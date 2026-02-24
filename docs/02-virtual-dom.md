# Vue3 虚拟DOM与Diff算法深度解析

## 概述

虚拟DOM（Virtual DOM）是用 JavaScript 对象来描述真实 DOM 的一种方式。通过对比新旧虚拟DOM的差异（Diff），可以最小化真实DOM的操作，从而提升性能。

## 1. VNode 数据结构

### 1.1 VNode 接口定义

```typescript
interface VNode {
  __v_isVNode: true          // VNode 标识
  type: VNodeType            // 节点类型
  props: VNodeProps | null   // 属性
  children: VNodeChildren    // 子节点
  key: string | number | null // 用于 diff
  shapeFlag: number          // 形状标志位
  el: Element | null         // 真实 DOM 引用
  component: ComponentInstance | null // 组件实例
  anchor: Node | null        // 锚点
}

// 节点类型
type VNodeType = 
  | string           // 元素: 'div', 'span'
  | Component        // 组件
  | typeof Fragment  // 片段
  | typeof Text      // 文本
  | typeof Comment   // 注释
```

### 1.2 ShapeFlags 位运算优化

```typescript
/**
 * 使用位运算来高效地判断节点类型
 * 一个数字可以同时包含多个标志
 */
export const ShapeFlags = {
  ELEMENT: 1,                    // 0000 0001
  FUNCTIONAL_COMPONENT: 1 << 1,  // 0000 0010
  STATEFUL_COMPONENT: 1 << 2,    // 0000 0100
  TEXT_CHILDREN: 1 << 3,         // 0000 1000
  ARRAY_CHILDREN: 1 << 4,        // 0001 0000
  SLOTS_CHILDREN: 1 << 5,        // 0010 0000
  // 组件 = 函数式 | 有状态
  COMPONENT: (1 << 1) | (1 << 2) // 0000 0110
}

// 使用示例
const vnode = { shapeFlag: ShapeFlags.ELEMENT | ShapeFlags.ARRAY_CHILDREN }

// 判断是否是元素
if (vnode.shapeFlag & ShapeFlags.ELEMENT) { ... }

// 判断是否有数组子节点
if (vnode.shapeFlag & ShapeFlags.ARRAY_CHILDREN) { ... }
```

## 2. Patch 流程

### 2.1 整体流程图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Patch 渲染流程                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                         ┌───────────────┐                               │
│                         │     patch     │                               │
│                         │   入口函数     │                               │
│                         └───────┬───────┘                               │
│                                 │                                        │
│         ┌───────────────────────┼───────────────────────┐               │
│         │                       │                       │               │
│         ▼                       ▼                       ▼               │
│  ┌──────────────┐       ┌──────────────┐       ┌──────────────┐        │
│  │  Element     │       │  Component   │       │  Fragment    │        │
│  │  元素节点     │       │  组件节点     │       │  片段节点     │        │
│  └───────┬──────┘       └───────┬──────┘       └───────┬──────┘        │
│          │                       │                      │               │
│          ▼                       ▼                      ▼               │
│  ┌──────────────┐       ┌──────────────┐       ┌──────────────┐        │
│  │ patchElement │       │ mountComponent│      │ patchChildren│        │
│  │  或 mount    │       │ 或 update    │       │              │        │
│  └───────┬──────┘       └──────────────┘       └──────────────┘        │
│          │                                                              │
│          ▼                                                              │
│  ┌──────────────┐                                                       │
│  │ patchChildren│                                                       │
│  │ 子节点处理    │                                                       │
│  └───────┬──────┘                                                       │
│          │                                                              │
│          ▼                                                              │
│  ┌──────────────────────────────────────────────────────────────┐      │
│  │                      diff 算法                                │      │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐  │      │
│  │  │ 头头对比 │  │ 尾尾对比 │  │ 新增/删除│  │ 乱序（LIS优化）│  │      │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────────────┘  │      │
│  └──────────────────────────────────────────────────────────────┘      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 patch 入口函数

```typescript
/**
 * patch 核心入口
 * @param n1 旧 VNode (null 表示首次挂载)
 * @param n2 新 VNode
 * @param container 容器
 * @param anchor 锚点
 */
function patch(
  n1: VNode | null,
  n2: VNode,
  container: Element,
  anchor: Node | null = null,
  parentComponent: ComponentInstance | null = null
) {
  // 如果新旧节点类型不同，卸载旧节点
  if (n1 && !isSameVNodeType(n1, n2)) {
    unmount(n1)
    n1 = null
  }

  const { type, shapeFlag } = n2

  switch (type) {
    case Text:
      processText(n1, n2, container, anchor)
      break
    case Comment:
      processComment(n1, n2, container, anchor)
      break
    case Fragment:
      processFragment(n1, n2, container, anchor, parentComponent)
      break
    default:
      if (shapeFlag & ShapeFlags.ELEMENT) {
        processElement(n1, n2, container, anchor, parentComponent)
      } else if (shapeFlag & ShapeFlags.COMPONENT) {
        processComponent(n1, n2, container, anchor, parentComponent)
      }
  }
}

/**
 * 判断两个 VNode 是否是同类型
 * 同类型的条件：type 相同 && key 相同
 */
function isSameVNodeType(n1: VNode, n2: VNode): boolean {
  return n1.type === n2.type && n1.key === n2.key
}
```

