# Python 高级后端面试知识体系

---

## 一、Python 语言深度

### 1.1 GIL（全局解释器锁）

**是什么：** CPython 中的一把全局互斥锁，同一时刻只允许一个线程执行 Python 字节码。

**为什么存在：** CPython 的内存管理（引用计数）不是线程安全的，GIL 是最简单的线程安全保证。

**影响：**

| 场景 | GIL 影响 |
|------|---------|
| CPU 密集型多线程 | 无法利用多核，甚至比单线程更慢（线程切换开销） |
| IO 密集型多线程 | 影响小，线程在等待 IO 时会释放 GIL |
| 多进程 | 不受 GIL 限制，每个进程有独立的 GIL |

**面试追问：**

- GIL 什么时候释放？→ 每执行一定数量字节码（check interval，默认 100）或遇到 IO 操作时
- 如何绕过 GIL？→ 多进程（multiprocessing）、C 扩展中释放 GIL、使用 `asyncio` 协程
- Python 3.13 的 free-threaded 模式？→ 实验性支持禁用 GIL（`--disable-gil`），但性能仍有 trade-off

```python
# CPU密集型 — 多线程反而更慢
import threading, time

def cpu_work():
    total = 0
    for i in range(50_000_000):
        total += i

# 单线程 ~2s，两个线程 ~4s（GIL 导致串行执行 + 切换开销）

# 正确做法：用多进程
from multiprocessing import Pool
with Pool(4) as p:
    p.map(cpu_work, range(4))
```

### 1.2 垃圾回收机制

Python 使用**引用计数为主，分代回收为辅**的 GC 策略。

**引用计数：**

```python
import sys

a = [1, 2, 3]
print(sys.getrefcount(a))  # 2（a 本身 + getrefcount 参数引用）

b = a          # refcount +1
del b          # refcount -1
del a          # refcount -1 → 0，对象被回收
```

- 优点：实时回收，无停顿
- 缺点：无法处理循环引用

**分代回收（解决循环引用）：**

- 三代：第 0 代（年轻对象）→ 第 1 代 → 第 2 代（长寿对象）
- 新创建的对象进入第 0 代
- 存活过一次 GC 的对象晋升到下一代
- 第 0 代回收最频繁，第 2 代最少

```python
import gc

# 循环引用示例
a = {}
b = {"ref": a}
a["ref"] = b

del a, b  # 引用计数不为 0，但分代 GC 可以检测并回收

# 查看 GC 状态
print(gc.get_threshold())  # (700, 10, 10) 触发阈值
print(gc.get_count())      # 各代当前对象数
```

**面试追问：**

- 什么对象不会被 GC 回收？→ 有 `__del__` 方法的循环引用对象（Python 3.4+ 已改进）
- `gc.collect()` 什么时候手动调用？→ 处理大量对象后需要立即释放内存时
- `weakref` 的作用？→ 弱引用不增加引用计数，用于缓存、观察者模式等场景

### 1.3 协程与 asyncio

**协程本质：** 用户态的轻量级线程，由事件循环（Event Loop）调度，切换成本极低。

**三个核心概念：**

| 概念 | 说明 |
|------|------|
| `async def` | 定义协程函数，调用返回协程对象 |
| `await` | 挂起当前协程，让出控制权给事件循环 |
| Event Loop | 调度协程执行，管理 IO 回调 |

```python
import asyncio

async def fetch_data(url: str) -> dict:
    # async with 会自动管理协程上下文
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as resp:
            return await resp.json()

# 并发执行多个请求
async def main():
    urls = ["http://api1", "http://api2", "http://api3"]
    # gather 并发执行，总时间 ≈ 最慢的单个请求
    results = await asyncio.gather(*[fetch_data(u) for u in urls])

    # vs 顺序执行，总时间 = 所有请求之和
    # for u in urls:
    #     await fetch_data(u)

asyncio.run(main())
```

**常见陷阱：**

