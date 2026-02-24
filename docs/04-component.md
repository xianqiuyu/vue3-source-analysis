# Vue3 组件系统深度解析

## 概述

Vue3 的组件系统是构建应用的核心。一个组件包含：状态（响应式数据）、模板（渲染）、生命周期、以及与外部的交互（props/emit/slots）。

## 组件生命周期

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Vue3 组件生命周期                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌──────────────────────────────────────────────────────────────────┐  │
│   │                       创建阶段                                    │  │
│   └──────────────────────────────────────────────────────────────────┘  │
│                                │                                         │
│                                ▼                                         │
│                   ┌────────────────────────┐                            │
│                   │    createComponentInstance                          │
│                   │       创建组件实例                                   │
│                   └────────────┬───────────┘                            │
│                                │                                         │
│                                ▼                                         │
│                   ┌────────────────────────┐                            │
│                   │     setupComponent                                   │
│                   │    设置组件（props、slots）                          │
│                   └────────────┬───────────┘                            │
│                                │                                         │
│                                ▼                                         │
│                   ┌────────────────────────┐                            │
│                   │    setup() 执行                                     │
│                   │    Composition API 入口                             │
│                   └────────────┬───────────┘                            │
│                                │                                         │
│   ┌──────────────────────────────────────────────────────────────────┐  │
│   │                       挂载阶段                                    │  │
│   └──────────────────────────────────────────────────────────────────┘  │
│                                │                                         │
│                                ▼                                         │
│   ┌─────────────────┐   ┌────────────────────────┐                      │
│   │  onBeforeMount  │──▶│    render() 执行        │                      │
│   │    挂载前        │   │    生成 VNode 树        │                      │
│   └─────────────────┘   └────────────┬───────────┘                      │
│                                      │                                   │
│                                      ▼                                   │
│                         ┌────────────────────────┐                      │
│                         │    patch / mount                               │
│                         │    创建真实 DOM                                │
│                         └────────────┬───────────┘                      │
│                                      │                                   │
│                                      ▼                                   │
│                         ┌─────────────────┐                             │
│                         │    onMounted    │                             │
│                         │     挂载后      │                             │
│                         └─────────────────┘                             │
│                                      │                                   │
│   ┌──────────────────────────────────────────────────────────────────┐  │
│   │                       更新阶段                                    │  │
│   └──────────────────────────────────────────────────────────────────┘  │
│                                      │                                   │
│                      ┌───────────────┘                                   │
│                      │ 响应式数据变化                                     │
│                      ▼                                                   │
│   ┌─────────────────┐   ┌────────────────────────┐                      │
│   │ onBeforeUpdate  │──▶│    re-render            │                      │
│   │    更新前        │   │    生成新 VNode 树      │                      │
│   └─────────────────┘   └────────────┬───────────┘                      │
│                                      │                                   │
│                                      ▼                                   │
│                         ┌────────────────────────┐                      │
│                         │       patch / diff                             │
│                         │    更新真实 DOM                                │
│                         └────────────┬───────────┘                      │
│                                      │                                   │
│                                      ▼                                   │
│                         ┌─────────────────┐                             │
│                         │   onUpdated     │                             │
│                         │    更新后       │                             │
│                         └─────────────────┘                             │
│                                      │                                   │
│   ┌──────────────────────────────────────────────────────────────────┐  │
│   │                       卸载阶段                                    │  │
│   └──────────────────────────────────────────────────────────────────┘  │
│                                      │                                   │
│   ┌─────────────────┐   ┌────────────────────────┐                      │
│   │ onBeforeUnmount │──▶│      unmount            │                      │
│   │    卸载前        │   │    移除 DOM、清理        │                      │
│   └─────────────────┘   └────────────┬───────────┘                      │
│                                      │                                   │
│                                      ▼                                   │
│                         ┌─────────────────┐                             │
│                         │  onUnmounted    │                             │
│                         │    卸载后       │                             │
│                         └─────────────────┘                             │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

## 1. 组件实例结构

### 1.1 ComponentInstance 接口

