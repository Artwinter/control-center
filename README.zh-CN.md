# 外设仪表台 / Peripheral Control Center

> English: [README.md](README.md)

**外设仪表台**是一款面向 Windows 的轻量级外设控制中心，用于管理 **ASUS ROG 游戏鼠标**和
**雷蛇旋风黑鲨 V2 专业版（Razer BlackShark V2 Pro）耳机**。程序直接与两台设备的 HID 接口通信，
无需 Armoury Crate、无需雷云（Razer Synapse）、无需驱动、无需 .NET SDK，也不依赖任何第三方运行库。

> 应用界面自称 **“Peripheral Instrument // Control Deck”**，可执行文件为 `PeripheralInstrument.exe`。

Windows 10/11 · .NET Framework 4.x（系统自带）· 单文件 x86 exe · 约 237 KB

> 非官方社区项目，与华硕（ASUSTeK）或雷蛇（Razer）无隶属、赞助或支持关系。

## 界面截图

| 鼠标页 | 耳机页 |
| --- | --- |
| ![鼠标页](screenshot.png) | ![耳机页](screenshot-headset.png) |

## 项目介绍

程序在一个窗口内管理两台设备：

- **鼠标** —— 华硕 ROG 月刃 AimPoint 36K（ROG Keris Wireless AimPoint 36K）。通过 2.4G 接收器
  （USB PID `0x1A68`）或蓝牙（`0x1A66`）连接；华硕 VID `0x0B05`。
- **耳机** —— 雷蛇旋风黑鲨 V2 专业版（2023），通过 2.4G 接收器连接
  （雷蛇 VID `0x1532`，PID `0x0555`）。

左侧常驻设备导轨用于在鼠标页与耳机页之间切换；鼠标使用信号红主色，耳机使用信号绿主色。

## 功能介绍

### 鼠标（读写）

- **DPI 管理** —— 4 个板载档位，50 步进调节，一键常用值（400 / 800 / 1600 / 2400 / 3200）。
  点击某个档位会真正把鼠标切换到该档并写入固件。
- **回报率** —— 125 / 250 / 500 / 1000 Hz。
- **Debounce 防抖** —— 4–32 ms（数值越小触发越快）。
- **角度修正（直线修正）** —— 开 / 关。
- **电量显示** —— 鼠标页显示电量百分比，托盘图标外圈同步显示。
- **即时生效** —— 所有调整立即写入鼠标并保存进板载固件，没有「保存」按钮。
- **托盘管理** —— 双环托盘图标（外圈红=鼠标，内圈绿=耳机），悬停提示与右键菜单；菜单含可点击的
  设备电量行、「显示主窗口」、「重新读取两台设备」、「开机自启动」与「退出」。
