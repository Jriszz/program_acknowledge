# Promise 与 WebSocket 通信机制

## 📋 概述

**WebSocket 文件位置**: [vendor/uibot/common/socket/lib/socket.ts](../vendor/uibot/common/socket/lib/socket.ts)

本文档总结两部分内容：
1. **Promise 基础知识** - JavaScript 异步编程的核心机制
2. **UBWebSocket 实现** - 项目中 WebSocket 封装的设计思想

---

## 🔵 第一部分：Promise 基础知识

### 什么是 Promise？

Promise 是 JavaScript 中用于处理异步操作的对象，代表一个现在可能还未完成、但将来会完成的操作。

### 三种状态

```typescript
// Promise 的三种状态（状态改变后不可逆转）
type PromiseState = 'pending' | 'fulfilled' | 'rejected';

// pending（进行中）  → 初始状态
// fulfilled（已成功）→ 操作成功完成
// rejected（已失败）  → 操作失败
```

### 基本用法

```typescript
// 创建 Promise
const promise = new Promise((resolve, reject) => {
  // 异步操作
  setTimeout(() => {
    if (/* 成功 */) {
      resolve('成功的结果');
    } else {
      reject('失败的原因');
    }
  }, 1000);
});

// 使用 Promise
promise
  .then(result => console.log(result))  // 成功时执行
  .catch(error => console.log(error))  // 失败时执行
  .finally(() => console.log('完成')); // 无论成功失败都执行
```

### Promise.race 实战场景

#### 场景 1：请求超时控制（最常用）

```typescript
// 模拟一个可能很慢的网络请求
function fetchFromServer() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve('数据加载成功');
    }, 5000); // 5秒后才返回
  });
}

// 设置超时控制
function timeout(ms) {
  return new Promise((_, reject) => {
    setTimeout(() => reject(new Error('请求超时')), ms);
  });
}

// 使用 race：哪个先完成就用哪个结果
Promise.race([
  fetchFromServer(),  // 真实的请求
  timeout(3000)       // 3秒超时
])
  .then(result => console.log(result))
  .catch(error => console.log(error.message));
// 输出: "请求超时"（因为3秒到了，fetchFromServer还没完成）
```

#### 场景 2：从多个 CDN 加载资源（取最快的）

```typescript
const cdn1 = fetch('https://cdn1.com/lib.js');
const cdn2 = fetch('https://cdn2.com/lib.js');
const cdn3 = fetch('https://cdn3.com/lib.js');

Promise.race([cdn1, cdn2, cdn3])
  .then(response => console.log('最快的 CDN 响应了'));
```

#### 场景 3：图片加载优化

```typescript
function loadImage(src) {
  return new Promise((resolve, reject) => {
    const img = new Image();
    img.onload = () => resolve(img);
    img.onerror = reject;
    img.src = src;
  });
}

// 高清图和缩略图同时加载，先显示先加载完的
Promise.race([
  loadImage('high-res.jpg'),
  loadImage('thumbnail.jpg')
]).then(img => document.body.appendChild(img));
```

### Promise 其他静态方法

```typescript
// all - 全部成功才成功
Promise.all([p1, p2, p3])
  .then(results => console.log(results)); // [result1, result2, result3]

// race - 第一个完成的结果（无论成功失败）
Promise.race([p1, p2, p3])
  .then(result => console.log(result)); // 最快的那个结果

// allSettled - 返回所有结果（无论成功失败）
Promise.allSettled([p1, p2, p3])
  .then(results => console.log(results));
// [
//   { status: 'fulfilled', value: ... },
//   { status: 'rejected', reason: ... },
//   { status: 'fulfilled', value: ... }
// ]

// any - 第一个成功的结果
Promise.any([p1, p2, p3])
  .then(result => console.log(result)); // 第一个成功的

// resolve - 返回一个成功的 Promise
Promise.resolve(value);

// reject - 返回一个失败的 Promise
Promise.reject(reason);
```

### async/await

Promise 的语法糖，让异步代码看起来像同步代码：

```typescript
async function fetchData() {
  try {
    const result = await promise;  // 等待 Promise 完成
    console.log(result);
  } catch (error) {
    console.log(error);
  }
}

// 等价于
function fetchData() {
  return promise
    .then(result => console.log(result))
    .catch(error => console.log(error));
}
```

