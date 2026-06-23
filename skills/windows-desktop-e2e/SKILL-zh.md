---
name: windows-desktop-e2e
description: 使用 pywinauto 和 Windows UI Automation 对 Windows 原生桌面应用（WPF、WinForms、Win32/MFC、Qt）进行 E2E 测试。
metadata:
  origin: ECC
  translated_from: en
  translated_at: 2026-06-22
---

# Windows Desktop E2E 测试

使用 **pywinauto** 基于 Windows UI Automation (UIA) 对 Windows 原生桌面应用程序进行端到端测试。涵盖 WPF、WinForms、Win32/MFC 和 Qt（5.x / 6.x）——其中 Qt 相关指导作为独立章节。

## 何时使用

- 编写或运行 Windows 原生桌面应用程序的 E2E 测试
- 从头搭建桌面 GUI 测试套件
- 诊断不稳定或失败的桌面自动化测试
- 为现有应用添加可测试性（AutomationId、可访问名称）
- 将桌面 E2E 集成到 CI/CD 流水线中（GitHub Actions `windows-latest`）

### 何时不使用

- Web 应用程序 → 使用 `e2e-testing` skill（Playwright）
- Electron / CEF / WebView2 应用 → HTML 层需要浏览器自动化，而非 UIA
- 移动应用 → 使用平台专用工具（UIAutomator、XCUITest）
- 不需要运行 GUI 的纯单元测试或集成测试

## 核心概念

所有 Windows 桌面自动化都依赖 **UI Automation (UIA)**，这是 Windows 内置的可访问性 API。每个受支持的框架都会暴露一个 UIA 元素树，Claude 可以读取并对这些元素执行操作：

```
Your test (Python)
    └── pywinauto (UIA backend)
        └── Windows UI Automation API   ← built into Windows, framework-agnostic
            └── App's UIA provider      ← each framework ships its own
                └── Running .exe
```

**各框架的 UIA 质量：**

| Framework (框架) | AutomationId | 可靠性 | 说明 |
|-----------|-------------|-------------|-------|
| WPF | 5/5 | 优秀 | `x:Name` 直接映射到 AutomationId |
| WinForms | 4/5 | 良好 | `AccessibleName` = AutomationId |
| UWP / WinUI 3 | 5/5 | 优秀 | 微软完全支持 |
| Qt 6.x | 5/5 | 优秀 | 默认启用可访问性；类名变为 `Qt6*` |
| Qt 5.15+ | 4/5 | 良好 | 改进了 Accessibility 模块 |
| Qt 5.7–5.14 | 3/5 | 一般 | 需要 `QT_ACCESSIBILITY=1`；需手动设置 objectName |
| Win32 / MFC | 3/5 | 一般 | 可访问 Control ID；常用文本匹配 |

## 安装与前置条件

```bash
# Python 3.8+, Windows only
pip install pywinauto pytest pytest-html Pillow pytest-timeout
# Optional: screen recording
# Install ffmpeg and add to PATH: https://ffmpeg.org/download.html
```

验证 UIA 是否可访问：

```python
from pywinauto import Desktop
Desktop(backend="uia").windows()  # lists all top-level windows
```

安装 **Accessibility Insights for Windows**（免费，来自微软）——这是在编写测试前检查 UIA 元素树的 DevTools 等价工具。

## 各框架的可测试性设置

**为每个交互控件赋予稳定的 AutomationId** 是您在编写测试前能做的最重要的一件事。

### WPF

```xml
<!-- XAML: x:Name becomes AutomationId automatically -->
<TextBox x:Name="usernameInput" />
<PasswordBox x:Name="passwordInput" />
<Button x:Name="btnLogin" Content="Login" />
<TextBlock x:Name="lblError" />
```

### WinForms

```csharp
// Set in designer or code
usernameInput.AccessibleName = "usernameInput";
passwordInput.AccessibleName = "passwordInput";
btnLogin.AccessibleName = "btnLogin";
lblError.AccessibleName = "lblError";
```

### Win32 / MFC