- **开机启动** —— 应用内开关 + 托盘菜单项，写入当前用户的
  `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 键值，无需管理员权限；登录时静默启动到托盘，
  手动双击仍会打开窗口。

### 耳机（只读）

- **2.4G 接收器连接状态** —— 显示接收器是否在线、耳机是否有响应。
- **电量百分比**（0–100）。
- **充电状态** —— 区分「电池供电」与「已连接充电线」。
- 切换到耳机页时读取一次，页面可见期间定时刷新；**每次查询后立即释放共享 HID 句柄**，
  因此雷云可以保持开启。
- 不提供 EQ、麦克风、THX、灯效或固件修改。

### 设备访问策略

当窗口隐藏、最小化或前台为全屏程序时，程序会**释放 vendor HID 句柄并停止轮询**，避免与设备
争抢 HID 链路。托盘电量由低频保活（约 5 分钟一次）刷新；全屏检测约每 3 秒一次，且不接触设备。

## 技术架构

- **语言 / 运行时** —— 使用 C# 编写，目标 **.NET Framework 4.x**（按 C# 5 语法兼容编写）。
- **界面** —— **WPF**，单一无边框窗口定义于 `ui/MainWindow.xaml`，以嵌入资源方式加载。
- **设备通信** —— 通过 **SetupAPI / hid.dll（`HidD_*`、`HidP_*`）/ kernel32
  （`CreateFile`、`ReadFile`、`WriteFile`）** 的 P/Invoke 直接访问 **HID**。ASUS 鼠标使用其私有
  HID 协议；雷蛇耳机使用 64 字节的“PA”交换。
- **打包** —— 使用系统自带的 `csc.exe` 将全部源码编译为单一 **x86** `.exe`，内嵌 XAML、多尺寸
  图标与 DPI 清单。无需 NuGet、SDK 或 Visual Studio。

## 环境要求

- Windows 10（已在 x64 上实测）或 Windows 11（未实测）；程序本身以 x86 编译。
- .NET Framework 4.5 及以上（Windows 10/11 自带 4.8）。
- ASUS ROG 鼠标通过 2.4G USB 接收器（PID `0x1A68`）或蓝牙（`0x1A66`）连接。
- 雷蛇旋风黑鲨 V2 专业版（2023）通过 2.4G USB 接收器（`1532:0555`）连接。
- 正常使用及开机自启动均不需要管理员权限。

## 兼容性与实测范围

| 设备 / 系统 | 状态 |
| --- | --- |
| ASUS ROG 月刃 AimPoint 36K（USB `0x1A68` / 蓝牙 `0x1A66`） | **已实测** |
| 雷蛇旋风黑鲨 V2 专业版（2023）（USB `1532:0555`） | **已实测**（仅只读路径） |
| 其他共用 ASUS 私有 HID 协议的 ROG 鼠标 | **未实测** —— DPI / 回报率 / 去抖的写入与型号相关 |
| 其他雷蛇耳机 | **未实测** —— 64 字节 "PA" 交换与型号相关 |
| Windows 10（x64，x86 程序） | **已实测** |
| Windows 11 | 未实测 —— 同一套 .NET 4.8 / HID 栈，预期可用 |

> 有意不发布编译好的二进制。固件写入与设备型号相关，最坏情况下不可逆。若你的硬件与上面两款不同，
> 请自行按源码编译，并先用 `--no-device`（仅界面）验证。

## 编译和运行

```powershell
# 在仓库根目录执行
.\build\build.ps1                        # -> dist\PeripheralInstrument.exe
.\build\build.ps1 -Out C:\tmp\test.exe   # 自定义输出路径
```

随后运行 `dist\PeripheralInstrument.exe`。exe 未签名，Windows SmartScreen 可能提示；
选择「更多信息」→「仍要运行」，或自行编译。

说明：

- .NET Framework 的 `csc.exe` 只支持 **C# 5** 语法（不能用 `out var`、字符串内插、`?.`）。
- `System.Drawing` / `System.Windows.Forms` 会被自动引入，**不要**手动 `/r:` 引用，
  重复引用会报 `error CS1703`。

### 诊断开关

| 开关 | 作用 |
| --- | --- |
| `--no-poll` | 保留托盘与窗口，但停止周期性轮询设备 |
| `--no-device` | 完全不打开 vendor HID 集合（仅检查界面） |
| `--shot <png>` | 将窗口离屏渲染为 PNG 后退出 |
| `--shot-live <png>` | 同上，但先读取设备实时状态 |
| `--shot-headset <png>` | 同 `--shot-live`，渲染耳机页 |
| `--icon <png>` | 导出托盘图标条 |

## 项目目录结构

```
control-center/
├─ build/
│  ├─ build.ps1                 构建脚本（系统自带 csc.exe -> 单文件 x86 exe）
│  └─ test.ps1                  耳机测试工程的构建脚本
├─ src/                         C# 源码（C# 5 / .NET Framework 4.x）
│  ├─ App.cs                    入口、单实例、DPI、离屏渲染
│  ├─ MainController.cs         界面绑定、轮询、挂起策略、耳机页状态
│  ├─ NativeMethods.cs          SetupAPI / HID / kernel32 的 P/Invoke
│  ├─ Connection.cs             连接方式识别（2.4G / 蓝牙 / 有线）
│  ├─ AsusHidDevice.cs          ASUS 鼠标枚举 + 同步 HID 收发
│  ├─ AsusProtocol.cs           ASUS 命令封装 / 状态解析
│  ├─ AutoStart.cs              开机自启动（HKCU Run 键读写）
│  ├─ TrayIcon.cs               托盘图标、双电量环、右键菜单、诊断
│  ├─ WindowFit.cs              窗口尺寸适配
│  ├─ RazerHidDevice.cs         雷蛇 HID 枚举 + PA 交换
│  ├─ RazerBlackSharkProtocol.cs 黑鲨帧解析
│  ├─ HeadsetService.cs         耳机读取服务
│  ├─ HeadsetController.cs      耳机页控制器
│  ├─ HeadsetPageState.cs       耳机页视图状态
│  └─ HeadsetTransactionPlan.cs 有界读取重试计划
├─ ui/
│  ├─ MainWindow.xaml           无边框 WPF 界面（Control Deck）
│  ├─ app.ico                   多尺寸程序图标
│  ├─ app.manifest              DPI 感知声明
│  └─ hero.png、icon-source.svg、icon-small-source.svg   图标资源
├─ tests/
│  ├─ HeadsetProtocolTests.cs   协议解析测试
│  ├─ HeadsetServiceTests.cs    服务 / 重试测试
│  ├─ HeadsetProbe.cs           真机探针
│  └─ HeadsetTests.csproj
├─ docs/superpowers/            设计与实现笔记（plans、specs）
├─ design-previews/             界面探索预览（tactical / industrial）
├─ screenshot.png               鼠标页截图
├─ screenshot-headset.png       耳机页截图
├─ tray-icons.png               托盘图标条
├─ README.md、README.zh-CN.md
├─ CHANGELOG.md、DESIGN.md、UX-CONTRACT.md、HANDOFF.md
└─ DISCLAIMER.md、CONTRIBUTING.md、LICENSE
```

## 免责声明

本项目为**非官方**项目，与华硕电脑（ASUSTeK Computer Inc.）及雷蛇（Razer Inc.）**无隶属、赞助或
支持关系**。“ROG”“Armoury Crate”“Razer”“BlackShark”“Synapse”等为其各自所有者的商标，
此处仅用于说明兼容性。

本工具通过**私有且未公开的 HID 协议**与鼠标通信，并会把设置写入鼠标的**板载固件**。相关命令仅在
单一型号（ROG Keris Wireless AimPoint 36K）上验证；其它 ROG 型号可能共用该协议但未经测试。
本软件按“原样”提供，不附带任何形式的担保。使用风险自负；作者不对硬件损坏、数据丢失或保修失效
承担责任。若希望保留恢复官方默认的方式，请保留 Armoury Crate（或一份设置备份）。若只想不接触
设备地查看界面，可先用 `--no-device`。

## 许可证

[MIT](LICENSE)。与 ASUSTeK 及 Razer 无关。