### 混合同步和异步任务

```typescript
Promise.race([
  // 同步任务会被自动包装成 Promise
  Promise.resolve('同步值1'),      // 已完成的 Promise
  '同步值2',                        // 普通值 → Promise.resolve('同步值2')
  new Promise(resolve => setTimeout(() => resolve('异步'), 100))
])
.then(result => console.log('胜出者:', result));
// 输出: "胜出者: 同步值1"（因为已经完成了，立即返回）
```

**注意**: 虽然可以混合使用，但 `race` 实际上更适合**多个不确定完成时间的异步任务竞争**。

---

## 🌐 第二部分：UBWebSocket 实现分析

### 📋 概述

**文件**: [vendor/uibot/common/socket/lib/socket.ts](../vendor/uibot/common/socket/lib/socket.ts)

UBWebSocket 是项目中对 WebSocket 的封装，提供了以下核心功能：
1. **自动重连机制** - 支持连接时和断线后的自动重连
2. **请求-响应匹配** - 通过 ID 匹配请求和响应
3. **心跳保活** - 定时发送心跳包保持连接
4. **消息分发** - 区分响应消息和主动推送消息
5. **异步连接** - 将 WebSocket 连接包装成 Promise

### 🎯 核心设计目标

1. **可靠的连接管理** - 自动重连、超时控制
2. **请求-响应模型** - 类似 HTTP 的请求响应机制
3. **事件驱动** - 通过事件通知连接状态变化
4. **类型安全** - 完整的 TypeScript 类型支持
5. **可扩展** - 抽象方法由子类实现具体协议

### 🏗️ 架构设计

#### 核心类型层次

```
┌─────────────────────────────────────────┐
│         UBWebSocket<T> (抽象类)           │
│  - T: 请求ID的类型（string | number）    │
│  - 继承 UBObject（支持事件系统）          │
│  - 实现 WebSocket 连接管理               │
└─────────────────────────────────────────┘
                    │
                    │ 子类实现
                    ↓
┌─────────────────────────────────────────┐
│          DeputySocket (具体实现)         │
│  - 实现具体的协议解析                    │
│  - 定义消息格式                          │
│  - 实现心跳逻辑                          │
└─────────────────────────────────────────┘
```

### 📝 关键类型定义

#### 1. UBWebSocketStatus - 连接状态

```typescript
export type UBWebSocketStatus = 'offline' | 'online' | 'connecting';

// offline    - 未连接
// online     - 已连接
// connecting - 连接中
```

#### 2. UBWebSocketEvents - 事件类型

```typescript
export type UBWebSocketEvents = {
  error(error: Error): void;              // 错误事件
  close(evt: CloseEvent): void;           // 关闭事件
  connected(url: string): void;           // 连接成功
  reconnecting(url: string): void;        // 重连中
  'reconnect-timeout'(): void;            // 重连超时
  'status-change'(status: UBWebSocketStatus): void; // 状态变化
};
```

**事件说明**:
- `error` - WebSocket 连接或通信错误
- `close` - 连接关闭（包括主动关闭和被动断开）
- `connected` - 首次连接成功
- `reconnecting` - 开始重连（被动断开后）
- `reconnect-timeout` - 重连超时（超过最大重连次数）
- `status-change` - 状态变化（供外部监控）

#### 3. IUBDeferred - 延迟对象（请求队列项）

```typescript
interface IUBDeferred<T> {
  id: T;                  // 请求ID
  resolve: Function;      // 成功回调
  reject: Function;       // 失败回调
}

// 用于存储待响应的请求
private _queue: IUBDeferred<T>[] = [];
```

**设计意图**: 类似 Deferred 模式，用于匹配请求和响应。

### 🔧 核心功能实现

#### 1. 连接管理

##### openInternal - 内部连接方法

```typescript
protected async openInternal(
  wsUrl: string,
  headers: OutgoingHttpHeaders = {}
): Promise<void> {
  // 创建 WebSocket 连接
  this._webSocket = new W3CWebSocket(
    wsUrl,
    null,
    null,
    headers,
    { timeout: 2000 },  // 连接超时 2 秒
    { maxReceivedMessageSize: 1024 * 1024 * 16 }  // 最大消息 16MB
  );

  // 返回 Promise，等待连接成功
  return new Promise((resolve, reject) => {
    this._status = 'connecting';
    this._webSocket.onopen = () => {
      this._status = 'online';
      this._isOpened = true;  // 标记已连接过（区分首次和重连）
      this.emit('connected', wsUrl);
      resolve();  // 连接成功，Promise 完成
    };

    this._webSocket.onerror = () => {
      reject(new UBError(evt.reason, evt.code));  // 连接失败
    };
  });
}
```

