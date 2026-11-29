# 运行时观测：禁止盲猜 Runtime Observation V1.1

> 本文件是 `CONSTITUTION.zh-CN.md` 的细则之一，被其第 11 节引用。
> 回答一个问题：**怎么判断「它现在到底是什么状态」，而不是推断。**
>
> v1.1 补入手机侧首选通道 mobile-mcp（结构化元素树），此前只有 adb/Frida 手工命令。

## 0 铁律

**任何关于「它现在是什么状态 / 它跑起来会怎样」的断言，必须有观测证据。没有观测到的，写【未验证】。**

这条覆盖所有平台：桌面 GUI、浏览器、iOS、Android、CLI、服务端。**没有"手机上不好观测所以推断一下"这种豁免。**

盲猜的典型形态（每一条都真实发生过）：

| 形态 | 为什么是猜 |
|---|---|
| 「这个按钮应该能点」 | 没点过 |
| 「热更新应该生效了」 | 没核对版本号或构建时间 |
| 「手机上跑通了」 | 没有截图、没有 logcat、没有 uiautomator 结构 |
| 「dev 动态调试已经接上」 | 没 attach 过进程，没看到断点或日志流 |
| 「布局在手机上看着没问题」 | 只看了模拟器桌面尺寸，没在目标机型/真机上渲染 |
| 「接口返回正常」 | 只看了 HTTP 200，没校验 body 字段 |

## 1 四条观测通道

### A0 手机首选：mobile-mcp（Agent 原生，Android + iOS 共用，36 工具）

**这是手机侧的第一选择，不要一上来就手敲 adb。** 它返回结构化元素树，不是让你看截图猜坐标。

```bash
mcp-server-mobile          # 全局二进制 ~/.npm-global/bin/mcp-server-mobile
mobilecli                  # 底座，单独也可用：mobilecli devices / mobilecli apps
```

Hermes 已注册为 MCP server `mobile-mcp`（`~/.hermes/config.yaml`，command 必须是全局的 `mcp-server-mobile`，用 `npx` 会找不到 mobilecli）。18 个客户端也已写入。

核心工具：

| 工具 | 用途 |
|---|---|
| `mobile_list_available_devices` | 有哪些真机/模拟器 |
| `mobile_list_elements_on_screen` | **结构化元素树**：`@e8 TextView text="Lutube" id="...tv_app_name" at=371,373 size=805x85` |
| `mobile_take_screenshot` / `mobile_save_screenshot` | 视觉 |
| `mobile_click_on_screen_at_coordinates` / `mobile_double_tap_on_screen` / `mobile_long_press_on_screen_at_coordinates` / `mobile_drag_on_screen` / `mobile_swipe_on_screen` | 手势 |
| `mobile_type_keys` / `mobile_press_button` | 输入与硬件键 |
| `mobile_get_foreground_app` / `mobile_launch_app` / `mobile_terminate_app` / `mobile_install_app` / `mobile_uninstall_app` / `mobile_clear_app_data` | 应用生命周期 |
| `mobile_get_device_logs` | logcat / unified log |
| `mobile_start_screen_recording` / `mobile_stop_screen_recording` | 录屏 |
| `mobile_list_crashes` / `mobile_get_crash` | 崩溃报告 |
| `mobile_batch_commands` | 一次调用串多个动作 |

**判据**：能拿到 `@ref` 和 `at=x,y size=WxH` 就算拿到界面；拿不到说明布局未提交或界面在 SurfaceView/Flutter/游戏引擎里渲染，这时退回截图 + 坐标，并注明「元素树不可用」。

Claude Code 里还有 `/mobile-mirror` 侧栏实时看设备；Hermes agent space 用截图，效果等价。

### A 桌面 GUI（macOS）

```bash
# 截图（含指定窗口）
screencapture -x /tmp/shot.png
screencapture -l$(osascript -e 'tell app "System Events" to id of window 1 of process "AppName"') /tmp/win.png

# 录屏
screencapture -V 10 /tmp/rec.mov

# 应用是否在跑 / 窗口标题
osascript -e 'tell application "System Events" to get name of every process whose background only is false'
osascript -e 'tell application "System Events" to get title of every window of process "AppName"'
```

MCP 侧有 `native_bridge`（`native_screen` 截图录屏 / `native_input` 鼠标键盘 / `native_apps` / `native_permissions`），交互操作优先用它，比 osascript 稳。

### B 浏览器

```js
const task = await taskSpace("verify ui");
const page = task.page("p1");
await page.screenshot();                    // 视觉
console.log(await page.snapshot());         // 语义结构（找元素用这个，不要靠坐标猜）
await page.evaluate(() => document.title);  // 运行时状态
```

判据：**snapshot 里能看到才算渲染出来**。截图有但 selector 查不到 = React 未提交或条件渲染没走到，不是「渲染慢」。同类问题在 egolite agent space 里实测过多次。

### C iOS

**模拟器（首选，可全自动化）**

