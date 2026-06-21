---
name: windows-desktop-e2e
description: 使用 pywinauto 和 Windows UI Automation 对 Windows 原生桌面应用（WPF、WinForms、Win32/MFC、Qt）进行 E2E 测试。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Windows 桌面 E2E 测试

**pywinauto** 与 Windows UI Automation（UIA）结合使用的 Windows 原生桌面应用程序端到端测试。涵盖 WPF、WinForms、Win32/MFC、Qt（5.x / 6.x），Qt 特定指南将作为单独章节提供。

## 何时激活

- 编写或运行 Windows 原生桌面应用程序的端到端测试时
- 从零开始设置桌面 GUI 测试套件时
- 诊断不稳定或失败的桌面自动化测试时
- 为现有应用添加可测试性（AutomationId、可访问名称）时
- 将桌面端到端测试集成到 CI/CD 流水线（GitHub Actions `windows-latest`）时

### 何时不使用

- Web 应用程序 → 使用 `e2e-testing` 技能（Playwright）
- Electron / CEF / WebView2 应用 → HTML 层需要浏览器自动化而非 UIA
- 移动应用 → 使用平台特定工具（UIAutomator、XCUITest）
- 不需要运行中 GUI 的纯单元或集成测试

## 核心概念

所有 Windows 桌面自动化都依赖于 **UI Automation（UIA）**，这是 Windows 内置的无障碍 API。所有受支持的框架都会公开一个可读取和操作的 UIA 元素树：

```
测试（Python）
    └── pywinauto（UIA 后端）
        └── Windows UI Automation API   ← Windows 内置，与框架无关
            └── 应用的 UIA 提供者          ← 各框架自行实现
                └── 正在运行的 .exe
```

**各框架的 UIA 质量：**

| 框架 | AutomationId | 可靠性 | 备注 |
|-----------|-------------|-------------|-------|
| WPF | 5/5 | 优秀 | `x:Name` 直接映射为 AutomationId |
| WinForms | 4/5 | 良好 | `AccessibleName` = AutomationId |
| UWP / WinUI 3 | 5/5 | 优秀 | Microsoft 完全支持 |
| Qt 6.x | 5/5 | 优秀 | 默认启用无障碍功能；类名已改为 `Qt6*` |
| Qt 5.15+ | 4/5 | 良好 | Accessibility 模块已改进 |
| Qt 5.7–5.14 | 3/5 | 一般 | 需要 `QT_ACCESSIBILITY=1`；objectName 需手动设置 |
| Win32 / MFC | 3/5 | 一般 | 可访问控件 ID；通常使用文本匹配 |

## 设置与前提条件

```bash
# Python 3.8+，仅限 Windows
pip install pywinauto pytest pytest-html Pillow pytest-timeout
# 可选：屏幕录制
# 安装 ffmpeg 并添加到 PATH：https://ffmpeg.org/download.html
```

确认 UIA 是否可访问：

```python
from pywinauto import Desktop
Desktop(backend="uia").windows()  # 列出所有顶级窗口
```

请安装 **Accessibility Insights for Windows**（Microsoft 提供，免费）— 它是在编写测试前检查 UIA 元素树的 DevTools 等效工具。

## 可测试性设置（按框架）

在编写测试之前，**为所有交互式控件设置稳定的 AutomationId** 是最有效的做法。

### WPF

```xml
<!-- XAML: x:Name 自动成为 AutomationId -->
<TextBox x:Name="usernameInput" />
<PasswordBox x:Name="passwordInput" />
<Button x:Name="btnLogin" Content="Login" />
<TextBlock x:Name="lblError" />
```

### WinForms

```csharp
// 在设计器或代码中设置
usernameInput.AccessibleName = "usernameInput";
passwordInput.AccessibleName = "passwordInput";
btnLogin.AccessibleName = "btnLogin";
lblError.AccessibleName = "lblError";
```

### Win32 / MFC

```cpp
// .rc 文件中的控件资源 ID 会作为 AutomationId 字符串公开
// IDC_EDIT_USERNAME -> AutomationId "1001"
// 优先使用 SetWindowText 设置名称；要获得更丰富的支持，请添加 IAccessible
```

