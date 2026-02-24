# 📚 Vue3 源码深度解析

[![Vue](https://img.shields.io/badge/Vue-3.4-brightgreen?logo=vue.js)](https://vuejs.org/)
[![中文文档](https://img.shields.io/badge/文档-中文-blue)](./docs)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> 🔍 深入 Vue3 源码，从原理层面理解框架设计思想

## 📖 目录

1. [响应式系统原理](./docs/01-reactivity.md) - Proxy、Track、Trigger
2. [虚拟DOM与Diff算法](./docs/02-virtual-dom.md) - VNode、快速Diff
3. [编译器原理](./docs/03-compiler.md) - Parse、Transform、Codegen
4. [组件系统](./docs/04-component.md) - 组件实例、生命周期、Setup

## 🎯 学习路线

```
┌──────────────────────────────────────────────────────────────────┐
│                        Vue3 源码学习路线                          │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   第一阶段: 响应式系统                                            │
│   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐         │
│   │ Proxy   │──▶│  Track  │──▶│ Trigger │──▶│ Effect  │         │
│   │ 代理机制 │   │ 依赖收集 │   │ 触发更新 │   │ 副作用  │         │
│   └─────────┘   └─────────┘   └─────────┘   └─────────┘         │
│                                                                  │
│   第二阶段: 虚拟DOM                                               │
│   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐         │
│   │ VNode   │──▶│  Patch  │──▶│  Diff   │──▶│ Commit  │         │
│   │ 虚拟节点 │   │ 打补丁  │   │ 差异对比 │   │ 提交DOM │         │
│   └─────────┘   └─────────┘   └─────────┘   └─────────┘         │
│                                                                  │
│   第三阶段: 编译器                                                │
│   ┌─────────┐   ┌─────────┐   ┌─────────┐                       │
│   │  Parse  │──▶│Transform│──▶│ Codegen │                       │
│   │ 模板解析 │   │  AST转换│   │ 代码生成 │                       │
│   └─────────┘   └─────────┘   └─────────┘                       │
│                                                                  │
│   第四阶段: 组件系统                                              │
│   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐         │
│   │ Instance│──▶│  Setup  │──▶│ Render  │──▶│Lifecycle│         │
│   │ 组件实例 │   │ 组合函数 │   │  渲染   │   │ 生命周期 │         │
│   └─────────┘   └─────────┘   └─────────┘   └─────────┘         │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## 🔬 核心概念速览

### 响应式系统

| 概念 | 作用 | 核心实现 |
|-----|------|---------|
| reactive | 创建响应式对象 | Proxy 代理 |
| ref | 创建响应式引用 | getter/setter |
| effect | 副作用函数 | 依赖追踪 |
| computed | 计算属性 | 惰性求值 + 缓存 |

### 渲染系统

| 概念 | 作用 | 核心算法 |
|-----|------|---------|
| VNode | 虚拟DOM节点 | 树形结构 |
| Patch | 更新视图 | 最小化DOM操作 |
| Diff | 对比新旧节点 | 双端 + 最长递增子序列 |
| Scheduler | 调度器 | 异步批量更新 |

## 📂 项目结构

```
vue3-source-analysis/
├── README.md                    # 项目说明
├── docs/                        # 详细文档
│   ├── 01-reactivity.md        # 响应式原理
│   ├── 02-virtual-dom.md       # 虚拟DOM
│   ├── 03-compiler.md          # 编译器
│   └── 04-component.md         # 组件系统
├── code-snippets/               # 核心代码片段
│   ├── reactive-proxy.ts        # Proxy 实现
│   ├── effect-track.ts          # 依赖收集
│   ├── diff-algorithm.ts        # Diff 算法
│   └── scheduler-queue.ts       # 调度器队列
└── diagrams/                    # 流程图
    ├── reactivity-flow.md       # 响应式流程
    └── render-flow.md           # 渲染流程
```

## 🚀 快速开始

```bash
# 克隆项目
git clone https://github.com/xxx/vue3-source-analysis.git

# 按顺序阅读文档
1. docs/01-reactivity.md
2. docs/02-virtual-dom.md
3. docs/03-compiler.md
4. docs/04-component.md
```

## 📚 推荐阅读

- [Vue3 官方文档](https://vuejs.org/)
- [Vue3 源码仓库](https://github.com/vuejs/core)
- [《Vue.js 设计与实现》](https://book.douban.com/subject/35768338/)

## 📄 License

MIT
