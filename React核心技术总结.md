# React 核心技术总结

> 本文档总结 RPA-GUI 项目中使用的 React 技术栈和必须掌握的核心概念

---

## 📊 项目 React 技术栈概览

### 核心框架
- **React 版本**: 17.0.2
- **类型系统**: TypeScript (全面支持)
- **状态管理**: MobX 6.1.5 + mobx-react 7.1.0
- **构建工具**: Rspack 1.6.4 + Rsbuild
- **UI 组件库**: uibot-antd (基于 Ant Design)

### 架构特点
```
Electron 架构
├── 主进程 (Main Process)
│   └── Node.js 环境 (完整 API 访问)
│
└── 渲染进程 (Renderer Process)
    ├── React 17.0.2
    ├── MobX 状态管理
    └── 用户界面渲染
```

---

## 🎯 必须掌握的 React 核心概念

### 1. React 基础概念

#### 1.1 组件化思想
**定义**: UI 拆分为独立、可复用的组件

**项目中的应用**:
```typescript
// [Home.client.tsx:23](../creator/src/renderer/pages/home/Home.client.tsx#L23)
export const Home: React.FC = observer(function Home() {
  // 组件逻辑
  return (
    <AppContext.Provider value={context}>
      {componentFactory(tab)}
      <CommentModal modalRef={commentModalRef} />
    </AppContext.Provider>
  );
});
```

**关键点**:
- 使用 `React.FC` 类型定义函数组件
- 组件是 UI 的最小单元
- 支持组合和嵌套

#### 1.2 JSX 语法
**定义**: JavaScript 的扩展语法，用于描述 UI

**项目中的应用**:
```typescript
// [screen/index.tsx:88-91](../creator/src/renderer/pages/screen/index.tsx#L88-L91)
return (
  <div className="screen-wrap" style={{ fontSize, color }}>
    {text}
  </div>
);
```

**关键点**:
- JSX 会被编译为 `React.createElement()`
- 使用 `{}` 插入 JavaScript 表达式
- 使用 `className` 代替 `class` (避免与 JS 关键字冲突)
- 使用 `style={{ }}` 对象形式设置样式

---

### 2. React Hooks（必须掌握）

#### 2.1 useState - 状态管理
**作用**: 在函数组件中添加状态

**项目中的应用**:
```typescript
// [screen/index.tsx:53-55](../creator/src/renderer/pages/screen/index.tsx#L53-L55)
const [fontSize, setFontSize] = useState(12);
const [color, setColor] = useState('0,0,0');
const [text, setText] = useState('');
```

**核心概念**:
```typescript
// 语法
const [state, setState] = useState(initialValue);

// 示例
const [count, setCount] = useState(0);        // 数字
const [name, setName] = useState('Alice');    // 字符串
const [user, setUser] = useState({            // 对象
  name: 'Alice',
  age: 25
});

// 更新状态
setCount(count + 1);           // 直接更新
setCount(prev => prev + 1);    // 函数式更新（推荐）
```

**最佳实践**:
- ✅ 状态更新是异步的
- ✅ 不要直接修改状态对象
- ✅ 函数式更新可以避免闭包陷阱

#### 2.2 useEffect - 副作用处理
**作用**: 处理副作用（数据获取、订阅、DOM 操作）

**项目中的应用**:
```typescript
// [screen/index.tsx:57-85](../creator/src/renderer/pages/screen/index.tsx#L57-L85)
useEffect(() => {
  document.title = 'Laiye Automation';
  win.app.screenNet.emit('setSize');

  // 监听事件
  win.app.screenNet.on('drawText', (res) => {
    if (!res) return;
    setText(Array.isArray(res.text) ? res.text.join('</br>') : res.text);
    setFontSize(res.fontSize);
    setColor(`rgb(${res.color.join(',')})`);
  });

  // 清理函数（组件卸载时执行）
  return () => {
    // 清理监听器、定时器等
  };
}, []); // 空依赖数组 = 只在组件挂载时执行一次
```

**核心概念**:
```typescript
// 语法
useEffect(() => {
  // 副作用代码

  return () => {
    // 清理函数（可选）
  };
}, [dependency1, dependency2]); // 依赖数组
```

**常见用法**:
```typescript
// 1. 无依赖（每次渲染都执行）
useEffect(() => {
  console.log('每次渲染都执行');
});

// 2. 空依赖（只执行一次，类似 componentDidMount）
useEffect(() => {
  fetchData();
}, []);

// 3. 有依赖（依赖变化时执行）
useEffect(() => {
  updateData();
}, [userId]);

// 4. 带清理（类似 componentWillUnmount）
useEffect(() => {
  const timer = setInterval(() => {}, 1000);
  return () => clearInterval(timer);
}, []);
```