### Qt — 请参阅以下专用章节

---

## 页面对象模型

```
tests/
├── conftest.py          # 应用启动夹具、失败时截图
├── pytest.ini
├── config.py
├── pages/
│   ├── __init__.py      # 导入必需
│   ├── base_page.py     # 定位器、等待、截图辅助方法
│   ├── login_page.py
│   └── main_page.py
├── tests/
│   ├── __init__.py
│   ├── test_login.py
│   └── test_main_flow.py
└── artifacts/           # 截图、视频、日志
```

### base_page.py

```python
import os, time
from pywinauto import Desktop
from config import ACTION_TIMEOUT, ARTIFACT_DIR

class BasePage:
    def __init__(self, window):
        self.window = window

    # --- 定位器（按优先级排序）---

    def by_id(self, auto_id, **kw):
        """AutomationId — 最稳定。作为首选使用。"""
        return self.window.child_window(auto_id=auto_id, **kw)

    def by_name(self, name, **kw):
        """显示文本 / 可访问名称。"""
        return self.window.child_window(title=name, **kw)

    def by_class(self, cls, index=0, **kw):
        """控件类 + 索引 — 脆弱，尽可能避免。"""
        return self.window.child_window(class_name=cls, found_index=index, **kw)

    # --- 等待 ---

    def wait_visible(self, spec, timeout=ACTION_TIMEOUT):
        spec.wait("visible", timeout=timeout)
        return spec

    def wait_gone(self, spec, timeout=ACTION_TIMEOUT):
        spec.wait_not("visible", timeout=timeout)
        return spec

    def wait_window(self, title, timeout=ACTION_TIMEOUT):
        """等待新的顶级窗口（对话框、子窗口）。"""
        dlg = Desktop(backend="uia").window(title=title)
        dlg.wait("visible", timeout=timeout)
        return dlg

    def wait_until(self, fn, timeout=ACTION_TIMEOUT, interval=0.3):
        """轮询任意条件 — 在 UIA 事件不可靠时使用。"""
        deadline = time.time() + timeout
        while time.time() < deadline:
            try:
                if fn():
                    return True
            except Exception:
                pass
            time.sleep(interval)
        raise TimeoutError(f"条件在{timeout}秒内未满足")

    # --- 操作 ---

    def click(self, spec):
        self.wait_visible(spec)
        spec.click_input()

    def type_text(self, spec, text):
        self.wait_visible(spec)
        ctrl = spec.wrapper_object()
        try:
            ctrl.set_edit_text(text)
        except Exception as e:
            # Qt 5.x 回退：UIA Value Pattern 可能不完整
            import sys, pywinauto.keyboard as kb
            print(f"[windows-desktop-e2e] set_edit_text 失败 ({e})，使用键盘回退", file=sys.stderr)
            ctrl.click_input()
            kb.send_keys("^a")
            kb.send_keys(text, with_spaces=True)

    def get_text(self, spec):
        ctrl = spec.wrapper_object()
        for attr in ("window_text", "get_value"):
            try:
                v = getattr(ctrl, attr)()
                if v:
                    return v
            except Exception:
                pass
        return ""

    # --- 工件 ---

    def screenshot(self, name):
        os.makedirs(ARTIFACT_DIR, exist_ok=True)
        path = os.path.join(ARTIFACT_DIR, f"{name}.png")
        self.window.capture_as_image().save(path)
        return path
```

### login_page.py

```python
from pages.base_page import BasePage

class LoginPage(BasePage):
    @property
    def username(self): return self.by_id("usernameInput")

    @property
    def password(self): return self.by_id("passwordInput")

    @property
    def btn_login(self): return self.by_id("btnLogin")

    @property
    def error_label(self): return self.by_id("lblError")

    def login(self, user, pwd):
        self.type_text(self.username, user)
        self.type_text(self.password, pwd)
        self.click(self.btn_login)

    def login_ok(self, user, pwd, main_title="Main Window"):
        self.login(user, pwd)
        return self.wait_window(main_title)

    def login_fail(self, user, pwd):
        self.login(user, pwd)
        self.wait_visible(self.error_label)
        return self.get_text(self.error_label)
```