```cpp
// Control resource IDs in .rc file are exposed as AutomationId strings
// IDC_EDIT_USERNAME -> AutomationId "1001"
// Prefer SetWindowText for Name; add IAccessible for richer support
```

### Qt — 见下方专门章节

---

## Page Object 模型 (Page Object Model)

```
tests/
├── conftest.py          # app launch fixture, failure screenshot
├── pytest.ini
├── config.py
├── pages/
│   ├── __init__.py      # required for imports
│   ├── base_page.py     # locators, wait, screenshot helpers
│   ├── login_page.py
│   └── main_page.py
├── tests/
│   ├── __init__.py
│   ├── test_login.py
│   └── test_main_flow.py
└── artifacts/           # screenshots, videos, logs
```

### base_page.py

```python
import os, time
from pywinauto import Desktop
from config import ACTION_TIMEOUT, ARTIFACT_DIR

class BasePage:
    def __init__(self, window):
        self.window = window

    # --- Locators (priority order) ---

    def by_id(self, auto_id, **kw):
        """AutomationId — most stable. Use as first choice."""
        return self.window.child_window(auto_id=auto_id, **kw)

    def by_name(self, name, **kw):
        """Visible text / accessible name."""
        return self.window.child_window(title=name, **kw)

    def by_class(self, cls, index=0, **kw):
        """Control class + index — fragile, avoid if possible."""
        return self.window.child_window(class_name=cls, found_index=index, **kw)

    # --- Waits ---

    def wait_visible(self, spec, timeout=ACTION_TIMEOUT):
        spec.wait("visible", timeout=timeout)
        return spec

    def wait_gone(self, spec, timeout=ACTION_TIMEOUT):
        spec.wait_not("visible", timeout=timeout)
        return spec

    def wait_window(self, title, timeout=ACTION_TIMEOUT):
        """Wait for a new top-level window (dialogs, child windows)."""
        dlg = Desktop(backend="uia").window(title=title)
        dlg.wait("visible", timeout=timeout)
        return dlg

    def wait_until(self, fn, timeout=ACTION_TIMEOUT, interval=0.3):
        """Poll an arbitrary condition — use when UIA events are unreliable."""
        deadline = time.time() + timeout
        while time.time() < deadline:
            try:
                if fn():
                    return True
            except Exception:
                pass
            time.sleep(interval)
        raise TimeoutError(f"Condition not met within {timeout}s")

    # --- Actions ---

    def click(self, spec):
        self.wait_visible(spec)
        spec.click_input()

    def type_text(self, spec, text):
        self.wait_visible(spec)
        ctrl = spec.wrapper_object()
        try:
            ctrl.set_edit_text(text)
        except Exception as e:
            # Qt 5.x fallback: UIA Value Pattern may be incomplete
            import sys, pywinauto.keyboard as kb
            print(f"[windows-desktop-e2e] set_edit_text failed ({e}), using keyboard fallback", file=sys.stderr)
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

    # --- Artifacts ---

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

> 对于新项目，优先使用 **Tier 1 沙箱 fixture**（见下文）——它以零额外成本提供文件系统隔离。此基础 fixture 仅用于最小化/遗留设置。

```python
import os, pytest
os.environ["QT_ACCESSIBILITY"] = "1"  # Required for Qt 5.x UIA support

from pywinauto import Application
from config import APP_PATH, MAIN_WINDOW_TITLE, LAUNCH_TIMEOUT, ARTIFACT_DIR

@pytest.fixture
def app(request):
    if not APP_PATH:
        pytest.exit("APP_PATH environment variable is not set", returncode=1)
    proc = Application(backend="uia").start(APP_PATH, timeout=LAUNCH_TIMEOUT)
    win  = proc.window(title=MAIN_WINDOW_TITLE)
    win.wait("visible", timeout=LAUNCH_TIMEOUT)
    yield win
    # Screenshot on failure
    if getattr(getattr(request.node, "rep_call", None), "failed", False):
        os.makedirs(ARTIFACT_DIR, exist_ok=True)
        try:
            win.capture_as_image().save(
                os.path.join(ARTIFACT_DIR, f"FAIL_{request.node.name}.png")
            )
        except Exception:
            pass
    # Graceful exit first, force-kill as fallback
    # proc is a pywinauto Application — use wait_for_process_exit(), not wait_for_process()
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
APP_PATH          = os.environ.get("APP_PATH", "")           # set via env — no default path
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
    smoke: fast smoke tests for critical paths
    flaky: known-unstable tests
