# Vue 核心技术总结

> 本文档系统总结 Vue.js 核心技术栈，涵盖从基础到进阶的完整知识体系

---

## 📊 Vue 技术栈概览

### 核心框架
- **Vue 版本**: Vue 3.x（Composition API）+ Vue 2.x（Options API）
- **类型系统**: TypeScript（全面支持）
- **状态管理**: Pinia（Vue 3 推荐）/ Vuex（Vue 2 经典）
- **构建工具**: Vite（推荐）/ Webpack
- **路由**: Vue Router 4.x
- **UI 组件库**: Element Plus / Ant Design Vue / Vuetify

### 架构特点
```
Vue 3 应用架构
├── 入口 (main.ts)
│   └── createApp() 创建应用实例
│
├── 路由层 (router/)
│   └── Vue Router 路由管理
│
├── 状态层 (stores/)
│   └── Pinia 状态管理
│
├── 视图层 (views/)
│   └── 页面级组件
│
├── 组件层 (components/)
│   └── 可复用 UI 组件
│
└── 组合式函数 (composables/)
    └── 可复用逻辑（类似 React Hooks）
```

---

## 🎯 必须掌握的 Vue 核心概念

### 1. Vue 基础概念

#### 1.1 组件化思想
**定义**: UI 拆分为独立、可复用的 SFC（单文件组件）

**项目中的应用**:
```vue
<!-- App.vue -->
<template>
  <div id="app">
    <NavBar />
    <router-view />
    <Footer />
  </div>
</template>

<script setup lang="ts">
import NavBar from '@/components/NavBar.vue'
import Footer from '@/components/Footer.vue'
</script>
```

**关键点**:
- 使用 `.vue` 单文件组件（SFC），模板/逻辑/样式分离
- `<script setup>` 是 Vue 3 的编译期语法糖，更简洁
- 组件是 UI 的最小单元，支持组合和嵌套

#### 1.2 模板语法
**定义**: 基于 HTML 的声明式模板语法

```vue
<template>
  <!-- 文本插值 -->
  <p>{{ message }}</p>

  <!-- 属性绑定 -->
  <img :src="imageUrl" :alt="imageAlt" />

  <!-- 事件绑定 -->
  <button @click="handleClick">点击</button>

  <!-- 双向绑定 -->
  <input v-model="inputValue" />

  <!-- 条件渲染 -->
  <p v-if="isVisible">可见</p>
  <p v-else>不可见</p>

  <!-- 列表渲染 -->
  <ul>
    <li v-for="item in items" :key="item.id">{{ item.name }}</li>
  </ul>
</template>
```

**关键点**:
- `{{ }}` 插值表达式，支持 JavaScript 表达式
- `v-bind` 缩写为 `:`，绑定动态属性
- `v-on` 缩写为 `@`，绑定事件
- `v-model` 实现表单双向绑定（Vue 特色）
- 模板会被编译为 `render` 函数（渲染函数）

---

### 2. 响应式系统（Vue 的核心灵魂）

#### 2.1 ref - 基础响应式引用
**作用**: 创建任意类型的响应式数据

```typescript
// <script setup> 中使用
import { ref } from 'vue'

const count = ref(0)           // 数字
const name = ref('Alice')      // 字符串
const user = ref({             // 对象
  name: 'Alice',
  age: 25
})

// 读取值需要 .value
console.log(count.value)       // 0

// 修改值
count.value++
user.value.age = 26

// 在模板中自动解包（不需要 .value）
// <p>{{ count }}</p>  → 显示 0
```

**核心概念**:
```typescript
// ref 的本质：将值包装为一个响应式对象
interface Ref<T> {
  value: T
}

// 模板中自动解包（unwrap）：
// 在 <template> 中，ref 会自动取 .value
// 在 <script> 中，需要手动 .value
```

**最佳实践**:
- ✅ 基本类型（string/number/boolean）使用 `ref`
- ✅ 在 JS 中访问需要 `.value`，模板中自动解包
- ✅ 可以配合 TypeScript 类型推导

#### 2.2 reactive - 对象响应式
**作用**: 创建深层响应式对象

```typescript
import { reactive } from 'vue'

const state = reactive({
  count: 0,
  user: {
    name: 'Alice',
    address: {
      city: 'Beijing'  // 深层嵌套也是响应式的
    }
  }
})

// 直接访问，不需要 .value
state.count++
state.user.name = 'Bob'
state.user.address.city = 'Shanghai'
```

**ref vs reactive 对比**:
```typescript
// ref - 适合基本类型，可替换整个值
const count = ref(0)
count.value = 1         // ✅ 可以替换整个值
const list = ref([])
list.value = [1, 2, 3]  // ✅ 可以替换整个数组

// reactive - 适合复杂对象，不能替换整个对象
const state = reactive({ count: 0 })
state.count = 1         // ✅ 修改属性正常
state = { count: 1 }    // ❌ 丢失响应式！
```

| 特性 | `ref` | `reactive` |
|------|-------|------------|
| **适用类型** | 任意类型 | 对象/数组 |
| **访问方式** | `.value` | 直接访问 |
| **替换整个值** | ✅ 支持 | ❌ 丢失响应式 |
| **解构** | ✅ 安全 | ❌ 丢失响应式 |
| **推荐场景** | 基本类型、需要替换的值 | 表单、配置对象 |

