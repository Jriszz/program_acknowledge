# UBEnv 类设计思想总结

## 1. 概述

`UBEnv` 是项目的全局环境变量管理类，位于 [vendor/uibot/common/base/lib/env.ts](../vendor/uibot/common/base/lib/env.ts)。它提供：
- 全局配置存储（版本、品牌、用户信息等）
- 类型安全的事件监听系统
- 动态属性访问能力

## 2. 核心设计思想

### 2.1 单例模式

```typescript
export const env = new UBEnv() as IUBEnv;
```

整个应用共享一个 `env` 实例，确保全局配置的一致性。

### 2.2 继承 EventEmitter

```typescript
class UBEnv extends UBObject implements IUBEnv
```

- `UBObject` 继承自 Node.js 的 `EventEmitter`
- 自动获得事件监听能力：`on`、`off`、`once`、`emit`

### 2.3 双重类型定义

```typescript
type UBEnvEvents = {
  change(key: PropertyKey): void;
};

interface IUBEnv {
  on: UBEvents<UBEnvEvents>['on'];
  emit: UBEvents<UBEnvEvents>['emit'];
  // ...
}
```

- `UBEnvEvents`：定义事件结构（事件名 → 回调类型）
- `IUBEnv`：使用 `UBEvents` 工具生成函数签名

## 3. 事件系统设计

### 3.1 四个监听方法

| 方法 | 用途 | 是否需要手动清理 |
|------|------|------------------|
| `on` | 持续监听 | 需要手动 `off` |
| `once` | 监听一次 | 自动清理 |
| `addListener` | `on` 的别名 | 需要手动 `removeListener` |
| `off` | 移除监听 | - |

### 3.2 为什么要 `off`？

**防止监听器累积**：

```typescript
// 错误示例
function init() {
  env.on('change', handler);  // 每次调用都添加新监听器
}

init();
init();
env.emit('change', 'key');  // handler 被执行 2 次！

// 正确示例
function init() {
  env.off('change', handler);  // 先清理
  env.on('change', handler);
}
```

**必须使用 `off` 的场景**：
- 组件卸载时
- 重复调用初始化函数时
- 临时监听结束时

### 3.3 事件触发机制

```typescript
set(key: string, value: any): void {
  this[key] = value;
  this.emit('change', key);  // 触发 change 事件
}
```

当设置属性时自动触发事件，实现响应式更新。

## 4. attach 方法与跨进程代理

### 4.1 为什么 UBEnv 要继承 UBObject？

除了事件系统（EventEmitter）之外，`UBEnv` 继承 `UBObject` 的另一个核心原因是：**需要使用 `attach` 方法实现跨进程属性代理**。

```typescript
class UBEnv extends UBObject implements IUBEnv {
  attach(env: UBEnv) {
    return bind(this, env, ['attach', 'argv'], UBObject);
    //                                           ↑
    //                                    指定原型链递归终止点
  }
}
```

### 4.2 attach 方法的作用

**`attach` 方法用于跨进程属性转发**，将一个 env 对象的属性访问代理到另一个 env 对象。

**使用场景**：
```typescript
// 主进程的 env
const mainEnv = new UBEnv();

// 渲染进程的 env
const rendererEnv = new UBEnv();

// 把 rendererEnv 的属性访问转发到 mainEnv
rendererEnv.attach(mainEnv);

// 现在 rendererEnv.version 实际上访问的是 mainEnv.version
rendererEnv.version = '6.0.0';  // 实际设置的是 mainEnv.version
```

### 4.3 bind 函数的工作原理