## 3. Diff 算法详解

### 3.1 Vue3 快速 Diff 算法

Vue3 使用的是**快速 Diff 算法**，相比 Vue2 的双端 Diff 有以下优化：

1. **预处理**：头部和尾部的相同节点直接 patch
2. **最长递增子序列**：最小化移动操作

### 3.2 Diff 五步曲

```typescript
function patchKeyedChildren(
  c1: VNode[],  // 旧子节点
  c2: VNode[],  // 新子节点
  container: Element,
  parentAnchor: Node | null
) {
  let i = 0
  const l2 = c2.length
  let e1 = c1.length - 1  // 旧子节点末尾索引
  let e2 = l2 - 1          // 新子节点末尾索引

  // ========== 第一步：从头部开始同步 ==========
  // (a b) c
  // (a b) d e
  while (i <= e1 && i <= e2) {
    const n1 = c1[i]
    const n2 = c2[i]
    if (isSameVNodeType(n1, n2)) {
      patch(n1, n2, container)
    } else {
      break
    }
    i++
  }

  // ========== 第二步：从尾部开始同步 ==========
  // a (b c)
  // d e (b c)
  while (i <= e1 && i <= e2) {
    const n1 = c1[e1]
    const n2 = c2[e2]
    if (isSameVNodeType(n1, n2)) {
      patch(n1, n2, container)
    } else {
      break
    }
    e1--
    e2--
  }

  // ========== 第三步：处理仅有新增的情况 ==========
  // (a b)
  // (a b) c d
  // i = 2, e1 = 1, e2 = 3
  // 需要新增 c2[2] 到 c2[3]
  if (i > e1) {
    if (i <= e2) {
      const nextPos = e2 + 1
      const anchor = nextPos < l2 ? c2[nextPos].el : parentAnchor
      while (i <= e2) {
        patch(null, c2[i], container, anchor)
        i++
      }
    }
  }

  // ========== 第四步：处理仅有删除的情况 ==========
  // (a b) c d
  // (a b)
  // i = 2, e1 = 3, e2 = 1
  // 需要删除 c1[2] 到 c1[3]
  else if (i > e2) {
    while (i <= e1) {
      unmount(c1[i])
      i++
    }
  }

  // ========== 第五步：处理乱序情况 ==========
  // [i ... e1]: a b [c d e] f g
  // [i ... e2]: a b [e d c h] f g
  else {
    const s1 = i  // 旧子节点乱序部分起点
    const s2 = i  // 新子节点乱序部分起点

    // 5.1 建立新节点 key -> index 的映射
    const keyToNewIndexMap = new Map()
    for (i = s2; i <= e2; i++) {
      const nextChild = c2[i]
      if (nextChild.key != null) {
        keyToNewIndexMap.set(nextChild.key, i)
      }
    }

    // 5.2 遍历旧节点，复用或删除
    let j
    let patched = 0
    const toBePatched = e2 - s2 + 1  // 需要处理的新节点数量
    let moved = false
    let maxNewIndexSoFar = 0

    // newIndexToOldIndexMap:
    // 索引是新子节点的相对索引
    // 值是旧子节点的索引 + 1（0 表示新增）
    const newIndexToOldIndexMap = new Array(toBePatched).fill(0)

    for (i = s1; i <= e1; i++) {
      const prevChild = c1[i]

      // 已经处理的数量 >= 需要处理的数量，剩余的都删除
      if (patched >= toBePatched) {
        unmount(prevChild)
        continue
      }

      let newIndex
      if (prevChild.key != null) {
        // 有 key，从映射中查找
        newIndex = keyToNewIndexMap.get(prevChild.key)
      } else {
        // 没有 key，遍历查找
        for (j = s2; j <= e2; j++) {
          if (newIndexToOldIndexMap[j - s2] === 0 &&
              isSameVNodeType(prevChild, c2[j])) {
            newIndex = j
            break
          }
        }
      }

      if (newIndex === undefined) {
        // 没找到，删除
        unmount(prevChild)
      } else {
        // 找到了
        newIndexToOldIndexMap[newIndex - s2] = i + 1

        // 判断是否需要移动
        if (newIndex >= maxNewIndexSoFar) {
          maxNewIndexSoFar = newIndex
        } else {
          moved = true
        }

        patch(prevChild, c2[newIndex], container)
        patched++
      }
    }

    // 5.3 移动和挂载
    // 使用最长递增子序列优化移动
    const increasingNewIndexSequence = moved
      ? getSequence(newIndexToOldIndexMap)
      : []
    j = increasingNewIndexSequence.length - 1

    // 从后往前遍历
    for (i = toBePatched - 1; i >= 0; i--) {
      const nextIndex = s2 + i
      const nextChild = c2[nextIndex]
      const anchor = nextIndex + 1 < l2 ? c2[nextIndex + 1].el : parentAnchor

      if (newIndexToOldIndexMap[i] === 0) {
        // 新增节点
        patch(null, nextChild, container, anchor)
      } else if (moved) {
        // 需要移动
        if (j < 0 || i !== increasingNewIndexSequence[j]) {
          // 不在最长递增子序列中，需要移动
          insert(nextChild.el!, container, anchor)
        } else {
          // 在最长递增子序列中，不需要移动
          j--
        }
      }
    }
  }
}
```