```typescript
interface ComponentInstance {
  uid: number                    // 唯一标识
  vnode: VNode                   // 组件 VNode
  type: Component                // 组件选项对象
  parent: ComponentInstance | null // 父组件实例
  
  // 状态
  props: Record<string, any>     // 组件属性
  attrs: Record<string, any>     // 非 props 属性
  slots: InternalSlots           // 插槽
  setupState: Record<string, any> // setup 返回值
  ctx: Record<string, any>        // 渲染上下文
  
  // 渲染
  render: Function | null        // 渲染函数
  subTree: VNode | null          // 组件的子树 VNode
  proxy: ComponentPublicInstance // 渲染代理
  
  // 生命周期
  isMounted: boolean
  isUnmounted: boolean
  
  // 生命周期钩子
  bc: Function[] | null    // beforeCreate
  c: Function[] | null     // created
  bm: Function[] | null    // beforeMount
  m: Function[] | null     // mounted
  bu: Function[] | null    // beforeUpdate
  u: Function[] | null     // updated
  bum: Function[] | null   // beforeUnmount
  um: Function[] | null    // unmounted
  
  // 依赖注入
  provides: Record<string | symbol, any>
  
  // 更新函数
  update: () => void
}
```

## 2. 组件创建流程

### 2.1 createComponentInstance

```typescript
/**
 * 创建组件实例
 */
function createComponentInstance(vnode, parent) {
  const type = vnode.type
  
  const instance = {
    uid: uid++,
    vnode,
    type,
    parent,
    
    // 初始化状态
    props: EMPTY_OBJ,
    attrs: EMPTY_OBJ,
    slots: EMPTY_OBJ,
    setupState: EMPTY_OBJ,
    ctx: EMPTY_OBJ,
    
    render: null,
    subTree: null,
    proxy: null,
    
    isMounted: false,
    isUnmounted: false,
    
    // 生命周期钩子
    bc: null, c: null, bm: null, m: null,
    bu: null, u: null, bum: null, um: null,
    
    // 继承父组件的 provides
    provides: parent ? parent.provides : Object.create(null),
    
    update: null!
  }
  
  // 创建渲染上下文
  instance.ctx = { _: instance }
  
  // 创建 emit 函数
  instance.emit = emit.bind(null, instance)
  
  return instance
}
```

### 2.2 setupComponent

```typescript
/**
 * 设置组件
 */
function setupComponent(instance) {
  const { props, children } = instance.vnode
  
  // 1. 初始化 props
  initProps(instance, props)
  
  // 2. 初始化 slots
  initSlots(instance, children)
  
  // 3. 设置有状态组件
  setupStatefulComponent(instance)
}

function setupStatefulComponent(instance) {
  const Component = instance.type
  
  // 创建公共实例代理
  instance.proxy = new Proxy(instance.ctx, PublicInstanceProxyHandlers)
  
  const { setup } = Component
  
  if (setup) {
    // 设置当前实例（供 composition API 使用）
    setCurrentInstance(instance)
    
    // 创建 setup 上下文
    const setupContext = createSetupContext(instance)
    
    // 执行 setup
    const setupResult = setup(instance.props, setupContext)
    
    // 重置当前实例
    setCurrentInstance(null)
    
    // 处理 setup 返回值
    handleSetupResult(instance, setupResult)
  } else {
    finishComponentSetup(instance)
  }
}
```

## 3. Setup 函数

### 3.1 Setup Context

```typescript
/**
 * setup 的第二个参数
 */
interface SetupContext {
  attrs: Record<string, any>
  slots: Slots
  emit: EmitFn
  expose: (exposed: Record<string, any>) => void
}

function createSetupContext(instance) {
  return {
    attrs: instance.attrs,
    slots: instance.slots,
    emit: instance.emit,
    expose: (exposed) => {
      instance.exposed = exposed
    }
  }
}
```

### 3.2 处理 Setup 返回值

```typescript
function handleSetupResult(instance, setupResult) {
  if (typeof setupResult === 'function') {
    // 返回 render 函数
    instance.render = setupResult
  } else if (typeof setupResult === 'object') {
    // 返回数据对象，使用 proxyRefs 自动解包
    instance.setupState = proxyRefs(setupResult)
  }
  
  finishComponentSetup(instance)
}

function finishComponentSetup(instance) {
  const Component = instance.type
  
  if (!instance.render) {
    // 使用组件选项中的 render
    if (Component.render) {
      instance.render = Component.render
    }
    // 或者编译 template（运行时编译）
  }
}
```

