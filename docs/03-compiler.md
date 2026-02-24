# Vue3 编译器原理深度解析

## 概述

Vue3 编译器负责将模板（template）转换为渲染函数（render function）。编译过程分为三个阶段：

```
Template → Parse → AST → Transform → 优化AST → Codegen → Render Function
```

## 编译流程图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          Vue3 编译器流程                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                       Template 模板                              │   │
│   │   <div class="container">                                       │   │
│   │     <span>{{ msg }}</span>                                      │   │
│   │   </div>                                                        │   │
│   └───────────────────────────┬─────────────────────────────────────┘   │
│                               │                                          │
│                               ▼                                          │
│   ┌───────────────────────────────────────────────────────────────────┐ │
│   │                         Parse 解析                                │ │
│   │  • 词法分析 (Tokenize)                                           │ │
│   │  • 语法分析 (Parse)                                              │ │
│   │  • 构建 AST                                                      │ │
│   └───────────────────────────┬───────────────────────────────────────┘ │
│                               │                                          │
│                               ▼                                          │
│   ┌───────────────────────────────────────────────────────────────────┐ │
│   │                          AST                                      │ │
│   │  {                                                                │ │
│   │    type: ROOT,                                                    │ │
│   │    children: [{                                                   │ │
│   │      type: ELEMENT,                                               │ │
│   │      tag: 'div',                                                  │ │
│   │      children: [...]                                              │ │
│   │    }]                                                             │ │
│   │  }                                                                │ │
│   └───────────────────────────┬───────────────────────────────────────┘ │
│                               │                                          │
│                               ▼                                          │
│   ┌───────────────────────────────────────────────────────────────────┐ │
│   │                       Transform 转换                              │ │
│   │  • 遍历 AST                                                      │ │
│   │  • 应用转换插件                                                   │ │
│   │  • 静态分析与标记                                                 │ │
│   │  • 代码生成节点 (codegenNode)                                    │ │
│   └───────────────────────────┬───────────────────────────────────────┘ │
│                               │                                          │
│                               ▼                                          │
│   ┌───────────────────────────────────────────────────────────────────┐ │
│   │                       Codegen 代码生成                            │ │
│   │  • 遍历 codegenNode                                              │ │
│   │  • 生成 render 函数代码                                          │ │
│   └───────────────────────────┬───────────────────────────────────────┘ │
│                               │                                          │
│                               ▼                                          │
│   ┌───────────────────────────────────────────────────────────────────┐ │
│   │                     Render Function                               │ │
│   │  function render(_ctx) {                                          │ │
│   │    return createVNode("div", { class: "container" }, [            │ │
│   │      createVNode("span", null, toDisplayString(_ctx.msg))         │ │
│   │    ])                                                             │ │
│   │  }                                                                │ │
│   └───────────────────────────────────────────────────────────────────┘ │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

## 1. Parse 解析阶段

### 1.1 AST 节点类型

```typescript
const NodeTypes = {
  ROOT: 0,              // 根节点
  ELEMENT: 1,           // 元素 <div>
  TEXT: 2,              // 文本
  COMMENT: 3,           // 注释 <!-- -->
  SIMPLE_EXPRESSION: 4, // 简单表达式
  INTERPOLATION: 5,     // 插值 {{ }}
  ATTRIBUTE: 6,         // 属性 class="foo"
  DIRECTIVE: 7,         // 指令 v-if, :prop, @click
  // ...更多类型
}
```

### 1.2 Parse 核心实现

```typescript
/**
 * 解析模板入口
 */
export function parse(content: string): RootNode {
  // 创建解析上下文
  const context = createParserContext(content)
  
  // 解析子节点
  const children = parseChildren(context, [])
  
  // 返回根节点
  return {
    type: NodeTypes.ROOT,
    children,
    loc: getSelection(context, { offset: 0, line: 1, column: 1 })
  }
}

/**
 * 解析子节点
 */
function parseChildren(context, ancestors) {
  const nodes = []
  
  while (!isEnd(context, ancestors)) {
    const s = context.source
    let node
    
    if (s.startsWith('{{')) {
      // 插值表达式
      node = parseInterpolation(context)
    } else if (s[0] === '<') {
      if (s.startsWith('<!--')) {
        // 注释
        node = parseComment(context)
      } else if (/[a-z]/i.test(s[1])) {
        // 元素
        node = parseElement(context, ancestors)
      }
    }
    
    // 文本
    if (!node) {
      node = parseText(context)
    }
    
    nodes.push(node)
  }
  
  return nodes
}
```

### 1.3 解析元素

```typescript
function parseElement(context, ancestors) {
  // 1. 解析开始标签
  const element = parseTag(context, 'start')
  
  // 自闭合标签
  if (element.isSelfClosing) {
    return element
  }
  
  // 2. 递归解析子节点
  ancestors.push(element)
  element.children = parseChildren(context, ancestors)
  ancestors.pop()
  
  // 3. 解析结束标签
  if (startsWithEndTagOpen(context.source, element.tag)) {
    parseTag(context, 'end')
  }
  
  return element
}
```

### 1.4 解析指令