**最佳实践**:
- ✅ 必须正确声明依赖项
- ✅ 返回清理函数防止内存泄漏
- ❌ 不要在 useEffect 中直接更新依赖的状态（会导致无限循环）

#### 2.3 useContext - 跨组件数据共享
**作用**: 在组件树中跨层级共享数据

**项目中的应用**:
```typescript
// [Home.client.tsx:24](../creator/src/renderer/pages/home/Home.client.tsx#L24)
const { bindPrefix } = useContext(LocaleContext);

// [Home.client.tsx:147](../creator/src/renderer/pages/home/Home.client.tsx#L147)
<AppContext.Provider value={context}>
  {children}
</AppContext.Provider>
```

**核心概念**:
```typescript
// 1. 创建 Context
const MyContext = React.createContext(defaultValue);

// 2. 提供数据
<MyContext.Provider value={data}>
  <ChildComponent />
</MyContext.Provider>

// 3. 消费数据
const data = useContext(MyContext);
```

**项目中的实际应用**:
```typescript
// LocaleContext - 国际化上下文
const LocaleContext = React.createContext<{
  t: (key: string) => string;
  bindPrefix: (prefix: string) => (key: string) => string;
}>(null);

// AppContext - 应用级上下文
const AppContext = React.createContext<{
  setTab: (tab: HOME_TYPES) => Promise<void>;
  commentModal: CommentModalRef;
  initMermaid: () => void;
}>(null);
```

**最佳实践**:
- ✅ 用于全局状态（主题、语言、用户信息）
- ❌ 避免用于频繁变化的状态（会导致大量重渲染）

#### 2.4 useRef - 持久化引用
**作用**: 在组件渲染之间保持值不变，或访问 DOM 元素

**项目中的应用**:
```typescript
// [Home.client.tsx:28](../creator/src/renderer/pages/home/Home.client.tsx#L28)
const commentModalRef = useRef<CommentModalRef>();

// 传递给子组件
<CommentModal modalRef={commentModalRef} />
```

**核心概念**:
```typescript
// 1. 基本用法
const ref = useRef(initialValue);
ref.current = newValue; // 修改值不会触发重渲染

// 2. 访问 DOM 元素
const inputRef = useRef<HTMLInputElement>();
<input ref={inputRef} />
inputRef.current.focus(); // 调用 DOM 方法

// 3. 存储定时器 ID
const timerRef = useRef<NodeJS.Timeout>();
timerRef.current = setInterval(() => {}, 1000);
```

**使用场景**:
- ✅ 访问 DOM 元素
- ✅ 存储不需要触发渲染的值
- ✅ 跨渲染保持值不变（避免闭包陷阱）

---

### 3. React 渲染原理

#### 3.1 渲染的两个阶段：Render 与 Commit

React 的每一次 UI 更新都分为两个核心阶段：

```
触发渲染 → Render 阶段（可中断） → Commit 阶段（不可中断） → 浏览器绘制
```

| 阶段 | 作用 | 是否可中断 | 操作对象 |
|------|------|-----------|---------|
| **Render** | 计算新的虚拟 DOM 树（Fiber 树） | 可中断/恢复 | 内存中的 Fiber 节点 |
| **Commit** | 将差异同步到真实 DOM | 不可中断 | 真实 DOM |

#### 3.2 触发渲染的三种方式

```typescript
// 1. 初始渲染 — 组件首次挂载
ReactDOM.render(<App />, document.getElementById('root'));

// 2. setState / useState 的 dispatch — 状态变更
const [count, setCount] = useState(0);
setCount(1); // 触发重新渲染

// 3. 父组件重渲染 — 即使子组件 props 未变，子组件默认也会重渲染
const Parent = () => {
  const [value, setValue] = useState(0);
  return (
    <div>
      <Child />  {/* Parent 重渲染时，Child 也会重渲染 */}
    </div>
  );
};
```

#### 3.3 协调（Reconciliation）— Diff 算法

当 React 需要更新 UI 时，它不会直接操作 DOM，而是先在内存中对比新旧两棵虚拟 DOM 树，计算出最小变更，这一过程叫做**协调（Reconciliation）**。

**Diff 算法的三大策略**：