### conftest.py

> 在新项目中，请优先使用 **Tier 1 沙箱夹具**（见下文）— 零额外成本即可获得文件系统隔离。此基本夹具仅适用于最小化/遗留设置。

```python
import os, pytest
os.environ["QT_ACCESSIBILITY"] = "1"  # Qt 5.x UIA 支持所需

from pywinauto import Application
from config import APP_PATH, MAIN_WINDOW_TITLE, LAUNCH_TIMEOUT, ARTIFACT_DIR

@pytest.fixture
def app(request):
    if not APP_PATH:
        pytest.exit("未设置 APP_PATH 环境变量", returncode=1)
    proc = Application(backend="uia").start(APP_PATH, timeout=LAUNCH_TIMEOUT)
    win  = proc.window(title=MAIN_WINDOW_TITLE)
    win.wait("visible", timeout=LAUNCH_TIMEOUT)
    yield win
    # 失败时截图
    if getattr(getattr(request.node, "rep_call", None), "failed", False):
        os.makedirs(ARTIFACT_DIR, exist_ok=True)
        try:
            win.capture_as_image().save(
                os.path.join(ARTIFACT_DIR, f"FAIL_{request.node.name}.png")
            )
        except Exception:
            pass
    # 尝试优雅退出，强制终止作为回退
    # proc 是 pywinauto Application — 使用 wait_for_process_exit() 而非 wait_for_process()
    try:
        win.close()
        proc.wait_for_process_exit(timeout=5)
    except Exception:
        proc.kill()

@pytest.hookimpl(tryfirst=True, hookwrapper=True)
def pytest_runtest_makereport(item, call):
    outcome = yield
    setattr(item, f"rep_{outcome.get_result().when}", outcome.get_result())
```

### config.py

```python
import os
APP_PATH          = os.environ.get("APP_PATH", "")           # 由环境变量设置 — 无默认路径
MAIN_WINDOW_TITLE = os.environ.get("APP_TITLE", "")
LAUNCH_TIMEOUT    = int(os.environ.get("LAUNCH_TIMEOUT", "15"))
ACTION_TIMEOUT    = int(os.environ.get("ACTION_TIMEOUT", "10"))
ARTIFACT_DIR      = os.path.join(os.path.dirname(__file__), "artifacts")
```

### pytest.ini

```ini
[pytest]
testpaths = tests
markers =
    smoke: 关键路径的快速冒烟测试
    flaky: 已知不稳定的测试
addopts = -v --tb=short --html=artifacts/report.html --self-contained-html
```

## 定位器策略

```
AutomationId  >  Name（文本）  >  ClassName + 索引  >  XPath
  （稳定）         （可读）            （脆弱）                   （最后手段）
```

Accessibility Insights → 在 **Properties** 窗格中检查 → 首先确认 `AutomationId`。

```python
# 运行时检查 — 粘贴到 REPL 中探索树结构
win.print_control_identifiers()
# 或缩小范围：
win.child_window(auto_id="groupBox1").print_control_identifiers()
```

## 等待模式

```python
# 等待控件显示
page.wait_visible(page.by_id("statusLabel"))

# 等待控件消失（如加载旋转器）
page.wait_gone(page.by_id("spinnerOverlay"))

# 等待对话框显示
dlg = page.wait_window("Confirm Delete")

# 自定义条件（如文本变化）
page.wait_until(lambda: page.get_text(page.by_id("lblStatus")) == "Ready")
```

**不要将 `time.sleep()` 作为主要同步手段** — 请使用 `wait()` 或 `wait_until()`。

## 工件管理