**关键点**:
- ✅ 将 WebSocket 连接包装成 Promise
- ✅ 支持自定义请求头
- ✅ 2 秒连接超时
- ✅ 连接成功后触发 `connected` 事件

##### openRetry - 重连机制

```typescript
protected async openRetry(
  wsUrl: string,
  headers: OutgoingHttpHeaders = {},
  retryCount = 3,           // 重试次数，-1 表示无限重试
  retryInterval = 1000      // 重试间隔（毫秒）
): Promise<void> {
  const open = async (retryCount: number) => {
    if (this._closing) return;  // 如果正在关闭，不重连

    try {
      await this.openInternal(wsUrl, headers);
    } catch (error) {
      if (--retryCount <= 0) {  // 重试次数用完
        this.emit('reconnect-timeout');
        throw new UBError(t('error.openError'));
      }
      await utils.wait(retryInterval);  // 等待一段时间后重试
      return open(retryCount);  // 递归重试
    }
  };

  return open(retryCount);
}
```

**重连策略**:
- ✅ 支持有限次数重连
- ✅ 支持无限重连（`INFINITE_RETRY = -1`）
- ✅ 每次重连间隔固定时间
- ✅ 重连超时后触发 `reconnect-timeout` 事件

##### close - 关闭连接

```typescript
async close(): Promise<void> {
  this._closing = true;  // 标记正在关闭（阻止重连）
  this._isOpened = false;
  this.reconnecting = false;

  // 清理定时器
  this._reconnectTimer && clearTimeout(this._reconnectTimer);
  this._keepaliveTimer && clearInterval(this._keepaliveTimer);

  if (!this._webSocket) return;

  const state = this._webSocket.readyState;

  try {
    if ([W3CWebSocket.CLOSING, W3CWebSocket.CLOSED].includes(state)) {
      return;  // 已经关闭或正在关闭
    }

    this._webSocket.close();

    if (W3CWebSocket.CONNECTING === state) {
      return;  // 连接中，直接返回
    }

    // 等待 close 事件触发
    return new Promise((resolve) => this.once('close', () => resolve()));
  } finally {
    this._webSocket = null;
  }
}
```

**关键点**:
- ✅ 设置 `_closing` 标志阻止重连
- ✅ 清理所有定时器
- ✅ 等待 `close` 事件确保连接完全关闭
- ✅ `finally` 中清空 `_webSocket`

#### 2. 消息处理

##### dispatch - 消息分发

```typescript
private dispatch(data: string) {
  const id = this.parseId(data);  // 提取消息ID
  const index = this._queue.findIndex(
    (deferred) => deferred.id === id
  );

  if (index < 0) {
    // 没有匹配的请求 → 主动推送的消息
    this.onData(data, (data) => this._webSocket.send(data));
    return;
  }

  // 有匹配的请求 → 响应消息
  const deferred = this._queue.splice(index, 1)[0];
  try {
    deferred.resolve(this.onReply(data));  // 解析并返回数据
  } catch (error) {
    deferred.reject(error);  // 解析失败，拒绝 Promise
  }
}
```

**分发逻辑**:
1. 提取消息中的 ID
2. 在 `_queue` 中查找匹配的请求
3. **找不到** → 主动推送的消息，调用 `onData`
4. **找到了** → 响应消息，调用 `onReply` 并完成对应的 Promise

##### sendRequest - 发送请求

```typescript
protected sendRequest(
  id: T,
  data: string,
  ack = true  // 是否需要响应
): Promise<any> {
  if (!this._webSocket) {
    throw new UBError(`websocket was disconnected`, UBErrorCode.invalidCall);
  }

  this._lastRequest = data;
  this._webSocket.send(data);

  return ack
    ? new Promise((resolve, reject) => {
        this._queue.push({ id, resolve, reject });  // 加入队列等待响应
      })
    : Promise.resolve();  // 不需要响应，立即返回
}
```

