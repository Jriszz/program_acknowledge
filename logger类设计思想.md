# Logger 日志系统设计思想

## 📋 概述

**文件位置**: [vendor/uibot/common/base/lib/logger.ts](../vendor/uibot/common/base/lib/logger.ts)

Logger 是 RPA-GUI 项目中统一使用的日志系统，提供分级日志记录、链式调用和可插拔的实现机制。

---

## 🎯 核心设计目标

1. **统一日志接口** - 提供标准化的日志 API
2. **日志级别管理** - 支持不同严重程度的日志
3. **链式调用** - 流畅的 API 设计
4. **可插拔实现** - 支持运行时替换日志实现
5. **类型安全** - 完整的 TypeScript 类型支持

---

## 🏗️ 架构设计

### 核心类型层次

```
┌─────────────────────────────────────────┐
│          IUBLogMethod (函数类型接口)       │
│  - 定义可调用对象类型                     │
│  - 支持函数重载                           │
│  - 返回 IUBLogger 支持链式调用            │
└─────────────────────────────────────────┘
                    │
                    │ 被使用
                    ↓
┌─────────────────────────────────────────┐
│           IUBLogger (类接口)              │
│  - 定义日志器接口                         │
│  - 包含多个日志方法 (error/warn/info)     │
│  - 每个方法都是 IUBLogMethod 类型         │
└─────────────────────────────────────────┘
                    │
                    │ 被实现
                    ↓
┌─────────────────────────────────────────┐
│           UBLogger (实现类)               │
│  - 默认控制台日志实现                     │
│  - 单例导出                               │
│  - 错误特殊处理（堆栈追踪）               │
└─────────────────────────────────────────┘
```

---

## 📝 关键类型定义

### 1. IUBLogMethod - 函数类型接口

**设计亮点**: 使用函数类型接口实现灵活的调用签名

```typescript
interface IUBLogMethod {
	(message: string): IUBLogger;      // 重载1：接收字符串
	(infoObject: object): IUBLogger;   // 重载2：接收对象
}
```

**核心特性**:
- ✅ **函数类型接口** - 接口本身是可调用的
- ✅ **函数重载** - 支持多种参数类型
- ✅ **链式调用** - 返回 IUBLogger 实现链式调用
- ✅ **类型安全** - 编译时类型检查

**为什么使用函数类型接口？**
```typescript
// vs 传统类接口
interface ILoggerMethod {
  log(message: string): IUBLogger;  // 需要方法名
}

// 优势：更简洁的调用方式
logger.error("错误")           // ✅ 直接调用
// vs
logger.error.log("错误")       // ❌ 需要多一层
```

### 2. UBLoggerLevel - 日志级别枚举

```typescript
export enum UBLoggerLevel {
	error = 'error',       // 错误：严重问题，需要立即处理
	warn = 'warn',         // 警告：潜在问题，需要关注
	info = 'info',         // 信息：重要信息，正常流程
	verbose = 'verbose',   // 详细：详细信息
	debug = 'debug',       // 调试：调试信息
	silly = 'silly'        // 啰嗦：最详细的日志
}
```

**设计原则**:
- 从严重到轻微：error → warn → info → verbose → debug → silly
- 字符串枚举：便于日志输出和序列化
- 标准化命名：遵循行业惯例（类似 log4j、winston）

### 3. UBLoggerOptions - 日志配置

```typescript
export type UBLoggerOptions = {
	level: UBLoggerLevel;        // 当前日志级别
	console?: boolean;           // 是否输出到控制台
	path?: string;               // 日志文件路径
	fileCountLimit?: number;     // 日志文件数量限制
};
```

**扩展性设计**:
- 预留文件日志选项
- 支持日志轮转（fileCountLimit）
- 可配置输出目标（console开关）

### 4. IUBLogger - 日志器接口

```typescript
export interface IUBLogger {
	readonly level: UBLoggerLevel;    // 只读日志级别
	error: IUBLogMethod;              // 错误日志
	warn: IUBLogMethod;               // 警告日志
	info: IUBLogMethod;               // 信息日志
	debug: IUBLogMethod;              // 调试日志
}
```

