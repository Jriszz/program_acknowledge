# MobX 状态管理设计思想

## 一、核心概念

### 1.1 什么是 UBMobX？

项目采用的自研状态管理系统，基于 MobX 进行深度封装，专门为 Electron 应用设计。

**核心特点：**
- 响应式数据管理（数据变 → UI 自动更新）
- 跨进程数据同步（主进程 ↔ 渲染进程 ↔ Web Worker）
- 内置序列化支持（自动保存/加载）
- 历史记录管理（撤销/重做）

---

## 二、基础装饰器

### 2.1 @register() - 类注册装饰器

**作用：** 将类注册到全局注册表

**语法：**
```typescript
@register('ClassName')
export class MyClass extends UBObservable { }
```

**做了什么：**
```typescript
// 在 UBObject 的静态变量 classes 中注册
classes['ClassName'] = {
    name: 'ClassName',
    Construct: MyClass,  // 构造函数
    optionsGetter: undefined
};
```

**为什么需要注册？**
- ✅ 支持序列化/反序列化
- ✅ 支持跨进程通信
- ✅ 支持类型反射（通过类名创建实例）

**不注册的后果：**
| 功能 | 不注册 | 注册 |
|------|--------|------|
| 创建实例 | ✅ 可以 | ✅ 可以 |
| 响应式更新 | ✅ 可以 | ✅ 可以 |
| 序列化 | ❌ 失败 | ✅ 可以 |
| 反序列化 | ❌ 失败 | ✅ 可以 |
| 跨进程同步 | ❌ 失败 | ✅ 可以 |

**注册到哪里？**
注册到 `UBObject` 类的**静态变量 `classes`**（全局对象，不是实例）