**两种模式**:
- `ack = true` - 需要响应，返回 Promise，等待响应后完成
- `ack = false` - 不需要响应，立即返回 resolved Promise

**使用示例**:
```typescript
// 需要响应的请求
const response = await this.sendRequest('req-1', JSON.stringify({
  type: 'getUserInfo',
  userId: 123
}), true);
console.log(response);  // 服务器返回的数据

// 不需要响应的请求
await this.sendRequest('req-2', JSON.stringify({
  type: 'log',
  message: 'hello'
}), false);
// 立即返回，不等待响应
```

#### 3. 心跳保活

##### 心跳配置

```typescript
private _keepaliveInterval = 5000;  // 心跳间隔（毫秒），0 表示停用
private _keepaliveTimeout = 0;       // 心跳响应超时，0 表示停用
private _pendingQueue: Array<Promise<any>> = [];  // 未响应的心跳队列
```

**两个超时的区别**:
- `keepaliveInterval` - **发送间隔**：每隔多少毫秒发送一次心跳
- `keepaliveTimeout` - **响应超时**：连续多少个心跳没响应就重连

##### sendKeepaliveData - 发送心跳

```typescript
private async sendKeepaliveData() {
  const result = this.getKeepaliveData();  // 子类实现
  let { message } = result;
  const { id } = result;

  typeof message === 'object' && (message = JSON.stringify(message));

  // 情况1：无 ID 的心跳（不需要响应）
  if (!id) {
    this._webSocket.send(message as string);
    return Promise.resolve();
  }

  // 情况2：有 ID 的心跳（需要响应）
  const pending = this.sendRequest(id, message);

  // 如果配置了 keepaliveTimeout，进行超时检测
  if (!this._keepaliveTimeout) {
    return;
  }

  this._pendingQueue.push(pending);

  // 检查是否超时
  const maxPending = this.keepaliveTimeout / this.keepaliveInterval;
  if (this._pendingQueue.length >= maxPending) {
    await this.onKeepaliveTimeout();  // 超时，触发重连
  }

  try {
    await pending;  // 等待心跳响应
  } catch {
    // 连接关闭导致的错误，忽略
  }

  // 收到响应，从队列移除
  const index = this._pendingQueue.findIndex(p => p === pending);
  this._pendingQueue.splice(index, 1);
}
```

**心跳超时计算**:
```typescript
// 示例配置
keepaliveInterval = 5000;    // 每 5 秒发一次心跳
keepaliveTimeout = 15000;    // 15 秒没响应就重连

// 计算
maxPending = 15000 / 5000 = 3

// 逻辑
if (_pendingQueue.length >= 3) {
  // 连续 3 个心跳没响应（15秒没收到）
  onKeepaliveTimeout();  // 触发重连
}
```

##### onKeepaliveTimeout - 心跳超时处理

```typescript
protected async onKeepaliveTimeout() {
  this.logger.warn('keepalive timeout close the connection');
  await this.close();  // 关闭当前连接

  if (this._reconnectInterval) {
    // 如果配置了重连间隔，开始重连
    this.logger.warn(`keepalive timeout reconnecting`);
    this._isOpened = true;
    this.reconnecting = true;
    const retryCount = this._reconnectTimeout === UBWebSocket.INFINITE_RETRY
      ? this._reconnectTimeout
      : Math.ceil(this._reconnectTimeout / this._reconnectInterval);
    this.openRetry(this._url, this._headers, retryCount, this._reconnectInterval);
  }
}
```

**默认处理**: 关闭连接 → 如果配置了重连，开始重连

子类可以重写此方法实现自定义逻辑。

#### 4. 事件流

##### 完整的连接生命周期

