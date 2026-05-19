# FastAPI 核心技术总结

## 一、FastAPI 概述

FastAPI 是一个基于 Python 3.8+ 的高性能 Web 框架，核心依赖两个库：

- **Starlette**：提供底层 ASGI 服务（路由、中间件、请求/响应处理）
- **Pydantic**：提供数据校验与序列化（基于 Python type hints）

性能接近 Go/NodeJS，是 Python 最快的 Web 框架之一。

---

## 二、核心原理

### 2.1 ASGI 与异步架构

FastAPI 基于 ASGI（Asynchronous Server Gateway Interface）协议，而非传统 WSGI。

**WSGI vs ASGI：**

| 特性 | WSGI | ASGI |
|------|------|------|
| 协议 | HTTP only | HTTP + WebSocket + 长轮询 |
| 并发模型 | 同步阻塞 | 异步非阻塞 |
| 调用签名 | `app(environ, start_response)` | `app(scope, receive, send)` |
| 代表框架 | Flask, Django(传统) | FastAPI, Starlette |

**ASGI 调用签名：**

```python
async def app(scope: dict, receive: Callable, send: Callable):
    # scope: 连接信息（type, method, path, headers等）
    # receive: 接收请求体的异步 callable
    # send: 发送响应的异步 callable
    ...
```

**关键点：** FastAPI 的每个路由处理函数可以是 `async def` 或普通 `def`。当使用普通 `def` 时，FastAPI 会自动在线程池中运行它，避免阻塞事件循环。

```python
# 异步路由 — 直接在事件循环中执行
@app.get("/async-endpoint")
async def async_handler():
    await some_io_operation()
    return {"result": "ok"}

# 同步路由 — 自动放入线程池执行，不阻塞事件循环
@app.get("/sync-endpoint")
def sync_handler():
    time.sleep(1)  # 不会阻塞事件循环
    return {"result": "ok"}
```

**面试问题：FastAPI 中 async def 和 def 有什么区别？**

> `async def` 在主事件循环中直接执行，适合 I/O 密集型操作（数据库、HTTP 请求）。普通 `def` 会被 FastAPI 自动放到线程池（`run_in_threadpool`）中执行，适合 CPU 密集型或调用同步库的场景。如果 async 函数中执行了阻塞操作（如 `time.sleep`），会阻塞整个事件循环。

---

### 2.2 类型系统与 Pydantic

FastAPI 的核心设计哲学是**利用 Python 类型注解（Type Hints）驱动一切**。

**Pydantic 模型：**

```python
from pydantic import BaseModel, Field, field_validator
from typing import Optional

class UserCreate(BaseModel):
    username: str = Field(..., min_length=3, max_length=50)
    email: str = Field(..., pattern=r"^[\w.-]+@[\w.-]+\.\w+$")
    age: Optional[int] = Field(None, ge=0, le=150)

    @field_validator("username")
    @classmethod
    def username_alphanumeric(cls, v):
        if not v.isalnum():
            raise ValueError("must be alphanumeric")
        return v
```

**Pydantic v2 核心改进：**
- 使用 Rust 编写的 `pydantic-core` 作为底层引擎，性能提升 5-50 倍
- `@validator` → `@field_validator`，`@root_validator` → `@model_validator`
- 新增 `model_dump()` 替代 `dict()`，`model_dump_json()` 替代 `json()`
- 支持 `model_config = ConfigDict(...)` 替代内部 `Config` 类

**FastAPI 如何利用类型注解：**

```python
from fastapi import FastAPI, Path, Query, Body, Header

app = FastAPI()

@app.put("/users/{user_id}")
async def update_user(
    user_id: int = Path(..., ge=1, description="用户ID"),
    q: Optional[str] = Query(None, max_length=50),
    user: UserCreate = Body(...),
    x_token: str = Header(...),
):
    ...
```

一个函数签名同时完成了：
1. **参数来源推断**（路径、查询、请求体、请求头）
2. **数据校验**（类型、范围、格式）
3. **数据转换**（JSON → Python 对象）
4. **API 文档生成**（OpenAPI Schema）

**面试问题：Pydantic 的数据校验流程是什么？**

> Pydantic 接收原始数据（dict/JSON）后，遍历模型定义的字段，对每个字段：1）执行类型强制转换（如 `"123"` → `123`）；2）运行 field_validator；3）运行 model_validator。校验失败抛出 `ValidationError`。整个过程在 Rust 层完成（v2），性能极高。