#### 2.3 响应式原理 — Proxy（Vue 3）

Vue 3 使用 ES6 `Proxy` 实现响应式，替代了 Vue 2 的 `Object.defineProperty`：

```typescript
// Vue 2 — Object.defineProperty（局限性）
// ❌ 无法检测属性的新增/删除
// ❌ 无法检测数组索引直接赋值
// ❌ 需要递归遍历所有属性（初始化性能差）

const obj = {}
Object.defineProperty(obj, 'name', {
  get() { /* 收集依赖 */ },
  set(val) { /* 触发更新 */ }
})

// Vue 3 — Proxy（优势）
// ✅ 可以检测属性的新增/删除
// ✅ 可以检测数组变化
// ✅ 懒递归（只在访问时才代理嵌套对象）
// ✅ 可以拦截 13 种操作

const state = new Proxy(target, {
  get(target, key, receiver) {
    // 依赖收集（track）
    track(target, key)
    return Reflect.get(target, key, receiver)
  },
  set(target, key, value, receiver) {
    // 触发更新（trigger）
    const result = Reflect.set(target, key, value, receiver)
    trigger(target, key)
    return result
  }
})
```

**依赖收集与触发机制**:
```
组件渲染 → 读取响应式数据 → get 拦截 → 收集依赖（effect）
                                          │
响应式数据变化 → set 拦截 → 触发更新 → 重新执行 effect → 重新渲染
```

#### 2.4 computed - 计算属性
**作用**: 基于响应式数据派生新值，自动缓存

```typescript
import { ref, computed } from 'vue'

const firstName = ref('张')
const lastName = ref('三')

// 只读计算属性
const fullName = computed(() => firstName.value + lastName.value)

// 可写计算属性
const fullNameWritable = computed({
  get: () => firstName.value + lastName.value,
  set: (val: string) => {
    firstName.value = val[0]
    lastName.value = val.slice(1)
  }
})
```

**关键点**:
- ✅ 自动追踪依赖，依赖不变则使用缓存
- ✅ 相比 `methods`，有缓存机制（依赖不变不重新计算）
- ✅ 必须是纯函数（不能有副作用）

#### 2.5 watch 与 watchEffect - 侦听器

```typescript
import { ref, watch, watchEffect } from 'vue'

const count = ref(0)
const user = reactive({ name: 'Alice', age: 25 })

// 1. watch — 明确指定侦听源
watch(count, (newVal, oldVal) => {
  console.log(`count: ${oldVal} → ${newVal}`)
})

// 侦听 reactive 对象的属性（需要用 getter 函数）
watch(
  () => user.name,
  (newName, oldName) => {
    console.log(`name: ${oldName} → ${newName}`)
  }
)

// 深层侦听
watch(
  () => user,
  (newUser) => {
    console.log('user 变化了', newUser)
  },
  { deep: true }  // 深层监听
)

// 2. watchEffect — 自动追踪依赖
const stop = watchEffect(() => {
  // 自动追踪内部使用的所有响应式数据
  console.log(`count is ${count.value}`)
  console.log(`user name is ${user.name}`)
})

// 停止侦听
stop()

// 3. watchPostEffect — DOM 更新后执行
watchPostEffect(() => {
  // 可以访问更新后的 DOM
})
```

**watch vs watchEffect**:

| 特性 | `watch` | `watchEffect` |
|------|---------|---------------|
| **指定依赖** | 显式指定 | 自动追踪 |
| **旧值访问** | ✅ 可以 | ❌ 不可以 |
| **惰性执行** | ✅ 默认惰性 | ❌ 立即执行 |
| **推荐场景** | 需要对比新旧值 | 副作用逻辑 |

---

### 3. Vue 渲染原理

#### 3.1 虚拟 DOM 与 Diff 算法

Vue 的更新策略：**组件级细粒度 + 虚拟 DOM 粗粒度**

```
响应式数据变化
       │
       ▼
  组件级精确追踪  ← Vue 独有优势：知道哪个组件变了
       │
       ▼
  只重新渲染变化的组件（而不是整个应用）
       │
       ▼
  组件内部使用虚拟 DOM Diff
       │
       ▼
  最小化 DOM 操作
```

**Vue 3 的 Diff 优化 — 快速 Diff 算法**:

```
新旧子节点对比流程:
1. 头部比对 → 相同则复用，指针后移
2. 尾部比对 → 相同则复用，指针前移
3. 新节点有剩余 → 添加新节点
4. 旧节点有剩余 → 移除旧节点
5. 乱序情况 → 最长递增子序列优化移动
```

```typescript
// PatchFlags — 编译期优化标记
// Vue 3 模板编译时会标记动态节点，Diff 时只比较动态部分
const enum PatchFlags {
  TEXT = 1,           // 动态文本
  CLASS = 2,          // 动态 class
  STYLE = 4,          // 动态 style
  PROPS = 8,          // 动态属性
  FULL_PROPS = 16,    // 有动态 key
  HYDRATE_EVENTS = 32,// 有事件监听器
  STABLE_FRAGMENT = 64, // 稳定序列
  KEYED_FRAGMENT = 128, // 带 key 的片段
  UNKEYED_FRAGMENT = 256,// 不带 key 的片段
  HOISTED = 512,       // 提升的静态节点
}
```