**核心代码**（[proxy.ts:74-97](../vendor/uibot/common/base/lib/proxy.ts#L74-L97)）：

```typescript
function bind<T>(source: T, target: T, excludes: string[] = [], Construct: Function = Object) {
  // 终止条件：检查是否到达指定的原型链层级
  if (Construct.prototype === source) {
    return source;  // 停止递归
  }

  // 获取原型
  const proto = Object.getPrototypeOf(source);

  // 遍历原型上的所有属性
  for (const key of Object.getOwnPropertyNames(proto)) {
    if (key === 'constructor' || excludes.includes(key)) {
      continue;  // 跳过排除的属性
    }

    const desc = Object.getOwnPropertyDescriptor(proto, key);

    // 重定向 getter 到 target
    if (desc.get) {
      desc.get = () => target[key];
    }

    // 重定向 setter 到 target
    if (desc.set) {
      desc.set = (value: any) => (target[key] = value);
    }

    // 重定向方法到 target
    if (typeof desc.value === 'function') {
      desc.value = (...args: any) => target[key](...args);
    }

    // 重新定义到 source
    Object.defineProperty(source, key, desc);
  }

  // 递归处理原型链
  bind(proto, target, excludes, Construct);

  return source;
}
```

### 4.4 UBObject 参数的作用

**`UBObject` 参数指定原型链递归的终止点**。

**原型链示例**：
```typescript
env (实例)
  ↓
UBEnv.prototype
  ↓
UBObject.prototype  ← 停止在这里！
  ↓
EventEmitter.prototype
  ↓
Object.prototype
```

**递归过程**：
```typescript
// 第1次：source = env (实例)
bind(env, target, [], UBObject);
  // 检查：UBObject.prototype === env? No
  // 处理 UBEnv.prototype 的属性
  bind(UBEnv.prototype, target, [], UBObject);

// 第2次：source = UBEnv.prototype
bind(UBEnv.prototype, target, [], UBObject);
  // 检查：UBObject.prototype === UBEnv.prototype? No
  // 处理 UBObject.prototype 的属性
  bind(UBObject.prototype, target, [], UBObject);

// 第3次：source = UBObject.prototype
bind(UBObject.prototype, target, [], UBObject);
  // 检查：UBObject.prototype === UBObject.prototype? Yes!
  // 停止递归
```

### 4.5 为什么要停在 UBObject？

```typescript
UBObject.prototype
  ├─ set()       ← 需要代理
  ├─ delete()    ← 需要代理
  ├─ logger      ← 需要代理
  └─ className   ← 需要代理

EventEmitter.prototype
  ├─ on()        ← 不需要代理（已在子类重新声明类型）
  ├─ emit()      ← 不需要代理
  └─ ...         ← 不需要代理
```

**停在 UBObject** = 只代理 UBObject 自己定义的属性，不处理 EventEmitter 继承来的属性。

### 4.6 参数总结

| 参数 | 作用 |
|------|------|
| `source` | 被代理的对象 |
| `target` | 代理目标（实际访问的对象） |
| `excludes` | 排除的属性（不代理） |
| `Construct` | **原型链递归终止点** |

**类比**：就像复制文件时指定深度，`UBObject` 就是"只处理这一层，不往上再处理了"。

### 4.7 继承 UBObject 的其他原因

| 原因 | 重要性 | 说明 |
|------|--------|------|
| EventEmitter | ⭐⭐⭐⭐⭐ | 事件系统 |
| attach/bind | ⭐⭐⭐⭐ | 跨进程属性转发 |
| logger | ⭐⭐⭐ | 日志访问 (`this.logger`) |
| 架构一致性 | ⭐⭐⭐ | 统一基础类 |
| className/is() | ⭐⭐ | 类型检查工具 |
| 属性拦截 | ⭐ | 扩展性（hook 机制） |

## 5. 类型安全设计

### 5.1 复杂类型转换的原因

目标：从简单的事件定义生成强类型的函数签名

```typescript
// 输入：简单的事件定义
type UBEnvEvents = {
  change(key: PropertyKey): void;
};

// 输出：强类型的函数签名
on(event: 'change', listener: (key: PropertyKey) => void): any
```

### 5.2 类型转换三步曲

```typescript
// 第一步：映射类型 - 遍历每个事件
{ [K in keyof T]: (event: K, listener: T[K]) => any }

// 第二步：提取值类型 - 去掉对象外壳
UBValueType<{ ... }>

// 第三步：函数重载 - 生成交叉类型
UBUnionToIntersection<{ ... }>
```

### 5.3 效果对比

```typescript
// ❌ 简单定义 - 无类型检查
on(event: string, listener: (...args: any[]) => void): any
env.on('chanje', handler);  // 拼写错误不会报错

// ✅ 复杂类型 - 完整类型安全
on: UBEvents<UBEnvEvents>['on']
env.on('chanje', handler);  // ❌ 报错：'"chanje"' 不是 '"change"'
env.on('change', (key) => {
  // key 自动推导为 PropertyKey
});
```

## 6. 关键语法解释

### 6.1 映射类型

```typescript
{ [K in keyof T]: ... }
```

类似于 JavaScript 的 `for...in`，但在类型层面遍历。

### 6.2 索引访问类型

```typescript
T[K]
```

从类型 T 中取出属性 K 的类型。

```typescript
type UBEnvEvents = {
  change(key: PropertyKey): void;
};

UBEnvEvents['change']  // 结果：(key: PropertyKey) => void
```

## 7. 使用示例

### 7.1 基础使用

```typescript
import { env } from 'uibot/base';

// 读取配置
console.log(env.version);
console.log(env.brand);

// 修改配置
env.version = '6.0.0';

// 使用 get/set 方法
env.set('customKey', 'value');
console.log(env.get('customKey'));
```

### 7.2 监听变化

```typescript
// 持续监听
const handler = (key: PropertyKey) => {
  console.log('配置变更:', key);
};

env.on('change', handler);

// 组件卸载时清理
// env.off('change', handler);
```

### 7.3 一次性监听

```typescript
env.once('change', (key) => {
  console.log('第一次变更:', key);
  // 自动清理，无需手动 off
});
```

### 7.4 动态属性

```typescript
// 设置自定义属性
env.set('myConfig', { enabled: true });

// 检查是否存在
if (env.has('myConfig')) {
  console.log(env.get('myConfig'));
}
```

## 8. 设计亮点

1. **单例模式**：全局唯一实例，确保配置一致性
2. **事件驱动**：配置变更自动通知，实现松耦合
3. **类型安全**：完整 TypeScript 类型推导，编译时检查
4. **灵活存储**：支持预定义属性和动态属性
5. **标准接口**：遵循 Node.js EventEmitter 规范，易于理解

## 9. 注意事项

1. **监听器清理**：使用 `on` 后记得在适当时机 `off`，避免内存泄漏和重复执行
2. **事件名拼写**：得益于强类型，拼写错误会在编译时被发现
3. **参数类型推导**：监听器回调的参数类型会自动推导，无需手动标注
4. **优先使用 `once`**：如果只需要监听一次，使用 `once` 自动清理更安全

## 10. 相关文件

- [env.ts](../vendor/uibot/common/base/lib/env.ts) - UBEnv 类实现
- [object.ts](../vendor/uibot/common/base/lib/object.ts) - UBObject 基类和事件类型定义
- [error.ts](../vendor/uibot/common/base/lib/error.ts) - 错误处理
- [proxy.ts](../vendor/uibot/common/base/lib/proxy.ts) - 代理绑定机制