```
┌─────────────────────────────────────────────────────────────┐
│ 1. 调用 openRetry()                                         │
│    - 设置 _closing = false                                  │
│    - 开始递归重试                                           │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. 调用 openInternal()                                      │
│    - 创建 WebSocket                                         │
│    - 设置 status = 'connecting'                             │
│    - 返回 Promise                                           │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 3a. 连接成功 (onopen)                                       │
│    - status = 'online'                                      │
│    - _isOpened = true                                       │
│    - 启动心跳定时器                                          │
│    - emit('connected')                                      │
│    - Promise resolve()                                      │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. 正常工作状态                                              │
│    - 收发消息                                                │
│    - 心跳保活                                                │
│    - 状态监控                                                │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 5a. 主动关闭 (close())                                      │
│    - _closing = true（阻止重连）                            │
│    - 清理定时器                                              │
│    - 关闭 WebSocket                                         │
│    - 等待 'close' 事件                                       │
│    - status = 'offline'                                     │
└─────────────────────────────────────────────────────────────┘

                   │
                   ▼ （被动断开）
┌─────────────────────────────────────────────────────────────┐
│ 3b. 连接失败 (onerror)                                      │
│    - Promise reject()                                       │
│    - 触发重连逻辑                                            │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 5b. 被动断开 (onclose, _webSocket 存在)                     │
│    - 清理心跳定时器                                          │
│    - 清空请求队列                                            │
│    - emit('close')                                          │
│    - 如果配置了 reconnectInterval                           │
│      - 等待 reconnectInterval 毫秒                          │
│      - 调用 openRetry() 重连                                │
│    - emit('reconnecting')                                   │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 6. 重连中...                                                │
│    - status = 'connecting'                                  │
│    - emit('reconnecting')                                   │
│    - 重复步骤 2                                              │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 7. 重连超时                                                 │
│    - 重试次数用完                                            │
│    - emit('reconnect-timeout')                              │
│    - 停止重连                                                │
└─────────────────────────────────────────────────────────────┘
```

### 🎨 抽象方法（子类实现）

```typescript
/**
 * 解析数据中的 id，用于匹配请求和响应
 * @param data 需解析的字符串数据
 * @return id 返回的请求或响应标识
 */
protected abstract parseId(data: string): T;

// 示例实现（子类）
protected parseId(data: string): string {
  const msg = JSON.parse(data);
  return msg.id;  // 提取消息 ID
}

/**
 * 处理响应消息（sendRequest 的响应）
 * @param data 接受到的字符串数据
 * @return 响应数据，将作为 sendRequest 的异步返回值
 */
protected abstract onReply(data: string): any;

// 示例实现（子类）
protected onReply(data: string): any {
  const msg = JSON.parse(data);
  if (msg.status !== 'ok') {
    throw new UBError(msg.error);  // 错误时抛异常
  }
  return msg.data;  // 返回数据
}

/**
 * 处理主动推送的消息
 * @param data 接受到的字符串数据
 * @param reply 用于发送响应的函数
 */
protected abstract onData(data: string, reply: (data: string) => void);

// 示例实现（子类）
protected onData(data: string, reply: (data: string) => void) {
  const msg = JSON.parse(data);
  if (msg.type === 'notification') {
    this.emit('notification', msg.content);  // 触发事件
  } else if (msg.type === 'request') {
    // 处理请求，并发送响应
    const response = this.handleRequest(msg);
    reply(JSON.stringify({ id: msg.id, data: response }));
  }
}

/**
 * 返回心跳数据
 * @return 心跳包发送的数据
 */
protected abstract getKeepaliveData(): { id?: T; message: object | string };

// 示例实现（子类）
protected getKeepaliveData(): { id?: string; message: object } {
  // 无 ID 的心跳（不需要响应）
  return {
    message: { type: 'ping' }
  };

  // 或有 ID 的心跳（需要响应）
  return {
    id: generateId(),
    message: { type: 'ping' }
  };
}
```

### 💡 设计模式应用

#### 1. 模板方法模式

```typescript
// 抽象类定义骨架
abstract class UBWebSocket {
  async openRetry(...) {
    // 框架逻辑：重试、超时、错误处理
    const open = async (retryCount: number) => {
      try {
        await this.openInternal(...);  // 调用具体实现
      } catch (error) {
        // 错误处理
      }
    };
  }

  // 子类实现具体协议
  protected abstract parseId(data: string): T;
  protected abstract onReply(data: string): any;
  protected abstract onData(data: string, reply: Function): void;
}
```

#### 2. 观察者模式

```typescript
// 通过事件系统通知外部
this.emit('connected', wsUrl);
this.emit('reconnecting', this.url);
this.emit('reconnect-timeout');
this.emit('status-change', status);

// 外部监听
socket.on('connected', (url) => console.log('已连接'));
socket.on('reconnecting', (url) => console.log('重连中'));
```