```typescript
/**
 * 解析指令
 * v-if, v-for, v-bind(:), v-on(@), v-slot(#)
 */
function parseDirective(name, value, start, context) {
  let dirName, arg, modifiers = []
  
  if (name.startsWith(':')) {
    // :prop -> v-bind:prop
    dirName = 'bind'
    arg = { content: name.slice(1), isStatic: true }
  } else if (name.startsWith('@')) {
    // @click -> v-on:click
    dirName = 'on'
    const [argName, ...mods] = name.slice(1).split('.')
    arg = { content: argName, isStatic: true }
    modifiers = mods
  } else if (name.startsWith('#')) {
    // #default -> v-slot:default
    dirName = 'slot'
    arg = { content: name.slice(1), isStatic: true }
  } else {
    // v-xxx:arg.mod
    const [dir, ...rest] = name.slice(2).split(':')
    dirName = dir
    // 解析参数和修饰符
  }
  
  return {
    type: NodeTypes.DIRECTIVE,
    name: dirName,
    exp: value ? { content: value.content } : undefined,
    arg,
    modifiers
  }
}
```

## 2. Transform 转换阶段

### 2.1 转换上下文

```typescript
interface TransformContext {
  root: RootNode
  parent: ParentNode | null
  currentNode: TemplateChildNode | null
  childIndex: number
  helpers: Map<symbol, number>
  nodeTransforms: NodeTransform[]
  directiveTransforms: Record<string, DirectiveTransform>
  
  // 辅助函数
  helper<T extends symbol>(name: T): T
  removeHelper<T extends symbol>(name: T): void
  replaceNode(node: TemplateChildNode): void
  removeNode(node?: TemplateChildNode): void
  onNodeRemoved(): void
}
```

### 2.2 核心转换插件

```typescript
// 内置转换插件列表
const nodeTransforms = [
  transformOnce,       // v-once
  transformIf,         // v-if/v-else/v-else-if
  transformMemo,       // v-memo
  transformFor,        // v-for
  transformFilter,     // 过滤器 (Vue2 兼容)
  trackVForSlotScopes,
  transformExpression, // 表达式转换
  transformSlotOutlet, // <slot>
  transformElement,    // 元素转换
  trackSlotScopes,
  transformText        // 文本转换
]

const directiveTransforms = {
  bind: transformBind,   // v-bind
  on: transformOn,       // v-on
  cloak: transformCloak, // v-cloak
  model: transformModel  // v-model
}
```

### 2.3 Transform 核心流程

```typescript
/**
 * 转换 AST
 */
export function transform(root: RootNode, options: TransformOptions) {
  // 创建转换上下文
  const context = createTransformContext(root, options)
  
  // 遍历 AST
  traverseNode(root, context)
  
  // 静态提升
  if (options.hoistStatic) {
    hoistStatic(root, context)
  }
  
  // 创建根节点的 codegenNode
  if (!options.ssr) {
    createRootCodegen(root, context)
  }
  
  // 收集 helpers
  root.helpers = new Set([...context.helpers.keys()])
}

/**
 * 遍历节点
 */
function traverseNode(node, context) {
  context.currentNode = node
  
  // 应用所有转换插件
  const { nodeTransforms } = context
  const exitFns = []
  
  for (const transform of nodeTransforms) {
    // 执行转换，可能返回退出函数
    const onExit = transform(node, context)
    if (onExit) {
      exitFns.push(onExit)
    }
    
    // 节点可能被移除或替换
    if (!context.currentNode) {
      return
    }
  }
  
  // 递归处理子节点
  switch (node.type) {
    case NodeTypes.IF:
      for (const branch of node.branches) {
        traverseNode(branch, context)
      }
      break
    case NodeTypes.FOR:
    case NodeTypes.ELEMENT:
    case NodeTypes.ROOT:
      traverseChildren(node, context)
      break
  }
  
  // 执行退出函数（逆序）
  context.currentNode = node
  let i = exitFns.length
  while (i--) {
    exitFns[i]()
  }
}
```

### 2.4 v-if 转换示例

```typescript
/**
 * v-if 转换
 */
export const transformIf = createStructuralDirectiveTransform(
  /^(if|else|else-if)$/,
  (node, dir, context) => {
    return processIf(node, dir, context, (ifNode, branch, isRoot) => {
      // 返回退出函数
      return () => {
        if (isRoot) {
          // 创建 codegenNode
          ifNode.codegenNode = createCodegenNodeForBranch(branch, 0, context)
        } else {
          // 链接分支
          const parentCondition = getParentCondition(ifNode.codegenNode!)
          parentCondition.alternate = createCodegenNodeForBranch(
            branch,
            ifNode.branches.length - 1,
            context
          )
        }
      }
    })
  }
)
```

## 3. Codegen 代码生成阶段

### 3.1 代码生成上下文

```typescript
interface CodegenContext {
  code: string
  indentLevel: number
  map?: SourceMapGenerator
  
  // 辅助方法
  push(code: string, node?: CodegenNode): void
  indent(): void
  deindent(): void
  newline(): void
}
```