#### 3.2 编译期优化

Vue 3 在编译阶段做了大量优化：

```vue
<template>
  <div>
    <p>静态文本</p>              <!-- 静态提升：只创建一次 -->
    <p :class="dynamic">内容</p> <!-- PatchFlag 标记：只对比 class -->
    <p>{{ message }}</p>          <!-- Block Tree 收集动态节点 -->
  </div>
</template>
```

```
编译优化三板斧:
┌────────────────────────────────────┐
│ 1. 静态提升（HoistStatic）          │
│    → 静态节点只创建一次，复用        │
│                                    │
│ 2. 补丁标记（PatchFlag）            │
│    → 动态节点标记变化类型            │
│    → Diff 时跳过不变的部分          │
│                                    │
│ 3. 块级树（Block Tree）             │
│    → 收集所有动态子节点到 flat 数组  │
│    → 跳过层级遍历，直接对比动态节点  │
└────────────────────────────────────┘
```

#### 3.3 渲染完整流程

```
                        模板 / JSX
                            │
                            ▼
                  ┌──── 编译阶段（Compiler）────┐
                  │                              │
                  │  1. parse → 生成 AST          │
                  │  2. transform → 优化 AST      │
                  │     - 静态提升                │
                  │     - PatchFlag 标记          │
                  │     - Block Tree 构建         │
                  │  3. codegen → 生成 render 函数│
                  │                              │
                  └──────────┬───────────────────┘
                             │
                             ▼
                  ┌──── 挂载阶段（Mount）────┐
                  │                          │
                  │  1. 调用 render()        │
                  │     → 生成虚拟 DOM 树    │
                  │                          │
                  │  2. 遍历 VNode 树        │
                  │     → 创建真实 DOM       │
                  │     → 挂载到容器         │
                  │                          │
                  └──────────┬───────────────┘
                             │
                             ▼
                  ┌──── 更新阶段（Update）────┐
                  │                            │
                  │  1. 响应式数据变化         │
                  │     → 触发组件 effect      │
                  │                            │
                  │  2. 重新执行 render()      │
                  │     → 生成新 VNode 树      │
                  │                            │
                  │  3. Diff 新旧 VNode 树     │
                  │     → 计算最小差异         │
                  │                            │
                  │  4. Patch 真实 DOM         │
                  │     → 只更新变化的部分     │
                  │                            │
                  └────────────────────────────┘
```

#### 3.4 Vue 3 渲染调度

```
响应式数据变化
       │
       ▼
  组件标记为 dirty（脏组件）
       │
       ▼
  加入微任务队列（nextTick）
       │
       ▼
  当前宏任务结束
       │
       ▼
  执行微任务：刷新所有脏组件
       │
       ▼
  批量更新 DOM
```

```typescript
import { nextTick } from 'vue'

// nextTick — 在 DOM 更新后执行回调
const count = ref(0)
count.value++
// DOM 还没更新
await nextTick()
// DOM 已更新

// 或者用回调形式
nextTick(() => {
  // DOM 已更新
})
```

#### 3.5 渲染原理速记图

```
┌──────────────────────────────────────────────────────────┐
│                    Vue 3 渲染全景                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  模板 → 编译 → render() 函数                              │
│                          │                               │
│                          ▼                               │
│            ┌──── 挂载/更新 ────┐                           │
│            │ 生成 VNode 树     │                           │
│            │ ↓                 │                           │
│            │ Diff 新旧 VNode   │ ← PatchFlag 优化         │
│            │ ↓                 │ ← 静态提升               │
│            │ Patch DOM         │ ← Block Tree              │
│            └───────┬──────────┘                           │
│                    │                                      │
│                 浏览器绘制                                 │
│                                                          │
│  关键机制:                                                │
│  • Proxy 响应式 → 精确追踪数据变化                         │
│  • 组件级更新 → 只更新变化的组件                            │
│  • 编译期优化 → 静态提升 + PatchFlag + Block Tree           │
│  • 异步更新队列 → nextTick 批量更新                         │
│  • Effect 系统 → 自动的依赖收集与触发                       │
└──────────────────────────────────────────────────────────┘
```

---

### 4. 组件系统

#### 4.1 组件定义方式

**Vue 3 `<script setup>` 语法（推荐）**:
```vue
<template>
  <div class="my-component">
    <h2>{{ title }}</h2>
    <slot />
    <button @click="handleClick">点击</button>
  </div>
</template>

<script setup lang="ts">
// 编译期语法糖，更简洁
// 不需要 return，顶层变量自动暴露给模板

import { ref } from 'vue'

// Props 定义
interface Props {
  title: string
  count?: number
}
const props = withDefaults(defineProps<Props>(), {
  count: 0
})

// Emits 定义
const emit = defineEmits<{
  (e: 'update', value: string): void
  (e: 'delete', id: number): void
}>()

const data = ref('')

const handleClick = () => {
  emit('update', data.value)
}
</script>

<style scoped>
/* scoped 样式只作用于当前组件 */
.my-component {
  padding: 16px;
}
</style>
```