---

### 2.3 依赖注入系统

FastAPI 拥有一个强大且优雅的依赖注入系统，这是它区别于其他框架的核心特性之一。

**基本用法：**

```python
from fastapi import Depends

def common_parameters(q: Optional[str] = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items/")
async def read_items(commons: dict = Depends(common_parameters)):
    return commons
```

**类作为依赖：**

```python
class CommonQueryParams:
    def __init__(self, q: Optional[str] = None, skip: int = 0, limit: int = 100):
        self.q = q
        self.skip = skip
        self.limit = limit

@app.get("/items/")
async def read_items(commons: CommonQueryParams = Depends()):
    # Depends() 无参数时，FastAPI 自动推断依赖类
    return {"q": commons.q}
```

**依赖嵌套（子依赖）：**

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

def get_current_user(token: str = Header(...), db: Session = Depends(get_db)):
    user = decode_token(token)
    return user

@app.get("/me")
async def read_me(user: User = Depends(get_current_user)):
    return user
```

**yield 依赖（资源管理）：**

```python
async def get_db():
    db = SessionLocal()
    try:
        yield db   # 请求处理期间，db 可用
    finally:
        db.close()  # 请求结束后自动清理

# 支持异步 + yield
async def get_redis():
    r = await aioredis.from_url("redis://localhost")
    try:
        yield r
    finally:
        await r.close()
```

**全局依赖：**

```python
app = FastAPI(dependencies=[Depends(verify_api_key)])

# 或路由级别
router = APIRouter(dependencies=[Depends(verify_api_key)])
```

**面试问题：FastAPI 依赖注入的实现原理？**

> FastAPI 在启动时分析每个路由函数的参数类型和默认值。如果参数默认值为 `Depends(...)`，FastAPI 会：1）递归解析该依赖函数自身的依赖；2）在请求到达时，按依赖拓扑排序依次调用；3）将结果注入路由函数。整个过程基于 Python 的类型注解和 inspect 模块实现。支持 yield 语法的依赖会在请求完成后执行清理逻辑。

---

### 2.4 中间件机制

中间件是在每个请求到达路由处理函数之前/之后执行的函数。

**内置中间件：**

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**自定义中间件（Starlette 风格）：**

```python
from starlette.middleware.base import BaseHTTPMiddleware

class TimingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        start = time.time()
        response = await call_next(request)
        elapsed = time.time() - start
        response.headers["X-Process-Time"] = str(elapsed)
        return response

app.add_middleware(TimingMiddleware)
```

**纯 ASGI 中间件（更高性能）：**

```python
@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start = time.time()
    response = await call_next(request)
    response.headers["X-Process-Time"] = str(time.time() - start)
    return response
```

**中间件执行顺序：** 后添加的先执行（栈结构 LIFO）。

```
Request → Middleware3 → Middleware2 → Middleware1 → Route Handler
Response ← Middleware3 ← Middleware2 ← Middleware1 ← Route Handler
```

**横切关注点（Cross-cutting Concerns）：**

一个请求从进来到返回，中间要经过很多"站"——日志、认证、CORS、限流、计时……这些逻辑**不属于任何具体业务**，但**几乎所有请求都需要**，它们像一把刀"横切"了所有请求处理流程，所以叫横切关注点。

用快递分拣中心类比：

```
每个包裹都要经过：
  ├─ 安检（安全检查）          ← 横切关注点
  ├─ 称重（计算运费）          ← 横切关注点
  ├─ 扫码（记录追踪）          ← 横切关注点
  │
  └─ 按目的地分拣（具体业务）   ← 业务逻辑
       ├─ 北京包裹 → 北京专线
       ├─ 上海包裹 → 上海专线
       └─ 广州包裹 → 广州专线
```

安检、称重、扫码对**所有包裹**都要做，不管目的地是哪——这就是横切关注点。

在 FastAPI 中对应关系：

```
所有请求
  │
  ├─ CORS中间件 ─────────── 横切（所有请求都过）
  ├─ 日志中间件 ─────────── 横切（所有请求都过）
  ├─ 计时中间件 ─────────── 横切（所有请求都过）
  │
  ▼