```
1. 同层比较 — 只对比同一层级的节点，不跨层
2. 类型比较 — 节点类型不同，直接销毁重建
3. Key 识别 — 通过 key 判断列表中的节点是否可复用
```

**同层比较示意**：
```
旧树:           新树:
  div             div        ← 同层对比
 ├── A           ├── A'      ← 发现不同，更新 A → A'
 ├── B           ├── B       ← 相同，跳过
 └── C           └── D       ← C → D，类型不同？销毁 C，新建 D
```

**Key 的作用**：
```typescript
// 没有 key 或用 index 作 key — React 无法识别身份
// 当列表顺序变化时，会导致不必要的 DOM 操作甚至状态错乱

// ✅ 使用稳定的唯一 id
{items.map(item => (
  <Item key={item.id} data={item} />
))}

// ❌ 使用 index（列表动态变化时）
{items.map((item, index) => (
  <Item key={index} data={item} />   // 插入/删除时 key 会错位
))}
```

#### 3.4 Fiber 架构（React 16+）

React 16 重写了核心算法，引入 **Fiber** 架构，将渲染工作拆分为小单元，实现了**可中断的异步渲染**。

**Fiber 是什么？**

每个 React 元素都对应一个 Fiber 节点，Fiber 是一种链表结构：

```
        FiberNode
       /    |    \
  child  sibling  return
     ↓      ↓        ↑
  子节点  兄弟节点   父节点
```

```typescript
// Fiber 节点的简化结构
interface FiberNode {
  type: string | Function;     // 元素类型（'div', Component 等）
  key: string | null;          // 列表中的 key
  props: object;               // 属性
  stateNode: HTMLElement;      // 对应的真实 DOM 节点

  // 链表指针
  child: FiberNode | null;     // 第一个子节点
  sibling: FiberNode | null;   // 下一个兄弟节点
  return: FiberNode | null;    // 父节点

  // 副作用
  effectTag: 'PLACEMENT' | 'UPDATE' | 'DELETION';
  alternate: FiberNode | null; // 指向另一棵树的对应节点（双缓冲）
}
```

**双缓冲技术**：

React 同时维护两棵 Fiber 树：

```
当前屏幕上的树（current）    ←→    正在构建的新树（workInProgress）
         ↓ 切换                              ↓ 构建
      用户看到的                        内存中计算的
```

- **current 树**：当前屏幕上显示的内容对应的 Fiber 树
- **workInProgress 树**：正在内存中构建的新 Fiber 树
- 当 workInProgress 树构建完成，在 Commit 阶段一次性切换指针，完成更新

#### 3.5 渲染完整流程

```
                        setState / dispatch 触发
                                  │
                                  ▼
                    ┌──── 调度（Scheduler）────┐
                    │  按优先级排列更新任务     │
                    │  高优先级：用户交互       │
                    │  低优先级：数据请求       │
                    └─────────┬───────────────┘
                              │
                              ▼
                ┌──── Render 阶段（可中断）────┐
                │                              │
                │  1. 从根节点开始深度优先遍历  │
                │  2. 对每个 Fiber 节点：       │
                │     - 调用函数组件/类组件     │
                │     - 得到新的 JSX（React 元素）│
                │     - 与旧 Fiber 对比（Diff） │
                │     - 标记 effectTag          │
                │  3. 遇到高优先级任务可暂停    │
                │  4. 生成 workInProgress 树    │
                │                              │
                └──────────┬───────────────────┘
                           │
                           ▼
              ┌──── Commit 阶段（不可中断）────┐
              │                                 │
              │  遍历带有 effectTag 的 Fiber：   │
              │                                 │
              │  Before Mutation（子阶段）       │
              │    → 读取 DOM 快照              │
              │                                 │
              │  Mutation（子阶段）              │
              │    → 插入 / 更新 / 删除 DOM 节点│
              │                                 │
              │  Layout（子阶段）                │
              │    → 执行 useEffect 清理函数     │
              │    → 执行 useLayoutEffect 回调   │
              │    → 切换 current 指针           │
              │                                 │
              └──────────┬──────────────────────┘
                         │
                         ▼
                 浏览器绘制（Paint）
                         │
                         ▼
              异步执行 useEffect 回调（不阻塞绘制）
```

#### 3.6 优先级调度（Lane 模型）

React 将更新任务按紧急程度分配不同的"车道（Lane）"：