**Options API（Vue 2 风格）**:
```typescript
export default {
  name: 'MyComponent',
  props: {
    title: { type: String, required: true },
    count: { type: Number, default: 0 }
  },
  emits: ['update', 'delete'],
  data() {
    return { data: '' }
  },
  computed: {
    fullName() { return this.firstName + this.lastName }
  },
  watch: {
    count(newVal, oldVal) { /* ... */ }
  },
  methods: {
    handleClick() { this.$emit('update', this.data) }
  },
  // 生命周期
  mounted() { /* ... */ }
}
```

| 特性 | `<script setup>` | Options API |
|------|-------------------|-------------|
| **语法** | 更简洁，无样板代码 | `data/methods/computed` 分离 |
| **TypeScript** | ✅ 原生支持 | ⚠️ 需要额外配置 |
| **性能** | ✅ 更好（编译优化） | 一般 |
| **适用场景** | Vue 3 新项目 | Vue 2 项目维护 |

#### 4.2 组件通信方式

```typescript
// 1. Props / Emits — 父子通信（最常用）
// 父组件
<ChildComponent
  title="Hello"
  :items="list"
  @update="handleUpdate"
/>

// 子组件
const props = defineProps<{ title: string; items: string[] }>()
const emit = defineEmits<{ (e: 'update', val: string): void }>()

// 2. v-model — 双向绑定（语法糖）
// 父组件
<CustomInput v-model="searchText" />
<!-- 等价于 -->
<CustomInput :modelValue="searchText" @update:modelValue="val => searchText = val" />

// 子组件
const modelValue = defineModel<string>()  // Vue 3.4+ 简写
// 或
const props = defineProps<{ modelValue: string }>()
const emit = defineEmits<{ (e: 'update:modelValue', val: string): void }>()

// 3. provide / inject — 跨层级通信
// 祖先组件
import { provide, ref } from 'vue'
const theme = ref('dark')
provide('theme', theme)          // 提供响应式数据
provide('themeKey', 'dark')      // 也可以提供静态值

// 后代组件（任意深度）
import { inject } from 'vue'
const theme = inject<string>('theme', 'light')  // 第二参数是默认值

// 4. Pinia — 全局状态管理（详见第8节）

// 5. 事件总线（Vue 3 已移除 $on/$emit，推荐使用 mitt）
// npm install mitt
import mitt from 'mitt'
const bus = mitt()
bus.emit('event', data)
bus.on('event', (data) => { /* ... */ })
```

#### 4.3 插槽（Slot）

```vue
<!-- 1. 默认插槽 -->
<!-- 父组件 -->
<Card>
  <p>卡片内容</p>
</Card>

<!-- Card.vue -->
<template>
  <div class="card">
    <slot>默认内容</slot>  <!-- fallback 内容 -->
  </div>
</template>

<!-- 2. 具名插槽 -->
<!-- 父组件 -->
<Layout>
  <template #header>
    <h1>标题</h1>
  </template>
  <template #default>
    <p>内容</p>
  </template>
  <template #footer>
    <p>页脚</p>
  </template>
</Layout>

<!-- Layout.vue -->
<template>
  <div>
    <header><slot name="header" /></header>
    <main><slot /></main>
    <footer><slot name="footer" /></footer>
  </div>
</template>

<!-- 3. 作用域插槽（子组件传数据给父组件的插槽） -->
<!-- 父组件 -->
<List :items="items">
  <template #default="{ item, index }">
    <span>{{ index }}: {{ item.name }}</span>
  </template>
</List>

<!-- List.vue -->
<template>
  <ul>
    <li v-for="(item, index) in items" :key="item.id">
      <slot :item="item" :index="index" />
    </li>
  </ul>
</template>
```

---

### 5. 生命周期

#### 5.1 Vue 3 组合式 API 生命周期

```typescript
import {
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted,
  onActivated,
  onDeactivated,
  onErrorCaptured
} from 'vue'

// setup() 本身相当于 beforeCreate + created

onBeforeMount(() => {
  // 挂载前 — DOM 还不存在
})

onMounted(() => {
  // 挂载后 — 可以访问 DOM
  // ✅ 发送 API 请求
  // ✅ 操作 DOM
  // ✅ 添加事件监听
})

onBeforeUpdate(() => {
  // 更新前 — 数据已变，DOM 未更新
})

onUpdated(() => {
  // 更新后 — DOM 已更新
})

onBeforeUnmount(() => {
  // 卸载前 — 清理定时器、事件监听等
})

onUnmounted(() => {
  // 卸载后 — 组件已完全移除
})

// keep-alive 组件专用
onActivated(() => {
  // 被激活时
})
onDeactivated(() => {
  // 被缓存时
})

// 错误捕获
onErrorCaptured((err, instance, info) => {
  // 捕获后代组件错误
  // 返回 false 阻止错误继续传播
  return false
})
```

#### 5.2 生命周期对照表