addopts = -v --tb=short --html=artifacts/report.html --self-contained-html
```

## 定位策略 (Locator Strategy)

```
AutomationId  >  Name (text)  >  ClassName + index  >  XPath
  (stable)         (readable)       (fragile)           (last resort)
```

使用 Accessibility Insights 检查 → **Properties** 面板 → 首先查找 `AutomationId`。

```python
# Inspect at runtime — paste into a REPL to explore the tree
win.print_control_identifiers()
# or narrow scope:
win.child_window(auto_id="groupBox1").print_control_identifiers()
```

## 等待模式 (Wait Patterns)

```python
# Wait for control to appear
page.wait_visible(page.by_id("statusLabel"))

# Wait for control to disappear (e.g. loading spinner)
page.wait_gone(page.by_id("spinnerOverlay"))

# Wait for a dialog to pop up
dlg = page.wait_window("Confirm Delete")

# Custom condition (e.g. text changes)
page.wait_until(lambda: page.get_text(page.by_id("lblStatus")) == "Ready")
```

**永远不要将 `time.sleep()` 作为主要的同步手段**——应使用 `wait()` 或 `wait_until()`。

## 制品管理 (Artifact Management)

```python
# Screenshot on demand
page.screenshot("after_login")

# Full-screen capture (when window is off-screen or minimised)
import pyautogui
pyautogui.screenshot("artifacts/fullscreen.png")

# Screen recording with ffmpeg (start before test, stop after)
import subprocess

def start_recording(name):
    return subprocess.Popen([
        "ffmpeg", "-f", "gdigrab", "-framerate", "10",
        "-i", "desktop", "-y", f"artifacts/videos/{name}.mp4"
    ], stdin=subprocess.PIPE, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)

def stop_recording(proc):
    proc.stdin.write(b"q"); proc.stdin.flush(); proc.wait(timeout=10)
```

## 逐步骤追踪 (Per-Step Trace)（可选加入）

默认的失败截图对于诊断不稳定测试往往信息不足。下面的逐步骤追踪**默认关闭**——仅在复现不稳定案例时启用。

### 启用

```bash
E2E_TRACE=1 pytest tests/test_login.py -v
# Include typed text in the JSONL log (DO NOT use on tests that type credentials/PII):
E2E_TRACE=1 E2E_TRACE_INCLUDE_TEXT=1 pytest ...
```

### 注入 BasePage

```python
import os, json, time
TRACE_ENABLED      = os.environ.get("E2E_TRACE") == "1"
TRACE_INCLUDE_TEXT = os.environ.get("E2E_TRACE_INCLUDE_TEXT") == "1"

class BasePage:
    _step = 0

    def _trace(self, action, spec=None, text=None):
        if not TRACE_ENABLED:
            return
        BasePage._step += 1
        idx = f"{BasePage._step:03d}"
        os.makedirs(ARTIFACT_DIR, exist_ok=True)
        try:
            self.window.capture_as_image().save(
                os.path.join(ARTIFACT_DIR, f"step_{idx}_{action}.png"))
        except Exception:
            pass  # capture failure must not break the test
        rec = {
            "ts": time.time(), "step": BasePage._step, "action": action,
            "locator": getattr(spec, "criteria", None),
            "text": text if TRACE_INCLUDE_TEXT else ("<redacted>" if text else None),
        }
        with open(os.path.join(ARTIFACT_DIR, "trace.jsonl"), "a") as f:
            f.write(json.dumps(rec) + "\n")

    def click(self, spec):
        self.wait_visible(spec); self._trace("click_before", spec)
        spec.click_input();      self._trace("click_after",  spec)

    def type_text(self, spec, text):
        self.wait_visible(spec); self._trace("type_before", spec, text)
        # ... existing set_edit_text / keyboard fallback ...
        self._trace("type_after", spec)