```
优先级从高到低：
┌──────────────────────────────────┐
│ SyncLane          → 同步（最高） │ ← ReactDOM.flushSync
│ InputContinuousLane → 连续输入   │ ← 拖拽、滚动
│ DefaultLane       → 默认         │ ← setTimeout、setState
│ TransitionLane    → 过渡         │ ← startTransition
│ IdleLane          → 空闲（最低） │ ← offscreen 预渲染
└──────────────────────────────────┘
```

```typescript
// React 18 的 startTransition — 将更新标记为低优先级
import { startTransition } from 'react';

// 高优先级：输入框实时响应
setInputValue(e.target.value);

// 低优先级：搜索结果可以稍后更新
startTransition(() => {
  setSearchQuery(e.target.value);
});
```

#### 3.7 Hooks 的渲染机制

Hooks 本质上是 Fiber 节点上的链表：

```
FiberNode
  │
  memoizedState → Hook1 → Hook2 → Hook3 → null
                  (useState) (useEffect) (useMemo)
```

```typescript
// 每次 Render 时，Hooks 按调用顺序依次从链表读取/更新
// 这就是为什么 Hooks 不能放在条件语句中

// ❌ 错误 — 顺序不一致，链表混乱
if (condition) {
  const [a, setA] = useState(1);  // 有时是第 1 个 Hook
}
const [b, setB] = useState(2);    // 有时是第 1 个，有时是第 2 个

// ✅ 正确 — 永远按固定顺序调用
const [a, setA] = useState(1);
const [b, setB] = useState(2);
```

**useState 的更新流程**：
```
1. 调用 setState(newValue)
2. 创建 Update 对象，加入 Fiber 的更新队列
3. 调度一次新的 Render
4. 下次 Render 时，遍历更新队列计算最新 state
5. 如果 state 与上次相同（Object.is），React 会跳过这次渲染（bail out）
```

**useEffect 的执行时机**：
```
Render 阶段 → 组件函数执行 → 返回 JSX
    ↓
Commit 阶段 → DOM 更新完成
    ↓
Layout 阶段 → useLayoutEffect 回调执行（同步，阻塞绘制）
    ↓
浏览器绘制（Paint）
    ↓
空闲时 → useEffect 回调执行（异步，不阻塞绘制）
```

#### 3.8 批处理（Batching）

React 会将多个状态更新合并为一次渲染：

```typescript
// React 18 之前：只有 React 事件处理函数中会自动批处理
const handleClick = () => {
  setCount(1);   // 不会立即渲染
  setName('A');  // 不会立即渲染
  // 函数结束后，合并触发一次渲染
};

// React 18 之前的问题：异步回调中不会批处理
setTimeout(() => {
  setCount(1);   // 渲染一次
  setName('A');  // 又渲染一次
}, 0);

// React 18：所有场景自动批处理（Automatic Batching）
// setTimeout、Promise、原生事件中也会合并更新
setTimeout(() => {
  setCount(1);
  setName('A');
  // 合并渲染一次
}, 0);

// 如果需要立即渲染（不批处理）
import { flushSync } from 'react-dom';
flushSync(() => {
  setCount(1);  // 立即渲染
});
setName('A');    // 之后再渲染一次
```

#### 3.9 项目中的渲染相关实践

**MobX observer 的渲染机制**：
```typescript
// observer 包装的组件，只在 observable 数据变化时重渲染
// 而不是父组件渲染时被动重渲染
export const Home: React.FC = observer(function Home() {
  // 内部使用 useSyncExternalStore 订阅 observable
  // observable 变化时精确触发此组件重渲染
  return <div>{store.count}</div>;
});
```

**React.memo 避免不必要渲染**：
```typescript
// 项目中组件通过 memo 包裹后，只有 props 变化时才重渲染
const ExpensiveList = React.memo(({ items }: { items: Item[] }) => {
  return (
    <div>
      {items.map(item => <div key={item.id}>{item.name}</div>)}
    </div>
  );
});
```

#### 3.10 渲染原理速记图