## 4. 组件代理（PublicInstance）

### 4.1 代理处理器

```typescript
/**
 * 公共实例代理处理器
 * 让模板/render 函数可以通过 this 访问数据
 */
const PublicInstanceProxyHandlers = {
  get({ _: instance }, key) {
    const { setupState, props, ctx } = instance
    
    // setupState 优先
    if (hasOwn(setupState, key)) {
      return setupState[key]
    }
    // 然后是 props
    else if (hasOwn(props, key)) {
      return props[key]
    }
    
    // 特殊属性
    switch (key) {
      case '$el':
        return instance.vnode.el
      case '$slots':
        return instance.slots
      case '$props':
        return instance.props
      case '$attrs':
        return instance.attrs
      case '$emit':
        return instance.emit
      case '$parent':
        return instance.parent?.proxy
      case '$root':
        return getRootInstance(instance).proxy
    }
    
    // 全局属性
    const publicGetter = publicPropertiesMap[key]
    if (publicGetter) {
      return publicGetter(instance)
    }
  },
  
  set({ _: instance }, key, value) {
    const { setupState, props } = instance
    
    if (hasOwn(setupState, key)) {
      setupState[key] = value
      return true
    }
    
    if (hasOwn(props, key)) {
      console.warn('Cannot mutate prop')
      return false
    }
    
    return true
  }
}
```

## 5. Props 处理

### 5.1 Props 初始化

```typescript
/**
 * 初始化 props
 */
function initProps(instance, rawProps) {
  const props = {}
  const attrs = {}
  
  const options = instance.type.props || {}
  
  if (rawProps) {
    for (const key in rawProps) {
      const value = rawProps[key]
      
      // 在 props 定义中 -> props
      // 否则 -> attrs
      if (key in options) {
        props[key] = value
      } else {
        attrs[key] = value
      }
    }
  }
  
  // 处理默认值
  for (const key in options) {
    if (!(key in props)) {
      const defaultValue = resolveDefault(options[key])
      if (defaultValue !== undefined) {
        props[key] = defaultValue
      }
    }
  }
  
  // props 使用 shallowReactive（不深度响应）
  instance.props = shallowReactive(props)
  instance.attrs = attrs
}
```

### 5.2 Props 验证

```typescript
/**
 * 开发模式下验证 props
 */
function validateProps(props, options) {
  for (const key in options) {
    const opt = options[key]
    const value = props[key]
    
    // 类型验证
    const expectedTypes = getExpectedTypes(opt)
    if (expectedTypes.length) {
      const isValid = expectedTypes.some(type => 
        validateType(value, type)
      )
      if (!isValid) {
        warn(`Invalid prop "${key}"`)
      }
    }
    
    // 必填验证
    if (opt.required && value === undefined) {
      warn(`Missing required prop "${key}"`)
    }
    
    // 自定义验证器
    if (opt.validator && !opt.validator(value)) {
      warn(`Invalid prop "${key}": custom validation failed`)
    }
  }
}
```

## 6. Emit 事件

### 6.1 Emit 实现

```typescript
/**
 * 触发组件事件
 */
function emit(instance, event, ...args) {
  const { props } = instance
  
  // 转换事件名: 'update' -> 'onUpdate'
  const handlerKey = toHandlerKey(camelize(event))
  
  const handler = props[handlerKey]
  
  if (handler) {
    handler(...args)
  }
}
```

### 6.2 v-model 实现

```typescript
// 组件上使用 v-model
// <Child v-model="value" />

// 编译为：
h(Child, {
  modelValue: value,
  'onUpdate:modelValue': (val) => value = val
})

// 子组件中
const Child = {
  props: ['modelValue'],
  emits: ['update:modelValue'],
  setup(props, { emit }) {
    const updateValue = (val) => {
      emit('update:modelValue', val)
    }
    return { updateValue }
  }
}
```

## 7. Slots 插槽

### 7.1 Slots 类型

```typescript
// 默认插槽
<Child>
  默认内容
</Child>

// 具名插槽
<Child>
  <template #header>头部</template>
  <template #footer>底部</template>
</Child>

// 作用域插槽
<Child>
  <template #default="{ item }">
    {{ item.name }}
  </template>
</Child>
```