```

### 注意事项

- **PII / 凭据**：`type_text` 内容默认以 `<redacted>` 显示。切勿在登录或支付流程中设置 `E2E_TRACE_INCLUDE_TEXT=1`。
- **性能开销**：每次操作约 50–200ms + 每步一个 PNG 文件。不要在默认的 CI 矩阵上启用——仅在专用的不稳定复现任务中使用。
- **制品膨胀**：长流程会产生数十 MB 数据；相应调整 `retention-days`。
- **并行/重跑清理**：这个简单示例追加写入 `trace.jsonl` 并使用类级别计数器。重跑前清空制品目录，并行测试时使用每个 worker 独立的制品目录。
- **覆盖缺口**：在 `BasePage` 之外执行的操作（测试代码中的原始 `pywinauto` 调用）不会被追踪。

## 不稳定测试处理 (Flaky Test Handling)

```python
# Quarantine — equivalent to Playwright's test.fixme()
@pytest.mark.skip(reason="Flaky: animation race on slow CI. Issue #42")
def test_animated_transition(self, app): ...

# Skip in CI only
@pytest.mark.skipif(os.environ.get("CI") == "true", reason="Flaky in CI #43")
def test_heavy_load(self, app): ...
```

常见原因与修复：

| 原因 | 修复 |
|-------|-----|
| 控件未就绪 | 将 `time.sleep` 替换为 `wait_visible` |
| 窗口未聚焦 | 在交互前添加 `win.set_focus()` |
| 动画进行中 | `wait_until(lambda: not loading_indicator.exists())` |
| 对话框时机 | `wait_window(title, timeout=15)` |
| CI 显示未就绪 | 设置 `DISPLAY` 或在 CI 中使用虚拟桌面 |
| `set_edit_text` 抛出 `NotImplementedError` | UIA ValuePattern 缺失（常见于 Qt 5.x）—— `BasePage.type_text` 已回退到 `keyboard.send_keys` |
| 控件存在但 `wait_visible` 超时 | 窗口最小化或屏幕外——在等待前调用 `win.restore()` + `win.set_focus()` |

## 测试隔离与沙箱 (Test Isolation & Sandbox)

三个隔离层级——使用满足您需求的最轻量级方案。

### 第 1 层 —— 文件系统隔离（默认，始终使用）

每个测试通过 `subprocess.Popen` 和 `Application.connect()` 获得自己独立的 `APPDATA` / `LOCALAPPDATA` / `TEMP`。pytest 的 `tmp_path` fixture 自动处理清理工作。

```python
# conftest.py — replace the basic `app` fixture with this
import os, subprocess, pytest
from pywinauto import Application
from config import APP_PATH, APP_ARGS, APP_TITLE, LAUNCH_TIMEOUT, ACTION_TIMEOUT, ARTIFACT_DIR

@pytest.fixture(scope="function")
def app(request, tmp_path):
    """Fresh process + isolated user-data dirs per test."""
    if not APP_PATH:
        pytest.exit("APP_PATH not set", returncode=1)

    # Redirect all per-user storage to an isolated tmp directory
    sandbox_env = os.environ.copy()
    sandbox_env["QT_ACCESSIBILITY"]  = "1"
    sandbox_env["APPDATA"]           = str(tmp_path / "AppData" / "Roaming")
    sandbox_env["LOCALAPPDATA"]      = str(tmp_path / "AppData" / "Local")
    sandbox_env["TEMP"] = sandbox_env["TMP"] = str(tmp_path / "Temp")
    for p in (sandbox_env["APPDATA"], sandbox_env["LOCALAPPDATA"], sandbox_env["TEMP"]):
        os.makedirs(p, exist_ok=True)

    if not APP_TITLE:
        pytest.exit("APP_TITLE environment variable is not set", returncode=1)

    # shlex.split handles quoted args with spaces; plain split() breaks on them
    import shlex
    # Launch via subprocess so we can pass env; connect pywinauto by PID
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
    # tmp_path is cleaned up automatically by pytest