#### 3. Promise 模式（Deferred）

```typescript
// 请求队列存储待响应的请求
private _queue: IUBDeferred<T>[] = [];

// 发送请求时创建 Promise
protected sendRequest(id: T, data: string, ack = true): Promise<any> {
  return ack
    ? new Promise((resolve, reject) => {
        this._queue.push({ id, resolve, reject });  // 存储 Promise 方法
      })
    : Promise.resolve();
}

// 收到响应时完成 Promise
private dispatch(data: string) {
  const deferred = this._queue.splice(index, 1)[0];
  deferred.resolve(this.onReply(data));  // 调用 resolve
}
```

**类似 Deferred 的实现**:
```typescript
// 标准 Deferred 模式
class Deferred {
  promise: Promise;
  resolve: Function;
  reject: Function;

  constructor() {
    this.promise = new Promise((resolve, reject) => {
      this.resolve = resolve;
      this.reject = reject;
    });
  }
}

// UBWebSocket 的实现（简化版）
interface IUBDeferred {
  resolve: Function;
  reject: Function;
}
```

#### 4. 状态模式

```typescript
// 三种状态
type UBWebSocketStatus = 'offline' | 'online' | 'connecting';

// 状态变化触发事件
set status(value) {
  this.emit('status-change', value);
  this._status = value;
}

// 外部可以根据状态采取不同策略
socket.on('status-change', (status) => {
  if (status === 'offline') {
    // 显示离线提示
  } else if (status === 'online') {
    // 显示在线提示
  } else if (status === 'connecting') {
    // 显示连接中动画
  }
});
```

### 🔍 使用示例

#### 基本使用

```typescript
class MySocket extends UBWebSocket<string> {
  // 实现抽象方法
  protected parseId(data: string): string {
    return JSON.parse(data).id;
  }

  protected onReply(data: string): any {
    const msg = JSON.parse(data);
    if (msg.error) {
      throw new Error(msg.error);
    }
    return msg.result;
  }

  protected onData(data: string, reply: (data: string) => void) {
    const msg = JSON.parse(data);
    this.emit('message', msg.content);
  }

  protected getKeepaliveData(): { id?: string; message: object } {
    return { message: { type: 'ping' } };
  }
}

// 使用
const socket = new MySocket();
socket.reconnectInterval = 3000;      // 重连间隔 3 秒
socket.reconnectTimeout = 30000;     // 最多重连 30 秒（10次）
socket.keepaliveInterval = 5000;     // 心跳间隔 5 秒
socket.keepaliveTimeout = 15000;     // 心跳超时 15 秒

// 连接
await socket.openRetry('ws://localhost:8080', {});

// 监听事件
socket.on('connected', (url) => {
  console.log('已连接:', url);
});

socket.on('reconnecting', (url) => {
  console.log('重连中:', url);
});

socket.on('reconnect-timeout', () => {
  console.log('重连超时');
});

socket.on('message', (content) => {
  console.log('收到消息:', content);
});

// 发送请求
const response = await socket.sendRequest('req-1', JSON.stringify({
  type: 'getData'
}), true);
console.log('响应:', response);

// 关闭
await socket.close();
```

### ⚠️ 注意事项和最佳实践

#### 1. 请求 ID 的唯一性

```typescript
// ✅ 正确：确保每个请求有唯一 ID
let requestId = 0;
function sendRequest() {
  requestId++;
  return socket.sendRequest(`req-${requestId}`, data, true);
}

// ❌ 错误：ID 重复
function sendRequest() {
  return socket.sendRequest('req-1', data, true);  // 多次调用会冲突
}
```

#### 2. 心跳配置建议

```typescript
// 推荐配置
keepaliveInterval = 5000;    // 5 秒
keepaliveTimeout = 15000;    // 15 秒（3 个心跳周期）

// 计算公式
keepaliveTimeout = keepaliveInterval * N
// N >= 3，避免网络抖动导致误判
```

#### 3. 重连策略

```typescript
// 场景 1：无限重连（适用于必须保持连接的场景）
reconnectTimeout = UBWebSocket.INFINITE_RETRY;
reconnectInterval = 3000;

// 场景 2：有限重连（适用于可选连接的场景）
reconnectTimeout = 30000;     // 30 秒
reconnectInterval = 3000;     // 每 3 秒重试一次
// 总共重试 10 次

// 场景 3：不重连（适用于一次性连接）
reconnectInterval = 0;
```