```python
# 错误：在 async 函数中调用同步阻塞 IO
async def bad():
    time.sleep(10)         # 阻塞整个事件循环！所有请求都会卡住
    requests.get(url)      # 同样阻塞！

# 正确：
async def good():
    await asyncio.sleep(10)                    # 非阻塞等待
    async with aiohttp.ClientSession() as s:   # 异步 HTTP
        async with s.get(url) as resp:
            return await resp.text()

# 或者把同步函数放到线程池
async def good_alt():
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(None, requests.get, url)
```

### 1.4 装饰器与元类

**装饰器本质：** 接受一个函数并返回一个新函数的高阶函数。

```python
from functools import wraps
import time

# 带参数的装饰器
def retry(max_retries: int = 3, delay: float = 1.0):
    def decorator(func):
        @wraps(func)  # 保留原函数的 __name__, __doc__
        def wrapper(*args, **kwargs):
            for attempt in range(max_retries):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_retries - 1:
                        raise
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(max_retries=3, delay=2.0)
def call_external_api():
    ...
```

**元类：** 控制类的创建过程。`type` 是所有类的元类。

```python
# 元类可以实现：ORM 映射、接口约束、自动注册等

class SingletonMeta(type):
    """单例模式的元类实现"""
    _instances = {}

    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Database(metaclass=SingletonMeta):
    def __init__(self):
        self.connection = "connected"

# 无论创建多少次，都是同一个实例
db1 = Database()
db2 = Database()
assert db1 is db2
```

### 1.5 Python 类型系统

```python
from typing import Optional, Union, Literal, TypedDict, Protocol, Generic, TypeVar

# Python 3.10+ 简化语法
def process(data: str | int | None) -> list[str]:
    ...

# Literal 类型 — 限制值为特定字面量
def set_mode(mode: Literal["read", "write", "append"]) -> None:
    ...

# TypedDict — 类型安全的字典
class UserInfo(TypedDict):
    name: str
    age: int
    email: str | None

def create_user(info: UserInfo) -> None:
    # 编辑器会检查 key 和类型
    ...

# Protocol — 结构化子类型（鸭子类型的类型检查）
class Closeable(Protocol):
    def close(self) -> None: ...

def cleanup(resource: Closeable) -> None:
    resource.close()  # 任何有 close() 方法的对象都可以

# Generic — 泛型
T = TypeVar("T")

class Repository(Generic[T]):
    def __init__(self):
        self._items: list[T] = []

    def add(self, item: T) -> None:
        self._items.append(item)

    def get(self, index: int) -> T:
        return self._items[index]
```

### 1.6 Python 内存模型与性能优化

**可变/不可变对象：**

| 类型 | 可变性 | 示例 |
|------|--------|------|
| int, float, str, tuple, frozenset | 不可变 | 修改会创建新对象 |
| list, dict, set | 可变 | 原地修改 |

```python
# 经典陷阱：默认参数的可变对象
def append_to(element, target=[]):  # 危险！[] 在函数定义时创建一次
    target.append(element)
    return target

# 正确写法
def append_to(element, target=None):
    if target is None:
        target = []
    target.append(element)
    return target

# 性能优化：字符串拼接
# 慢（每次创建新字符串）
result = ""
for s in strings:
    result += s

# 快
result = "".join(strings)

# 快（列表推导式 vs 循环 append）
squares = [x**2 for x in range(1000)]       # 快
squares = list(map(lambda x: x**2, range(1000)))  # 差不多
squares = []
for x in range(1000):
    squares.append(x**2)  # 略慢
```

---

## 二、数据库

### 2.1 MySQL 索引原理

**B+ 树索引：** InnoDB 的默认索引结构。

**为什么用 B+ 树而不是 B 树 / 红黑树 / 哈希？**

| 结构 | 问题 |
|------|------|
| 哈希 | 不支持范围查询 |
| 红黑树 | 树太高，磁盘 IO 次数多 |
| B 树 | 非叶子节点存数据，每页能放的 key 少，树更高 |
| B+ 树 | 非叶子节点只存 key，叶子节点链表相连，范围查询高效 |

**索引优化原则：**

