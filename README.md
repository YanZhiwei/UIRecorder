<p align="left">
    <span><b>简体中文</b></span>
    <span> • </span>
    <a href="README.en.md">English</a>
</p>

<h1 align="center">UI Recorder</h1>

<p align="center">
    <em>基于 UI Automation 的 Windows 桌面 UI 录制与元素定位工具</em>
</p>

<p align="center">
    <a href="https://github.com/YanZhiwei/UIRecorder/blob/dev/LICENSE.txt">
        <img src="https://img.shields.io/github/license/YanZhiwei/UIRecorder?style=flat-square" alt="License">
    </a>
    <img src="https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square" alt=".NET 8">
    <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square" alt="Windows">
    <img src="https://img.shields.io/badge/UI%20Automation-UIA3-2F6F4E?style=flat-square" alt="UIA3">
</p>

UI Recorder 是一个基于 .NET 8 与 Avalonia 的 Windows 桌面工具，用于**识别、高亮并录制 UI 元素**。它通过 UI Automation (UIA3) 从鼠标位置解析元素，鼠标悬停时实时高亮元素边界，按住 `Ctrl` 点击即可把元素加入定位符集合，最终以可复用的 `.locator` JSON 文件持久化保存，供自动化测试、RPA 或回放工具使用。

## 功能特性

- **实时高亮**：鼠标移动时自动识别光标下的元素，并绘制高亮边框与控件类型。
- **一键录制**：按住 `Ctrl` 并点击目标元素，即可将其加入录制结果。
- **层级树展示**：按应用（定位符文件）分组，以树形结构展示已录制的元素。
- **定位符持久化**：录制结果序列化为 JSON 格式的 `.locator` 文件，包含提供程序、平台版本与完整的元素链路。
- **进程过滤**：自动跳过 Recorder 自身与 Visual Studio（`devenv`），避免误录。
- **多提供程序扩展**：基于 `Mortise.Accessibility` 抽象，当前内置 UIA 提供程序，并额外支持微信客户端（WeChat）的元素识别。

## 屏幕截图

![UI Recorder Screenshot](screenshots/UIRecorder-Screenshot.jpg "UI Recorder Screenshot")

## 快速开始

1. 运行 `Recorder` 应用程序（窗口保持置顶，方便与目标应用同屏操作）。
2. 点击 **录制** 按钮，开始监听鼠标与键盘事件。
3. 将鼠标移动到目标应用的控件上，观察元素高亮反馈。
4. 按住 `Ctrl` 并左键点击需要记录的元素，元素会出现在左侧树中。
5. 点击 **关闭**，录制结果会保存到 `.locators` 目录并退出程序。

## 定位符文件

每个目标应用对应一个 `.locator` 文件，命名取自应用进程名，例如 `Calculator.locator`：

```json
[
  {
    "uniqueId": "num1Button",
    "fileName": "Calculator",
    "provider": "Uia",
    "platform": "Win32NT",
    "version": "3.0.0",
    "components": [
      {
        "className": "Button",
        "name": "一",
        "controlType": "Button",
        "id": "num1Button"
      }
    ]
  }
]
```

`components` 字段保存了从顶层窗口到目标控件的完整元素链路，回放或测试框架可据此重新定位元素。

## 工作原理

```mermaid
flowchart LR
    A[鼠标移动] --> B[全局钩子捕获坐标]
    B --> C[Win32 窗口命中测试]
    C --> D[UIA3 从坐标解析元素]
    D --> E[绘制高亮矩形]
    F[Ctrl + 左键点击] --> G[录制元素链路]
    G --> H[写入 .locators JSON]
```

- 鼠标与键盘事件通过 `Tenon.Infra.Windows.Win32` 提供的全局钩子在后台 STA 线程中采集。
- 元素解析由 `Mortise.UiaAccessibility` 完成，高亮绘制由 `WindowsHighlightRectangle` 负责。
- 录制结果通过 `Mortise.Accessibility.Locator.Json` 序列化到本地 `.locators` 目录。

## 架构与设计

UIRecorder 不是一个单体应用，而是由三层仓库协同组成的工具链：