### 3.2 Codegen 核心实现

```typescript
/**
 * 代码生成入口
 */
export function generate(ast: RootNode, options: CodegenOptions = {}) {
  const context = createCodegenContext(ast, options)
  const { push, indent, deindent, newline } = context
  
  // 生成 helper 导入
  genFunctionPreamble(ast, context)
  
  // 生成 render 函数签名
  const functionName = 'render'
  const args = ['_ctx', '_cache']
  push(`function ${functionName}(${args.join(', ')}) {`)
  indent()
  
  // 生成 with 块（开发模式）
  if (ast.hoists.length) {
    push(`const { ${ast.helpers.map(aliasHelper).join(', ')} } = _Vue`)
    newline()
  }
  
  // 生成返回语句
  push(`return `)
  
  // 生成 VNode 树
  if (ast.codegenNode) {
    genNode(ast.codegenNode, context)
  } else {
    push(`null`)
  }
  
  // 关闭函数
  deindent()
  push(`}`)
  
  return {
    code: context.code,
    ast,
    preamble: '', // SSR 使用
    map: context.map?.toJSON()
  }
}
```

### 3.3 生成 VNode 调用

```typescript
/**
 * 生成 VNode 调用
 */
function genVNodeCall(node, context) {
  const { push, helper } = context
  const {
    tag,
    props,
    children,
    patchFlag,
    dynamicProps,
    isBlock
  } = node
  
  // 选择创建函数
  if (isBlock) {
    push(`(${helper(OPEN_BLOCK)}(), `)
    push(`${helper(CREATE_BLOCK)}(`)
  } else {
    push(`${helper(CREATE_VNODE)}(`)
  }
  
  // 生成参数
  genNodeList(
    [tag, props, children, patchFlag, dynamicProps].filter(Boolean),
    context
  )
  
  push(`)`)
  if (isBlock) {
    push(`)`)
  }
}
```

## 4. 编译优化

### 4.1 静态提升 (Static Hoisting)

```html
<div>
  <span class="static">静态内容</span>
  <span>{{ dynamic }}</span>
</div>
```

编译后：
```javascript
// 提升到模块作用域
const _hoisted_1 = createVNode("span", { class: "static" }, "静态内容")

function render(_ctx) {
  return createVNode("div", null, [
    _hoisted_1, // 直接复用，不重新创建
    createVNode("span", null, toDisplayString(_ctx.dynamic))
  ])
}
```

### 4.2 Patch Flags 标记

```html
<div :class="cls" :id="id">{{ text }}</div>
```

编译后：
```javascript
createVNode("div", {
  class: _ctx.cls,
  id: _ctx.id
}, toDisplayString(_ctx.text), 
  PatchFlags.TEXT | PatchFlags.CLASS | PatchFlags.PROPS, // patch flags
  ["id"] // 动态 props 列表
)
```

### 4.3 缓存事件处理器

```html
<button @click="onClick">Click</button>
```

编译后：
```javascript
createVNode("button", {
  onClick: _cache[0] || (_cache[0] = ($event) => _ctx.onClick($event))
}, "Click")
```

### 4.4 Block Tree

```html
<div v-if="show">
  <span>{{ msg }}</span>
</div>
<div v-else>
  <span>else</span>
</div>
```

Block Tree 结构：
```javascript
// Block 追踪动态节点
const block = openBlock()
const vnode = createBlock('div', null, [
  // dynamicChildren 只包含动态节点
  // 跳过静态子树的 diff
])
```

## 5. 完整编译示例

### 输入模板
```html
<template>
  <div class="container">
    <h1>{{ title }}</h1>
    <ul>
      <li v-for="item in list" :key="item.id">
        {{ item.name }}
      </li>
    </ul>
    <button @click="handleClick">Click</button>
  </div>
</template>
```

### 输出渲染函数
```javascript
import { createVNode, toDisplayString, renderList, openBlock, createBlock, Fragment } from 'vue'

const _hoisted_1 = { class: "container" }

function render(_ctx, _cache) {
  return (openBlock(), createBlock("div", _hoisted_1, [
    createVNode("h1", null, toDisplayString(_ctx.title), 1 /* TEXT */),
    createVNode("ul", null, [
      (openBlock(true), createBlock(Fragment, null, renderList(_ctx.list, (item) => {
        return (openBlock(), createBlock("li", { key: item.id }, toDisplayString(item.name), 1 /* TEXT */))
      }), 128 /* KEYED_FRAGMENT */))
    ]),
    createVNode("button", {
      onClick: _cache[0] || (_cache[0] = (...args) => (_ctx.handleClick && _ctx.handleClick(...args)))
    }, "Click")
  ]))
}
```

## 总结

Vue3 编译器的核心优化：

1. **解析阶段**：高效的模板解析，生成 AST
2. **转换阶段**：应用转换插件，标记静态节点，收集动态信息
3. **代码生成**：生成高度优化的渲染函数
4. **静态提升**：提升静态内容，减少运行时开销
5. **Patch Flags**：标记动态内容，实现靶向更新
6. **Block Tree**：追踪动态节点，跳过静态子树
