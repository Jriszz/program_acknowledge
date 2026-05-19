# createProxy 设计思想总结

## 1. 概述

`createProxy` 是项目的响应式配置代理创建函数，位于 [vendor/uibot/common/base/lib/proxy.ts](../vendor/uibot/common/base/lib/proxy.ts)。它提供：
- 对象变化的监听和拦截
- 递归代理嵌套对象
- 属性访问的排除机制
- 循环引用的智能处理

## 2. 核心功能

### 2.1 基本用法

```typescript
import { createProxy, UBProxyAction } from 'uibot/base';

const config = { theme: 'dark', lang: 'zh-CN' };

const proxy = createProxy(config, (action, targets, keys, newValue) => {
    console.log('操作:', action);
    console.log('目标对象:', targets);
    console.log('属性路径:', keys);
    console.log('新值:', newValue);
    return true;  // 允许修改
});

proxy.theme = 'light';  // 触发 listener
```

### 2.2 监听的操作类型

| 操作类型 | 枚举值 | 触发时机 |
|---------|--------|---------|
| 属性设置 | `UBProxyAction.set` | `proxy.key = value` |
| 属性删除 | `UBProxyAction.delete` | `delete proxy.key` |
| 属性定义 | `UBProxyAction.define` | `Object.defineProperty()` |

## 3. 核心设计思想

### 3.1 递归代理

**自动为嵌套对象创建代理**，确保深层属性变化也能被捕获。

```typescript
const config = {
    theme: 'dark',
    user: {
        name: 'admin',
        settings: {
            fontSize: 14
        }
    }
};

const proxy = createProxy(config, listener);

// user 对象会自动被代理
proxy.user.name = 'newName';  // ✅ 触发 listener

// settings 对象也会自动被代理
proxy.user.settings.fontSize = 16;  // ✅ 触发 listener
```