```python
# 按需截图
page.screenshot("after_login")

# 全屏捕获（窗口在屏幕外或最小化时）
import pyautogui
pyautogui.screenshot("artifacts/fullscreen.png")

# 使用 ffmpeg 进行屏幕录制（测试前开始，测试后停止）
import subprocess

def start_recording(name):
    return subprocess.Popen([
        "ffmpeg", "-f", "gdigrab", "-framerate", "10",
        "-i", "desktop", "-y", f"artifacts/videos/{name}.mp4"
    ], stdin=subprocess.PIPE, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)

def stop_recording(proc):
    proc.stdin.write(b"q"); proc.stdin.flush(); proc.wait(timeout=10)
```

## 处理不稳定测试

```python
# 隔离 — 相当于 Playwright 的 test.fixme
@pytest.mark.skip(reason="不稳定：CI 慢速环境下的动画竞态。Issue #42")
def test_animated_transition(self, app): ...

# 仅在 CI 中跳过
@pytest.mark.skipif(os.environ.get("CI") == "true", reason="CI 中不稳定 #43")
def test_heavy_load(self, app): ...
```

常见原因与修复：

| 原因 | 修复 |
|-------|-----|
| 控件未准备好 | 将 `time.sleep` 替换为 `wait_visible` |
| 窗口未获得焦点 | 在交互前添加 `win.set_focus()` |
| 动画进行中 | `wait_until(lambda: not loading_indicator.exists())` |
| 对话框时机问题 | `wait_window(title, timeout=15)` |
| CI 环境显示器未就绪 | 设置 `DISPLAY` 或在 CI 中使用虚拟桌面 |

## 测试隔离与沙箱

三个隔离层级 — 请使用满足需求的最轻量级层级。

### Tier 1 — 文件系统隔离（默认，始终使用）

每个测试通过 `subprocess.Popen` 和 `Application.connect()` 获取自己独立的 `APPDATA` / `LOCALAPPDATA` / `TEMP`。pytest 的 `tmp_path` 夹具会自动处理清理工作。

```python
# conftest.py — 用此替换基本的 `app` 夹具
import os, subprocess, pytest
from pywinauto import Application
from config import APP_PATH, APP_ARGS, APP_TITLE, LAUNCH_TIMEOUT, ACTION_TIMEOUT, ARTIFACT_DIR

@pytest.fixture(scope="function")
def app(request, tmp_path):
    """每个测试使用新进程 + 隔离的用户数据目录。"""
    if not APP_PATH:
        pytest.exit("未设置 APP_PATH", returncode=1)

    # 将所有用户存储重定向到隔离的 tmp 目录
    sandbox_env = os.environ.copy()
    sandbox_env["QT_ACCESSIBILITY"]  = "1"
    sandbox_env["APPDATA"]           = str(tmp_path / "AppData" / "Roaming")
    sandbox_env["LOCALAPPDATA"]      = str(tmp_path / "AppData" / "Local")
    sandbox_env["TEMP"] = sandbox_env["TMP"] = str(tmp_path / "Temp")
    for p in (sandbox_env["APPDATA"], sandbox_env["LOCALAPPDATA"], sandbox_env["TEMP"]):
        os.makedirs(p, exist_ok=True)

    if not APP_TITLE:
        pytest.exit("未设置 APP_TITLE 环境变量", returncode=1)

    # shlex.split 处理带空格的引号参数；plain split() 会出错
    import shlex
    # 通过 subprocess 启动并传递环境变量；通过 PID 连接 pywinauto
    proc = subprocess.Popen(
        [APP_PATH] + shlex.split(APP_ARGS),
        env=sandbox_env,
    )
    pw_app = Application(backend="uia").connect(process=proc.pid, timeout=LAUNCH_TIMEOUT)
    win    = pw_app.window(title=APP_TITLE)
    win.wait("visible", timeout=LAUNCH_TIMEOUT)
    yield win

    if getattr(getattr(request.node, "rep_call", None), "failed", False):
        os.makedirs(ARTIFACT_DIR, exist_ok=True)
        try:
            win.capture_as_image().save(
                os.path.join(ARTIFACT_DIR, f"FAIL_{request.node.name}.png")
            )
        except Exception:
            pass
    try:
        win.close()
        proc.wait(timeout=5)
    except Exception:
        proc.kill()
    # tmp_path 由 pytest 自动清理

@pytest.hookimpl(tryfirst=True, hookwrapper=True)
def pytest_runtest_makereport(item, call):
    outcome = yield
    setattr(item, f"rep_{outcome.get_result().when}", outcome.get_result())
```