```sql
-- 最左前缀原则
-- 索引 (a, b, c)
WHERE a = 1              -- 命中
WHERE a = 1 AND b = 2    -- 命中
WHERE a = 1 AND b = 2 AND c = 3  -- 命中
WHERE b = 2              -- 不命中（跳过了 a）
WHERE a = 1 AND c = 3    -- 只命中 a（c 无法利用索引）

-- 覆盖索引：查询字段全在索引中，无需回表
SELECT a, b FROM t WHERE a = 1;  -- 索引 (a, b) 即覆盖

-- EXPLAIN 分析
EXPLAIN SELECT * FROM users WHERE email = 'test@example.com';
-- 关注：type（const/eq_ref/ref/range/index/ALL）
--       key（实际用到的索引）
--       rows（预估扫描行数）
--       Extra（Using index = 覆盖索引，Using filesort = 额外排序）
```

### 2.2 事务与隔离级别

**ACID：** 原子性（Atomicity）、一致性（Consistency）、隔离性（Isolation）、持久性（Durability）

**四种隔离级别：**

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 实现 |
|---------|------|-----------|------|------|
| READ UNCOMMITTED | 有 | 有 | 有 | 直接读最新数据 |
| READ COMMITTED | 无 | 有 | 有 | 每次 SELECT 生成新 Read View |
| REPEATABLE READ（InnoDB 默认） | 无 | 无 | 部分防止 | 事务开始时生成 Read View |
| SERIALIZABLE | 无 | 无 | 无 | 所有 SELECT 隐式加共享锁 |

**MVCC 原理（InnoDB）：**

- 每行数据有两个隐藏列：`trx_id`（最后修改的事务 ID）、`roll_pointer`（指向 undo log）
- Read View 包含：当前活跃事务 ID 列表、最小事务 ID、下一个分配的事务 ID
- 通过对比 `trx_id` 和 Read View 决定数据是否可见，不可见则沿 undo log 链找可见版本

**InnoDB 锁：**

```sql
-- 行锁：锁定索引记录
SELECT * FROM t WHERE id = 1 FOR UPDATE;

-- 间隙锁（Gap Lock）：锁定索引记录之间的间隙，防止幻读
-- 在 REPEATABLE READ 下，范围查询会加间隙锁
SELECT * FROM t WHERE id > 5 FOR UPDATE;  -- 锁定 (5, +∞)

-- 临键锁（Next-Key Lock）= 行锁 + 间隙锁，InnoDB 默认加锁方式
-- 死锁检测：InnoDB 自动检测死锁并回滚代价最小的事务
```

### 2.3 Redis

**五大数据结构及底层编码：**

| 类型 | 底层编码 | 适用场景 |
|------|---------|---------|
| String | int / embstr / raw | 缓存、计数器、分布式锁 |
| List | quicklist（双向链表 + ziplist） | 消息队列、最新列表 |
| Hash | ziplist / hashtable | 对象存储 |
| Set | intset / hashtable | 去重、交集并集运算 |
| Sorted Set | ziplist / skiplist + hashtable | 排行榜、延迟队列 |

**缓存三大问题：**

```python
# 1. 缓存穿透：查询不存在的数据，绕过缓存直接打到 DB
# 解决方案：
# - 布隆过滤器：快速判断数据是否可能存在
# - 缓存空值：SET key "" EX 300

# 2. 缓存击穿：热点 key 过期瞬间，大量请求打到 DB
# 解决方案：
# - 互斥锁重建
# - 热点 key 永不过期（逻辑过期）

# 3. 缓存雪崩：大量 key 同时过期
# 解决方案：
# - 过期时间加随机偏移：expire = base + random(0, 300)
# - 多级缓存：L1 本地缓存 + L2 Redis
```

**Redis 分布式锁：**

