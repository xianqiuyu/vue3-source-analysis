# Vue3 响应式系统深度解析

## 概述

Vue3 的响应式系统是整个框架的基石，它使用 **Proxy** 替代了 Vue2 的 `Object.defineProperty`，带来了更强大的功能和更好的性能。

## 核心流程图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        响应式系统工作流程                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌──────────────┐                                                       │
│   │   reactive   │                                                       │
│   │   创建代理    │                                                       │
│   └───────┬──────┘                                                       │
│           │                                                              │
│           ▼                                                              │
│   ┌──────────────┐     读取属性      ┌──────────────┐                    │
│   │    Proxy     │─────────────────▶│    track     │                    │
│   │    代理对象   │                   │   依赖收集    │                    │
│   └───────┬──────┘                   └───────┬──────┘                    │
│           │                                   │                          │
│           │ 修改属性                           ▼                          │
│           │                          ┌──────────────┐                    │
│           └─────────────────────────▶│   trigger    │                    │
│                                       │   触发更新   │                    │
│                                       └───────┬──────┘                    │
│                                               │                          │
│                                               ▼                          │
│                                       ┌──────────────┐                    │
│                                       │   effects    │                    │
│                                       │  执行副作用   │                    │
│                                       └──────────────┘                    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

## 1. reactive 实现原理

### 1.1 为什么使用 Proxy？

| 对比项 | Object.defineProperty | Proxy |
|--------|----------------------|-------|
| 监听新属性 | ❌ 需要 `Vue.set()` | ✅ 自动监听 |
| 监听数组索引 | ❌ 需要重写方法 | ✅ 自动监听 |
| 监听 delete | ❌ 不支持 | ✅ `deleteProperty` |
| 监听 in 操作 | ❌ 不支持 | ✅ `has` |
| 监听 for...in | ❌ 不支持 | ✅ `ownKeys` |
| 性能 | 初始化时递归 | 惰性代理 |

### 1.2 核心代码解析

```typescript
/**
 * reactive 核心实现
 * @see packages/reactivity/src/reactive.ts
 */
export function reactive<T extends object>(target: T): T {
  // 如果是只读对象，直接返回
  if (isReadonly(target)) {
    return target
  }
  return createReactiveObject(
    target,
    false,           // 非只读
    mutableHandlers, // 可变对象的处理器
    mutableCollectionHandlers, // 集合类型处理器
    reactiveMap      // 缓存 Map
  )
}

function createReactiveObject(
  target: object,
  isReadonly: boolean,
  baseHandlers: ProxyHandler<any>,
  collectionHandlers: ProxyHandler<any>,
  proxyMap: WeakMap<object, any>
) {
  // 非对象直接返回
  if (!isObject(target)) {
    return target
  }

  // 已经是代理对象，直接返回
  if (target[ReactiveFlags.RAW]) {
    return target
  }

  // 从缓存中获取
  const existingProxy = proxyMap.get(target)
  if (existingProxy) {
    return existingProxy
  }

  // 创建代理
  const proxy = new Proxy(target, baseHandlers)
  
  // 缓存
  proxyMap.set(target, proxy)
  
  return proxy
}
```

### 1.3 Proxy Handlers 详解

```typescript
/**
 * 可变对象的 handlers
 */
const mutableHandlers: ProxyHandler<object> = {
  // 读取属性
  get(target, key, receiver) {
    // 特殊 key 处理
    if (key === ReactiveFlags.IS_REACTIVE) return true
    if (key === ReactiveFlags.RAW) return target

    const res = Reflect.get(target, key, receiver)

    // 收集依赖
    track(target, TrackOpTypes.GET, key)

    // 惰性代理：只有访问时才递归
    if (isObject(res)) {
      return reactive(res)
    }

    return res
  },

  // 设置属性
  set(target, key, value, receiver) {
    const oldValue = target[key]
    const result = Reflect.set(target, key, value, receiver)

    // 只有值真正改变时才触发更新
    if (hasChanged(value, oldValue)) {
      trigger(target, TriggerOpTypes.SET, key, value, oldValue)
    }

    return result
  },

  // 删除属性
  deleteProperty(target, key) {
    const hadKey = hasOwn(target, key)
    const result = Reflect.deleteProperty(target, key)

    if (result && hadKey) {
      trigger(target, TriggerOpTypes.DELETE, key)
    }

    return result
  },

  // in 操作符
  has(target, key) {
    track(target, TrackOpTypes.HAS, key)
    return Reflect.has(target, key)
  },

  // for...in / Object.keys
  ownKeys(target) {
    track(target, TrackOpTypes.ITERATE, ITERATE_KEY)
    return Reflect.ownKeys(target)
  }
}
```