```
Vue 3 Composition API    │  Vue 2 Options API     │  React 对应
──────────────────────────┼────────────────────────┼──────────────
setup()                   │  beforeCreate/created  │  函数体
onBeforeMount()           │  beforeMount           │  —
onMounted()               │  mounted               │  useEffect([], {})
onBeforeUpdate()          │  beforeUpdate          │  —
onUpdated()               │  updated               │  useEffect 无依赖
onBeforeUnmount()         │  beforeDestroy         │  useEffect 清理函数
onUnmounted()             │  destroyed             │  useEffect 清理函数
```

---

### 6. 组合式函数（Composables）

**类似 React 的自定义 Hooks**，用于提取和复用有状态的逻辑。

```typescript
// composables/useCounter.ts
import { ref, computed } from 'vue'

export function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  const doubled = computed(() => count.value * 2)

  function increment() {
    count.value++
  }

  function decrement() {
    count.value--
  }

  function reset() {
    count.value = initialValue
  }

  return { count, doubled, increment, decrement, reset }
}
```

```typescript
// composables/useFetch.ts — 数据请求封装
import { ref, watchEffect, toValue } from 'vue'
import type { Ref } from 'vue'

export function useFetch<T>(url: Ref<string> | string) {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const loading = ref(false)

  async function fetch() {
    loading.value = true
    error.value = null
    try {
      const response = await fetch(toValue(url))
      data.value = await response.json()
    } catch (err) {
      error.value = err as Error
    } finally {
      loading.value = false
    }
  }

  watchEffect(() => {
    fetch()
  })

  return { data, error, loading, refresh: fetch }
}
```

**在组件中使用**:
```vue
<script setup lang="ts">
import { useCounter } from '@/composables/useCounter'
import { useFetch } from '@/composables/useFetch'

const { count, doubled, increment } = useCounter(10)
const { data, loading, error } = useFetch<User[]>('/api/users')
</script>
```

**最佳实践**:
- ✅ 命名以 `use` 开头（约定）
- ✅ 接受 `ref` 或 `getter` 作为参数（灵活性）
- ✅ 返回包含多个 `ref` 的对象
- ✅ 内部清理副作用（`onUnmounted` 中清除定时器等）

---

### 7. 模板 Ref 与 DOM 操作

```vue
<template>
  <input ref="inputRef" />
  <ChildComponent ref="childRef" />
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

// 1. DOM 元素引用
const inputRef = ref<HTMLInputElement | null>(null)

onMounted(() => {
  inputRef.value?.focus()
})

// 2. 子组件引用（需要 defineExpose 暴露）
const childRef = ref<InstanceType<typeof ChildComponent> | null>(null)

onMounted(() => {
  childRef.value?.someMethod()
})
</script>
```

```vue
<!-- ChildComponent.vue -->
<script setup lang="ts">
// 默认子组件是私有的，需要显式暴露
function someMethod() { /* ... */ }
function privateMethod() { /* ... */ }

defineExpose({ someMethod })  // 只暴露 someMethod
</script>
```

**模板 Ref 与 v-for**:
```vue
<template>
  <div v-for="item in list" :key="item.id" :ref="setItemRef">
    {{ item.name }}
  </div>
</template>

<script setup lang="ts">
const itemRefs = ref<HTMLElement[]>([])

function setItemRef(el: any) {
  if (el) itemRefs.value.push(el)
}
</script>
```

---

### 8. 状态管理 — Pinia

#### 8.1 为什么选择 Pinia？

| Pinia | Vuex |
|-------|------|
| ✅ 无 mutations（直接修改 state） | ❌ 需要 mutations |
| ✅ 完整 TypeScript 支持 | ⚠️ 类型支持不完善 |
| ✅ 支持 Composition API | ⚠️ 主要 Options API |
| ✅ 轻量（约 1KB） | 较重 |
| ✅ 支持多个 store | 单一 store 树 |
| ✅ 内置 DevTools 支持 | ✅ 支持 |

#### 8.2 定义 Store

```typescript
// stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

// Setup Store 风格（推荐，类似 Composition API）
export const useUserStore = defineStore('user', () => {
  // State
  const userInfo = ref<User | null>(null)
  const token = ref('')

  // Getters（computed）
  const isLoggedIn = computed(() => !!token.value)
  const userName = computed(() => userInfo.value?.name ?? '未登录')

  // Actions
  async function login(credentials: LoginParams) {
    const res = await api.login(credentials)
    token.value = res.token
    userInfo.value = res.user
  }

  function logout() {
    token.value = ''
    userInfo.value = null
  }

  return { userInfo, token, isLoggedIn, userName, login, logout }
})
```

#### 8.3 使用 Store

```vue
<script setup lang="ts">
import { useUserStore } from '@/stores/user'
import { storeToRefs } from 'pinia'

const userStore = useUserStore()

// 解构需要 storeToRefs 保持响应式
const { userInfo, isLoggedIn } = storeToRefs(userStore)
// 方法可以直接解构
const { login, logout } = userStore

// 直接访问
console.log(userStore.userName)

// 修改 state
userStore.token = 'new-token'

// $patch 批量修改
userStore.$patch({
  token: 'new-token',
  userInfo: { name: 'Alice' }
})

// $reset 重置 state
userStore.$reset()
</script>
```

#### 8.4 Store 间组合