```python
import redis
import uuid
import time

class RedisLock:
    def __init__(self, client: redis.Redis, key: str, timeout: int = 10):
        self.client = client
        self.key = key
        self.timeout = timeout
        self.identifier = str(uuid.uuid4())

    def acquire(self) -> bool:
        """尝试获取锁"""
        end_time = time.time() + self.timeout
        while time.time() < end_time:
            # SET key value NX PX timeout — 原子操作
            if self.client.set(
                self.key, self.identifier,
                nx=True, px=self.timeout * 1000
            ):
                return True
            time.sleep(0.001)
        return False

    def release(self):
        """释放锁 — 用 Lua 脚本保证原子性"""
        script = """
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        else
            return 0
        end
        """
        self.client.eval(script, 1, self.key, self.identifier)

    def __enter__(self):
        self.acquire()
        return self

    def __exit__(self, *args):
        self.release()
```

**为什么释放锁要用 Lua 脚本？** 因为 GET + DEL 不是原子操作，可能出现：A 释放锁 → B 获取锁 → A 执行 DEL 误删了 B 的锁。

**面试追问：**

- Redis 集群模式下锁的问题？→ 主从同步延迟可能导致锁丢失，Redlock 算法解决（但争议较大）
- Redisson 的看门狗机制？→ 自动续期，防止业务未执行完锁就过期

### 2.4 SQL 优化实战

```sql
-- 慢查询分析
SHOW VARIABLES LIKE 'slow_query_log%';
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 1;  -- 超过 1 秒记录

-- 常见优化手段
-- 1. 避免 SELECT *
SELECT id, name, email FROM users WHERE id = 1;

-- 2. 批量操作代替循环
INSERT INTO t (a, b) VALUES (1,1), (2,2), (3,3);  -- 好
-- 而不是 3 次 INSERT

-- 3. 分页优化（深分页问题）
-- 慢：OFFSET 100000 要扫描并丢弃前 10 万行
SELECT * FROM t ORDER BY id LIMIT 10 OFFSET 100000;
-- 快：游标分页
SELECT * FROM t WHERE id > 100000 ORDER BY id LIMIT 10;

-- 4. EXISTS 代替 IN（子查询结果集大时）
SELECT * FROM orders o WHERE EXISTS (
    SELECT 1 FROM users u WHERE u.id = o.user_id AND u.active = 1
);
```

---

## 三、系统设计与分布式

### 3.1 高可用设计三板斧

**限流：**

```python
# 令牌桶算法
import time

class TokenBucket:
    def __init__(self, rate: float, capacity: int):
        self.rate = rate          # 每秒生成令牌数
        self.capacity = capacity  # 桶容量
        self.tokens = capacity
        self.last_time = time.time()

    def consume(self, n: int = 1) -> bool:
        now = time.time()
        self.tokens = min(
            self.capacity,
            self.tokens + (now - self.last_time) * self.rate
        )
        self.last_time = now

        if self.tokens >= n:
            self.tokens -= n
            return True
        return False

# 滑动窗口限流（基于 Redis）
def is_rate_limited(key: str, limit: int, window: int) -> bool:
    now = time.time()
    pipe = redis_client.pipeline()
    pipe.zremrangebyscore(key, 0, now - window)  # 清理过期记录
    pipe.zadd(key, {str(now): now})               # 添加当前请求
    pipe.zcard(key)                                # 统计窗口内请求数
    pipe.expire(key, window)
    _, _, count, _ = pipe.execute()
    return count > limit
```

**熔断：**

```python
# 熔断器三种状态：CLOSED → OPEN → HALF_OPEN
class CircuitBreaker:
    def __init__(self, failure_threshold=5, recovery_timeout=30):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.state = "CLOSED"
        self.last_failure_time = None

    def call(self, func, *args, **kwargs):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.recovery_timeout:
                self.state = "HALF_OPEN"  # 尝试恢复
            else:
                raise Exception("Circuit breaker is OPEN")

        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise

    def _on_success(self):
        self.failure_count = 0
        self.state = "CLOSED"

    def _on_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        if self.failure_count >= self.failure_threshold:
            self.state = "OPEN"
```

**降级：** 在系统压力大时，返回兜底数据或简化逻辑，保证核心功能可用。

### 3.2 分布式事务