#### 4. 错误处理

```typescript
// ✅ 正确：监听所有错误相关事件
socket.on('error', (error) => {
  console.error('WebSocket 错误:', error);
  // 显示错误提示
});

socket.on('close', (evt) => {
  console.log('连接关闭:', evt.code, evt.reason);
  // 清理资源
});

socket.on('reconnect-timeout', () => {
  console.log('重连超时');
  // 显示错误提示，引导用户手动重连
});

// ✅ 正确：捕获 sendRequest 的错误
try {
  const response = await socket.sendRequest(id, data, true);
} catch (error) {
  console.error('请求失败:', error);
  // 处理错误
}
```

#### 5. 内存泄漏防范

```typescript
class MyComponent {
  private handlers: Array<() => void> = [];

  init() {
    // 记录清理函数
    const handler = (url: string) => this.handleConnected(url);
    socket.on('connected', handler);
    this.handlers.push(() => socket.off('connected', handler));

    const handler2 = (status: string) => this.handleStatusChange(status);
    socket.on('status-change', handler2);
    this.handlers.push(() => socket.off('status-change', handler2));
  }

  destroy() {
    // 清理所有监听器
    this.handlers.forEach(cleanup => cleanup());
    this.handlers = [];
  }
}
```

### 🚀 Promise 在项目中的实际应用

#### 1. 连接超时控制（Promise.race）

```typescript
// 可以给 WebSocket 连接添加超时
async function connectWithTimeout(socket: UBWebSocket, timeout: number) {
  return Promise.race([
    socket.openRetry(url, headers),
    new Promise((_, reject) =>
      setTimeout(() => reject(new Error('连接超时')), timeout)
    )
  ]);
}

// 使用
try {
  await connectWithTimeout(socket, 5000);  // 5 秒超时
} catch (error) {
  console.log('连接失败:', error.message);
}
```

#### 2. 批量请求并发（Promise.all）

```typescript
// 并发发送多个请求，等待所有响应
const results = await Promise.all([
  socket.sendRequest('req-1', data1, true),
  socket.sendRequest('req-2', data2, true),
  socket.sendRequest('req-3', data3, true)
]);
console.log(results);  // [result1, result2, result3]
```

#### 3. 竞速请求（Promise.race）

```typescript
// 从多个服务器请求数据，取最快的
const results = await Promise.race([
  socket1.sendRequest('req-1', data, true),
  socket2.sendRequest('req-1', data, true),
  socket3.sendRequest('req-1', data, true)
]);
console.log('最快的服务器响应:', results);
```

### 📚 相关文件

- [vendor/uibot/common/base/lib/object.ts](../vendor/uibot/common/base/lib/object.ts) - UBObject 基类（事件系统）
- [vendor/uibot/common/base/lib/logger.ts](../vendor/uibot/common/base/lib/logger.ts) - 日志系统
- [vendor/uibot/common/base/lib/error.ts](../vendor/uibot/common/base/lib/error.ts) - 错误处理

### 🎯 总结

#### Promise 总结

1. ✅ **三种状态** - pending、fulfilled、rejected
2. ✅ **链式调用** - then/catch/finally
3. ✅ **静态方法** - all、race、allSettled、any
4. ✅ **async/await** - 同步风格的异步代码
5. ✅ **Promise.race** - 超时控制、竞速请求

#### UBWebSocket 总结

1. ✅ **自动重连** - 支持无限重连和有限重连
2. ✅ **请求-响应模型** - 通过 ID 匹配请求和响应
3. ✅ **心跳保活** - 定时发送心跳，检测连接状态
4. ✅ **事件驱动** - 连接状态变化通过事件通知
5. ✅ **异步连接** - 将 WebSocket 连接包装成 Promise
6. ✅ **消息分发** - 区分响应消息和主动推送
7. ✅ **可扩展** - 抽象方法由子类实现具体协议

**核心价值**: 提供可靠、易用、类型安全的 WebSocket 封装，支持自动重连、心跳保活等企业级特性。

---

**最后更新**: 2025-01-22
**学习状态**: ✅ 已完成