| 仓库 | 角色 | 与 UIRecorder 的关系 |
| --- | --- | --- |
| **UIRecorder**（本仓库） | 产品层：界面、录制流程、依赖装配 | — |
| [**Mortise**](https://github.com/YanZhiwei/Mortise) | 自动化框架：元素抽象、UIA 检测、高亮、定位符存储 | 编译期依赖抽象包，运行期注入实现 |
| [**Tenon**](https://github.com/YanZhiwei/Tenon) | 通用基础设施：Win32 钩子、窗口封装、序列化、对象映射 | 被 Mortise 与 UIRecorder 共同复用 |

```mermaid
flowchart LR
    UR["UIRecorder<br/>产品 / UI / 组合根"] ==> M["Mortise<br/>Accessibility 框架"]
    M ==> T["Tenon<br/>通用基础设施"]
    M -.-> F["FlaUI.UIA3"]
    T -.-> W["Win32 / Windows UIA"]
```

### 为什么这样拆分（松耦合设计）

- **依赖倒置**：ViewModel 只认识 `Accessible`、`AccessibleDetector`、`IAccessibleLocatorStorage` 等抽象，具体实现由组合根在启动时装配——换识别器、换存储、换高亮都只需新增实现包，录制流程不动。
- **独立演进**：三个仓库独立发版、独立 CI。Mortise 增加 Chromium/浏览器能力时，UIRecorder 不必跟随改动。
- **按需引用**：不需要 FlaUI、WinForms 的项目不会被拖入这些依赖；纯 Web 工具只引用浏览器相关包。
- **多宿主复用**：同一套框架可被 WinForms/WPF/CLI/Web 宿主使用，`Samples/WindowsHighlightSample` 就是第二个宿主。
- **影响面可控**：换存储格式只动 `Locator.*` 实现包，换 UI 框架只动 `Recorder`，升级 FlaUI 只动 `Mortise.UiaAccessibility`。
- **并非零耦合**：`.locator` 的 JSON Schema 是跨仓库、跨语言的稳定契约，改动需要版本化；组合根是全项目唯一允许认识全部具体类型的地方。

分层结构、关键流程时序图、变更影响矩阵以及每项设计取舍的完整论证，详见 [docs/architecture.md](docs/architecture.md)。

## 项目结构

```
UIRecorder/
├── Recorder/                       # Avalonia 主程序
│   ├── ViewModels/                 # 录制、保存等命令与钩子逻辑
│   ├── Views/                      # 主窗口（树形列表 + 录制/关闭按钮）
│   ├── Models/Node.cs              # 定位符树的节点模型
│   ├── Extensions/                 # 依赖注入注册
│   └── .locators/                  # 内置示例定位符文件
├── Samples/
│   └── WindowsHighlightSample/     # WinForms 高亮能力示例
├── docs/                           # 架构设计说明
└── screenshots/                    # 文档截图
```

## 从源码构建

环境要求：Windows 10/11、[.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)。

```bash
git clone https://github.com/YanZhiwei/UIRecorder.git
cd UIRecorder
dotnet build UIRecorder.sln
dotnet run --project Recorder
```

> 高亮与全局钩子依赖 Win32 API，因此仅支持 Windows 平台。

## 技术栈

| 组件 | 用途 |
| --- | --- |
| Avalonia 11 + CommunityToolkit.Mvvm | 跨平台 UI 与 MVVM 基础 |
| FlaUI.UIA3 | UI Automation 底层封装 |
| Mortise.Accessibility.* | 元素识别、高亮、定位符抽象与 JSON 存储 |
| Tenon.Infra.Windows.Win32 | 全局键鼠钩子与窗口操作 |

## 路线图

- [x] UIA 元素识别与实时高亮
- [x] 元素定位符录制与 JSON 持久化
- [x] 微信客户端（WeChat）元素支持
- [ ] 操作回放（Replay）
- [ ] 接入更多 Accessibility 提供程序
- [ ] 录制脚本导出（代码生成）

## 贡献指南

欢迎任何形式的贡献：

1. Fork 本仓库。
2. 创建特性分支：`git checkout -b feature-branch`。
3. 提交更改：`git commit -am "Add some feature"`。
4. 推送分支：`git push origin feature-branch`。
5. 提交 Pull Request。

## 许可证

本项目基于 [MIT License](LICENSE.txt) 发布。

## 联系方式

- Email: [yan.zhiwei@hotmail.com](mailto:yan.zhiwei@hotmail.com)
- Issues: <https://github.com/YanZhiwei/UIRecorder/issues>