| 方案 | 原理 | 适用场景 |
|------|------|---------|
| 2PC | 协调者统一提交/回滚 | 强一致性要求，但阻塞 |
| TCC | Try-Confirm-Cancel 三步 | 业务层控制，侵入性强 |
| Saga | 正向操作 + 补偿操作 | 长事务，最终一致性 |
| 本地消息表 | 本地事务 + 消息异步投递 | 高可靠，实现简单 |

```python
# Saga 模式示例：订单创建流程
class OrderSaga:
    """编排式 Saga：订单创建涉及多个服务"""

    async def execute(self, order_data):
        compensation_steps = []

        try:
            # 步骤 1: 创建订单
            order = await self.order_service.create(order_data)
            compensation_steps.append(lambda: self.order_service.cancel(order.id))

            # 步骤 2: 扣减库存
            await self.inventory_service.deduct(order_data["items"])
            compensation_steps.append(
                lambda: self.inventory_service.restore(order_data["items"])
            )

            # 步骤 3: 扣减余额
            await self.payment_service.charge(order_data["user_id"], order_data["amount"])
            compensation_steps.append(
                lambda: self.payment_service.refund(
                    order_data["user_id"], order_data["amount"]
                )
            )

        except Exception:
            # 按反向顺序执行补偿
            for step in reversed(compensation_steps):
                try:
                    await step()
                except Exception:
                    # 记录补偿失败，人工处理
                    await self.alert_service.notify_compensation_failed(step)
            raise
```

### 3.3 消息队列

**核心问题：**

| 问题 | 解决方案 |
|------|---------|
| 消息丢失 | 生产者 confirm、MQ 持久化、消费者手动 ack |
| 重复消费 | 消费者幂等（唯一 ID + 去重表） |
| 消息顺序性 | 单队列单消费者、或按 key 路由到同一队列 |
| 消息积压 | 增加消费者、临时扩容、批量消费 |

```python
# 消费者幂等方案
async def process_message(msg: dict):
    msg_id = msg["id"]

    # 方案 1：Redis 去重
    if await redis.set(f"msg:processed:{msg_id}", "1", nx=True, ex=86400):
        await do_business_logic(msg)

    # 方案 2：数据库唯一约束
    try:
        await db.execute(
            "INSERT INTO processed_messages (id) VALUES (:id)",
            {"id": msg_id}
        )
        await do_business_logic(msg)
    except UniqueViolationError:
        pass  # 已处理过
```

---

## 四、并发编程

### 4.1 线程、进程、协程对比

| 维度 | 多线程 | 多进程 | 协程 |
|------|--------|--------|------|
| 切换成本 | 中（内核态切换） | 高（进程上下文切换） | 低（用户态切换） |
| 内存占用 | 中（共享地址空间） | 高（独立地址空间） | 极低（同一进程内） |
| 并行能力 | 受 GIL 限制 | 真正并行 | 并发（非并行） |
| 适用场景 | IO 密集型 | CPU 密集型 | 高并发 IO |
| 通信方式 | 共享变量（需加锁） | Queue / Pipe | 天然共享（单线程） |

### 4.2 线程安全与锁

```python
import threading
from concurrent.futures import ThreadPoolExecutor

# 线程安全的计数器
class SafeCounter:
    def __init__(self):
        self._value = 0
        self._lock = threading.Lock()

    def increment(self):
        with self._lock:  # with 语法自动加锁释放
            self._value += 1

    @property
    def value(self):
        return self._value

# 线程池
def fetch_url(url: str) -> str:
    # IO 密集型任务
    return requests.get(url).text

urls = ["http://example.com"] * 100
with ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(fetch_url, urls))

# Condition：生产者-消费者模式
class ProducerConsumer:
    def __init__(self):
        self.buffer = []
        self.lock = threading.Lock()
        self.not_empty = threading.Condition(self.lock)

    def produce(self, item):
        with self.not_empty:
            self.buffer.append(item)
            self.not_empty.notify()  # 通知消费者

    def consume(self):
        with self.not_empty:
            while not self.buffer:
                self.not_empty.wait()  # 等待生产者通知
            return self.buffer.pop(0)
```