### Tier 2 — Windows 作业对象（可选：进程生命周期管控）

将进程附加到作业对象，当测试夹具的作业句柄被 GC 时**自动终止**进程。还可防止生成脱离夹具清理的子进程。

> **隔离范围：** 作业对象不做文件系统访问虚拟化或
> 网络流量阻止。文件写入和网络隔离需要
> AppContainer、Windows 防火墙规则或 Tier 3（Windows 沙箱）。
> Tier 2 仅用于进程生命周期和子进程管控。

无需额外依赖。

```python
import ctypes, ctypes.wintypes as wt

def restrict_process(pid: int):
    """
    将进程附加到作业对象以防止：
    - 在作业外生成进程（LIMIT_KILL_ON_JOB_CLOSE）
    不阻止网络 — 请使用 Windows 防火墙规则。
    """
    JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE = 0x00002000
    # 最小权限：SET_QUOTA (0x0100) | TERMINATE (0x0001)
    PROCESS_SET_QUOTA_AND_TERMINATE    = 0x0101

    kernel32 = ctypes.windll.kernel32
    job   = kernel32.CreateJobObjectW(None, None)
    hproc = kernel32.OpenProcess(PROCESS_SET_QUOTA_AND_TERMINATE, False, pid)

    # 正确的结构体布局 — LimitFlags 在偏移 +16 处（而非 +44）
    class JOBOBJECT_BASIC_LIMIT_INFORMATION(ctypes.Structure):
        _fields_ = [
            ("PerProcessUserTimeLimit", wt.LARGE_INTEGER),
            ("PerJobUserTimeLimit",     wt.LARGE_INTEGER),
            ("LimitFlags",             wt.DWORD),
            ("MinimumWorkingSetSize",   ctypes.c_size_t),
            ("MaximumWorkingSetSize",   ctypes.c_size_t),
            ("ActiveProcessLimit",      wt.DWORD),
            ("Affinity",               ctypes.c_size_t),
            ("PriorityClass",          wt.DWORD),
            ("SchedulingClass",        wt.DWORD),
        ]

    info = JOBOBJECT_BASIC_LIMIT_INFORMATION()
    info.LimitFlags = JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE
    ok = kernel32.SetInformationJobObject(job, 2, ctypes.byref(info), ctypes.sizeof(info))
    if not ok:
        raise ctypes.WinError()
    kernel32.AssignProcessToJobObject(job, hproc)
    kernel32.CloseHandle(hproc)
    return job  # 保持存活 — 作业关闭时（GC 时）进程终止

# proc = subprocess.Popen(...) 之后：  job = restrict_process(proc.pid)
```

### Tier 3 — Windows 沙箱（CI 完全 OS 隔离）

当每次运行都需要干净的 Windows 映像（无残留注册表键、无共享 GPU 状态、真正隔离）时，可在 [Windows 沙箱](https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview)内运行**整个测试套件**。

**要求：** Windows 10/11 Pro 或企业版，已启用虚拟化。

在项目根目录创建 `e2e-sandbox.wsb`：

```xml
<Configuration>
  <MappedFolders>
    <!-- 应用二进制文件（只读） -->
    <MappedFolder>
      <HostFolder>C:\path\to\your\build\Release</HostFolder>
      <SandboxFolder>C:\app</SandboxFolder>
      <ReadOnly>true</ReadOnly>
    </MappedFolder>
    <!-- 测试套件（为工件可读可写） -->
    <MappedFolder>
      <HostFolder>C:\path\to\your\e2e_test</HostFolder>
      <SandboxFolder>C:\e2e_test</SandboxFolder>
      <ReadOnly>false</ReadOnly>
    </MappedFolder>
  </MappedFolders>
  <LogonCommand>
    <!--
      Windows 沙箱默认没有 Python。先静默安装，
      然后安装依赖并运行测试。工件通过
      上述 MappedFolder 写回主机。
    -->
    <Command>powershell -Command "
      winget install --id Python.Python.3.11 --silent --accept-package-agreements;
      $env:PATH += ';' + $env:LOCALAPPDATA + '\Programs\Python\Python311\Scripts';
      cd C:\e2e_test;
      pip install -r requirements.txt;
      pytest tests\ -v
    "</Command>
  </LogonCommand>
</Configuration>
```