**位置：** [object.ts:37-46](../vendor/uibot/common/base/lib/object.ts#L37-L46)

---

### 2.2 @observe.include - 属性标记装饰器

**作用：** 标记需要响应的属性

**语法：**
```typescript
@register('MyClass')
export class MyClass extends UBObservable {
    @observe.include
    private _data = 'hello';

    private _temp = '';  // 不会被观察
}
```

**做了什么：**
1. 将属性添加到 MobX observable 对象
2. 标记为可序列化
3. 拦截 getter/setter 追踪变化

**为什么需要标记？**
- 性能优化 - 只观察需要的属性
- 明确语义 - 一眼看出哪些是响应式状态
- 序列化控制 - 只序列化标记的属性

---

## 三、序列化机制

### 3.1 序列化流程

**核心原理：** 把对象转换成 JSON（包括类名和数据）

**步骤：**
```
对象
    ↓
1. 获取类名（通过 constructor 在注册表查找）
    ↓
2. 获取构造参数（调用 getConstructorArguments()）
    ↓
3. 收集可观测属性（所有 @observe.include 标记的属性）
    ↓
4. 合并成 JSON
```

**代码位置：** [serializeable.ts:245-277](../vendor/uibot/common/base/lib/serializeable.ts#L245-L277)

**关键代码：**
```typescript
this[SERIALIZE_CACHE] = {
    ...this.doSerialize(),  // 可观测属性
    [CONSTRUCT_KEY]: {
        name: UBObject.getClassName(this),  // 类名
        args: this[SERIALIZE_GET_CONSTRUCT_ARGS](),  // 构造参数
        id: this[UNIQUE_ID]  // 唯一ID
    }
};
```

**示例：**
```typescript
// 输入对象
const user = new User();
user.name = 'John';
user.age = 30;

// 输出 JSON
{
    "__ctor": {
        "name": "User",
        "args": []
    },
    "name": "John",
    "age": 30
}
```

---

### 3.2 如何获取类名

**核心方法：** `UBObject.getClassName(obj)`

**位置：** [object.ts:64-70](../vendor/uibot/common/base/lib/object.ts#L64-L70)

**流程：**
```typescript
// 1. 获取构造函数
const Construct = obj.constructor;  // User

// 2. 在注册表查找
const className = Object.keys(classes).find(
    k => classes[k].Construct === Construct
);
// 返回 'User'
```

**为什么需要注册？**
- 未注册 → 在 classes 中找不到 → 反序列化失败
- 已注册 → 找到构造函数 → 反序列化成功

---

### 3.3 构造参数

**默认实现：** 返回空数组

**位置：** [serializeable.ts:165-167](../vendor/uibot/common/base/lib/serializeable.ts#L165-L167)

```typescript
protected [SERIALIZE_GET_CONSTRUCT_ARGS]() {
    return [];  // 默认无参数
}
```

**特殊情况：** 有参数的构造函数需要重写

```typescript
class UBFlow extends UBObservable {
    constructor(project: UBFlowProject, options: UBFlowOptions) {
        super();
        // ...
    }

    // 重写：返回构造参数
    protected [SERIALIZE_GET_CONSTRUCT_ARGS]() {
        return [
            this._project,
            {
                blockVariablePrefix: this._blockVariablePrefix,
                blockVariableSuffix: this._blockVariableSuffix
            }
        ];
    }
}
```

---

## 四、实例化方式

### 4.1 两种方式对比

**方式1：直接 new（多实例）**
```typescript
const flow1 = new UBFlow(project1);
const flow2 = new UBFlow(project2);  // 不同的实例
```

**方式2：getInstance（单例）**
```typescript
const config = UBObject.getInstance('AppConfig');
// 永远返回同一个实例
```

**何时使用哪种？**
- `new` - 需要多个实例（如：每个流程文件一个 UBFlow）
- `getInstance` - 全局唯一实例（如：AppConfig）

---

## 五、架构层次

```
┌─────────────────────────────────────┐
│      应用层 Observable              │
│  UBAgent, UBFlow, UBCommand        │
└─────────────────────────────────────┘
              ↓ 继承
┌─────────────────────────────────────┐
│     UBObservable (跨进程同步)         │
│  - @observe.include 装饰器           │
│  - IPC 数据同步                      │
└─────────────────────────────────────┘
              ↓ 继承
┌─────────────────────────────────────┐
│   UBSerializeable (序列化支持)       │
│  - deepObserve 深度观察              │
│  - 序列化/反序列化                   │
│  - 循环引用处理                      │
└─────────────────────────────────────┘
              ↓ 继承
┌─────────────────────────────────────┐
│      UBObject (基础类)              │
│  - 反射系统                          │
│  - 类注册管理                        │
└─────────────────────────────────────┘
              ↓ 基于
┌─────────────────────────────────────┐
│       标准 MobX                     │
│  observable, computed, action       │
└─────────────────────────────────────┘
```

---

## 六、使用场景

### 6.1 需要状态管理

✅ UI 需要根据数据变化实时更新
✅ 需要在多个组件间共享状态
✅ 需要持久化（保存到文件/数据库）
✅ 需要撤销/重做功能

### 6.2 不需要状态管理

❌ 纯业务逻辑，不涉及 UI
❌ 一次性的计算或转换
❌ 不需要共享的配置

---

## 七、实际案例

### 7.1 UBFlowInspector - 简单状态管理

**位置：** [inspector.ts:10-35](../creator/src/renderer/observable/flow/lib/inspector.ts#L10-L35)

```typescript
@register('UBFlowInspector')
export class UBFlowInspector extends UBBaseInspector {
    private _flow: UBFlow;  // 不需要观察

    @observe.include
    private _pauseNode: UBBaseTaskNode;  // 需要观察

    get pauseNode() {
        return this._pauseNode;
    }

    protected async onBreak(file: string, line: number) {
        this._pauseNode = await this._flow.findByTaskFile(file);
        // MobX 自动追踪 → UI 自动更新
    }
}
```

**为什么只有一个可观测属性？**
- 只需要追踪当前暂停的节点
- 其他都是方法和逻辑，不需要响应

---

### 7.2 UBFlow - 复杂状态管理

**位置：** [flow.ts:62-90](../creator/src/renderer/observable/flow/lib/flow.ts#L62-L90)

```typescript
@register('UBFlow')
export class UBFlow extends UBObservable {
    @observe.include
    private static _current: UBFlow;  // 静态可观测属性

    @observe.include
    private _nodes: Record<string, UBNode>;  // 节点集合

    @observe.include
    private _history = new UBHistory();  // 历史记录

    // 派生状态
    get nodeList() {
        return Object.values(this._nodes);
    }

    get selection() {
        return Object.values(this._nodes).filter(n => n.selected);
    }
}
```

---

## 八、最佳实践

### 8.1 应该这样做

```typescript
// ✅ 完整模板
@register('MyStateManager')
export class MyStateManager extends UBObservable {
    @observe.include
    private _data: any = {};

    @observe.include
    private _items: any[] = [];

    // getter 暴露可观测属性
    get data() {
        return this._data;
    }

    get items() {
        return this._items;
    }

    // 修改状态
    updateData(newData: any) {
        this._data = newData;  // → UI 自动更新
    }
}
```

### 8.2 不要这样做

```typescript
// ❌ 忘记注册
export class MyClass extends UBObservable {
    @observe.include
    private _data = {};
}
// 无法序列化

// ❌ 不需要的也标记
@observe.include
private _temp = '';  // 临时数据不需要

// ❌ 在派生状态中修改数据
get filteredItems() {
    this._items.push(newItem);  // 不要修改
    return this._items.filter(...);
}
```

---

## 九、关键文件位置

| 文件 | 作用 |
|------|------|
| [object.ts](../vendor/uibot/common/base/lib/object.ts) | 类注册系统、反射机制 |
| [serializeable.ts](../vendor/uibot/common/base/lib/serializeable.ts) | 序列化/反序列化实现 |
| [observable.ts](../vendor/uibot/common/base/lib/observable.ts) | UBObservable 核心实现 |
| [history.ts](../vendor/uibot/common/base/lib/history.ts) | 撤销/重做功能 |

---

## 十、决策树

```
这个数据会影响 UI 显示吗？
  ├─ 是 → 需要状态管理 ✅
  └─ 否 ↓
       需要在多个组件间共享吗？
       ├─ 是 → 需要状态管理 ✅
       └─ 否 ↓
            需要持久化吗？
            ├─ 是 → 需要状态管理 ✅
            └─ 否 ↓
                 需要撤销/重做吗？
                 ├─ 是 → 需要状态管理 ✅
                 └─ 否 → 不需要状态管理 ❌
```

---

## 十一、总结

**核心要点：**
1. **@register()** = 类的"身份证"，支持序列化/反序列化
2. **@observe.include** = 属性的"响应开关"，标记需要追踪的属性
3. **序列化** = 保存类名 + 数据，反序列化时根据类名重建对象
4. **实例化** = `new` 多实例 vs `getInstance` 单例

**核心原则：**
- 不是所有状态都需要 MobX - 只管理需要响应的状态
- 可观测属性要明确标记 - 使用 `@observe.include`
- 类必须注册 - 使用 `@register()` 支持序列化
- 用 getter 暴露 - 不要直接暴露私有属性