```typescript
// stores/cart.ts
export const useCartStore = defineStore('cart', () => {
  const userStore = useUserStore()

  const items = ref<CartItem[]>([])

  const total = computed(() => {
    // 可以访问其他 store 的 state
    const discount = userStore.userInfo?.discount ?? 1
    return items.value.reduce((sum, item) => sum + item.price, 0) * discount
  })

  return { items, total }
})
```

---

### 9. 路由 — Vue Router

#### 9.1 路由配置

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import type { RouteRecordRaw } from 'vue-router'

const routes: RouteRecordRaw[] = [
  {
    path: '/',
    name: 'Home',
    component: () => import('@/views/Home.vue')  // 懒加载
  },
  {
    path: '/user/:id',
    name: 'User',
    component: () => import('@/views/User.vue'),
    props: true  // 将路由参数作为 props 传递
  },
  {
    path: '/dashboard',
    name: 'Dashboard',
    component: () => import('@/views/Dashboard.vue'),
    meta: { requiresAuth: true },  // 路由元信息
    children: [
      {
        path: 'profile',
        component: () => import('@/views/Profile.vue')
      }
    ]
  },
  {
    path: '/:pathMatch(.*)*',
    name: 'NotFound',
    component: () => import('@/views/NotFound.vue')
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

// 全局前置守卫
router.beforeEach((to, from) => {
  const userStore = useUserStore()
  if (to.meta.requiresAuth && !userStore.isLoggedIn) {
    return { name: 'Login', query: { redirect: to.fullPath } }
  }
})
```

#### 9.2 在组件中使用路由

```vue
<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()    // 当前路由信息（只读）
const router = useRouter()  // 路由实例

// 读取路由参数
console.log(route.params.id)
console.log(route.query.keyword)

// 编程式导航
function goToUser(id: number) {
  router.push({ name: 'User', params: { id } })
}

function goBack() {
  router.back()
}

// 路由守卫（组件内）
import { onBeforeRouteLeave, onBeforeRouteUpdate } from 'vue-router'

onBeforeRouteLeave((to, from) => {
  const confirmed = window.confirm('确定离开？')
  if (!confirmed) return false
})

onBeforeRouteUpdate(async (to) => {
  // 路由参数变化时（如 /user/1 → /user/2）
  await loadUser(to.params.id as string)
})
</script>
```

---

### 10. 内置组件与特殊指令

#### 10.1 内置组件

```vue
<!-- 1. Transition — 过渡动画 -->
<Transition name="fade">
  <p v-if="show">Hello</p>
</Transition>

<style>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>

<!-- 2. TransitionGroup — 列表过渡 -->
<TransitionGroup name="list" tag="ul">
  <li v-for="item in items" :key="item.id">{{ item.text }}</li>
</TransitionGroup>

<!-- 3. KeepAlive — 缓存组件 -->
<KeepAlive :include="['ComponentA', 'ComponentB']" :max="10">
  <component :is="currentComponent" />
</KeepAlive>

<!-- 4. Teleport — 传送门 -->
<Teleport to="body">
  <div class="modal">这个 div 会被渲染到 body 下</div>
</Teleport>

<!-- 5. Suspense — 异步组件（实验性） -->
<Suspense>
  <template #default>
    <AsyncComponent />
  </template>
  <template #fallback>
    <div>加载中...</div>
  </template>
</Suspense>

<!-- 6. component :is — 动态组件 -->
<component :is="currentTab === 'home' ? HomeTab : SettingsTab" />
```

#### 10.2 常用内置指令

```vue
<template>
  <!-- v-show — 切换 display（适合频繁切换） -->
  <p v-show="isVisible">始终在 DOM 中，只是隐藏</p>

  <!-- v-if / v-else-if / v-else — 条件渲染（适合不频繁切换） -->
  <p v-if="type === 'A'">A</p>
  <p v-else-if="type === 'B'">B</p>
  <p v-else>C</p>

  <!-- v-for — 列表渲染 -->
  <li v-for="(item, index) in items" :key="item.id">
    {{ index }} - {{ item.name }}
  </li>

  <!-- v-model — 双向绑定 -->
  <input v-model="text" />
  <input v-model.trim="text" />          <!-- 自动 trim -->
  <input v-model.number="age" />         <!-- 自动转数字 -->
  <input v-model.lazy="text" />          <!-- change 时才更新 -->

  <!-- v-model 自定义修饰符 -->
  <MyInput v-model.capitalize="text" />

  <!-- v-once — 只渲染一次 -->
  <p v-once>{{ initialValue }}</p>

  <!-- v-memo — 记忆模板（性能优化） -->
  <div v-memo="[item.id]">
    <!-- 只有 item.id 变化时才重新渲染 -->
    {{ item.name }}
  </div>

  <!-- v-html — 输出原始 HTML（注意 XSS 风险） -->
  <div v-html="rawHtml"></div>

  <!-- v-text — 更新文本内容 -->
  <span v-text="message"></span>
</template>
```

---

### 11. 性能优化

#### 11.1 组件级优化

```typescript
// 1. shallowRef / shallowReactive — 避免深层响应式
import { shallowRef, shallowReactive, triggerRef } from 'vue'

// 只有 .value 的变化是响应式的，内部属性变化不触发更新
const list = shallowRef<Item[]>([])

// 修改内部属性不会触发更新
list.value[0].name = 'new'  // ❌ 不触发

// 替换整个值会触发更新
list.value = [...list.value]  // ✅ 触发
// 或手动触发
triggerRef(list)

// shallowReactive — 只有根级属性是响应式的
const state = shallowReactive({
  user: { name: 'Alice' }  // 修改 user.name 不会触发更新
})

// 2. markRaw — 标记对象永远不做响应式转换
import { markRaw } from 'vue'
const staticData = markRaw(largeObject)  // 跳过 Proxy 代理

// 3. v-once / v-memo — 减少不必要的更新
```

#### 11.2 异步组件与代码分割

```typescript
import { defineAsyncComponent } from 'vue'

// 路由级懒加载
const routes = [
  {
    path: '/heavy',
    component: () => import('@/views/HeavyPage.vue')
  }
]

// 组件级懒加载
const AsyncDialog = defineAsyncComponent(() =>
  import('@/components/Dialog.vue')
)

// 带选项
const AsyncComp = defineAsyncComponent({
  loader: () => import('@/components/Heavy.vue'),
  loadingComponent: Loading,      // 加载中显示的组件
  errorComponent: Error,           // 加载失败显示的组件
  delay: 200,                      // 延迟显示 loading
  timeout: 3000                    // 超时时间
})
```

#### 11.3 虚拟滚动

```vue
<!-- 大列表渲染优化 -->
<script setup lang="ts">
import { useVirtualList } from '@vueuse/core'

const { list, containerProps, wrapperProps } = useVirtualList(
  largeList,
  { itemHeight: 40, overscan: 10 }
)
</script>

<template>
  <div v-bind="containerProps" style="height: 400px; overflow: auto;">
    <div v-bind="wrapperProps">
      <div v-for="{ data, index } in list" :key="index" style="height: 40px;">
        {{ data.name }}
      </div>
    </div>
  </div>
</template>
```

---

### 12. TypeScript 与 Vue

#### 12.1 组件类型定义

```typescript
// 1. Props 类型
interface Props {
  title: string
  count?: number
  items: readonly string[]      // 只读数组
  callback: (id: number) => void
}

const props = withDefaults(defineProps<Props>(), {
  count: 0
})

// 2. Emits 类型
const emit = defineEmits<{
  (e: 'change', id: number): void
  (e: 'update', value: string, old: string): void
}>()

// 3. 模板 Ref 类型
const inputRef = ref<HTMLInputElement>()

// 4. 组件实例类型
type ChildInstance = InstanceType<typeof ChildComponent>
const childRef = ref<ChildInstance>()

// 5. defineModel（Vue 3.4+）
const modelValue = defineModel<string>({ required: true })
const count = defineModel<number>('count', { default: 0 })
```

#### 12.2 泛型组件

```vue
<script setup lang="ts" generic="T extends { id: number }">
// generic 属性声明泛型参数
defineProps<{
  items: T[]
  selected?: T
}>()

const emit = defineEmits<{
  (e: 'select', item: T): void
}>()
</script>
```

---

### 13. 错误处理

```typescript
// 1. 全局错误处理
const app = createApp(App)

app.config.errorHandler = (err, instance, info) => {
  console.error('全局错误:', err)
  console.error('组件实例:', instance)
  console.error('错误信息:', info)
}

// 2. 组件内错误捕获
import { onErrorCaptured } from 'vue'

onErrorCaptured((err, instance, info) => {
  console.error('捕获到子组件错误:', err)
  // 返回 false 阻止错误继续向上传播
  return false
})

// 3. 异步错误处理
import { useErrorHandler } from '@/composables/useError'

async function fetchData() {
  try {
    const data = await api.getData()
    return data
  } catch (error) {
    // 统一处理
    handleError(error as Error)
  }
}
```

---

## 🔍 Vue vs React 核心对比

### 设计理念对比

| 维度 | Vue | React |
|------|-----|-------|
| **模板 vs JSX** | HTML 模板（更接近 Web） | JSX（更接近 JS） |
| **响应式模型** | Proxy 自动追踪（推模式） | setState 手动触发（拉模式） |
| **更新粒度** | 组件级精确更新 | 组件级 + Fiber Diff |
| **状态管理** | ref/reactive（语言级） | useState（API 级） |
| **双向绑定** | ✅ v-model 原生支持 | ❌ 需要手动实现 |
| **编译优化** | ✅ 编译期标记静态/动态节点 | ❌ 运行时 Diff |
| **学习曲线** | 渐进式，入门更简单 | 函数式思维，概念更统一 |
| **生态** | 官方全家桶 | 社区驱动 |

### 常见概念映射

| Vue | React |
|-----|-------|
| `ref` / `reactive` | `useState` |
| `computed` | `useMemo` |
| `watch` / `watchEffect` | `useEffect` |
| `onMounted` | `useEffect([], {})` |
| `onUnmounted` | `useEffect` 清理函数 |
| `provide` / `inject` | `createContext` + `useContext` |
| `defineProps` / `defineEmits` | `props` 参数 |
| `v-model` | 受控组件 `value` + `onChange` |
| `v-if` / `v-show` | 条件渲染 `{condition && ...}` |
| `v-for` | `array.map()` |
| `<slot>` | `props.children` |
| `<KeepAlive>` | 无内置等价物 |
| `<Teleport>` | `createPortal` |
| Pinia | Redux / Zustand / MobX |
| Vue Router | React Router |
| `composables` | Custom Hooks |
| `nextTick` | `flushSync` |

---

## 🎓 Vue 学习路径建议

### 阶段一：基础概念（1-2周）
1. ✅ 模板语法（插值、指令、修饰符）
2. ✅ 组件化思想（SFC 单文件组件）
3. ✅ Props / Emits 组件通信
4. ✅ 事件处理
5. ✅ 条件渲染与列表渲染

### 阶段二：响应式核心（2-3周）
1. ✅ ref / reactive 响应式基础
2. ✅ computed 计算属性
3. ✅ watch / watchEffect 侦听器
4. ✅ 生命周期钩子
5. ✅ 理解 Proxy 响应式原理

### 阶段三：组件进阶（2-3周）
1. ✅ 组合式函数（Composables）
2. ✅ 插槽（Slot）
3. ✅ 依赖注入（provide / inject）
4. ✅ 模板 Ref 与 DOM 操作
5. ✅ 动态组件与异步组件

### 阶段四：生态与工程化（3-4周）
1. ✅ Pinia 状态管理
2. ✅ Vue Router 路由
3. ✅ TypeScript 与 Vue
4. ✅ 性能优化
5. ✅ Vite 构建工具

---

## 🔍 常见问题 FAQ

### Q1: ref 和 reactive 怎么选？
**A**: 简单来说：
```typescript
// 基本类型 → ref
const count = ref(0)
const name = ref('Alice')

// 对象/数组且不需要整体替换 → reactive
const form = reactive({ name: '', age: 0 })

// 需要整体替换 → ref（reactive 不能替换整个对象）
const list = ref<Item[]>([])
list.value = newList  // ✅ ref 可以替换
```

### Q2: watch 和 watchEffect 怎么选？
**A**:
| 场景 | 选择 |
|------|------|
| 需要知道旧值 | `watch` |
| 需要精确控制侦听哪些数据 | `watch` |
| 简单副作用，自动追踪依赖 | `watchEffect` |
| 异步操作后执行 | `watchPostEffect` |

### Q3: computed 和 methods 有什么区别？
**A**: computed 有缓存，methods 没有：
```typescript
// computed — 依赖不变时使用缓存，不会重新计算
const fullName = computed(() => firstName.value + lastName.value)

// methods / 普通函数 — 每次调用都会执行
function getFullName() {
  return firstName.value + lastName.value
}
```

### Q4: 为什么 v-for 必须加 key？
**A**: 和 React 一样，key 帮助 Vue 识别节点身份，优化 Diff：
```vue
<!-- ✅ 使用唯一 id -->
<li v-for="item in items" :key="item.id">{{ item.name }}</li>

<!-- ❌ 不要用 index（列表动态变化时） -->
<li v-for="(item, index) in items" :key="index">{{ item.name }}</li>
```

### Q5: Vue 3 为什么不用 Object.defineProperty 了？
**A**: Proxy 解决了 `Object.defineProperty` 的所有局限：
- ✅ 可以检测属性的新增和删除
- ✅ 可以检测数组索引和 length 变化
- ✅ 懒代理，性能更好
- ✅ 可以拦截 13 种操作（vs defineProperty 只有 get/set）

---

## 🎯 快速检查清单

### Vue 基础
- [ ] 理解模板语法和指令
- [ ] 掌握组件化思想（SFC）
- [ ] 会使用 Props / Emits 通信
- [ ] 会使用 v-model 双向绑定
- [ ] 会条件渲染和列表渲染

### 响应式核心
- [ ] 掌握 ref / reactive（响应式基础）
- [ ] 掌握 computed（计算属性）
- [ ] 掌握 watch / watchEffect（侦听器）
- [ ] 理解 Proxy 响应式原理
- [ ] 了解 shallowRef / shallowReactive

### 组件进阶
- [ ] 掌握 `<script setup>` 语法
- [ ] 会使用插槽（Slot）
- [ ] 会编写 Composables
- [ ] 理解 provide / inject
- [ ] 掌握模板 Ref

### 生态与工程化
- [ ] 会使用 Pinia 状态管理
- [ ] 会配置 Vue Router 路由
- [ ] 掌握 TypeScript 与 Vue 结合
- [ ] 了解性能优化策略
- [ ] 了解 Vite 构建配置

---

## 📖 推荐学习资源

### 官方文档
- [Vue 3 官方文档](https://cn.vuejs.org/)（中文，推荐）
- [Vue Router 文档](https://router.vuejs.org/zh/)
- [Pinia 文档](https://pinia.vuejs.org/zh/)
- [Vite 文档](https://cn.vitejs.dev/)

### 进阶学习
- [Vue 3 设计思想](https://vue-js.com/analysis-vue/)
- [Vue 3 源码解析](https://github.com/vuejs/core)
- [VueUse — 组合式函数集合](https://vueuse.org/)

### 相关文档
- [React核心技术总结.md](./React核心技术总结.md)

---

**最后更新**: 2026-05-18
**文档版本**: 1.0