**接口设计要点**:
- ✅ **只读级别** - readonly 防止外部修改
- ✅ **统一方法签名** - 所有方法使用同一函数类型
- ✅ **标准方法** - error/warn/info/debug 覆盖主要场景

---

## 🔧 实现类分析

### UBLogger 类实现

```typescript
class UBLogger implements IUBLogger {
	get level(): UBLoggerLevel {
		return UBLoggerLevel.debug;  // 固定返回 debug 级别
	}

	error(ev: any) {
		if (ev instanceof Error) {
			console.error(ev.message);
			// C++扩展中抛出的异常包含nativeStack键
			const nativeStack = ev['nativeStack'] as string;
			// UBError异常包含innerError键
			const innerError = ev['innerError'] as Error;
			innerError && this.error(innerError);
			nativeStack && console.error(nativeStack);
			console.error(ev.stack);
		} else {
			console.error(ev);
		}
		return this;  // ← 返回自身支持链式调用
	}

	warn(ev: any) {
		console.warn(ev);
		return this;
	}

	info(ev: any) {
		console.info(ev);
		return this;
	}

	debug(ev: any) {
		console.debug(ev);
		return this;
	}
}
```

### 实现特点

#### 1. 错误特殊处理

```typescript
error(ev: any) {
	if (ev instanceof Error) {
		// 处理 Error 对象的特殊字段
		const nativeStack = ev['nativeStack'];  // C++ 扩展堆栈
		const innerError = ev['innerError'];    // 内嵌错误
		// 递归处理内部错误
		// 输出完整堆栈信息
	}
}
```

**设计意图**:
- 适配 C++ 扩展抛出的异常（nativeStack）
- 支持嵌套错误（innerError）
- 完整的错误链追踪

#### 2. 宽松的参数类型

```typescript
error(ev: any) { ... }  // 使用 any 而非 string | object
```

**原因**:
- 接口定义了重载（string 和 object）
- 实现使用 `any` 可以处理更多类型（Error、null、undefined等）
- 运行时更灵活，编译时通过接口保证类型安全

#### 3. 链式调用实现

```typescript
error(ev: any) {
	console.error(ev);
	return this;  // ← 关键：返回实例自身
}

// 使用示例
logger
  .error("错误1")
  .warn("警告")
  .info("信息");
```

---

## 🔄 可插拔实现机制

### setLoggerImpl 函数

```typescript
export const logger = new UBLogger() as IUBLogger;

export function setLoggerImpl(impl: IUBLogger) {
	bind(logger, impl);  // ← 使用 proxy 的 bind 函数
}
```

**设计亮点**:
1. **默认实现** - 导出默认 UBLogger 实例
2. **运行时替换** - 通过 setLoggerImpl 替换实现
3. **代理绑定** - 使用 proxy.ts 的 bind 函数动态代理

### 使用示例

```typescript
import { logger, setLoggerImpl } from 'uibot/base';

// 默认使用控制台日志
logger.error("错误");  // 输出到 console

// 替换为文件日志实现
class FileLogger implements IUBLogger {
  // ... 文件日志实现
}

setLoggerImpl(new FileLogger());
logger.error("错误");  // 输出到文件
```

---

## 💡 设计模式应用

### 1. 函数类型接口模式

```typescript
// 定义可调用对象
interface IUBLogMethod {
  (msg: string): IUBLogger;
}

// 实现：函数或方法
const log: IUBLogMethod = (msg) => {
  console.log(msg);
  return logger;
};
```

**优势**:
- 简洁的调用语法
- 支持链式调用
- 类型安全的函数重载

### 2. 单例模式

```typescript
export const logger = new UBLogger() as IUBLogger;
//              ↑
//              └─ 导出唯一实例，全局共享
```

### 3. 策略模式

```typescript
// 不同日志实现策略
interface IUBLogger { ... }

class ConsoleLogger implements IUBLogger { ... }
class FileLogger implements IUBLogger { ... }
class RemoteLogger implements IUBLogger { ... }

// 运行时切换策略
setLoggerImpl(new FileLogger());
```