```
┌─────────────────────────────────────────────────────────┐
│                    React 渲染全景                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  触发源: setState / dispatch / 父组件重渲染 / forceUpdate │
│                          │                              │
│                          ▼                              │
│                  ┌──── Scheduler ────┐                  │
│                  │ 优先级排序 + 时间切片 │                  │
│                  └───────┬───────────┘                  │
│                          │                              │
│            ┌──── Render（可中断）────┐                   │
│            │ 遍历 Fiber 树           │                   │
│            │ 执行组件函数            │                   │
│            │ Diff 新旧子元素         │                   │
│            │ 标记 effectTag          │                   │
│            └──────────┬─────────────┘                   │
│                       │                                 │
│          ┌──── Commit（不可中断）────┐                   │
│          │ 操作真实 DOM             │                    │
│          │ 执行 Layout Effects      │                    │
│          │ 切换 current 指针        │                    │
│          └──────────┬──────────────┘                    │
│                     │                                   │
│                  Paint                                  │
│                     │                                   │
│          ┌── Passive Effects ──┐                        │
│          │ useEffect 异步执行   │                        │
│          └────────────────────┘                         │
│                                                         │
│  关键机制:                                               │
│  • Fiber 链表结构 → 可中断恢复                           │
│  • 双缓冲 → current / workInProgress                    │
│  • Lane 优先级 → 高优先级插队                            │
│  • 批处理 → 多个更新合并一次渲染                          │
│  • Hooks 链表 → 按顺序存取状态                           │
└─────────────────────────────────────────────────────────┘
```

---

### 4. React 组件类型

#### 4.1 函数组件 vs 类组件
**项目只使用函数组件**（React 17+ 推荐）

| 特性 | 函数组件 | 类组件 |
|------|---------|--------|
| **语法** | `function App() {}` | `class App extends Component {}` |
| **状态管理** | Hooks | `this.state` |
| **生命周期** | `useEffect` | `componentDidMount` 等 |
| **性能** | 更好 | 较差 |
| **项目使用** | ✅ 全部使用 | ❌ 不使用 |

#### 4.2 组件类型定义
**项目中的应用**:
```typescript
// 1. 基本函数组件
export const ScreenCommand: React.FC = observer(function ScreenCommand() {
  return <div>Screen</div>;
});

// 2. 带泛型的组件
interface Props {
  title: string;
  count: number;
}

export const MyComponent: React.FC<Props> = ({ title, count }) => {
  return <div>{title}: {count}</div>;
};

// 3. 使用 observer 包装（MobX）
export const Home: React.FC = observer(function Home() {
  return <div>Home</div>;
});
```

**React.FC 类型说明**:
```typescript
type React.FC<P = {}> = React.FunctionComponent<P>

// 包含:
- children?: ReactNode
- displayName?: string
- defaultProps?: Partial<P>
```

---

### 5. 事件处理

#### 5.1 事件绑定
**项目中的应用**:
```typescript
// [screen/index.tsx:60](../creator/src/renderer/pages/screen/index.tsx#L60)
win.app.screenNet.on('drawText', (res) => {
  if (!res) return;
  setText(res.text);
});
```

**React 事件处理特点**:
```typescript
// 1. 事件命名：驼峰式
<button onClick={handleClick}>   // ✅ 正确
<button onclick={handleClick}>   // ❌ 错误（HTML 风格）

// 2. 传递函数引用，不是调用
<button onClick={handleClick}>    // ✅ 正确
<button onClick={handleClick()}>  // ❌ 错误（立即执行）

// 3. 阻止默认行为
const handleSubmit = (e: React.FormEvent) => {
  e.preventDefault();
  // 处理逻辑
};

// 4. 传递参数
<button onClick={() => handleClick(id)}>  // 使用箭头函数
```

#### 5.2 事件类型
**常用事件类型**:
```typescript
React.MouseEvent<HTMLButtonElement>    // 鼠标事件
React.ChangeEvent<HTMLInputElement>    // 输入变化事件
React.FormEvent<HTMLFormElement>       // 表单事件
React.KeyboardEvent<HTMLInputElement>  // 键盘事件
React.ClipboardEvent<HTMLDivElement>   // 剪贴板事件
```

---

### 6. 条件渲染与列表渲染

#### 6.1 条件渲染
**项目中的应用**:
```typescript
// [Home.client.tsx:30-36](../creator/src/renderer/pages/home/Home.client.tsx#L30-L36)
const componentFactory = (tab: HOME_TYPES) => {
  const components = {
    [HOME_TYPES.main]: <Main />,
    [HOME_TYPES.welcome]: <Welcome />
  };
  return components[tab] ? components[tab] : null;
};
```

**常见条件渲染方式**:
```typescript
// 1. 三元运算符
{isLoggedIn ? <Dashboard /> : <Login />}

// 2. 逻辑与 (&&)
{isLoading && <Spinner />}

// 3. 函数返回
const componentFactory = (type) => {
  switch (type) {
    case 'A': return <ComponentA />;
    case 'B': return <ComponentB />;
    default: return null;
  }
};
```