路由分发
  │
  ├─ /admin/*  → Depends(require_admin)  ← 不是横切，只管 admin 路由
  ├─ /api/*    → Depends(get_db)         ← 不是横切，只管需要数据库的路由
  └─ /public/* → 无额外依赖              ← 公开接口，啥都不注入
```

**面试问题：中间件和依赖注入的区别？适用场景？**

> | | 中间件 | 依赖注入 |
> |---|---|---|
> | 作用范围 | **所有请求**，无差别 | **特定路由**，按需注入 |
> | 适合场景 | CORS、日志、计时、压缩 | 认证、数据库会话、权限 |
> | 控制粒度 | 粗 — 只能全部过或不过 | 细 — 每个路由自己决定 |
> | 所在层级 | ASGI 层（路由匹配之前） | 路由层（匹配到具体路由后） |
>
> 简单记：**中间件是"广播"，依赖注入是"点播"。** 中间件在 ASGI 层运行，适合横切关注点（所有请求都要做的事）。依赖注入在路由层运行，适合业务相关的共享逻辑（只有特定路由需要做的事）。

---

### 2.5 路由系统

**路由注册方式：**

```python
# 方式一：装饰器
@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}

# 方式二：APIRouter 模块化
from fastapi import APIRouter

router = APIRouter(prefix="/users", tags=["users"])

@router.get("/")           # GET /users/
@router.post("/")          # POST /users/
@router.get("/{user_id}")  # GET /users/{user_id}
@router.put("/{user_id}")  # PUT /users/{user_id}
```

**路由匹配机制：**
1. FastAPI 使用 Starlette 的路由系统，基于 **Trie 树**进行路径匹配
2. 静态路径优先于动态路径（`/users/me` 优先于 `/users/{user_id}`）
3. 路径参数在 URL 中按位置匹配，查询参数从 query string 提取

```python
# 路径参数的约束
@app.get("/items/{item_id}")
async def read_item(item_id: int = Path(..., ge=1, lt=1000)):
    return {"item_id": item_id}
```

**面试问题：FastAPI 如何区分路径参数、查询参数和请求体？**

> FastAPI 根据类型注解和默认值推断参数来源：
> - **路径参数**：函数参数名与路由模板中的 `{name}` 匹配（如 `{item_id}` → `item_id: int`）
> - **查询参数**：函数参数名不在路由模板中，且类型为简单类型（str, int, bool 等）
> - **请求体**：参数类型为 Pydantic 模型，或使用 `Body()` 显式声明
> - **请求头/Cookie**：使用 `Header()` / `Cookie()` 显式声明

---

### 2.6 请求生命周期

```
客户端请求
    │
    ▼
ASGI Server (Uvicorn)
    │
    ▼
中间件链（按 LIFO 顺序）
    │
    ▼
路由匹配（Trie 树查找）
    │
    ▼
依赖注入解析（递归构建依赖图）
    │
    ▼
请求参数校验（Pydantic）
    │
    ├── 校验失败 → 返回 422 ValidationError
    │
    ▼
路由处理函数执行
    │
    ▼
响应序列化（return dict → JSON Response）
    │
    ▼
yield 依赖清理（finally 块）
    │
    ▼
中间件后处理
    │
    ▼
返回响应给客户端
```

---

### 2.7 自动文档生成

FastAPI 自动生成两种 API 文档：

- **Swagger UI**：`/docs` — 交互式 API 测试界面
- **ReDoc**：`/redoc` — 精美的 API 参考文档

```python
app = FastAPI(
    title="My API",
    description="API 描述",
    version="1.0.0",
    docs_url="/documentation",   # 自定义 Swagger UI 路径
    redoc_url="/redoc",
)
```

**原理：** FastAPI 在启动时遍历所有路由，根据类型注解生成 OpenAPI 3.0 Schema（JSON），Swagger UI 和 ReDoc 读取该 Schema 渲染文档。

```python
# 获取原始 OpenAPI Schema
from fastapi.openapi.utils import get_openapi

def custom_openapi():
    if app.openapi_schema:
        return app.openapi_schema
    openapi_schema = get_openapi(
        title="Custom API",
        version="1.0.0",
        description="...",
        routes=app.routes,
    )
    app.openapi_schema = openapi_schema
    return app.openapi_schema

app.openapi = custom_openapi
```

---

### 2.8 后台任务

```python
from fastapi import BackgroundTasks

def send_email(email: str, message: str):
    # 模拟发送邮件
    time.sleep(2)

@app.post("/send-notification")
async def send_notification(email: str, background_tasks: BackgroundTasks):
    background_tasks.add_task(send_email, email, "Hello")
    return {"message": "Notification sent in background"}
```

**原理：** `BackgroundTasks` 使用 `Starlette` 的后台任务机制，在响应发送后执行任务。适合轻量级异步任务（发邮件、写日志）。重量级任务应使用 Celery 等任务队列。

---

### 2.9 WebSocket 支持

```python
from fastapi import WebSocket

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            data = await websocket.receive_text()
            await websocket.send_text(f"Echo: {data}")
    except WebSocketDisconnect:
        pass
```

---

## 三、架构设计要点

### 3.1 推荐项目结构

```
project/
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI 实例，挂载路由
│   ├── core/
│   │   ├── config.py    # 配置管理（pydantic-settings）
│   │   ├── security.py  # 认证/授权逻辑
│   │   └── deps.py      # 全局依赖
│   ├── api/
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── router.py     # 汇总子路由
│   │   │   ├── endpoints/
│   │   │   │   ├── users.py
│   │   │   │   └── items.py
│   ├── models/          # SQLAlchemy ORM 模型
│   │   ├── user.py
│   ├── schemas/         # Pydantic 模型（请求/响应）
│   │   ├── user.py
│   ├── services/        # 业务逻辑层
│   │   ├── user_service.py
│   ├── crud/            # 数据库 CRUD 操作
│   │   ├── user.py
│   └── db/
│       ├── session.py   # 数据库会话管理
│       └── base.py      # Base declarative
├── tests/
├── alembic/             # 数据库迁移
└── requirements.txt
```

### 3.2 配置管理（pydantic-settings）

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    PROJECT_NAME: str = "MyAPI"
    DATABASE_URL: str
    SECRET_KEY: str
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    DEBUG: bool = False

    model_config = {"env_file": ".env", "env_file_encoding": "utf-8"}

settings = Settings()  # 自动从环境变量/.env文件加载
```

---

## 四、常见面试问题

### Q1: FastAPI 为什么快？

> 1. **ASGI 异步架构**：基于 Starlette，非阻塞 I/O，单进程可处理大量并发连接
> 2. **Pydantic v2 Rust 核心**：数据校验和序列化在 Rust 层完成
> 3. **轻量级抽象**：框架本身开销极小，大部分处理直接由 Starlette 完成
> 4. **异步 I/O**：原生支持 async/await，数据库/HTTP 调用不阻塞

### Q2: FastAPI 如何处理并发？

> FastAPI 运行在 ASGI 服务器（如 Uvicorn）上，使用单线程事件循环处理请求。`async def` 路由直接在事件循环中执行，普通 `def` 路由通过 `anyio.run_in_threadpool` 放入线程池。因此，一个 FastAPI 进程可以同时处理数百甚至数千个并发请求（I/O 密集型场景）。

### Q3: 如何实现认证和授权？

```python
from fastapi.security import OAuth2PasswordBearer
from jose import jwt

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

async def get_current_user(token: str = Depends(oauth2_scheme)):
    payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
    user = get_user(payload["sub"])
    if user is None:
        raise HTTPException(status_code=401)
    return user

@app.get("/protected")
async def protected_route(user: User = Depends(get_current_user)):
    return {"user": user.username}
```

> FastAPI 通过依赖注入实现认证。`OAuth2PasswordBearer` 自动从请求头提取 Bearer Token，然后通过 `get_current_user` 依赖解码 JWT 并校验。将此依赖加到需要保护的路由即可。

### Q4: FastAPI 的异常处理机制？

```python
from fastapi import HTTPException
from fastapi.responses import JSONResponse

# 内置异常
@app.get("/items/{item_id}")
async def read_item(item_id: int):
    if item_id not in items:
        raise HTTPException(status_code=404, detail="Item not found")

# 自定义异常处理器
class UnicornException(Exception):
    def __init__(self, name: str):
        self.name = name

@app.exception_handler(UnicornException)
async def unicorn_exception_handler(request: Request, exc: UnicornException):
    return JSONResponse(
        status_code=418,
        content={"message": f"Oops! {exc.name} did something."},
    )

# 全局异常处理（捕获所有未处理异常）
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    return JSONResponse(status_code=500, content={"detail": "Internal error"})
```

### Q5: 如何实现数据库集成？

```python
# SQLAlchemy 2.0 异步模式
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/db")
AsyncSessionLocal = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

async def get_db():
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

> FastAPI 通过依赖注入管理数据库会话。`yield` 依赖确保每个请求获得独立的 session，请求结束后自动关闭。推荐使用 SQLAlchemy 2.0 的 async 模式配合 asyncpg / aiomysql。

### Q6: FastAPI 如何处理文件上传？

```python
from fastapi import UploadFile, File

@app.post("/upload")
async def upload_file(file: UploadFile = File(...)):
    contents = await file.read()
    return {
        "filename": file.filename,
        "size": len(contents),
        "content_type": file.content_type,
    }

# 多文件上传
@app.post("/uploads")
async def upload_files(files: list[UploadFile] = File(...)):
    return {"count": len(files)}
```

### Q7: 如何做请求限流？

```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter

@app.get("/limited")
@limiter.limit("5/minute")
async def limited_route(request: Request):
    return {"message": "ok"}
```

### Q8: FastAPI 的 CORS 如何配置？

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://example.com"],  # 生产环境指定具体域名
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["*"],
)
```

> CORS 中间件会在响应中添加 `Access-Control-Allow-*` 头。`allow_origins=["*"]` 在开发环境可用，但生产环境应指定具体域名，特别是启用 `allow_credentials=True` 时不能使用通配符。

### Q9: FastAPI 如何做分页？

```python
from fastapi import Query
from typing import List

@app.get("/items", response_model=List[ItemOut])
async def list_items(
    skip: int = Query(0, ge=0, description="跳过的记录数"),
    limit: int = Query(20, ge=1, le=100, description="每页数量"),
    db: AsyncSession = Depends(get_db),
):
    result = await db.execute(
        select(Item).offset(skip).limit(limit)
    )
    return result.scalars().all()
```

### Q10: FastAPI 的 response_model 有什么用？

```python
class UserOut(BaseModel):
    id: int
    username: str
    # 不包含 password 字段

class UserInDB(BaseModel):
    id: int
    username: str
    hashed_password: str

@app.get("/users/{user_id}", response_model=UserOut)
async def get_user(user_id: int, db=Depends(get_db)):
    user = await db.get(User, user_id)  # UserInDB 实例，含密码
    return user  # 自动过滤掉 hashed_password，只返回 UserOut 的字段
```

> `response_model` 的作用：1）过滤输出字段（安全，不暴露敏感数据）；2）自动序列化和类型转换；3）生成 OpenAPI 文档的响应 Schema；4）可配合 `response_model_exclude_unset=True` 只返回实际设置的字段。

---

## 五、性能优化实践

### 5.1 数据库查询优化

```python
# 批量插入优于逐条插入
async def bulk_create_users(users: List[UserCreate], db: AsyncSession):
    db_objects = [User(**u.model_dump()) for u in users]
    db.add_all(db_objects)
    await db.commit()

# 使用 eager loading 避免 N+1 问题
from sqlalchemy.orm import selectinload
result = await db.execute(
    select(User).options(selectinload(User.posts))
)
```

### 5.2 缓存策略

```python
from fastapi_cache import FastAPICache
from fastapi_cache.backends.redis import RedisBackend
from fastapi_cache.decorator import cache

@app.on_event("startup")
async def startup():
    redis = aioredis.from_url("redis://localhost")
    FastAPICache.init(RedisBackend(redis), prefix="cache")

@app.get("/expensive")
@cache(expire=60)  # 缓存60秒
async def expensive_operation():
    await asyncio.sleep(2)
    return {"result": "cached"}
```

### 5.3 生产部署

```bash
# 推荐：Uvicorn + Gunicorn 多进程
gunicorn app.main:app \
    -w 4 \
    -k uvicorn.workers.UvicornWorker \
    --bind 0.0.0.0:8000
```

> `-w` 设置工作进程数，通常为 `2 * CPU核心数 + 1`。每个进程有独立的事件循环。

---

## 六、与其他框架对比

| 特性 | FastAPI | Flask | Django | Tornado |
|------|---------|-------|--------|---------|
| ASGI 支持 | 原生 | 否（WSGI） | 3.0+ 支持 | 否（自有实现） |
| 异步支持 | 原生 | 需扩展 | 部分支持 | 原生 |
| 自动文档 | 内置 | 需手动 | 需手动 | 无 |
| 类型校验 | Pydantic | 无 | Form/Manual | 无 |
| 性能 | 极高 | 中等 | 中等 | 高 |
| 依赖注入 | 内置 | 无 | 无 | 无 |
| 学习曲线 | 低 | 低 | 高 | 中 |
| ORM | 不绑定 | 不绑定 | 内置 | 不绑定 |