### 4.3 Python 并发模型选择

```python
# 决策树：
# 1. 是 CPU 密集型还是 IO 密集型？
#    CPU 密集型 → multiprocessing
#    IO 密集型 → 继续
# 2. 并发量有多大？
#    小（<100）→ threading + ThreadPoolExecutor
#    大（>1000）→ asyncio
# 3. 需要真正的并行吗？
#    是 → multiprocessing
#    否 → asyncio 足够

# 实际项目中常见的混合模式
async def handle_request():
    # 异步处理 IO
    data = await fetch_from_db()

    # CPU 密集计算放到进程池
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(
        process_pool,  # ProcessPoolExecutor
        cpu_intensive_calc, data
    )
    return result
```

---

## 五、网络与协议

### 5.1 TCP 核心知识

```
三次握手：
  Client → SYN → Server      （"我要连接"）
  Server → SYN+ACK → Client  （"收到，我也要连接"）
  Client → ACK → Server      （"确认，开始传数据"）

为什么三次？→ 防止历史连接请求突然到达导致服务器误建连接

四次挥手：
  Client → FIN → Server      （"我说完了"）
  Server → ACK → Client      （"收到，等我把话说完"）
  Server → FIN → Client      （"我也说完了"）
  Client → ACK → Server      （"收到，再见"）

为什么四次？→ Server 的 ACK 和 FIN 可能不同时发（还有数据要发）
```

### 5.2 HTTP 协议演进

| 版本 | 核心改进 |
|------|---------|
| HTTP/1.1 | 持久连接（Keep-Alive）、管道化、Host 头 |
| HTTP/2 | 多路复用、头部压缩（HPACK）、服务器推送、二进制帧 |
| HTTP/3 | 基于 QUIC（UDP）、0-RTT 连接、解决队头阻塞 |

**HTTPS（TLS 1.3 握手简化）：**

```
Client → Server: ClientHello（支持的加密套件 + 密钥共享）
Server → Client: ServerHello（选定加密套件 + 密钥共享 + 证书）
Client → Server: Finished（验证通过，开始加密通信）

仅 1-RTT，TLS 1.2 需要 2-RTT
```

### 5.3 常见状态码

| 状态码 | 含义 | 典型场景 |
|--------|------|---------|
| 200 | 成功 | GET/PUT/PATCH 成功 |
| 201 | 已创建 | POST 创建资源成功 |
| 204 | 无内容 | DELETE 成功 |
| 301 | 永久重定向 | 域名变更 |
| 304 | 未修改 | 协商缓存命中 |
| 400 | 请求错误 | 参数校验失败 |
| 401 | 未认证 | 未携带 Token |
| 403 | 无权限 | 权限不足 |
| 404 | 未找到 | 资源不存在 |
| 409 | 冲突 | 重复创建 |
| 429 | 请求过多 | 触发限流 |
| 500 | 服务器错误 | 未捕获异常 |
| 502 | 网关错误 | 上游服务不可用 |
| 503 | 服务不可用 | 服务过载/维护 |

---

## 六、安全

### 6.1 认证与授权

**JWT（JSON Web Token）：**

```python
import jwt
from datetime import datetime, timedelta

SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"

def create_token(user_id: int) -> str:
    payload = {
        "sub": user_id,
        "exp": datetime.utcnow() + timedelta(hours=24),
        "iat": datetime.utcnow(),
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def verify_token(token: str) -> dict:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except jwt.ExpiredSignatureError:
        raise AuthenticationError("Token expired")
    except jwt.InvalidTokenError:
        raise AuthenticationError("Invalid token")
```

**Token 刷新机制：**

- Access Token：短期（15-30 分钟）
- Refresh Token：长期（7-30 天），仅用于获取新 Access Token
- Refresh Token 存储在 HttpOnly Cookie 中，Access Token 可存内存

**RBAC vs ABAC：**

| 模型 | 原理 | 适用场景 |
|------|------|---------|
| RBAC | 用户 → 角色 → 权限 | 中小型系统，权限相对固定 |
| ABAC | 基于属性（用户/资源/环境）的动态判断 | 复杂权限，如"只在工作时间访问本部门数据" |