```bash
xcrun simctl list devices available          # 有哪些模拟器
xcrun simctl boot "iPhone 16 Pro"            # 启动
xcrun simctl install booted /path/App.app
xcrun simctl launch booted com.bundle.id
xcrun simctl io booted screenshot /tmp/ios.png
xcrun simctl spawn booted log stream --level debug --predicate 'subsystem == "com.bundle.id"'
xcrun simctl get_app_container booted com.bundle.id app     # 装到哪了
xcrun simctl terminate booted com.bundle.id
```

MCP 侧 `xcodebuildmcp` 有 26 个工具覆盖同一套流程（`boot_sim` / `build_sim` / `install_app_sim` / `launch_app_sim` / `screenshot` / `snapshot_ui` / `record_sim_video` / `get_app_bundle_id` / `get_sim_app_path` / `stop_app_sim` / `log` 等），**优先用它**，它自带构建与重装链路。

`snapshot_ui` 是拿界面结构树的关键工具——判断「控件在不在、能不能点」拿结构树，不要靠看截图猜坐标。

**真机**

```bash
idevice_id -l                    # 已连接的真机 UDID
ios-deploy -c                    # 列出可部署设备
ios-deploy --bundle App.app --justlaunch
```

### D Android

```bash
adb devices -l                          # 设备与状态
adb install -r app.apk
adb shell am start -n com.pkg/.MainActivity
adb exec-out screencap -p > /tmp/a.png  # 截图
adb logcat -d -v time | tail -200       # 日志
adb logcat -s MyTag:V                   # 按 tag 过滤
adb shell dumpsys package com.pkg | grep -E "versionName|versionCode|firstInstallTime"
adb shell uiautomator dump /sdcard/ui.xml && adb pull /sdcard/ui.xml /tmp/ui.xml   # 界面结构树
adb shell pidof com.pkg
```

**Frida（本机已装全套）**

```bash
frida-ps -U                        # 设备上的进程
frida-ps -Ua                       # 已安装应用
frida -U -n <进程名> -l hook.js    # attach 并加载脚本
frida -U -f com.pkg -l hook.js --no-pause   # spawn 模式
```

`frida` / `frida-ps` / `frida-apk` / `frida-compile` / `frida-discover` 都在 `~/.local/bin/`。注意 frida 17 起 `Module.findExportByName` 已移除，用 `Module.getGlobalExportByName` 与 `Process.getModuleByName(...).findExportByName`；旧写法抛错会被外层 try 吞掉，表现为脚本静默失效。

**反编译**：`jadx`（读 Java/Kotlin）、`apktool`（读 manifest/resources/smali、可重打包）都已装。

**缺的（可选，不装也能干活）**：`scrcpy`（屏幕镜像）、`objection`（运行时插桩 CLI）、`emulator` 未在 PATH（SDK 目录在 `~/Library/Android/sdk`）。

## 2 热更新的三种真实验证

热更新最容易盲猜——「我改了她应该看到了」。

| 平台 | 验证方式 | 判据 |
|---|---|---|
| Web / dev server | 改文件 → 等 HMR → `page.evaluate` 查 DOM 或 store 的实际值 | 值变了才算生效，不是日志打印了算 |
| Android 热修 | `adb shell dumpsys package <pkg> \| grep versionCode` 前后对比 | 版本号/补丁标记变了才算加载 |
| Android 重装 | `adb shell dumpsys package <pkg> \| grep firstInstallTime` | 重装时间变了才说明装上了新包 |
| iOS 模拟器 | `simctl get_app_container` + 重装 + 查 bundle 的 CFBundleVersion | 路径或版本变了才算 |
| iOS 真机 | `ios-deploy` 重装后看设备上的构建时间 | 同上 |

## 3 判据分级

| 声明 | 最低证据 |
|---|---|
| 「跑起来了」 | 进程存在（`pidof` / `frida-ps` / `simctl launch` 返回 PID） |
| 「装上了」 | `dumpsys` 的 versionCode / `get_app_container` 的路径与版本 |
| 「界面渲染了」 | 截图 **+** 界面结构树里能看到目标节点 |
| 「交互生效了」 | 操作前后各一次观测，状态确实变了 |
| 「热更新生效了」 | 上表对应的版本/时间戳变化 |
| 「布局没溢出」 | 目标机型尺寸下的截图，不是桌面缩放窗口 |

**「跑起来了」不等于「显示对了」，不等于「能操作」，不等于「用户能用」。** 这四级之间的跳跃是盲猜最集中的地方。

## 4 环境缺失时怎么办

工具确实不可用时（没装、没设备、没权限），正确做法是**明确报告缺什么**，而不是退回推断：

```
【未验证】手上没有 Android 真机/模拟器（adb devices 为空），
App 的实际渲染与交互未测。以下判断基于代码阅读，标注为【推断】。
需要验证请提供：连上设备后我跑 adb install + screencap + uiautomator dump。
```

**写成这样比写「应该没问题」有价值一百倍。**