## 2. effect 与依赖收集

### 2.1 数据结构设计

```
targetMap (WeakMap)
  └── target1 (原始对象)
        └── depsMap (Map)
              ├── key1 (属性名)
              │     └── dep (Set<ReactiveEffect>)
              │           ├── effect1
              │           └── effect2
              └── key2
                    └── dep (Set<ReactiveEffect>)
                          └── effect3
```

### 2.2 effect 函数实现

```typescript
/**
 * effect 核心实现
 */
export function effect<T = any>(
  fn: () => T,
  options?: ReactiveEffectOptions
): ReactiveEffectRunner {
  // 创建 ReactiveEffect 实例
  const _effect = new ReactiveEffect(fn, options?.scheduler)

  // 合并选项
  if (options) {
    extend(_effect, options)
  }

  // 非 lazy 模式立即执行
  if (!options?.lazy) {
    _effect.run()
  }

  // 返回 runner
  const runner = _effect.run.bind(_effect)
  runner.effect = _effect
  return runner
}

class ReactiveEffect<T = any> {
  active = true
  deps: Dep[] = []  // 反向收集，用于清理
  parent: ReactiveEffect | undefined = undefined

  constructor(
    public fn: () => T,
    public scheduler: EffectScheduler | null = null
  ) {}

  run() {
    if (!this.active) {
      return this.fn()
    }

    // 保存之前的 activeEffect
    let parent: ReactiveEffect | undefined = activeEffect
    let lastShouldTrack = shouldTrack

    while (parent) {
      if (parent === this) {
        // 防止循环依赖
        return
      }
      parent = parent.parent
    }

    try {
      this.parent = activeEffect
      activeEffect = this
      shouldTrack = true

      // 清除旧依赖（解决分支切换问题）
      cleanupEffect(this)

      return this.fn()
    } finally {
      activeEffect = this.parent
      shouldTrack = lastShouldTrack
      this.parent = undefined
    }
  }

  stop() {
    if (this.active) {
      cleanupEffect(this)
      this.onStop?.()
      this.active = false
    }
  }
}
```

### 2.3 track 依赖收集

```typescript
/**
 * 依赖收集
 */
export function track(target: object, type: TrackOpTypes, key: unknown) {
  // 没有活跃的 effect，不需要收集
  if (!shouldTrack || !activeEffect) {
    return
  }

  // 获取或创建 target 的依赖 Map
  let depsMap = targetMap.get(target)
  if (!depsMap) {
    targetMap.set(target, (depsMap = new Map()))
  }

  // 获取或创建 key 的依赖 Set
  let dep = depsMap.get(key)
  if (!dep) {
    depsMap.set(key, (dep = createDep()))
  }

  // 收集依赖
  trackEffects(dep)
}

function trackEffects(dep: Dep) {
  // 避免重复收集
  if (dep.has(activeEffect!)) return

  // 添加到 dep
  dep.add(activeEffect!)
  
  // 反向收集（用于清理）
  activeEffect!.deps.push(dep)
}
```

### 2.4 trigger 触发更新

```typescript
/**
 * 触发更新
 */
export function trigger(
  target: object,
  type: TriggerOpTypes,
  key?: unknown,
  newValue?: unknown,
  oldValue?: unknown
) {
  const depsMap = targetMap.get(target)
  if (!depsMap) {
    return
  }

  // 收集需要执行的 effects
  let deps: (Dep | undefined)[] = []

  if (key !== void 0) {
    deps.push(depsMap.get(key))
  }

  // 处理数组 length 变化
  if (type === TriggerOpTypes.ADD && isArray(target)) {
    deps.push(depsMap.get('length'))
  }

  // 执行 effects
  const effects: ReactiveEffect[] = []
  for (const dep of deps) {
    if (dep) {
      effects.push(...dep)
    }
  }

  triggerEffects(createDep(effects))
}

function triggerEffects(dep: Dep) {
  // 创建新集合遍历，避免无限循环
  const effects = [...dep]

  for (const effect of effects) {
    // 避免执行当前正在执行的 effect
    if (effect !== activeEffect) {
      if (effect.scheduler) {
        // 有调度器，使用调度器执行
        effect.scheduler()
      } else {
        // 直接执行
        effect.run()
      }
    }
  }
}
```

## 3. ref 实现原理

### 3.1 为什么需要 ref？