### 6.2 常见攻击与防御

```python
# 1. SQL 注入
# 危险
query = f"SELECT * FROM users WHERE name = '{name}'"
# 安全 — 参数化查询
query = "SELECT * FROM users WHERE name = :name"
await db.execute(query, {"name": name})

# 2. XSS（跨站脚本）
# 前端问题，但后端也需处理：
# - 设置 Content-Type: application/json（API 模式）
# - 对用户输入做 HTML 转义（如果返回 HTML）
from html import escape
safe_content = escape(user_input)

# 3. CSRF（跨站请求伪造）
# - SameSite Cookie 属性设为 Lax 或 Strict
# - 检查 Origin / Referer 头
# - 使用 CSRF Token

# 4. 敏感数据
# 密码存储：使用 bcrypt / argon2
import bcrypt

hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
bcrypt.checkpw(input_password.encode(), hashed)  # 验证

# 绝不能：明文存储、使用 MD5/SHA256（太快，易被暴力破解）
```

---

## 七、框架原理

### 7.1 FastAPI 深度

```python
# 依赖注入系统
from fastapi import Depends, FastAPI

# 依赖可以是函数、类、生成器
async def get_db():
    db = SessionLocal()
    try:
        yield db     # yield 实现依赖的生命周期管理
    finally:
        db.close()   # 请求结束后自动清理

# 依赖链：B 依赖 A
async def get_current_user(token: str = Header(), db=Depends(get_db)):
    user = verify_token(token)
    return db.query(User).get(user["sub"])

@app.get("/me")
async def me(user=Depends(get_current_user)):  # 自动注入整个依赖链
    return user
```

**中间件原理：**

```python
# Starlette 中间件是 ASGI 的洋葱模型
@app.middleware("http")
async def add_process_time(request: Request, call_next):
    start = time.time()
    response = await call_next(request)  # 传递给下一层
    response.headers["X-Process-Time"] = str(time.time() - start)
    return response

# 执行顺序：
# Request → Middleware1 → Middleware2 → Route Handler
# Response ← Middleware1 ← Middleware2 ← Route Handler
```

### 7.2 Django ORM 查询优化

```python
# N+1 问题
# 慢：每个 order 都查一次 user（N+1 查询）
orders = Order.objects.all()
for order in orders:
    print(order.user.name)  # 每次循环都查数据库

# 快：select_related（外键/一对一 — JOIN 查询）
orders = Order.objects.select_related("user").all()
for order in orders:
    print(order.user.name)  # 不再额外查询

# 快：prefetch_related（多对多/反向外键 — 两次查询 + Python 合并）
books = Book.objects.prefetch_related("authors").all()
for book in books:
    authors = [a.name for a in book.authors.all()]  # 不再额外查询

# 只查需要的字段
User.objects.only("id", "name")      # SELECT id, name
User.objects.values("id", "name")    # 返回字典而非模型实例
```

---

## 八、运维与工程化

### 8.1 Docker

```dockerfile
# 多阶段构建：减小镜像体积
FROM python:3.12 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /usr/local/lib/python3.12/site-packages /usr/local/lib/python3.12/site-packages
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 8.2 性能分析

```python
# cProfile 分析性能瓶颈
import cProfile

cProfile.run("main()", sort="cumtime")

# 实际项目中的慢接口分析
import time
import logging

logger = logging.getLogger(__name__)

class TimingMiddleware:
    async def __call__(self, request: Request, call_next):
        start = time.time()
        response = await call_next(request)
        elapsed = time.time() - start
        if elapsed > 1.0:
            logger.warning(f"Slow request: {request.method} {request.url} took {elapsed:.2f}s")
        response.headers["X-Response-Time"] = str(elapsed)
        return response
```

### 8.3 日志与监控

```python
# 结构化日志
import logging
import json
from datetime import datetime

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            "timestamp": datetime.utcnow().isoformat(),
            "level": record.levelname,
            "message": record.getMessage(),
            "module": record.module,
            "function": record.funcName,
            "line": record.lineno,
        }
        if hasattr(record, "request_id"):
            log_data["request_id"] = record.request_id
        return json.dumps(log_data)