@pytest.hookimpl(tryfirst=True, hookwrapper=True)
def pytest_runtest_makereport(item, call):
    outcome = yield
    setattr(item, f"rep_{outcome.get_result().when}", outcome.get_result())
```

### 第 2 层 —— Windows Job Object（可选：进程生命周期管控）

将进程附加到 Job Object，以便在测试 fixture 的 job handle 被垃圾回收时**自动终止**该进程。同时防止应用生成逃脱 fixture 清理的子进程。

> **隔离范围：** Job Object 不会虚拟化文件系统访问或阻止网络流量。文件写入和网络隔离需要使用 AppContainer、Windows 防火墙规则或第 3 层（Windows Sandbox）。仅在需要进程生命周期和子进程管控时使用第 2 层。

无需额外依赖。

```python
import ctypes, ctypes.wintypes as wt

def restrict_process(pid: int):
    """
    Attach the process to a Job Object that prevents it from:
    - spawning processes outside the job (LIMIT_KILL_ON_JOB_CLOSE)
    Does NOT block network — use Windows Firewall rules for that.
    """
    JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE = 0x00002000
    # Minimal rights: SET_QUOTA (0x0100) | TERMINATE (0x0001)
    PROCESS_SET_QUOTA_AND_TERMINATE    = 0x0101

    kernel32 = ctypes.windll.kernel32
    job   = kernel32.CreateJobObjectW(None, None)
    hproc = kernel32.OpenProcess(PROCESS_SET_QUOTA_AND_TERMINATE, False, pid)

    # Correct struct layout — LimitFlags is at offset +16, not +44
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
    return job  # keep alive — job closes (kills proc) when GC'd

# After proc = subprocess.Popen(...):  job = restrict_process(proc.pid)
```

### 第 3 层 —— Windows Sandbox（CI 全操作系统隔离）

当您需要每次运行都使用干净的 Windows 镜像（无残留注册表键、无共享 GPU 状态、真正的隔离）时，在 [Windows Sandbox](https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview) 中运行**整个测试套件**。

**要求：** Windows 10/11 专业版或企业版，已启用虚拟化。

在项目根目录创建 `e2e-sandbox.wsb`：

```xml
<Configuration>
  <MappedFolders>
    <!-- App binary (read-only) -->
    <MappedFolder>
      <HostFolder>C:\path\to\your\build\Release</HostFolder>
      <SandboxFolder>C:\app</SandboxFolder>
      <ReadOnly>true</ReadOnly>
    </MappedFolder>
    <!-- Test suite (read-write for artifacts) -->
    <MappedFolder>
      <HostFolder>C:\path\to\your\e2e_test</HostFolder>
      <SandboxFolder>C:\e2e_test</SandboxFolder>
      <ReadOnly>false</ReadOnly>
    </MappedFolder>
  </MappedFolders>
  <LogonCommand>
    <!--
      Windows Sandbox starts with no Python. Install it silently first,
      then install deps and run tests. Artifacts are written back to the
      host via the MappedFolder above.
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

启动命令：`WindowsSandbox.exe e2e-sandbox.wsb`

> pywinauto 和应用都在**沙箱内部**运行（需要同一会话）。制品通过映射文件夹写回宿主机。

### 层级对比

| 层级 | 隔离范围 | 设置成本 | 可在 CI 上运行 | 使用场景 |
|------|-----------|-----------|-------------|----------|
| 1 — `tmp_path` 环境变量重定向 | 文件系统 | 零 | 始终 | 所有测试的默认方案 |
| 2 — Job Object | 进程树 | 低 | 始终 | 防止子进程逃逸 |
| 3 — Windows Sandbox | 完整操作系统 | 中 | 需要专业版/企业版镜像 | 夜间洁净室运行 |

### 防止测试挂起

添加 `pytest-timeout` 来限制单个测试的运行时间。在 `pytest.ini` 中设置 `timeout = 60` 和 `timeout_method = thread`。注意：`thread` 方法无法在 Windows 上终止 Qt 应用子进程——在 `conftest.py` 中添加 `atexit.register(lambda: [p.kill() for p in psutil.Process().children(recursive=True)])` 来清理孤儿进程。

