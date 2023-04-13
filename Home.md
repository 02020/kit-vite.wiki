```ts
import type { ComponentInternalInstance, DefineComponent, Slot } from 'vue'
import { defineComponent, getCurrentInstance, renderSlot } from 'vue'

export type DefineTemplateComponent<
 Bindings extends object,
 Slots extends Record<string, Slot | undefined>,
 Props = {},
> = DefineComponent<Props> & {
  new(): { $slots: { default(_: Bindings & { $slots: Slots }): any } }
}

export type ReuseTemplateComponent<
  Bindings extends object,
  Slots extends Record<string, Slot | undefined>,
> = DefineComponent<Bindings> & {
  new(): { $slots: Slots }
}

const _map = new WeakMap<ComponentInternalInstance, Map<string | symbol, Slot | undefined>>()

function getTemplateRegistry() {

  const instance = getCurrentInstance()!.parent!
  if (!_map.has(instance))
    _map.set(instance, new Map())
  return _map.get(instance)!
}

export const DefineTemplate = defineComponent({
  props: {
    name: {
      type: String,
      default: 'default',
    },
  },
  setup(props, { slots }) {
    const reg = getTemplateRegistry()
    return () => {
      // register the render function
      reg.set(props.name, slots.default)
    }
  },
}) as DefineTemplateComponent<any, Record<string, Slot | undefined>, { name?: string }>

export const ReuseTemplate = defineComponent({
  inheritAttrs: false,
  props: {
    name: {
      type: String,
      default: 'default',
    },
  },
  setup(props, { attrs, slots }) {
    const reg = getTemplateRegistry()
    return () => {
      // get the render function from DefineTemplate
      const render = reg.get(props.name)

      return renderSlot({ default: render }, 'default', { ...attrs, $slots: slots })
    }
  },
}) as ReuseTemplateComponent<{ name?: string }, Record<string, Slot | undefined>>


export function createReusableTemplate<
  Bindings extends object,
  Slots extends Record<string, Slot | undefined> = Record<string, Slot | undefined>,
>() {
  // eslint-disable-next-line symbol-description
  const key = Symbol()

  const define = defineComponent((_, { slots }) => {
    const reg = getTemplateRegistry()
    return () => {
      reg.set(key, slots.default)
    }
  }) as DefineTemplateComponent<Bindings, Slots>

  const reuse = defineComponent({
    inheritAttrs: false,
    setup(_, { attrs, slots }) {
      const reg = getTemplateRegistry()
      return () => {
        const render = reg.get(key)

        return renderSlot({ default: render }, 'default', { ...attrs, $slots: slots })
      }
    },
  }) as ReuseTemplateComponent<Bindings, Slots>

  return makeDestructurable(
    { define, reuse },
    [define, reuse] as const,
  )
}

/**
 * @see What the hack? https://antfu.me/posts/destructuring-with-object-or-array
 */
function makeDestructurable<
  T extends Record<string, unknown>,
  A extends readonly any[],
>(obj: T, arr: A): T & A {
  const clone = { ...obj }
  Object.defineProperty(clone, Symbol.iterator, {
    enumerable: false,
    value() {
      let index = 0
      return {
        next: () => ({
          value: arr[index++],
          done: index > arr.length,
        }),
      }
    },
  })
  return clone as T & A
}

```