- Proxy 只能代理对象，无法代理基本类型值
- ref 通过包装对象 `{ value: xxx }` 实现基本类型的响应式

### 3.2 核心实现

```typescript
/**
 * ref 实现
 */
export function ref<T>(value: T): Ref<T> {
  return createRef(value, false)
}

function createRef(rawValue: unknown, shallow: boolean) {
  // 已经是 ref，直接返回
  if (isRef(rawValue)) {
    return rawValue
  }
  return new RefImpl(rawValue, shallow)
}

class RefImpl<T> {
  private _value: T
  private _rawValue: T
  public dep?: Dep = undefined
  public readonly __v_isRef = true

  constructor(value: T, public readonly __v_isShallow: boolean) {
    this._rawValue = __v_isShallow ? value : toRaw(value)
    // 如果是对象，使用 reactive 包装
    this._value = __v_isShallow ? value : toReactive(value)
  }

  get value() {
    // 收集依赖
    trackRefValue(this)
    return this._value
  }

  set value(newVal) {
    // 比较原始值
    newVal = this.__v_isShallow ? newVal : toRaw(newVal)
    if (hasChanged(newVal, this._rawValue)) {
      this._rawValue = newVal
      this._value = this.__v_isShallow ? newVal : toReactive(newVal)
      // 触发更新
      triggerRefValue(this)
    }
  }
}
```

## 4. computed 实现原理

### 4.1 特性

- **惰性求值**：只有访问时才计算
- **缓存**：依赖不变时，返回缓存值
- **响应式**：依赖变化时，重新计算

### 4.2 核心实现

```typescript
/**
 * computed 实现
 */
export function computed<T>(
  getterOrOptions: ComputedGetter<T> | WritableComputedOptions<T>
) {
  let getter: ComputedGetter<T>
  let setter: ComputedSetter<T>

  // 处理参数
  const onlyGetter = isFunction(getterOrOptions)
  if (onlyGetter) {
    getter = getterOrOptions
    setter = NOOP
  } else {
    getter = getterOrOptions.get
    setter = getterOrOptions.set
  }

  return new ComputedRefImpl(getter, setter)
}

class ComputedRefImpl<T> {
  public dep?: Dep = undefined
  private _value!: T
  public readonly effect: ReactiveEffect<T>
  public readonly __v_isRef = true
  public _dirty = true  // 脏标记

  constructor(
    getter: ComputedGetter<T>,
    private readonly _setter: ComputedSetter<T>
  ) {
    // 创建内部 effect
    this.effect = new ReactiveEffect(getter, () => {
      // 调度器：依赖变化时，标记为脏
      if (!this._dirty) {
        this._dirty = true
        // 触发依赖于这个 computed 的 effect
        triggerRefValue(this)
      }
    })
  }

  get value() {
    // 收集依赖
    trackRefValue(this)

    // 脏了才重新计算
    if (this._dirty) {
      this._dirty = false
      this._value = this.effect.run()!
    }

    return this._value
  }

  set value(newValue: T) {
    this._setter(newValue)
  }
}
```

## 5. 关键问题解析

### 5.1 为什么使用 WeakMap？

```typescript
const targetMap = new WeakMap<object, Map<any, Dep>>()
```

- **弱引用**：当原始对象被垃圾回收时，相关依赖也会被回收
- **键必须是对象**：正好符合需求
- **防止内存泄漏**：不会阻止垃圾回收

### 5.2 嵌套 effect 如何处理？

```typescript
effect(() => {
  console.log(obj.a)    // effect1
  effect(() => {
    console.log(obj.b)  // effect2
  })
  console.log(obj.c)    // 应该是 effect1
})
```

解决方案：使用 **effectStack**（Vue3.2+ 使用 parent 指针优化）

### 5.3 分支切换问题

```typescript
effect(() => {
  document.body.innerHTML = obj.ok ? obj.text : 'not'
})
```

当 `obj.ok` 变为 `false` 后，`obj.text` 的变化不应该触发更新。

解决方案：每次 effect 执行前，**清除旧依赖**，重新收集。

### 5.4 无限循环问题

```typescript
effect(() => {
  obj.count++  // 先读取，再设置
})
```

解决方案：在 trigger 时，如果 effect 正在执行，跳过它。

## 总结

Vue3 响应式系统的核心：

1. **Proxy** 实现属性拦截
2. **track** 在 getter 中收集依赖
3. **trigger** 在 setter 中触发更新
4. **effect** 管理副作用函数
5. **WeakMap** 存储依赖关系，防止内存泄漏