### 4. 代理模式

```typescript
// 通过 bind 函数代理到实际实现
export function setLoggerImpl(impl: IUBLogger) {
	bind(logger, impl);  // logger 代理到 impl
}

// logger 的所有调用都被代理到 impl
logger.error("test");  // 实际调用 impl.error("test")
```

---

## 🎓 TypeScript 技术要点

### 1. 函数重载

**接口声明多个重载**:
```typescript
interface IUBLogMethod {
	(message: string): IUBLogger;      // 重载1
	(infoObject: object): IUBLogger;   // 重载2
}
```

**实现只需要一个函数**:
```typescript
error(ev: any) {
  // 这个实现兼容所有重载
  return this;
}
```

### 2. 函数类型接口 vs 类接口

**类接口** - 定义方法的集合:
```typescript
interface IClass {
  method(): void;  // 有方法名
}

class Impl implements IClass {
  method() { }  // 必须实现所有方法
}
```

**函数类型接口** - 定义可调用对象:
```typescript
interface IFunction {
  (): void;  // 直接调用签名，无方法名
}

const func: IFunction = () => {};  // 只需一个函数
```

### 3. 类型断言

```typescript
export const logger = new UBLogger() as IUBLogger;
//                                       ↑
//                                       └─ 断言为接口类型
```

**原因**:
- UBLogger 完整实现了 IUBLogger，实际上不需要断言
- 断言确保导出的是接口类型而非类类型
- 便于后续替换实现

---

## 📊 与其他模块的集成

### 1. 与 proxy.ts 的集成

```typescript
import { bind } from './proxy';

export function setLoggerImpl(impl: IUBLogger) {
	bind(logger, impl);  // ← 使用代理绑定
}
```

**作用**:
- 动态代理 logger 的所有属性和方法到 impl
- 支持跨进程的日志调用
- 实现可插拔的日志系统

### 2. 与 error.ts 的集成

```typescript
error(ev: any) {
	if (ev instanceof Error) {
		// 处理标准 Error
		// 处理 UBError（带 innerError）
		// 处理 C++ 异常（带 nativeStack）
	}
}
```

### 3. 在 Electron 多进程环境

```typescript
// 主进程
setLoggerImpl(new MainProcessLogger());

// 渲染进程
// 通过代理，渲染进程的 logger 调用会被转发到主进程
logger.error("渲染进程错误");  // 跨进程调用
```

---

## 🔍 使用示例

### 基础使用

```typescript
import { logger } from 'uibot/base';

// 不同级别的日志
logger.error("发生错误");
logger.warn("警告信息");
logger.info("普通信息");
logger.debug("调试信息");

// 传入对象
logger.error({ code: 500, message: "服务器错误" });
logger.info({ userId: 123, action: "login" });
```

### 链式调用

```typescript
logger
  .info("开始处理")
  .debug({ step: 1, data: [1, 2, 3] })
  .info("处理完成")
  .error("发生错误");
```

### 错误处理

```typescript
try {
  // ...
} catch (err) {
  logger.error(err);  // 自动提取堆栈信息
}
```

### 自定义实现

```typescript
import { logger, setLoggerImpl, IUBLogger } from 'uibot/base';

class FileLogger implements IUBLogger {
  private logFile: fs.WriteStream;

  constructor(filePath: string) {
    this.logFile = fs.createWriteStream(filePath, { flags: 'a' });
  }

  get level() { return UBLoggerLevel.info; }

  error(ev: any) {
    this.logFile.write(`[ERROR] ${ev}\n`);
    return this;
  }

  warn(ev: any) {
    this.logFile.write(`[WARN] ${ev}\n`);
    return this;
  }

  info(ev: any) {
    this.logFile.write(`[INFO] ${ev}\n`);
    return this;
  }

  debug(ev: any) {
    this.logFile.write(`[DEBUG] ${ev}\n`);
    return this;
  }
}

// 替换默认实现
setLoggerImpl(new FileLogger('./app.log'));
```

---

## ⚠️ 注意事项和最佳实践

### 1. 日志级别选择