#### 6.2 列表渲染
```typescript
// 使用 map 渲染列表
const items = [
  { id: 1, name: 'Item 1' },
  { id: 2, name: 'Item 2' },
];

{items.map(item => (
  <div key={item.id}>
    {item.name}
  </div>
))}
```

**关键点**:
- ✅ 必须提供唯一的 `key` 属性
- ✅ 使用 `map()` 返回新数组
- ❌ 不要使用 `index` 作为 key（除非列表静态）

---

### 7. 组件通信

#### 7.1 Props 传递（父 → 子）
```typescript
// 父组件
<ChildComponent
  title="Hello"
  count={10}
  onAction={handleAction}
/>

// 子组件
interface ChildProps {
  title: string;
  count: number;
  onAction: () => void;
}

const ChildComponent: React.FC<ChildProps> = ({ title, count, onAction }) => {
  return <div onClick={onAction}>{title}: {count}</div>;
};
```

#### 7.2 回调函数（子 → 父）
```typescript
// 父组件定义回调
const handleChildEvent = (data: string) => {
  console.log('来自子组件的数据:', data);
};

<ChildComponent onEvent={handleChildEvent} />

// 子组件调用回调
interface ChildProps {
  onEvent: (data: string) => void;
}

const ChildComponent: React.FC<ChildProps> = ({ onEvent }) => {
  const handleClick = () => {
    onEvent('子组件的数据');
  };
  return <button onClick={handleClick}>发送给父组件</button>;
};
```

#### 7.3 Context API（跨层级）
**详见 2.3 useContext**

#### 7.4 自定义事件（项目特有）
```typescript
// 使用 EventEmitter 实现跨组件通信
import { EventEmitter } from 'events';

const eventBus = new EventEmitter();

// 组件 A 发送事件
eventBus.emit('custom-event', data);

// 组件 B 监听事件
useEffect(() => {
  const handler = (data) => console.log(data);
  eventBus.on('custom-event', handler);

  return () => {
    eventBus.off('custom-event', handler); // 清理
  };
}, []);
```

---

### 8. 性能优化

#### 8.1 React.memo - 组件记忆化
**作用**: 避免不必要的重渲染

```typescript
const ExpensiveComponent = React.memo(({ data }) => {
  console.log('渲染');
  return <div>{data}</div>;
});

// 只有 props 变化时才重新渲染
```

#### 8.2 useMemo - 缓存计算结果
```typescript
const expensiveValue = useMemo(() => {
  return computeExpensiveValue(a, b);
}, [a, b]); // 依赖数组
```

**项目中的潜在应用**:
```typescript
// 计算派生数据
const filteredNodes = useMemo(() => {
  return nodes.filter(node => node.visible);
}, [nodes]);
```

#### 8.3 useCallback - 缓存函数
```typescript
const memoizedCallback = useCallback(() => {
  doSomething(a, b);
}, [a, b]); // 依赖数组
```

**使用场景**:
- 传递给子组件的回调函数
- 作为其他 Hook 的依赖

#### 8.4 懒加载（代码分割）
**项目中的构建配置**:
```javascript
// [rspack.config.base.js](../creator/.build/renderer/rspack.config.base.js)
optimization: {
  splitChunks: {
    chunks: 'all',
    name: 'vendors'  // 将第三方库打包到 vendors.js
  }
}
```

**组件懒加载**:
```typescript
const LazyComponent = React.lazy(() => import('./LazyComponent'));

<Suspense fallback={<div>加载中...</div>}>
  <LazyComponent />
</Suspense>
```

---

### 9. 状态管理 - MobX

#### 9.1 为什么使用 MobX 而不是 Redux？
**项目选择理由**:
- ✅ 更少的样板代码
- ✅ 更好的 TypeScript 支持
- ✅ 自动追踪依赖（无需手动 selector）
- ✅ 支持多种数据结构（对象、数组、Map）

#### 9.2 observer 模式
**项目中的应用**:
```typescript
// [Home.client.tsx:23](../creator/src/renderer/pages/home/Home.client.tsx#L23)
export const Home: React.FC = observer(function Home() {
  // 当 observable 状态变化时，自动重渲染
  return <div>Home</div>;
});
```