### 7.2 Slots 初始化

```typescript
/**
 * 初始化插槽
 */
function initSlots(instance, children) {
  const slots = {}
  
  if (instance.vnode.shapeFlag & ShapeFlags.SLOTS_CHILDREN) {
    if (typeof children === 'function') {
      // 默认插槽
      slots.default = children
    } else if (typeof children === 'object') {
      // 具名插槽
      for (const key in children) {
        const value = children[key]
        slots[key] = typeof value === 'function'
          ? (props) => normalizeSlot(value(props))
          : () => normalizeSlot(value)
      }
    }
  }
  
  instance.slots = slots
}
```

## 8. 生命周期钩子

### 8.1 钩子注册

```typescript
/**
 * 创建生命周期钩子注册函数
 */
function createHook(lifecycle) {
  return (hook, target = currentInstance) => {
    if (target) {
      const hooks = target[lifecycle] || (target[lifecycle] = [])
      // 包装钩子，设置当前实例
      const wrappedHook = (...args) => {
        setCurrentInstance(target)
        const res = hook(...args)
        setCurrentInstance(null)
        return res
      }
      hooks.push(wrappedHook)
    }
  }
}

// 导出钩子函数
export const onBeforeMount = createHook('bm')
export const onMounted = createHook('m')
export const onBeforeUpdate = createHook('bu')
export const onUpdated = createHook('u')
export const onBeforeUnmount = createHook('bum')
export const onUnmounted = createHook('um')
```

### 8.2 钩子调用

```typescript
/**
 * 在合适的时机调用钩子
 */
function setupRenderEffect(instance, container, anchor) {
  instance.update = effect(() => {
    if (!instance.isMounted) {
      // 挂载流程
      
      // 调用 beforeMount 钩子
      if (instance.bm) {
        invokeArrayFns(instance.bm)
      }
      
      // 执行 render
      const subTree = (instance.subTree = instance.render())
      
      // patch
      patch(null, subTree, container, anchor)
      
      instance.isMounted = true
      
      // 调用 mounted 钩子（使用 queuePostFlushCb 延迟到 DOM 更新后）
      if (instance.m) {
        queuePostFlushCb(instance.m)
      }
      
    } else {
      // 更新流程
      
      // 调用 beforeUpdate 钩子
      if (instance.bu) {
        invokeArrayFns(instance.bu)
      }
      
      const prevTree = instance.subTree
      const nextTree = (instance.subTree = instance.render())
      
      patch(prevTree, nextTree, container, anchor)
      
      // 调用 updated 钩子
      if (instance.u) {
        queuePostFlushCb(instance.u)
      }
    }
  }, {
    scheduler: () => queueJob(instance.update)
  })
}
```

## 9. Provide / Inject

### 9.1 Provide 实现

```typescript
/**
 * 提供依赖
 */
export function provide(key, value) {
  const currentInstance = getCurrentInstance()
  
  if (currentInstance) {
    let provides = currentInstance.provides
    const parentProvides = currentInstance.parent?.provides
    
    // 首次提供时，创建新对象，原型指向父级
    if (provides === parentProvides) {
      provides = currentInstance.provides = Object.create(parentProvides)
    }
    
    provides[key] = value
  }
}
```

### 9.2 Inject 实现

```typescript
/**
 * 注入依赖
 */
export function inject(key, defaultValue, treatDefaultAsFactory = false) {
  const currentInstance = getCurrentInstance()
  
  if (currentInstance) {
    // 从父级的 provides 中获取
    const provides = currentInstance.parent?.provides
    
    if (provides && key in provides) {
      return provides[key]
    }
    
    // 使用默认值
    if (arguments.length > 1) {
      return treatDefaultAsFactory && typeof defaultValue === 'function'
        ? defaultValue()
        : defaultValue
    }
    
    warn(`injection "${key}" not found`)
  }
}
```

## 总结

Vue3 组件系统的核心要点：

1. **组件实例**：包含状态、渲染、生命周期等信息
2. **Setup 函数**：Composition API 的入口
3. **代理机制**：统一访问 setupState、props、ctx
4. **Props/Emit**：父子组件通信
5. **Slots**：内容分发机制
6. **生命周期**：在正确的时机调用钩子
7. **Provide/Inject**：跨层级依赖注入