启动：`WindowsSandbox.exe e2e-sandbox.wsb`

> pywinauto 和应用程序都在沙箱**内**运行（需要同一会话）。
> 工件通过映射的文件夹写回主机。

### 层级比较

| 层级 | 隔离范围 | 设置成本 | CI 中工作 | 使用时机 |
|------|-----------|-----------|-------------|----------|
| 1 — `tmp_path` 环境重定向 | 文件系统 | 零 | 始终 | 所有测试的默认值 |
| 2 — 作业对象 | 进程树 | 低 | 始终 | 防止子进程逃逸 |
| 3 — Windows 沙箱 | 完全 OS | 中 | 需要 Pro/Enterprise 映像 | 定期洁净室运行 |

### 防止测试挂起

添加 `pytest-timeout` 为单个测试设置上限。在 `pytest.ini` 中设置 `timeout = 60` 和 `timeout_method = thread`。注意：`thread` 方法在 Windows 上无法终止 Qt 应用的子进程 — 请在 `conftest.py` 中添加 `atexit.register(lambda: [p.kill() for p in psutil.Process().children(recursive=True)])` 来清理孤儿进程。

## CI/CD 集成

```yaml
# .github/workflows/e2e-desktop.yml
name: Desktop E2E
on: [push, pull_request]

jobs:
  e2e:
    runs-on: windows-latest   # 真实 GUI 环境，无需 Xvfb
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }

      - name: 安装依赖
        run: pip install pywinauto pytest pytest-html Pillow

      - name: 构建应用
        run: cmake --build build --config Release  # 根据构建系统调整

      - name: 运行 E2E
        env:
          APP_PATH: ${{ github.workspace }}\build\Release\MyApp.exe
          APP_TITLE: "My Application"
          CI: "true"
        run: pytest tests/ --html=artifacts/report.html --self-contained-html --junitxml=artifacts/results.xml -v

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: e2e-artifacts
          path: artifacts/
          retention-days: 14
```

## Qt 相关内容

### 在 Qt 5.x 中启用 UIA

Qt 5.x 的无障碍功能在部分构建（尤其是 5.7 到 5.14）中默认是禁用的。请在启动前设置环境变量。Qt 6.x 默认启用无障碍功能 — Qt 6 可跳过此步骤。

```python
# conftest.py — 添加到模块顶部
import os
os.environ["QT_ACCESSIBILITY"] = "1"
```

或在 CI 中导出：

```yaml
env:
  QT_ACCESSIBILITY: "1"
```

### 为 Qt 控件添加稳定标识符

```cpp
// 优先：同时设置 objectName 和 accessibleName
void setTestId(QWidget* w, const char* id) {
    w->setObjectName(id);
    w->setAccessibleName(id);  // 将成为 UIA Name 属性
}

// 在对话框构造函数中：
setTestId(ui->usernameEdit, "usernameInput");
setTestId(ui->passwordEdit, "passwordInput");
setTestId(ui->loginButton,  "btnLogin");
setTestId(ui->errorLabel,   "lblError");
```

为避免拼写错误，将所有 ID 集中到头文件中：

```cpp
// test_ids.h
#define TID_USERNAME   "usernameInput"
#define TID_PASSWORD   "passwordInput"
#define TID_BTN_LOGIN  "btnLogin"
#define TID_LBL_ERROR  "lblError"
```

### Qt 特定注意事项

**QComboBox** — 下拉菜单是独立的顶级窗口：