### 3.3 最长递增子序列（LIS）

```typescript
/**
 * 获取最长递增子序列的索引
 * 
 * 输入: [2, 3, 1, 5, 6, 8, 7, 9, 4]
 * 输出: [1, 3, 4, 7] (对应值 3, 5, 6, 9)
 * 
 * 这些索引对应的元素不需要移动
 */
function getSequence(arr: number[]): number[] {
  const p = arr.slice()  // 记录前驱索引
  const result = [0]     // 存储索引
  let i, j, u, v, c
  const len = arr.length

  for (i = 0; i < len; i++) {
    const arrI = arr[i]
    if (arrI !== 0) {  // 0 表示新增的节点，跳过
      j = result[result.length - 1]
      if (arr[j] < arrI) {
        // arrI 大于最后一个，直接追加
        p[i] = j
        result.push(i)
        continue
      }

      // 二分查找，找到第一个大于 arrI 的位置
      u = 0
      v = result.length - 1
      while (u < v) {
        c = (u + v) >> 1
        if (arr[result[c]] < arrI) {
          u = c + 1
        } else {
          v = c
        }
      }

      // 替换
      if (arrI < arr[result[u]]) {
        if (u > 0) {
          p[i] = result[u - 1]
        }
        result[u] = i
      }
    }
  }

  // 回溯，构建最终结果
  u = result.length
  v = result[u - 1]
  while (u-- > 0) {
    result[u] = v
    v = p[v]
  }

  return result
}
```

## 4. 图解 Diff 过程

### 4.1 简单情况：头部新增

```
旧: a b c
新: d a b c

第一步（头对头）: a != d, 停止
第二步（尾对尾）: c == c, b == b, a == a
第三步: i > e1 (0 > -1), 需要新增 d

结果: 在头部插入 d
```

### 4.2 简单情况：尾部删除

```
旧: a b c d
新: a b

第一步（头对头）: a == a, b == b, 停止
第二步（尾对尾）: d != b, 停止
第四步: i > e2 (2 > 1), 需要删除 c, d

结果: 删除 c 和 d
```

### 4.3 复杂情况：乱序

```
旧: a b c d e f g
新: a b e c d h f g

第一步（头对头）: a == a, b == b, 停止于 i=2
第二步（尾对尾）: g == g, f == f, 停止于 e1=4, e2=5

乱序部分:
旧: [c d e]
新: [e c d h]

建立映射: { e: 2, c: 3, d: 4, h: 5 }

newIndexToOldIndexMap 计算后:
[5, 3, 4, 0]  // 0 表示 h 是新增

LIS: [1, 2] (对应 c, d 不需要移动)

操作:
1. 新增 h
2. 移动 e 到正确位置
3. c, d 不动
```

## 5. 性能优化点

### 5.1 静态提升（Static Hoisting）

```html
<div>
  <span>静态文本</span>  <!-- 可以提升 -->
  <span>{{ dynamic }}</span>
</div>
```

编译后：
```javascript
// 静态 VNode 提升到模块作用域
const _hoisted = createVNode('span', null, '静态文本')

function render(ctx) {
  return createVNode('div', null, [
    _hoisted,  // 直接复用
    createVNode('span', null, ctx.dynamic)
  ])
}
```

### 5.2 Patch Flags

```typescript
const PatchFlags = {
  TEXT: 1,           // 动态文本
  CLASS: 1 << 1,     // 动态 class
  STYLE: 1 << 2,     // 动态 style
  PROPS: 1 << 3,     // 动态 props
  FULL_PROPS: 1 << 4, // 需要完整对比
  HYDRATE_EVENTS: 1 << 5,
  STABLE_FRAGMENT: 1 << 6,
  KEYED_FRAGMENT: 1 << 7,
  UNKEYED_FRAGMENT: 1 << 8,
  NEED_PATCH: 1 << 9,
  DYNAMIC_SLOTS: 1 << 10,
  DEV_ROOT_FRAGMENT: 1 << 11,
  HOISTED: -1,
  BAIL: -2
}
```

## 总结

Vue3 虚拟 DOM 的核心优化：

1. **VNode 结构优化**：使用 ShapeFlags 位运算
2. **快速 Diff 算法**：预处理 + 最长递增子序列
3. **静态提升**：编译时优化，减少运行时开销
4. **Patch Flags**：标记动态部分，靶向更新