## CI/CD 集成

```yaml
# .github/workflows/e2e-desktop.yml
name: Desktop E2E
on: [push, pull_request]

jobs:
  e2e:
    runs-on: windows-latest   # real GUI environment, no Xvfb needed
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }

      - name: Install deps
        run: pip install pywinauto pytest pytest-html Pillow

      - name: Build app
        run: cmake --build build --config Release  # adjust to your build system

      - name: Run E2E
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

## Qt 专属内容 (Qt Specific)

### 在 Qt 5.x 中启用 UIA

Qt 5.x 的可访问性在部分构建中默认是禁用的（尤其是 5.7–5.14）。在**启动之前**设置环境变量。Qt 6.x 默认启用可访问性——Qt 6 可跳过此步骤。

```python
# conftest.py — add at module top
import os
os.environ["QT_ACCESSIBILITY"] = "1"
```

或在 CI 中导出：

```yaml
env:
  QT_ACCESSIBILITY: "1"
```

### 为 Qt Widgets 添加稳定标识符

```cpp
// Preferred: both objectName and accessibleName
void setTestId(QWidget* w, const char* id) {
    w->setObjectName(id);
    w->setAccessibleName(id);  // becomes UIA Name property
}

// In your dialog constructor:
setTestId(ui->usernameEdit, "usernameInput");
setTestId(ui->passwordEdit, "passwordInput");
setTestId(ui->loginButton,  "btnLogin");
setTestId(ui->errorLabel,   "lblError");
```

将所有 ID 集中在一个头文件中，以避免拼写错误：

```cpp
// test_ids.h
#define TID_USERNAME   "usernameInput"
#define TID_PASSWORD   "passwordInput"
#define TID_BTN_LOGIN  "btnLogin"
#define TID_LBL_ERROR  "lblError"
```

### Qt 特有怪癖 (Qt-Specific Quirks)

**QComboBox** —— 下拉菜单是一个独立的顶层窗口：

```python
from pywinauto import Desktop

def select_combo_item(page, combo_spec, item_text):
    page.click(combo_spec)
    # Dropdown appears as a new root-level window
    # class_name varies by Qt version — verify with Accessibility Insights
    # Qt 5.x: "Qt5QWindowIcon"  |  Qt 6.x: "Qt6QWindowIcon" — verify with Accessibility Insights
    popup = Desktop(backend="uia").window(class_name_re="Qt[56]QWindowIcon")
    popup.wait("visible", timeout=5)
    popup.child_window(title=item_text).click_input()
```

**QMessageBox / QDialog** —— 同样是独立的顶层窗口：

```python
dlg = page.wait_window("Confirm")          # wait for dialog title
dlg.child_window(title="OK").click_input() # click button inside it
```

**QTableWidget / QTableView** —— 行/单元格访问：

```python
table = page.by_id("tblUsers").wrapper_object()
cell  = table.cell(row=0, column=1)
print(cell.window_text())
```

**自绘控件**（仅使用 `paintEvent`、`QGraphicsView`、`QOpenGLWidget`）—— UIA 无法看到其内部结构。请使用下面的回退方案。

## 回退方案：截图模式 (Screenshot Mode)

当控件无法通过 UIA 访问时（自绘控件、第三方控件、游戏引擎）：

```bash
pip install pyautogui Pillow opencv-python
```

```python
import pyautogui, cv2, numpy as np
from PIL import Image

def find_image_on_screen(template_path, confidence=0.85):
    """Locate a template image on screen. Returns (x, y) center or None."""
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
        raise RuntimeError(f"Image not found on screen: {template_path}")
    pyautogui.click(*pos)