# 使用
logger = logging.getLogger(__name__)
handler = logging.StreamHandler()
handler.setFormatter(JSONFormatter())
logger.addHandler(handler)

# 请求链路追踪
import uuid
from contextvars import ContextVar

request_id_var: ContextVar[str] = ContextVar("request_id", default="")

@app.middleware("http")
async def request_tracing(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
    request_id_var.set(request_id)
    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id
    return response
```

---

## 九、设计模式（后端常用）

### 9.1 创建型

```python
# 工厂模式
class NotificationSender:
    @staticmethod
    def create(type_: str):
        if type_ == "email":
            return EmailSender()
        elif type_ == "sms":
            return SMSSender()
        elif type_ == "push":
            return PushSender()
        raise ValueError(f"Unknown type: {type_}")

sender = NotificationSender.create("email")

# 单例模式（Python 模块天然单例）
# database.py
class Database:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance._init()
        return cls._instance

# 或更简单：模块级变量
db_connection = create_connection()  # 模块只加载一次
```

### 9.2 结构型

```python
# 策略模式（替代 if-else）
class PricingStrategy(Protocol):
    def calculate(self, base_price: float) -> float: ...

class RegularPricing:
    def calculate(self, base_price: float) -> float:
        return base_price

class VIPPricing:
    def calculate(self, base_price: float) -> float:
        return base_price * 0.8

class Order:
    def __init__(self, strategy: PricingStrategy):
        self.strategy = strategy

    def get_total(self, base: float) -> float:
        return self.strategy.calculate(base)
```

---

## 十、面试高频场景题

### Q1：如何设计一个短链服务？

```
1. 发号器生成唯一 ID（雪花算法 / 数据库自增）
2. Base62 编码（0-9a-zA-Z = 62 个字符）将 ID 转为短字符串
3. 存储：短码 → 长URL 映射（MySQL + Redis 缓存）
4. 302 重定向（而非 301，便于统计分析）
5. 预生成短码池（提升写入性能）
```

### Q2：如何保证接口幂等性？

```
1. 唯一 ID：每次请求携带唯一 request_id，服务端去重
2. 数据库唯一约束：利用唯一索引防止重复插入
3. 乐观锁：更新时带版本号
   UPDATE t SET value = new, version = version + 1
   WHERE id = 1 AND version = old_version
4. 状态机：业务状态只能单向流转
5. Token 机制：提交前先获取 token，提交时校验并删除
```

### Q3：如何设计一个延迟任务系统？

```
方案 1：Redis Sorted Set
  - score = 执行时间戳，member = 任务 ID
  - 定时轮询 ZRANGEBYSCORE 取出到期的任务

方案 2：RabbitMQ 死信队列
  - 消息设置 TTL，过期后进入死信队列被消费

方案 3：时间轮
  - 适合高精度延迟（秒级），单机使用

方案 4：Celery + Redis/RabbitMQ
  - apply_async(countdown=60) — 60 秒后执行
```

### Q4：如何做数据库读写分离？

```
1. 主从复制：MySQL binlog 同步
2. 应用层路由：
   - 写操作走主库
   - 读操作走从库
   - 关键读（如写入后立即读）走主库
3. 实现方式：
   - Django: 配置多个 DATABASE，手动 Router
   - FastAPI: 依赖注入不同数据库 Session
4. 从库延迟问题：
   - 半同步复制（至少一个从库确认接收）
   - 强制走主库的"读己之写"策略
```

---

> **总结：高级 Python 后端面试考察的是三个层次 ——**
>
> 1. **语言深度**：不只是会写 Python，而是理解 GIL、GC、协程等底层机制
> 2. **系统思维**：能做技术选型并解释 trade-off（为什么选 Redis 而不是本地缓存？为什么用消息队列？）
> 3. **实战经验**：线上问题排查、性能优化、高可用设计的真实案例