**核心概念**:
```typescript
import { observer } from 'mobx-react';

// 1. 定义 observable 状态
import { makeObservable, observable, action } from 'mobx';

class Store {
  @observable count = 0;

  constructor() {
    makeObservable(this);
  }

  @action
  increment() {
    this.count++;
  }
}

// 2. 使用 observer 包装组件
const MyComponent = observer(() => {
  const store = useMemo(() => new Store(), []);

  return (
    <div>
      <p>Count: {store.count}</p>
      <button onClick={() => store.increment()}>+1</button>
    </div>
  );
});
```

#### 9.3 项目中的 MobX 架构
**Observable 类组织**:
```
observable/
├── flow/          # 流程相关状态
├── commands/      # 命令相关状态
├── blocks/        # 块组件状态
├── project/       # 项目状态
└── library/       # 库管理状态
```

**使用 @register 装饰器**:
```typescript
// [observable/flow/lib/flow.ts](../creator/src/renderer/observable/flow/lib/flow.ts)
@register('UBFlow')
export class UBFlow extends UBObservable {
  @observe.include
  private _nodes: UBBaseTaskNode[] = [];

  get nodes() {
    return this._nodes;
  }

  @action
  addNode(node: UBBaseTaskNode) {
    this._nodes.push(node);
  }
}
```

---

### 10. 表单处理

#### 10.1 受控组件
```typescript
const [inputValue, setInputValue] = useState('');

<input
  type="text"
  value={inputValue}
  onChange={(e) => setInputValue(e.target.value)}
/>
```

#### 10.2 非受控组件
```typescript
const inputRef = useRef<HTMLInputElement>();

<input type="text" ref={inputRef} />

const handleSubmit = () => {
  console.log(inputRef.current.value);
};
```

---

### 11. 错误边界（Error Boundaries）

**作用**: 捕获子组件树的 JavaScript 错误

```typescript
class ErrorBoundary extends React.Component<
  { children: ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError(error: any) {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('错误边界捕获:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <h1>出错了！</h1>;
    }
    return this.props.children;
  }
}

// 使用
<ErrorBoundary>
  <MyComponent />
</ErrorBoundary>
```

**注意**: 错误边界无法捕获以下错误:
- ❌ 事件处理器中的错误
- ❌ 异步代码（如 setTimeout、fetch）
- ❌ 服务端渲染错误

---

## 🎓 React 学习路径建议

### 阶段一：基础概念（1-2周）
1. ✅ JSX 语法
2. ✅ 组件化思想
3. ✅ Props 传递
4. ✅ 事件处理
5. ✅ 条件渲染与列表渲染

### 阶段二：Hooks 核心（2-3周）
1. ✅ useState - 状态管理
2. ✅ useEffect - 副作用处理
3. ✅ useContext - 跨组件通信
4. ✅ useRef - 持久化引用
5. ✅ useMemo/useCallback - 性能优化

### 阶段三：状态管理（2-3周）
1. ✅ MobX 基础（observable, action, computed）
2. ✅ observer 模式
3. ✅ 项目中的 MobX 架构

### 阶段四：进阶主题（3-4周）
1. ✅ 性能优化
2. ✅ 错误处理
3. ✅ TypeScript 类型系统
4. ✅ Electron 集成

---

## 📚 项目特色 React 技术点

### 1. MobX + React 完美结合
```typescript
// 使用 observer 包装组件
export const Home: React.FC = observer(function Home() {
  // 自动追踪 observable 状态变化
  const [tab, setTab] = useState(HOME_TYPES.welcome);

  return <AppContext.Provider value={context}>
    {componentFactory(tab)}
  </AppContext.Provider>;
});
```

### 2. Context API 全局状态管理
```typescript
// LocaleContext - 国际化
const { bindPrefix } = useContext(LocaleContext);
const t = bindPrefix('main-next:titlebar');

// AppContext - 应用级状态
<AppContext.Provider value={context}>
  {children}
</AppContext.Provider>
```

### 3. 自定义 Hook
```typescript
// [hooks/index.ts](../creator/src/renderer/hooks/index.ts)
export const useShortcut = (shortcutManager: UBShortcut) => {
  const addShortcut = useCallback((config: ShortcutConfig) => {
    shortcutManager.addShortcut(config);
  }, [shortcutManager]);

  return { addShortcut };
};

// 使用
const { addShortcut } = useShortcut(win.app.shortcut);
addShortcut({
  name: 'stop',
  keys: ['Ctrl', 'F11'],
  executor: stopExecutor
});
```

