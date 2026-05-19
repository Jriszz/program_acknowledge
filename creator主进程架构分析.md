# Creator 主进程架构分析

**学习时间**: 2025-01-28
**掌握程度**: ⭐⭐⭐⭐ (理解核心)
**文件路径**: [creator/src/main/index.ts](../creator/src/main/index.ts)

---

## 📋 目录

1. [主进程入口分析](#主进程入口分析)
2. [UBCreatorApp 核心类](#ubcreatorapp-核心类)
3. [运行模式机制](#运行模式机制)
4. [页面注册系统](#页面注册系统)
5. [完整启动流程](#完整启动流程)
6. [与父框架的关系](#与父框架的关系)

---

## 1️⃣ 主进程入口分析

### 文件：[main/index.ts](../creator/src/main/index.ts)

```typescript
// 1. 导入依赖
import { env, getApp, wait } from 'uibot';  // 父框架提供
import { EXTEND_WIN_NAME, UBLoginOEMWindow } from './pages/loginOEM';
import * as pages from './pages';
import { UBCreatorApp, getRunModeAction, setOEMLoginInfo } from 'base/app/client';
import 'base/web-application/client';
import './migrate';

// 2. 设置 OEM 登录信息
setOEMLoginInfo({
    name: EXTEND_WIN_NAME,
    Construct: UBLoginOEMWindow
});

// 3. 环境配置
process.env.NODE_TLS_REJECT_UNAUTHORIZED = '0';  // 关闭 TLS 验证（开发用）
env.productId = process.env.DEF_CREATOR_PRODUCTID || 'C01';  // 产品 ID

// 4. 获取应用实例并注册页面
const app = getApp() as UBCreatorApp;  // 从父框架获取应用实例
app.register(Object.values(pages));     // 注册所有页面

// 5. 运行应用
app.run(async () => {
    await getRunModeAction(app.runMode)();  // 根据运行模式执行不同逻辑
});

// 6. 监听退出事件
app.on('quit', async () => {
    // await app.closeRpcService();
});
```

### 核心概念

#### 1.1 继承而非创建

```typescript
const app = getApp() as UBCreatorApp;  // ✅ 从父框架获取
```

**关键点**：
- `getApp()` 由父框架（rpa-gui）提供
- Creator 不创建新应用，而是**扩展**父框架的应用
- 通过 `UBElectronApp.extend()` 扩展应用类

**与父框架的关系**：

```
父框架 (gui)
├── vendor/win-main/lib/app.ts
│   └── export const app = UBElectronApp.extend(UBElectronApp);
│
└── creator/src/base/app/client/index.ts
    └── UBElectronApp.extend(UBCreatorAppInternal);  // 进一步扩展
```

#### 1.2 页面注册系统

```typescript
app.register(Object.values(pages));  // 批量注册页面
```

**pages 来源**：[main/pages/index.ts](../creator/src/main/pages/index.ts)

```typescript
export * from './license';
export * from './login';
export * from './record-dialog';
export * from './record';
export * from './home';              // 主页（流程图编辑器）
export * from './update';
export * from './update-check';
export * from './ui-analyzer';
export * from './extension-installer';
export * from './rich-text-editor';
export * from './screen';
export * from './dialog';
export * from './jsonForm';
```

**注册的作用**：
- 让应用知道有哪些页面
- 支持通过 `app.open('login')` 打开页面
- 自动管理窗口生命周期

#### 1.3 运行模式机制

```typescript
await getRunModeAction(app.runMode)();
```

**运行模式定义**：[base/app/client/index.ts:48](../creator/src/base/app/client/index.ts#L48)

```typescript
export type UBRunMode =
    | 'client'    // 客户端模式（默认）
    | 'analyzer'  // 分析器模式
    | 'migrate'   // 迁移模式
    | 'jsonForm'  // 自定义表单模式
    | 'dialog'    // 对话框模式
    | 'screen'    // 屏幕录制模式
```

**运行模式如何设置**：
- 通过命令行参数 `--run-mode=xxx`
- 例如：`creator.exe --run-mode=analyzer`

---

## 2️⃣ UBCreatorApp 核心类

### 文件：[base/app/client/index.ts](../creator/src/base/app/client/index.ts)

#### 2.1 继承层次

```typescript
class UBCreatorAppInternal extends UBElectronApp {
    // Creator 特定的属性和方法
}

UBElectronApp.extend(UBCreatorAppInternal);

export type UBCreatorApp = IUBApp & UBCreatorAppInternal;
```

**继承链**：

```
UBBaseApp (基础应用类)
    ↓
UBApp (client/web 适配层)
    ↓
UBElectronApp (Electron 应用)
    ↓
UBCreatorAppInternal (Creator 特定扩展)  ← 当前层级
```

#### 2.2 核心属性

```typescript
class UBCreatorAppInternal extends UBElectronApp {
    private _runMode: UBRunMode = 'client';        // 运行模式
    private _cmdProjectPath: string;               // 命令行指定的项目路径
    private _tray: Tray;                           // 系统托盘
    private _shortcut: UBShortcut;                 // 快捷键
    private _jsonConfigPath: string;               // JSON 表单配置路径
    private _pipePath: { pipeRead: ''; pipeWrite: '' }; // 管道路径
    private _screenNet: UBScreenNet;               // 屏幕录制网络
    private _logName: UBCreatorLogNames;           // 日志名称
    private _onlineFlowMode: boolean;              // 在线流程模式

    // Getter 属性
    get appName() { /* ... */ }
    get cmdProjectPath() { /* ... */ }
    get runMode() { return this._runMode; }
    get deputy() { return getDeputy<UBClientDeputy>(); }
    get appConfig() { /* ... */ }
    get buildInConfig() { /* ... */ }
    get projectsDirectory() { /* ... */ }
    get commandsDirectory() { /* ... */ }
    get showUpdateAlert() { /* ... */ }
    get machineCode() { /* ... */ }
    get loginType() { /* ... */ }
}
```

#### 2.3 核心方法

##### 2.3.1 初始化

```typescript
async initialize(options?: { logDirectory?: string; loggerOptions?: UBLoggerOptions }): Promise<void> {
    // 1. 设置语言资源位置
    this.langResourceLocation = path.join(this.workDirectory, 'locale');
    this.lang === 'en-US' && (env.mageName = 'IDP');

    // 2. 设置重启命令
    const execPath = path.join(
        this.rootDirectory,
        os.platform() === 'win32' ? `${env.creatorName}.exe` : env.creatorName
    );
    this.relaunchCommand = { execPath };
    this.relaunchDisplayName = this.displayNames.creatorName;

    // 3. 设置应用图标
    app.appIconPath = app.getResourceGroupPath(`ico/creator.${app.isLinux ? 'png' : 'ico'}`);

    // 4. 启动 RPC 服务
    await this.openRpcService();

    // 5. 调用父类初始化
    await super.initialize(options);

    // 6. 首次启动执行数据迁移
    if (!this.appConfig.firstStartupCompleted) {
        await UBMigrateScript.execute(this.rootDirectory);
        await this.waitPendingTask();
        this.reloadConfig();
        this.appConfig.firstStartupCompleted = true;
    }

    // 7. 仅客户端模式则启动单例模式
    this.singleInstance = this._runMode === 'client';

    // 8. 初始化验证器
    initAuthorizer(this.appConfig.authorizer);
}
```

**关键点**：
1. **RPC 服务启动**：`openRpcService()` - 与渲染进程通信
2. **数据迁移**：首次启动时执行版本升级
3. **单例模式**：只允许一个客户端实例
4. **授权器初始化**：支持激活码、浮动授权等

##### 2.3.2 加载和卸载

```typescript
async load() {
    this.logger.info('UBCreatorAppInternal creator open function');

    if (this.runMode === 'client') {
        this.registerTray();  // 注册系统托盘
        this._shortcut.open(); // 启动快捷键
    }

    // 清理临时文件
    const tempPath = path.join(this.workDirectory, 'temp');
    const [exist] = await createFileTask().exists(tempPath).run();
    if (exist) {
        await createFileTask().rmdir(tempPath, { recursive: true }).run();
    }

    this._onlineFlowMode = await this.getOnlineFlowMode();
    this._isOpened = true;
}

async unload() {
    this.logger.info('UBCreatorAppInternal creator close function');
    this.reloadConfig('user');
    this._tray?.destroy();
    this._shortcut.close();
    this._isOpened = false;
    this._onlineFlowMode = undefined;
}
```

##### 2.3.3 RPC 服务管理

```typescript
async openRpcService() {
    this.logger.info('UBCreatorAppInternal openRpcService');

    // 监听重连事件
    UBRpcClient.instance.on('reconnected', this.onReconnected);

    // 启动 RPC 客户端
    await UBRpcClient.instance.open(this.versionDirectory, this.appName);

    // 注册更新器
    await this.registerUpdater();
}

async closeRpcService() {
    if (UBRpcClient.instance.opened) {
        await updater.unRegister(this.updaterName);
        await UBRpcClient.instance.close();
    }
}

private async registerUpdater() {
    const sessionId = await UBRpcClient.instance.systemClass.getSessionIdByPid(process.pid);
    await updater.register(this.updaterName, {
        beforeUpdate: async () => {},
        getAfterUpdateInfo: async () => {
            return [{
                sessionId: sessionId,
                admin: false,
                commandline: this.relaunchCommand.execPath
            }];
        }
    });
}
```

##### 2.3.4 系统托盘

```typescript
private registerTray() {
    const iconPath = app.getResourceGroupPath(`ico/creator.${app.isLinux ? 'png' : 'ico'}`);

    if (this._tray) {
        this._tray.destroy();
    }

    this._tray = new Tray(iconPath);
    const menu = new Menu();

    // 显示主窗口
    const MenuItemOptionShow: MenuItemConstructorOptions = {
        click: () => this.showCreator(),
        label: t('showMainWindow')
    };

    // 退出应用
    let isQuitClicked = false;
    const MenuItemOptionQuit: MenuItemConstructorOptions = {
        click: async () => {
            if (isQuitClicked) return;
            isQuitClicked = true;
            try {
                const home = this.findWindow('home');
                if (!home) {
                    app.exit();
                } else {
                    this.quitConfirm();
                }
            } finally {
                isQuitClicked = false;
            }
        },
        label: t('exitCreator', { brand: env.brand })
    };

    const menuItemShow = new MenuItem(MenuItemOptionShow);
    const menuItemQuit = new MenuItem(MenuItemOptionQuit);
    menu.append(menuItemShow);
    menu.append(menuItemQuit);

    this._tray.setToolTip(t('registerTitle'));
    this._tray.setContextMenu(menu);
    this._tray.on('double-click', () => this.showCreator());
}
```

##### 2.3.5 解析命令行参数

```typescript
private parseArgv(argv: Array<string>) {
    for (let i = 1; i < argv.length; i++) {
        if (argv[i] === '--port' && ++i < argv.length) {
            const deputy = getDeputy<UBClientDeputy>(UBBotScriptEngine.lua);
            deputy.port = argv[i];
        }
        else if (argv[i] === '--pyport' && ++i < argv.length) {
            const deputy = getDeputy<UBClientDeputy>(UBBotScriptEngine.python);
            deputy.port = argv[i];
        }
        else if (argv[i].startsWith('--run-mode=')) {
            this._runMode = argv[i].split('=')[1] as UBRunMode;
            if (this._runMode === 'analyzer') {
                this._logName = UBCreatorLogNames.Analyzer;
            }
        }
        else if (argv[i].startsWith('--project-path')) {
            this._cmdProjectPath = argv[i].split('=')[1];
        }
        else if (argv[i].startsWith('--migrate-mode')) {
            this._runMode = 'migrate';
            this._logName = UBCreatorLogNames.Migrate;
        }
        else if (argv[i].startsWith('--jsonConfigPath=')) {
            this._jsonConfigPath = argv[i].split('=')[1];
            this._runMode = 'jsonForm';
            this._logName = UBCreatorLogNames.JsonForm;
        }
        // ... 更多参数解析
    }
}
```

**支持的命令行参数**：

| 参数 | 说明 | 示例 |
|------|------|------|
| `--port=xxxx` | Lua Deputy 端口 | `--port=50505` |
| `--pyport=xxxx` | Python Deputy 端口 | `--pyport=50506` |
| `--run-mode=xxx` | 运行模式 | `--run-mode=analyzer` |
| `--project-path=xxx` | 项目路径 | `--project-path=C:\MyProject` |
| `--migrate-mode` | 迁移模式 | `--migrate-mode` |
| `--jsonConfigPath=xxx` | JSON 表单配置路径 | `--jsonConfigPath=config.json` |

---

## 3️⃣ 运行模式机制

### 3.1 运行模式定义

**文件**：[base/app/client/index.ts:48-57](../creator/src/base/app/client/index.ts#L48-L57)

```typescript
export type UBRunMode =
    | 'client'     // 客户端模式（默认）
    | 'analyzer'   // 分析器模式
    | 'migrate'    // 迁移模式
    | 'jsonForm'   // 自定义表单模式
    | 'dialog'     // 对话框模式
    | 'screen'     // 屏幕录制模式
;

// 运行模式动作映射
const RunModeActionMap: Partial<Record<UBRunMode, () => Promise<void>>> = {};

export const setRunModeAction = (runMode: UBRunMode, action: () => Promise<void>) => {
    RunModeActionMap[runMode] = action;
};

export const getRunModeAction = (runMode: UBRunMode): (() => Promise<void>) => {
    return RunModeActionMap[runMode] || (() => Promise.resolve());
};
```

**设计模式**：策略模式（Strategy Pattern）
- 不同的运行模式对应不同的启动策略
- 通过 `setRunModeAction()` 注册策略
- 通过 `getRunModeAction()` 获取并执行策略

### 3.2 Client 模式（客户端模式）

**文件**：[main/run_mode_action/client.ts](../creator/src/main/run_mode_action/client.ts)

```typescript
setRunModeAction('client', async () => {
    // 1. 初始化 Deputy（执行引擎）
    const luaDeputy = getDeputy(UBBotScriptEngine.lua);
    const pythonDeputy = getDeputy(UBBotScriptEngine.python);
    await Promise.all([
        luaDeputy.open(app.buildInConfig.deputy),
        pythonDeputy.open(app.buildInConfig.deputy)
    ]);

    // 2. 读取机器码
    app.machineCode = await app.deputy.getMachineCode();

    // 3. 创建默认目录
    const defaultProjectDirectory = path.join(app.documentDirectory, 'Projects');
    const defaultLibraryDirectory = path.join(app.documentDirectory, 'Libs');
    const defaultBotScriptDirectory = path.join(app.documentDirectory, 'Bot');

    await Promise.all([
        mkdir(defaultBotScriptDirectory, { recursive: true }),
        mkdir(defaultLibraryDirectory, { recursive: true }),
        mkdir(defaultProjectDirectory, { recursive: true })
    ]);

    // 4. 打开登录页或主页
    const { customLoginPage } = app.buildInConfig;

    if (customLoginPage) {
        // OEM 自定义登录页
        app.open(customLoginPage.name, {
            Construct: UBLoginOEMWindow,
            width: customLoginPage.width,
            height: customLoginPage.height
        });
    } else {
        // 默认登录页
        app.open('login', null, { startUp: true });
    }
});
```

**Client 模式启动流程**：

```
1. 初始化 Deputy（Lua + Python 执行引擎）
   ↓
2. 读取机器码（用于授权验证）
   ↓
3. 创建默认目录
   ├─ Projects/     # 用户项目
   ├─ Libs/         # 自定义库
   └─ Bot/          # BotScript
   ↓
4. 打开登录页
   ├─ OEM 自定义登录页（如果配置）
   └─ 默认登录页
```

### 3.3 其他运行模式

#### Analyzer 模式
- **用途**：UI 分析器，识别界面元素
- **文件**：[run_mode_action/analyzer.ts](../creator/src/main/run_mode_action/analyzer.ts)

#### Migrate 模式
- **用途**：数据迁移，版本升级
- **文件**：[run_mode_action/migrate.ts](../creator/src/main/run_mode_action/migrate.ts)

#### JsonForm 模式
- **用途**：自定义表单编辑器
- **文件**：[run_mode_action/json_form.ts](../creator/src/main/run_mode_action/json_form.ts)

#### Dialog 模式
- **用途**：对话框窗口
- **文件**：[run_mode_action/dialog.ts](../creator/src/main/run_mode_action/dialog.ts)

#### Screen 模式
- **用途**：屏幕录制
- **文件**：[run_mode_action/screen.ts](../creator/src/main/run_mode_action/screen.ts)

---

## 4️⃣ 页面注册系统

### 4.1 页面定义

**文件**：[main/pages/home.ts](../creator/src/main/pages/home.ts)

```typescript
export default {
    name: 'home',
    Construct: UBHomeWindow,
    url: 'home/index.html',
    options: {
        width: 1400,
        height: 900,
        minWidth: 1200,
        minHeight: 700,
        // ... 更多配置
    }
};
```

### 4.2 页面注册

```typescript
import * as pages from './pages';

app.register(Object.values(pages));
```

**注册的作用**：
1. **页面查找**：`app.findWindow('home')` 可以找到已注册的页面
2. **页面打开**：`app.open('home')` 可以打开已注册的页面
3. **生命周期管理**：自动管理窗口的创建、显示、隐藏、关闭

### 4.3 已注册的页面

| 页面名称 | 文件 | 用途 |
|---------|------|------|
| `license` | [pages/license.ts](../creator/src/main/pages/license.ts) | 许可证页面 |
| `login` | [pages/login.ts](../creator/src/main/pages/login.ts) | 登录页面 |
| `record-dialog` | [pages/record-dialog.ts](../creator/src/main/pages/record-dialog.ts) | 录制对话框 |
| `record` | [pages/record.ts](../creator/src/main/pages/record.ts) | 录制页面 |
| `home` | [pages/home.ts](../creator/src/main/pages/home.ts) | 主页（流程图编辑器） |
| `update` | [pages/update.ts](../creator/src/main/pages/update.ts) | 更新页面 |
| `update-check` | [pages/update-check.ts](../creator/src/main/pages/update-check.ts) | 更新检查页面 |
| `ui-analyzer` | [pages/ui-analyzer.ts](../creator/src/main/pages/ui-analyzer.ts) | UI 分析器 |
| `extension-installer` | [pages/extension-installer.ts](../creator/src/main/pages/extension-installer.ts) | 扩展安装器 |
| `rich-text-editor` | [pages/rich-text-editor.ts](../creator/src/main/pages/rich-text-editor.ts) | 富文本编辑器 |
| `screen` | [pages/screen.ts](../creator/src/main/pages/screen.ts) | 屏幕录制 |
| `dialog` | [pages/dialog.ts](../creator/src/main/pages/dialog.ts) | 对话框 |
| `jsonForm` | [pages/jsonForm.ts](../creator/src/main/pages/jsonForm.ts) | JSON 表单 |

---

## 5️⃣ 完整启动流程

### 时间线

```
T0 (0ms)       Node.js 加载 main/index.js
               ↓
T1 (10ms)      执行 main/index.ts
               ├─ 导入依赖
               ├─ 设置 OEM 登录信息
               ├─ 配置环境变量
               ├─ 获取应用实例 const app = getApp()
               └─ 注册页面 app.register(pages)
               ↓
T2 (20ms)      app.run(async () => { ... })
               ↓
T3 (30ms)      UBElectronApp.run() [父框架]
               ├─ 等待 Electron 就绪
               ├─ UBApp.initialize() [父框架]
               ├─ UBBaseApp.initialize() [父框架]
               └─ UBCreatorAppInternal.initialize() [Creator]
               ↓
T4 (100ms)     UBCreatorAppInternal.initialize()
               ├─ 设置语言资源位置
               ├─ 设置重启命令
               ├─ 设置应用图标
               ├─ 启动 RPC 服务 openRpcService()
               ├─ 执行数据迁移（首次启动）
               ├─ 启用单例模式
               └─ 初始化授权器 initAuthorizer()
               ↓
T5 (500ms)     解析命令行参数 parseArgv()
               ├─ --run-mode=client
               ├─ --project-path=xxx
               └─ 设置 _runMode
               ↓
T6 (1000ms)    app.run() 的回调执行
               ├─ getRunModeAction(app.runMode)
               └─ 执行对应的运行模式动作
               ↓
T7 (1500ms)    Client 模式启动
               ├─ 初始化 Deputy（Lua + Python）
               ├─ 读取机器码
               ├─ 创建默认目录
               └─ 打开登录页 app.open('login')
               ↓
T8 (2000ms)    创建登录窗口
               ├─ new UBLoginWindow()
               ├─ win.open()
               └─ win.loadURL('login/index.html')
               ↓
T9 (3000ms)    【渲染进程启动】
               ├─ 加载 login/index.html
               ├─ 执行渲染进程 JS
               ├─ React 挂载
               └─ 登录页显示
```

### 关键步骤详解

#### 步骤 1：获取应用实例

```typescript
const app = getApp() as UBCreatorApp;
```

**getApp() 从哪里来**？

从父框架（gui）的 `vendor/win-main/lib/app.ts`：

```typescript
export const app = UBElectronApp.extend(UBElectronApp);
```

**Creator 如何扩展**：

从 `creator/src/base/app/client/index.ts`：

```typescript
UBElectronApp.extend(UBCreatorAppInternal);

export type UBCreatorApp = IUBApp & UBCreatorAppInternal;
```

#### 步骤 2：应用初始化

```typescript
await super.initialize(options);
```

**调用链**：

```
UBCreatorAppInternal.initialize()
    ↓
UBElectronApp.initialize() [vendor/win-main/lib/app.ts]
    ↓
UBApp.initialize() [vendor/uibot/client/app/lib/app.ts]
    ↓
UBBaseApp.initialize() [vendor/uibot/common/app/lib/app.ts]
```

**UBBaseApp.initialize() 做什么**：

1. 初始化 i18n
2. 加载语言包
3. 注册错误处理
4. 读取配置文件

**UBApp.initialize() 做什么**：

1. 平台特定初始化（Node.js 错误处理）
2. RPC 代理端口初始化
3. 读取 lang.ini 文件

**UBElectronApp.initialize() 做什么**：

1. 启动开发服务器（开发模式）
2. 监听窗口事件
3. 执行业务初始化

**UBCreatorAppInternal.initialize() 做什么**：

1. 设置语言资源位置
2. 启动 RPC 服务
3. 执行数据迁移
4. 初始化授权器

#### 步骤 3：执行运行模式动作

```typescript
await getRunModeAction(app.runMode)();
```

**流程**：

```
getRunModeAction('client')
    ↓
返回 RunModeActionMap['client']
    ↓
执行注册的回调函数
    ↓
├─ 初始化 Deputy
├─ 读取机器码
├─ 创建默认目录
└─ 打开登录页
```

#### 步骤 4：打开页面

```typescript
app.open('login', null, { startUp: true });
```

**app.open() 做什么**：

```
app.findWindow('login')
    ↓
找到已注册的页面定义
    ↓
创建窗口实例 new UBLoginWindow()
    ↓
win.open()
    ↓
win.loadURL('login/index.html')
    ↓
【渲染进程启动】
```

---

## 6️⃣ 与父框架的关系

### 6.1 继承关系图

```
┌─────────────────────────────────────────┐
│           rpa-gui (父框架)               │
├─────────────────────────────────────────┤
│  vendor/                                │
│  ├── uibot/                             │
│  │   └── common/app/lib/app.ts          │
│  │       └── UBBaseApp                  │ ← 基础应用类
│  │                                       │
│  ├── uibot/                             │
│  │   └── client/app/lib/app.ts          │
│  │       └── UBApp                      │ ← 平台适配层
│  │                                       │
│  └── win-main/lib/app.ts                │
│      └── UBElectronApp                  │ ← Electron 应用
│                                           │
├─────────────────────────────────────────┤
│         creator (子项目)                 │
├─────────────────────────────────────────┤
│  src/base/app/client/index.ts           │
│      └── UBCreatorAppInternal           │ ← Creator 扩展
│                                           │
│  src/main/index.ts                      │
│      └── getApp() → UBCreatorApp        │
└─────────────────────────────────────────┘
```

### 6.2 依赖关系

```typescript
// Creator 从父框架导入
import { env, getApp, wait } from 'uibot';
import { UBElectronApp } from 'win-main';

// Creator 扩展父框架
class UBCreatorAppInternal extends UBElectronApp {
    // Creator 特定的属性和方法
}

UBElectronApp.extend(UBCreatorAppInternal);

export type UBCreatorApp = IUBApp & UBCreatorAppInternal;
```

### 6.3 功能分层

| 层级 | 模块 | 职责 |
|------|------|------|
| **框架层** | UBBaseApp | 基础功能（配置、日志、i18n） |
| **平台层** | UBApp | 平台适配（client/web） |
| **Electron 层** | UBElectronApp | Electron 应用管理 |
| **应用层** | UBCreatorApp | Creator 业务逻辑 |

### 6.4 Creator 扩展的功能

**新增属性**：
- `runMode` - 运行模式
- `cmdProjectPath` - 命令行项目路径
- `tray` - 系统托盘
- `shortcut` - 快捷键
- `onlineFlowMode` - 在线流程模式
- `machineCode` - 机器码
- `loginType` - 登录类型

**新增方法**：
- `openRpcService()` - 启动 RPC 服务
- `closeRpcService()` - 关闭 RPC 服务
- `registerTray()` - 注册系统托盘
- `clearCookiesCache()` - 清理 Cookies
- `getAuthorizer()` - 获取授权器
- `pack()` - 打包项目
- `rebootDeputy()` - 重启执行引擎

---

## 7️⃣ 核心概念总结

### 7.1 设计模式

#### 1. 继承模式

```typescript
class UBCreatorAppInternal extends UBElectronApp {
    // 扩展父类功能
}

UBElectronApp.extend(UBCreatorAppInternal);
```

**优点**：
- 代码复用
- 层次清晰
- 符合"is-a"关系

**缺点**：
- 继承层次深（4层）
- 强耦合
- 违反"组合优于继承"原则

**评估**：
- ✅ 框架层继承是必要的（平台适配）
- ⚠️ 但应该控制继承层次（3层是上限）
- 💡 建议：在 `UBCreatorAppInternal` 内部使用组合管理复杂功能

#### 2. 策略模式

```typescript
const RunModeActionMap: Partial<Record<UBRunMode, () => Promise<void>>> = {};

setRunModeAction('client', async () => { /* ... */ });
setRunModeAction('analyzer', async () => { /* ... */ });

// 运行时选择策略
await getRunModeAction(app.runMode)();
```

**优点**：
- 运行时灵活切换
- 避免大量 if-else
- 易于扩展新模式

#### 3. 单例模式

```typescript
const app = getApp() as UBCreatorApp;  // 全局唯一实例
```

**优点**：
- 全局访问
- 避免重复创建
- 统一状态管理

#### 4. 注册模式

```typescript
app.register(Object.values(pages));

// 使用
app.open('login');
```

**优点**：
- 解耦页面定义和使用
- 支持动态注册
- 统一管理生命周期

### 7.2 关键流程

#### 应用启动流程

```
main/index.ts
    ↓
getApp() → UBCreatorApp
    ↓
app.run(async () => { ... })
    ↓
UBElectronApp.run()
    ├─ initialize()
    │   ├─ super.initialize()
    │   ├─ openRpcService()
    │   ├─ 数据迁移
    │   └─ initAuthorizer()
    └─ 执行回调
        └─ getRunModeAction(runMode)()
            └─ app.open('login')
                └─ 【渲染进程启动】
```

#### 页面打开流程

```
app.open('login')
    ↓
findWindow('login')
    ↓
new UBLoginWindow()
    ↓
win.open()
    ↓
win.loadURL('login/index.html')
    ↓
【渲染进程启动】
```

#### RPC 通信流程

```
主进程（UBCreatorApp）
    ↓
openRpcService()
    ↓
UBRpcClient.instance.open()
    ↓
创建 IPC 服务端
    ↓
等待渲染进程连接
    ↓
渲染进程（UBRenderProcess）
    ↓
rpcClient.open()
    ↓
创建 IPC 客户端
    ↓
双向通信建立
```

---

## 8️⃣ 与你已学知识的关联

### 8.1 基础框架的应用

#### UBEnv 的使用

```typescript
env.productId = process.env.DEF_CREATOR_PRODUCTID || 'C01';
env.mageName = 'IDP';
env.creatorName // 获取 Creator 名称
env.brand // 获取品牌
env.productType // 获取产品类型
```

**关联**：
- ✅ [env类设计思想.md](./env类设计思想.md)
- ✅ 全局环境配置
- ✅ 事件驱动的配置变更

#### EventEmitter 的使用

```typescript
app.on('quit', async () => {
    // await app.closeRpcService();
});

UBRpcClient.instance.on('reconnected', this.onReconnected);
```

**关联**：
- ✅ [项目结构分析.md](./项目结构分析.md)
- ✅ 事件驱动架构
- ✅ 观察者模式

#### Logger 的使用

```typescript
this.logger.info('UBCreatorAppInternal creator open function');
this.logger.error(`UBCreatorAppInternal initRpcService error`);
```

**关联**：
- ✅ [logger类设计思想.md](./logger类设计思想.md)
- ✅ 函数重载
- ✅ 链式调用

#### I18n 的使用

```typescript
const t = bindPrefix('public');
t('showMainWindow');
t('exitCreator', { brand: env.brand });
```

**关联**：
- ✅ 国际化机制
- ✅ bindPrefix 前缀绑定

### 8.2 进程通信的应用

#### Electron 主进程与渲染进程

```
主进程（UBCreatorApp）
    ↓
app.open('login')
    ↓
win.loadURL('login/index.html')
    ↓
【渲染进程启动】
```

**关联**：
- ✅ [学习进度追踪.md](./学习进度追踪.md) - Electron 架构部分
- ✅ 主进程管理窗口和生命周期
- ✅ 渲染进程负责 UI 渲染

#### RPC 通信

```typescript
// 主进程：启动 RPC 服务
await UBRpcClient.instance.open(this.versionDirectory, this.appName);

// 渲染进程：连接 RPC 服务
rpcClient = new UBRenderProcess(`rpc-renderer-${remoteWindow.name}`);
await rpcClient.open();
```

**关联**：
- ✅ [学习进度追踪.md](./学习进度追踪.md) - RPC 通信部分
- ✅ 双向通信
- ✅ 类型安全的远程调用

---

## 9️⃣ 下一步学习方向

### 9.1 渲染进程架构

**推荐文件**：
- [src/renderer/entry/react/index.tsx](../creator/src/renderer/entry/react/index.tsx) - React 入口
- [src/renderer/observable/flow/](../creator/src/renderer/observable/flow/) - 流程图状态
- [src/renderer/pages/home/](../creator/src/renderer/pages/home/) - 主页组件

**学习重点**：
1. React 如何挂载
2. MobX 状态管理
3. @antv/x6 流程图集成
4. 页面路由配置

### 9.2 状态管理架构

**推荐文件**：
- [src/renderer/observable/flow/](../creator/src/renderer/observable/flow/) - 流程状态
- [src/renderer/observable/project/](../creator/src/renderer/observable/project/) - 项目状态
- [src/renderer/observable/workspace/](../creator/src/renderer/observable/workspace/) - 工作区状态

**学习重点**：
1. MobX observable 定义
2. Actions 和 computed
3. 状态持久化
4. 跨组件状态共享

### 9.3 流程图编辑器

**推荐文件**：
- [src/renderer/pages/home/](../creator/src/renderer/pages/home/) - 主页
- [src/blocks/](../creator/src/blocks/) - 流程块定义
- [src/commands/](../creator/src/commands/) - 命令定义

**学习重点**：
1. @antv/x6 的集成方式
2. 节点和边的定义
3. 拖拽和连接
4. 代码生成

### 9.4 Deputy 执行引擎

**推荐文件**：
- [vendor/uibot/deputy/](../vendor/uibot/deputy/) - Deputy 系统
- [src/base/python-invoker/](../creator/src/base/python-invoker/) - Python 调用器

**学习重点**：
1. Deputy 的初始化
2. 如何执行 BotScript
3. 如何执行 Python
4. 引擎重启机制

---

## 🔟 实战建议

### 10.1 调试技巧

#### 1. 查看日志

```bash
# Creator 日志位置
# Windows: %APPDATA%\..\Local\<brand>\Creator\logs
# macOS: ~/Library/Logs/<brand>/Creator
```

#### 2. VSCode 调试配置

```json
{
    "type": "node",
    "request": "launch",
    "name": "调试 Creator 主进程",
    "runtimeExecutable": "${workspaceFolder}/creator/node_modules/.bin/electron",
    "windows": {
        "runtimeExecutable": "${workspaceFolder}/creator/node_modules/.bin/electron.cmd"
    },
    "runtimeArgs": ["."],
    "cwd": "${workspaceFolder}/creator"
}
```

#### 3. 命令行参数调试

```bash
# 以不同运行模式启动
npm run dev -- --run-mode=analyzer
npm run dev -- --run-mode=client --project-path=C:\MyProject
```

### 10.2 修改建议

#### 1. 添加新的运行模式

```typescript
// 1. 在 base/app/client/index.ts 添加类型
export type UBRunMode = 'client' | 'analyzer' | 'myMode';

// 2. 在 main/run_mode_action/ 创建 my_mode.ts
setRunModeAction('myMode', async () => {
    // 自定义启动逻辑
});

// 3. 命令行启动
npm run dev -- --run-mode=myMode
```

#### 2. 添加新页面

```typescript
// 1. 在 main/pages/ 创建 myPage.ts
export default {
    name: 'myPage',
    Construct: UBMyPageWindow,
    url: 'myPage/index.html',
    options: { /* ... */ }
};

// 2. 在 main/pages/index.ts 导出
export * from './myPage';

// 3. 使用
app.open('myPage');
```

---

## 📚 参考文档

### 已有文档
- [env类设计思想.md](./env类设计思想.md) - UBEnv 类分析
- [createProxy设计思想.md](./createProxy设计思想.md) - Proxy 机制
- [logger类设计思想.md](./logger类设计思想.md) - Logger 系统
- [Promise与WebSocket通信机制.md](./Promise与WebSocket通信机制.md) - WebSocket 通信
- [学习进度追踪.md](./学习进度追踪.md) - 完整学习路径

### 关键文件
- [creator/src/main/index.ts](../creator/src/main/index.ts) - 主进程入口
- [creator/src/base/app/client/index.ts](../creator/src/base/app/client/index.ts) - Creator 应用类
- [creator/src/main/run_mode_action/client.ts](../creator/src/main/run_mode_action/client.ts) - Client 模式
- [vendor/win-main/lib/app.ts](../vendor/win-main/lib/app.ts) - 父框架应用类
- [vendor/uibot/client/app/lib/app.ts](../vendor/uibot/client/app/lib/app.ts) - 平台适配层

---

**最后更新**: 2025-01-28
**下一步**: 学习渲染进程架构和 MobX 状态管理