```typescript
// ✅ 正确：合理使用日志级别
logger.error("数据库连接失败");    // 影响功能
logger.warn("内存使用率超过80%");   // 潜在问题
logger.info("用户登录成功");       // 重要事件
logger.debug("变量值: " + value);  // 调试信息

// ❌ 错误：级别使用不当
logger.error("用户登录成功");      // 不应该用 error
logger.debug("数据库连接失败");    // 应该用 error
```

### 2. 避免日志污染

```typescript
// ✅ 正确：在生产环境关闭调试日志
if (env.isProduction) {
  setLoggerLevel(UBLoggerLevel.info);
}

// ❌ 错误：在生产环境输出大量调试日志
for (let i = 0; i < 10000; i++) {
  logger.debug(`Processing item ${i}`);  // 会产生大量日志
}
```

### 3. 结构化日志

```typescript
// ✅ 推荐：使用对象记录结构化信息
logger.error({
  code: 'DB_ERROR',
  message: 'Connection failed',
  host: 'localhost',
  port: 5432,
  timestamp: Date.now()
});

// ❌ 不推荐：字符串拼接
logger.error(`Error: DB_ERROR - Connection failed to localhost:5432 at ${Date.now()}`);
// 难以解析和分析
```

### 4. 性能考虑

```typescript
// ❌ 不推荐：在循环中记录日志
for (const item of items) {
  logger.debug(`Processing: ${item}`);  // 大量日志影响性能
}

// ✅ 推荐：批量记录或条件记录
let debugCount = 0;
for (const item of items) {
  debugCount++;
  if (debugCount % 100 === 0) {
    logger.debug(`Processed ${debugCount} items`);
  }
}
```

### 5. 敏感信息保护

```typescript
// ❌ 危险：记录敏感信息
logger.info(`User login: ${password}`);  // 密码会被记录
logger.debug(`API Key: ${apiKey}`);      // 密钥会被记录

// ✅ 正确：脱敏处理
logger.info(`User login: ${username}`);  // 只记录用户名
logger.debug(`API Key: ${apiKey.slice(0, 4)}****`);  // 脱敏
```

---

## 🚀 未来扩展方向

### 可能的改进

1. **日志格式化**
   ```typescript
   interface IUBLogger {
     format(formatter: (msg: any) => string): IUBLogger;
   }

   logger.format(msg => JSON.stringify(msg)).info({ a: 1 });
   ```

2. **日志传输**
   ```typescript
   interface IUBLogger {
     transport(transport: ILogTransport): IUBLogger;
   }

   logger.transport(new HttpTransport('https://log.server'));
   ```

3. **日志过滤**
   ```typescript
   interface IUBLogger {
     filter(filter: (msg: any) => boolean): IUBLogger;
   }

   logger.filter(msg => msg.level === 'error');
   ```

4. **日志拦截器**
   ```typescript
   interface IUBLogger {
     use(interceptor: (msg: any) => void): IUBLogger;
   }

   logger.use(msg => {
     // 发送到监控系统
     metrics.increment('log.count', { level: msg.level });
   });
   ```

---

## 📚 相关文件

- [proxy.ts](./proxy.ts) - 提供 bind 函数用于动态代理
- [error.ts](./error.ts) - UBError 错误类定义
- [env.ts](./env.ts) - 环境配置，可能影响日志级别

---

## 🎯 总结

Logger 模块的设计体现了以下优秀实践：

1. ✅ **接口分离** - IUBLogMethod 和 IUBLogger 各司其职
2. ✅ **函数类型接口** - 简洁的调用语法
3. ✅ **链式调用** - 流畅的 API 体验
4. ✅ **可插拔实现** - 运行时替换日志策略
5. ✅ **类型安全** - 完整的 TypeScript 类型支持
6. ✅ **错误处理** - 特殊处理 Error 对象
7. ✅ **代理集成** - 与 proxy.ts 无缝集成

**核心价值**: 提供统一、灵活、类型安全的日志系统，支持从控制台到文件的多种实现方式。

---

**最后更新**: 2025-01-20
**学习状态**: ✅ 已完成