### 4. Ref 转发模式
```typescript
// 父组件
const commentModalRef = useRef<CommentModalRef>();
<CommentModal modalRef={commentModalRef} />

// 子组件
interface CommentModalProps {
  modalRef?: Ref<CommentModalRef>;
}

export const CommentModal: React.FC<CommentModalProps> = React.forwardRef(
  (props, ref) => {
    React.useImperativeHandle(ref, () => ({
      open: () => { /* ... */ },
      close: () => { /* ... */ }
    }));
    return <Modal>...</Modal>;
  }
);
```

### 5. 组件工厂模式
```typescript
// [Home.client.tsx:30-36](../creator/src/renderer/pages/home/Home.client.tsx#L30-L36)
const componentFactory = (tab: HOME_TYPES) => {
  const components = {
    [HOME_TYPES.main]: <Main />,
    [HOME_TYPES.welcome]: <Welcome />
  };
  return components[tab] || null;
};
```

---

## 🔍 常见问题 FAQ

### Q1: useEffect 的依赖数组什么时候用空数组 `[]`？
**A**: 当你希望副作用只在**组件挂载时执行一次**时使用：
```typescript
useEffect(() => {
  fetchData(); // 类似 componentDidMount
}, []);
```

### Q2: 为什么状态更新后拿不到最新值？
**A**: 因为状态更新是**异步**的：
```typescript
// ❌ 错误
setCount(count + 1);
console.log(count); // 旧值

// ✅ 正确（函数式更新）
setCount(prev => {
  const newValue = prev + 1;
  console.log(newValue); // 新值
  return newValue;
});
```

### Q3: 什么时候使用 MobX，什么时候用 useState？
**A**:
| 场景 | 使用 |
|------|------|
| 组件内部状态 | useState |
| 跨组件共享状态 | MobX |
| 需要持久化 | MobX (支持序列化) |
| 简单 UI 状态 | useState |

### Q4: React.memo 有什么用？
**A**: 避免不必要的重渲染：
```typescript
// 父组件重渲染时，子组件不会重渲染（除非 props 变化）
const Child = React.memo(({ data }) => {
  return <div>{data}</div>;
});
```

### Q5: 为什么要在 useEffect 中返回清理函数？
**A**: 防止**内存泄漏**：
```typescript
useEffect(() => {
  const timer = setInterval(() => {}, 1000);
  const handler = () => {};

  eventBus.on('event', handler);

  // 组件卸载时清理
  return () => {
    clearInterval(timer);
    eventBus.off('event', handler);
  };
}, []);
```

---

## 🎯 快速检查清单

### React 基础
- [ ] 理解 JSX 语法
- [ ] 掌握组件化思想
- [ ] 会使用 Props 传递数据
- [ ] 会处理事件
- [ ] 会条件渲染和列表渲染

### React Hooks
- [ ] 掌握 useState（状态管理）
- [ ] 掌握 useEffect（副作用）
- [ ] 掌握 useContext（跨组件通信）
- [ ] 掌握 useRef（持久化引用）
- [ ] 了解 useMemo/useCallback（性能优化）

### MobX 状态管理
- [ ] 理解 observable 概念
- [ ] 会使用 action 修改状态
- [ ] 会使用 observer 包装组件
- [ ] 理解项目中的 @register 装饰器
- [ ] 理解 @observe.include 装饰器

### 项目实践
- [ ] 能看懂 [Home.client.tsx](../creator/src/renderer/pages/home/Home.client.tsx)
- [ ] 能看懂 [screen/index.tsx](../creator/src/renderer/pages/screen/index.tsx)
- [ ] 能创建新的 React 组件
- [ ] 能使用 MobX 管理状态
- [ ] 能处理组件通信

---

## 📖 推荐学习资源

### 官方文档
- [React 官方文档](https://react.dev/)（最新版）
- [React 中文文档](https://zh-hans.react.dev/)
- [MobX 官方文档](https://mobx.js.org/)

### 项目相关
- [项目结构分析.md](./项目结构分析.md)
- [MobX状态管理设计思想.md](./MobX状态管理设计思想.md)
- [学习进度追踪.md](./学习进度追踪.md)

### 关键代码位置
- [creator/src/renderer/pages/](../creator/src/renderer/pages/) - 页面组件
- [creator/src/renderer/observable/](../creator/src/renderer/observable/) - MobX 状态管理
- [creator/src/renderer/context/](../creator/src/renderer/context/) - Context 定义
- [creator/src/renderer/hooks/](../creator/src/renderer/hooks/) - 自定义 Hooks

---

**最后更新**: 2025-01-29
**文档版本**: 1.0
**维护者**: RPA-GUI 项目组