```

### DPI / 缩放规则（仅截图模式）

截图匹配对 Windows 显示缩放（100% / 125% / 150%）极其敏感。三条硬性规则：

1. **在与目标机器相同的缩放比例下截取模板。** 不要试图用 `PIL.Image.resize` 来挽救不匹配——`cv2.matchTemplate` 对重采样伪影非常敏感。
2. **固定 CI 的显示缩放。** 在 `windows-latest` 上，添加类似 `Set-DisplayResolution 1920 1080 -Force` 的步骤，并禁用每显示器 DPI 缩放，以便截图尺寸是可复现的。
3. **在每件制品旁记录缩放比例。** 截图时，将 `GetDpiForWindow(hwnd) / 96` 写入 `artifacts/<test>/metadata.json`——事后分析将变得明确而无需猜测。

> 进程级 DPI 感知（`SetProcessDpiAwarenessContext`）**在测试应用为 Qt 应用时可能与 Qt 自身的 DPI 处理冲突**。优先使用"相同缩放模板 + CI 固定"方案，而非在 fixture 中切换全局 DPI 模式。

### 调试匹配置信度 (Debugging Match Confidence)

在调整 `confidence` 阈值时，唯一合理的工作方式是**查看**匹配落在哪里。下面的辅助函数仅用于诊断——不要从测试代码中调用它。

```python
def debug_match(template_path, out="artifacts/match_debug.png", confidence=0.85):
    """Diagnosis-only. Draw the best-match rectangle + score back on the current screen.

    NOT for production tests — use when calibrating confidence or chasing false matches.
    """
    import os, cv2, pyautogui, numpy as np
    screen = np.array(pyautogui.screenshot())[:, :, ::-1]
    tpl    = cv2.imread(template_path)
    if tpl is None:
        raise RuntimeError(f"Template unreadable: {template_path}")
    res    = cv2.matchTemplate(screen, tpl, cv2.TM_CCOEFF_NORMED)
    _, mv, _, ml = cv2.minMaxLoc(res)
    h, w   = tpl.shape[:2]
    colour = (0, 255, 0) if mv >= confidence else (0, 0, 255)  # green pass / red fail
    cv2.rectangle(screen, ml, (ml[0]+w, ml[1]+h), colour, 2)
    cv2.putText(screen, f"score={mv:.3f} thr={confidence}",
                (ml[0], max(20, ml[1]-6)),
                cv2.FONT_HERSHEY_SIMPLEX, 0.7, colour, 2)
    os.makedirs(os.path.dirname(out) or ".", exist_ok=True)
    cv2.imwrite(out, screen)
    return mv
```

**谨慎使用**——图像匹配会在 DPI 变化、主题切换和部分遮挡时失效。始终优先尝试 UIA；仅在确实无法通过 UIA 访问控件时回退到截图。

## 反模式 (Anti-Patterns)

```python
# BAD: fixed sleep
time.sleep(3)
page.click(page.by_id("btnSubmit"))

# GOOD: condition wait
page.wait_visible(page.by_id("btnSubmit"))
page.click(page.by_id("btnSubmit"))
```

```python
# BAD: brittle class+index locator as primary strategy
page.by_class("Edit", index=2).type_keys("hello")

# GOOD: AutomationId
page.by_id("usernameInput").set_edit_text("hello")
```

```python
# BAD: assert on pixel coordinates
assert btn.rectangle().left == 120

# GOOD: assert on content / state
assert page.get_text(page.by_id("lblStatus")) == "Logged in"
assert page.by_id("btnLogout").is_enabled()
```

```python
# BAD: share app instance across all tests (state leaks)
@pytest.fixture(scope="session")
def app(): ...

# GOOD: fresh process per test (or per class at most)
@pytest.fixture(scope="function")
def app(): ...
```

## 运行测试

```bash
# All tests
pytest tests/ -v

# Smoke only
pytest tests/ -m smoke -v

# Specific file
pytest tests/test_login.py -v

# With custom app path
APP_PATH="C:\build\Release\MyApp.exe" APP_TITLE="MyApp" pytest tests/ -v

# Detect flaky tests (repeat each 5 times)
pip install pytest-repeat
pytest tests/test_login.py --count=5 -v
```

## 相关技能 (Related Skills)

- `e2e-testing` — Web 应用的 Playwright E2E 测试
- `cpp-testing` — 使用 GoogleTest 进行 C++ 单元/集成测试
- `cpp-coding-standards` — C++ 代码风格和模式