**实现原理** ([proxy.ts:29-30](../vendor/uibot/common/base/lib/proxy.ts#L29-L30))：

```typescript
get(target, p) {
    const value = target[p];

    // 如果值是对象，递归创建代理
    if (typeof value === 'object' && value !== null && value.constructor !== Date) {
        return createProxy(
            value,
            (action, targets, keys, newValue) =>
                listener(action, [target, ...targets], [p, ...keys], newValue),
            excludes
        );
    }

    return value;
}
```

**关键点**：
- 访问嵌套对象时自动创建代理
- 路径信息会累积传递（`[target, ...targets]`, `[p, ...keys]`）
- `Date` 对象不代理（避免破坏 Date 特性）

### 3.2 循环引用检测

使用 Symbol 标记 `orgin` 检测已代理对象，避免重复代理。

```typescript
export const orgin = Symbol('orgin');

get(target, p) {
    if (p === orgin) {
        return target;  // 返回原始对象
    }

    const value = target[p];

    // 检查是否已经是代理对象
    if (value && value[orgin]) {
        return value;  // 直接返回已代理的对象
    }

    // ... 创建新代理
}
```

**为什么需要循环引用检测**：

```typescript
const obj = { name: 'test' };
obj.self = obj;  // 循环引用

const proxy = createProxy(obj, listener);

// 访问 obj.self 时，如果没有检测：
// proxy.self → 代理 obj → obj.self → 代理 obj → 无限递归 ❌

// 有检测后：
// proxy.self → 发现已经是代理对象 → 直接返回 ✅
```

**使用示例**：

```typescript
const proxy = createProxy({ theme: 'dark' }, listener);

// 获取原始对象
const original = proxy[orgin];
console.log(original === proxy);  // false
console.log(original.theme);  // 'dark'
```

### 3.3 排除机制

通过 `excludes` 参数指定不需要代理和监听的属性。

```typescript
const config = {
    id: 'static-id',
    theme: 'dark',
    _internal: { data: 'secret' }
};

const proxy = createProxy(config, listener, ['id', '_internal']);

// id 属性的变化不会被监听
proxy.id = 'new-id';  // ❌ 不触发 listener

// theme 属性的变化会被监听
proxy.theme = 'light';  // ✅ 触发 listener
```

**实现原理** ([proxy.ts:21-23](../vendor/uibot/common/base/lib/proxy.ts#L21-L23))：

```typescript
get(target, p) {
    if (excludes.includes(p)) {
        return target[p];  // 直接返回，不创建代理
    }
    // ...
}

set(target, p, value) {
    if (excludes.includes(p)) {
        target[p] = value;  // 直接设置，不触发 listener
        return true;
    }
    // ...
}
```

**使用场景**：
- 静态属性（如 id、version）
- 内部属性（如 `_internal`）
- 不需要持久化的计算属性

### 3.4 has 方法拦截

拦截 `in` 操作符，让代理对象的行为更完整。

```typescript
has(target, p) {
    return p === orgin || p in target;
}
```

**作用**：

```typescript
const proxy = createProxy({ theme: 'dark' }, listener);

'theme' in proxy;  // true
'orgin' in proxy;  // true ← 因为 has 方法返回 p === orgin
```

**为什么要实现 has**：
- 完整性：让代理对象的行为接近真实对象
- 标准行为：Symbol 属性应该能被 `in` 检测到
- 防御性编程：防止外部代码使用 `in` 检查时出错

## 4. 实际应用场景

### 4.1 配置自动持久化

在项目的配置系统中，`createProxy` 用于实现配置的自动保存。

**初始化流程** ([app.ts:142-154](../vendor/uibot/common/app/lib/app.ts#L142-L154))：

```typescript
getConfig(name: string, folder?: string) {
    const configStore = this.createConfig(name, folder);
    const all = configStore.all;  // ① 从文件读取配置到内存

    const update = throttle(() => {
        configStore.all = all;  // ② 把内存中的配置写回文件
        pendingResolve[name]();
        pendingResolve[name] = null;
    }, 200);

    configs[name] = createProxy(all, () => {
        // ③ 监听配置变化
        pendingResolve[name] && pendingResolve[name]();  // 完成上次的 Promise
        this.addPendingTask(new Promise((resolve) => (pendingResolve[name] = resolve)));
        update();  // ④ 触发节流更新
        return true;
    });

    return configs[name];
}
```

**工作流程**：

```typescript
// 用户修改配置
const config = app.getConfig('user');
config.theme = 'light';  // ← 触发 listener

// listener 执行：
// 1. 完成上次的 Promise（如果有）
// 2. 添加新的异步任务到等待队列
// 3. 调用 update()（节流函数，200ms）
// 4. update() 执行：configStore.all = all
// 5. UBConfigstore 的 set all 被调用
// 6. 写入文件（主文件 + 临时文件）
```

**关键设计**：

1. **内存缓存（all）**：
   ```typescript
   const all = configStore.all;  // 只读一次文件
   // 后续的修改都作用在内存中的 all 对象
   // 写入时直接把 all 传回文件
   ```

2. **节流优化（throttle）**：
   ```typescript
   const update = throttle(() => {
       configStore.all = all;
   }, 200);
   // 200ms 内的多次修改只写入一次磁盘
   ```

3. **异步任务管理**：
   ```typescript
   this.addPendingTask(new Promise(...));
   // 确保应用退出前，所有配置都已保存
   ```

### 4.2 setConfig 方法

批量更新配置的方法 ([app.ts:161-171](../vendor/uibot/common/app/lib/app.ts#L161-L171))：

```typescript
setConfig(name: string, value: object): boolean {
    const config = configs[name];        // 通过 name 找到配置对象
    const configStore = configStores[name]; // 通过 name 找到配置存储
    if (!config || !configStore) return false;

    const all = Object.assign(configStore.all, { ...value });
    // 合并新旧配置，后者覆盖前者

    throttle(() => {
        configStore.all = all;
        return true;
    }, 200)();
}
```

**使用示例**：

```typescript
// 批量更新多个配置项
app.setConfig('user', {
    theme: 'light',
    lang: 'en-US',
    fontSize: 14
});
```

**name 参数的作用**：

```typescript
configs = {
    'user': Proxy({ theme: 'dark' }),
    'system': Proxy({ version: '1.0' }),
    'layout': Proxy({ width: 800 })
};

configStores = {
    'user': { _path: '.../user/config.json', all: ... },
    'system': { _path: '.../system/config.json', all: ... },
    'layout': { _path: '.../layout/config.json', all: ... }
};

setConfig('user', { theme: 'light' })
// ↓
const configStore = configStores['user'];  // 找到用户配置存储
// ↓
configStore.all = all;  // 写入到 '.../user/config.json'
```

### 4.3 配置类型系统

**IUBConfigStore 接口** ([app.ts:21-24](../vendor/uibot/common/app/lib/app.ts#L21-L24))：

```typescript
export interface IUBConfigStore<T = any> {
    all: T;
    init?: (defaults: string) => void;
}
```

**定义配置类型**：

```typescript
// 定义配置结构
interface AppConfig {
    theme: 'light' | 'dark';
    lang: 'zh-CN' | 'en-US';
    fontSize: number;
}

// 定义配置存储类型
type AppConfigStore = IUBConfigStore<AppConfig>;

// 使用
const configStore: AppConfigStore = {
    all: {
        theme: 'dark',
        lang: 'zh-CN',
        fontSize: 14
    }
};
```

## 5. listener 回调详解

### 5.1 参数说明

```typescript
type UBProxyListener = (
    action: UBProxyAction,    // 操作类型
    targets: any[],           // 目标对象链
    keys: PropertyKey[],      // 属性路径
    newValue?: any           // 新值（仅 set 和 define）
) => boolean;
```

**参数详解**：

```typescript
const config = {
    user: {
        settings: {
            theme: 'dark'
        }
    }
};

const proxy = createProxy(config, (action, targets, keys, newValue) => {
    console.log('操作类型:', action);
    console.log('对象链:', targets);
    console.log('属性路径:', keys);
    console.log('新值:', newValue);
    return true;
});

proxy.user.settings.theme = 'light';

// 输出：
// 操作类型: 0 (set)
// 对象链: [config对象, user对象, settings对象]
// 属性路径: ['user', 'settings', 'theme']
// 新值: 'light'
```

### 5.2 返回值的作用

```typescript
// 返回 true → 允许修改
return true;

// 返回 false → 阻止修改
return false;
```

**使用示例**：

```typescript
const proxy = createProxy({ theme: 'dark' }, (action, targets, keys, newValue) => {
    if (keys[0] === 'id') {
        return false;  // 阻止修改 id 属性
    }

    if (keys[keys.length - 1] === 'theme' && newValue !== 'light') {
        console.warn('只允许设置为 light 主题');
        return false;  // 阻止修改
    }

    return true;  // 允许其他修改
});

proxy.id = 'new-id';  // ❌ 无效
proxy.theme = 'dark';  // ❌ 无效
proxy.theme = 'light';  // ✅ 有效
```

## 6. 配置文件写入机制

### 6.1 UBConfigstore 实现

**客户端实现** ([client/configstore/index.ts:84-103](../vendor/uibot/client/configstore/index.ts#L84-L103))：

```typescript
set all(value) {
    try {
        this._mutex.lockSync(0);  // 🔒 获取互斥锁

        // 写入主配置文件
        writeFileSync(this._path, JSON.stringify(value, undefined, '\t'));

        // 写入临时配置文件（备份）
        writeFileSync(this._tempPath, JSON.stringify(value, undefined, '\t'));

    } catch (error) {
        logger.error(`UBConfigstore set all error`);
        throw error;
    } finally {
        this._mutex.unlockSync();  // 🔓 释放锁
    }
}
```

**双文件机制**：
- **主文件**：实际使用的配置文件
- **临时文件**：备份文件，用于异常恢复和数据互通

**线程安全**：
- 使用 `UBMutex` 互斥锁
- 防止多进程同时写入导致数据损坏

### 6.2 初始化时的数据互通

```typescript
init(defaults: any) {
    this._mutex.lockSync(0);

    // 数据互通逻辑
    const tempContent = fs.readFileSync(this._tempPath, 'utf8');
    const realContent = fs.readFileSync(this._path, 'utf8');

    if (!tempContent && realContent) {
        // 临时文件为空，使用主文件
        fs.writeFileSync(this._tempPath, realContent);
    } else if (tempContent && !realContent) {
        // 主文件为空，使用临时文件
        fs.writeFileSync(this._path, tempContent);
    } else if (tempContent !== realContent) {
        // 两个文件不一致，以主文件为准
        fs.writeFileSync(this._tempPath, realContent);
    }

    this._mutex.unlockSync();
}
```

## 7. 数据流转图

```
┌─────────────────────────────────────────┐
│           配置文件 (disk)                │
│      { "theme": "light" }               │
└─────────────┬───────────────────────────┘
              │ configStore.all (getter)
              ↓
┌─────────────────────────────────────────┐
│      all (内存对象) ←─┐                 │
│      { theme: 'light' }  │              │
│                         │               │
│   ← Proxy 修改这个对象   │               │
│                         │               │
└─────────────────────────┼───────────────┘
                          │ configStore.all = all (setter)
                          ↓
┌─────────────────────────────────────────┐
│         configs['name']                  │
│    (Proxy 对象，返回给用户)              │
└─────────────────────────────────────────┘
```

## 8. 配置系统架构

```
configs (普通对象 - 配置仓库)
├── ['system'] → Proxy对象 → system\config.json
├── ['user'] → Proxy对象 → data\user123\config.json
├── ['layout'] → Proxy对象 → data\layout\config.json
├── ['root'] → Proxy对象 → config.json
├── ['lang'] → Proxy对象 → config\zh-CN\config.json
└── ['app'] → Proxy对象 → app\config.json
```

每个配置类型对应：
- 不同的文件路径
- 独立的配置内容
- 独立的监听和持久化

## 9. 设计亮点

1. **自动持久化**：配置修改自动保存，无需手动调用保存方法
2. **节流优化**：200ms 防抖，减少磁盘 I/O
3. **递归代理**：深层嵌套对象的变化也能被监听
4. **线程安全**：互斥锁保护，防止并发写入
5. **双文件备份**：主文件 + 临时文件，数据安全性高
6. **异步任务管理**：确保应用退出前数据已保存
7. **排除机制**：灵活控制哪些属性需要监听
8. **循环引用检测**：智能处理复杂对象结构

## 10. 注意事项

1. **不要直接修改 all**：应该通过 Proxy 对象修改，否则不会触发监听
2. **excludes 参数**：静态属性和内部属性应该排除，避免不必要的监听
3. **listener 返回值**：返回 `false` 会阻止修改，谨慎使用
4. **Date 对象**：不会被代理，访问时返回原生 Date 对象
5. **性能考虑**：递归代理会有性能开销，避免过深的嵌套结构
6. **内存泄漏**：确保在适当时候清理监听器（如果有的话）

## 11. 相关文件

- [proxy.ts](../vendor/uibot/common/base/lib/proxy.ts) - createProxy 和 bind 函数实现
- [app.ts](../vendor/uibot/common/app/lib/app.ts) - 配置管理和 getConfig/setConfig 方法
- [configstore/index.ts](../vendor/uibot/client/configstore/index.ts) - 客户端配置存储实现
- [object.ts](../vendor/uibot/common/base/lib/object.ts) - UBObject 基类
- [env类设计思想.md](./env类设计思想.md) - bind 函数的详细说明

## 12. 与其他模式的对比

### 12.1 vs Vue 3 的 reactive

| 特性 | createProxy | Vue 3 reactive |
|-----|-------------|----------------|
| 递归代理 | ✅ 支持 | ✅ 支持 |
| 排除机制 | ✅ 支持 | ❌ 不支持 |
| 循环引用检测 | ✅ 支持 | ✅ 支持 |
| 操作拦截 | set/delete/define | set/delete/has/ownKeys |
| 使用场景 | 配置持久化 | 响应式 UI |

### 12.2 vs Object.defineProperty

| 特性 | Proxy | Object.defineProperty |
|-----|-------|----------------------|
| 动态属性 | ✅ 自动拦截 | ❌ 需要手动调用 |
| 性能 | 略低 | 略高 |
| 数组支持 | ✅ 原生支持 | ❌ 需要特殊处理 |
| delete 操作 | ✅ 可拦截 | ❌ 不可拦截 |

## 13. 最佳实践

### 13.1 定义配置类型

```typescript
interface AppConfig {
    theme: string;
    lang: string;
    settings?: {
        fontSize?: number;
        autoSave?: boolean;
    };
}

type AppConfigStore = IUBConfigStore<AppConfig>;
```

### 13.2 使用排除参数

```typescript
const config = {
    _id: 'static-id',      // 静态属性
    _version: '1.0.0',     // 静态属性
    theme: 'dark',         // 动态属性
    lang: 'zh-CN'          // 动态属性
};

const proxy = createProxy(
    config,
    listener,
    ['_id', '_version']  // 排除静态属性
);
```

### 13.3 合理使用 listener

```typescript
const proxy = createProxy(config, (action, targets, keys, newValue) => {
    // 记录日志
    logger.debug(`Config changed: ${keys.join('.')} = ${newValue}`);

    // 验证数据
    if (keys[0] === 'theme' && !['light', 'dark'].includes(newValue)) {
        logger.warn('Invalid theme value');
        return false;
    }

    // 发送通知
    emitter.emit('config-changed', { keys, newValue });

    return true;
});
```

### 13.4 避免过深嵌套

```typescript
// ❌ 不推荐：过深的嵌套
const config = {
    level1: {
        level2: {
            level3: {
                level4: {
                    value: 'deep'
                }
            }
        }
    }
};

// ✅ 推荐：扁平化结构
const config = {
    level1_level2_level3_level4_value: 'deep'
};
```