```python
from pywinauto import Desktop

def select_combo_item(page, combo_spec, item_text):
    page.click(combo_spec)
    # 下拉菜单显示为新的根级窗口
    # class_name 因 Qt 版本而异 — 使用 Accessibility Insights 确认
    # Qt 5.x: "Qt5QWindowIcon"  |  Qt 6.x: "Qt6QWindowIcon" — 使用 Accessibility Insights 确认
    popup = Desktop(backend="uia").window(class_name_re="Qt[56]QWindowIcon")
    popup.wait("visible", timeout=5)
    popup.child_window(title=item_text).click_input()
```

**QMessageBox / QDialog** — 同样是独立的顶级窗口：

```python
dlg = page.wait_window("Confirm")          # 等待对话框标题
dlg.child_window(title="OK").click_input() # 点击内部按钮
```

**QTableWidget / QTableView** — 行/单元格访问：

```python
table = page.by_id("tblUsers").wrapper_object()
cell  = table.cell(row=0, column=1)
print(cell.window_text())
```

**自绘控件**（仅 `paintEvent`、`QGraphicsView`、`QOpenGLWidget`）— UIA 无法探查内部。请使用以下回退方案。

## 回退方案：截图模式

当控件无法通过 UIA 访问时（自绘控件、第三方控件、游戏引擎）：

```bash
pip install pyautogui Pillow opencv-python
```

```python
import pyautogui, cv2, numpy as np
from PIL import Image

def find_image_on_screen(template_path, confidence=0.85):
    """在屏幕上查找模板图像。返回中心坐标 (x, y) 或 None。"""
    screen   = np.array(pyautogui.screenshot())
    template = np.array(Image.open(template_path))
    result   = cv2.matchTemplate(
        cv2.cvtColor(screen, cv2.COLOR_RGB2BGR),
        cv2.cvtColor(template, cv2.COLOR_RGB2BGR),
        cv2.TM_CCOEFF_NORMED,
    )
    _, max_val, _, max_loc = cv2.minMaxLoc(result)
    if max_val >= confidence:
        h, w = template.shape[:2]
        return max_loc[0] + w // 2, max_loc[1] + h // 2
    return None

def click_image(template_path, confidence=0.85):
    pos = find_image_on_screen(template_path, confidence)
    if pos is None:
        raise RuntimeError(f"屏幕上未找到图像：{template_path}")
    pyautogui.click(*pos)
```

**谨慎使用** — 图像匹配在 DPI 变更、主题切换、部分遮挡时会失效。始终优先尝试 UIA，仅在真正无法访问的控件上回退到截图。

## 反模式

```python
# 错误：固定 sleep
time.sleep(3)
page.click(page.by_id("btnSubmit"))

# 正确：条件等待
page.wait_visible(page.by_id("btnSubmit"))
page.click(page.by_id("btnSubmit"))
```

```python
# 错误：以脆弱的类+索引定位器作为主要策略
page.by_class("Edit", index=2).type_keys("hello")

# 正确：AutomationId
page.by_id("usernameInput").set_edit_text("hello")
```

```python
# 错误：基于像素坐标断言
assert btn.rectangle().left == 120

# 正确：基于内容/状态断言
assert page.get_text(page.by_id("lblStatus")) == "Logged in"
assert page.by_id("btnLogout").is_enabled()
```

```python
# 错误：所有测试共享应用实例（状态泄漏）
@pytest.fixture(scope="session")
def app(): ...

# 正确：每个测试使用新进程（或最多每个类）
@pytest.fixture(scope="function")
def app(): ...
```

## 运行测试

```bash
# 全部测试
pytest tests/ -v

# 仅冒烟测试
pytest tests/ -m smoke -v

# 特定文件
pytest tests/test_login.py -v

# 使用自定义应用路径运行
APP_PATH="C:\build\Release\MyApp.exe" APP_TITLE="MyApp" pytest tests/ -v

# 检测不稳定测试（每个测试重复 5 次）
pip install pytest-repeat
pytest tests/test_login.py --count=5 -v
```

## 相关技能

- `e2e-testing` — Web 应用程序的 Playwright E2E 测试
- `cpp-testing` — 使用 GoogleTest 的 C++ 单元/集成测试
- `cpp-coding-standards` — C++ 代码风格与模式
