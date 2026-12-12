<p align="left">
    <span><b>简体中文</b></span>
    <span> • </span>
    <a href="architecture.en.md">English</a>
</p>

# UI Recorder 架构设计说明

本文说明 UI Recorder 的整体架构、与周边仓库的关系，以及关键设计选择背后的原因。README 关注"怎么用"，本文关注"为什么这样拆、这样实现"。

## 1. 定位与边界

UI Recorder 是一个**应用**，而不是框架。它的职责只有三件事：

1. 采集输入事件（鼠标移动、点击、按键）；
2. 把屏幕坐标解析为可描述、可复用的 UI 元素；
3. 把结果持久化为 `.locator` 文件，供测试/RPA 工具消费。

元素识别、高亮绘制、定位符存储这些可复用能力全部下沉到 **Mortise** 框架；通用基础设施（序列化、Win32 封装、对象映射）来自 **Tenon**。UIRecorder 自身只保留产品逻辑与界面。

## 2. 仓库全景

```mermaid
flowchart TB
    subgraph App["应用层"]
        UR["UIRecorder<br/>(Avalonia + MVVM)"]
    end
    subgraph Framework["自动化框架 Mortise"]
        AB["Accessibility.Abstractions<br/>Accessible / Detector"]
        UIA["UiaAccessibility<br/>+ WeChat 扩展"]
        HL["Highlighter.Windows<br/>分层高亮窗口"]
        LOC["Locator.Abstractions<br/>+ Locator.Json"]
        BR["Browser / Chromium 提供程序"]
    end
    subgraph Infra["基础设施 Tenon"]
        TEN["Win32 钩子 / 窗口封装<br/>序列化 / 映射 / 扩展"]
    end
    subgraph Third["第三方"]
        FL["FlaUI.UIA3"]
        AV["Avalonia / CommunityToolkit.Mvvm"]
        OS["Windows UIA / Win32 API"]
    end

    UR --> AB
    UR --> UIA
    UR --> HL
    UR --> LOC
    UR --> TEN
    UIA --> FL
    FL --> OS
    HL --> OS
    TEN --> OS
    AB -.-> BR
```

| 仓库 | 角色 | 与 UIRecorder 的关系 |
| --- | --- | --- |
| [YanZhiwei/UIRecorder](https://github.com/YanZhiwei/UIRecorder) | 本仓库，Windows 桌面录制工具 | — |
| [YanZhiwei/Mortise](https://github.com/YanZhiwei/Mortise) | UI/浏览器自动化框架：元素抽象、检测、高亮、定位符、UIA 与 Chromium 提供程序 | **直接依赖**（5 个 `Mortise.*` NuGet 包） |
| [YanZhiwei/Tenon](https://github.com/YanZhiwei/Tenon) | 通用 .NET 基础设施：缓存、锁、事件总线、仓储、序列化、Win32 封装 | **直接依赖**（`ISerializer`、全局钩子、窗口封装） |
| [YanZhiwei/Mortise.ChromiumAccessibility](https://github.com/YanZhiwei/Mortise.ChromiumAccessibility) | 早期独立的 Chromium 自动化框架 | 未引用；相关能力已并入 Mortise 的 `src/Browser` |
| [YanZhiwei/mortise-lib](https://github.com/YanZhiwei/mortise-lib) | TypeScript Web 自动化库 | 未引用；同生态的 Web 侧实现 |
| [YanZhiwei/koi-rpa](https://github.com/YanZhiwei/koi-rpa) | Python + Playwright 的 RPA 实验项目 | 未引用；独立的自动化实验场 |

一句话概括依赖方向：**UIRecorder（产品）→ Mortise（自动化框架）→ Tenon（基础设施）→ FlaUI / Win32 / Windows UIA**。

## 3. 分层架构

```mermaid
flowchart TB
    subgraph L1["表现层 Recorder"]
        V["Views/MainWindow.axaml<br/>元素树 + 录制/关闭"]
        VM["MainWindowViewModel<br/>命令、钩子、队列、线程"]
        DI["ServiceCollectionExtension<br/>依赖注入注册"]
    end
    subgraph L2["框架抽象 Mortise"]
        AC["Accessible<br/>UniqueId / FileName / Components"]
        AD["AccessibleDetector<br/>FromPoint / 优先级"]
        ST["IAccessibleLocatorStorage<br/>Add / Save / Load"]
        IR["IHighlightRectangle<br/>SetLocation / Hide"]
    end
    subgraph L3["平台实现"]
        UP["UiaAccessible / UiaAccessibleDetector"]
        WC["WeChatAccessibleDetector"]
        JS["JsonAccessibleLocatorStorage"]
        WH["WindowsHighlightRectangle"]
    end
    subgraph L4["基础设施"]
        FL["FlaUI.UIA3"]
        TK["Tenon: 全局钩子 / 窗口 / 序列化"]
        OS["Win32 + UIA COM"]
    end

    V --> VM
    VM --> AD
    VM --> ST
    VM --> IR
    VM --> AC
    AD -.实现.-> UP
    AD -.扩展.-> WC
    ST -.实现.-> JS
    IR -.实现.-> WH
    UP --> FL
    UP --> TK
    JS --> TK
    WH --> TK
    FL --> OS
    TK --> OS
```

- **表现层**：Avalonia + CommunityToolkit.Mvvm。ViewModel 只依赖抽象（`Accessible`、`IAccessibleLocatorStorage`、`IHighlightRectangle`），不直接 `new` 任何平台实现，具体实现在 `App.OnFrameworkInitializationCompleted` 通过 DI 注入。
- **抽象层**：`Accessible` 描述一次录制的完整语义（唯一 ID、文件名、提供程序、平台、版本、元素链路），`AccessibleDetector` 描述"从坐标取元素"，`IAccessibleLocatorStorage` 描述"存取定位符"。
- **实现层**：UIA 提供程序（含微信扩展）、JSON 定位符存储、Windows 高亮窗口。
- **基础设施层**：FlaUI 负责 UIA COM 互操作，Tenon 负责全局钩子、窗口命中测试和序列化。

## 4. 关键流程

### 4.1 悬停高亮

```mermaid
sequenceDiagram
    participant Hook as 全局鼠标钩子
    participant Q as 并发队列
    participant Thread as 后台 STA 线程
    participant Win32 as Win32 / Tenon
    participant UIA as UiaAccessibleDetector
    participant HL as WindowsHighlightRectangle

    Hook->>Q: MouseMove(x, y)
    Thread->>Q: TryPop（清空旧坐标，只取最新）
    Thread->>Win32: Window.Get(hwnd) / GetProcessId
    alt 命中自身或 devenv
        Thread->>HL: Hide()
    else 目标应用
        Thread->>UIA: FromPoint(x, y)
        UIA-->>Thread: AccessibleComponent + BoundingRectangle
        Thread->>HL: SetLocation(rect, ControlType)
    end
```

### 4.2 录制与保存

```mermaid
sequenceDiagram
    participant User as 用户
    participant VM as MainWindowViewModel
    participant Det as AccessibleDetector
    participant Acc as Accessible
    participant Store as IAccessibleLocatorStorage
    participant Disk as .locators/*.locator

    User->>VM: 点击「录制」
    VM->>VM: 安装键鼠钩子，启动 STA 工作线程
    User->>VM: 按住 Ctrl + 左键点击元素
    VM->>Det: FromPoint(坐标)
    Det-->>VM: AccessibleComponent
    VM->>Acc: Record(nativeElement)（构建元素链路）
    VM->>Store: Add(accessible)（按 FileName 分组去重）
    VM->>VM: 同步到 TreeView
    User->>VM: 点击「关闭」
    VM->>Store: Save()
    Store->>Disk: JSON 序列化
    VM->>VM: 发送 CloseWindowMessage 并退出
```

## 5. 设计决策与原因

### 5.1 为什么拆成 UIRecorder / Mortise / Tenon 三个仓库？

| 决策 | 原因 |
| --- | --- |
| 框架（Mortise）与应用（UIRecorder）分离 | 元素抽象、UIA 检测、高亮、定位符存储对其他工具同样有价值；UIRecorder 只是第一个消费者，后续可以出现 CLI、测试框架适配器等 |
| Mortise 内部再拆 `Abstractions` / 实现包 | 调用方只依赖抽象包即可编译；`UiaAccessibility`、`Locator.Json`、`Highlighter.Windows` 按需引用，避免把 FlaUI、WinForms 拖进不需要它们的项目 |
| 通用能力放到 Tenon | 序列化、对象映射、Win32 钩子与自动化领域无关，放在通用基础设施库里可以被其他项目复用，避免形成"每个仓库都有一份 Win32 封装"的重复 |

### 5.2 为什么定位符是"元素链路"而不是单个选择器？

UIA 中很少有真正稳定的唯一标识：`AutomationId` 可能重复，`Name` 会随语言变化。因此 `Accessible.Components` 保存的是从顶层窗口到目标控件的**完整控件栈**，每层记录 `className / name / controlType / id`。这样做的原因：

- 单层匹配失败时可以逐层回退，定位成功率显著高于单选择器；
- 元素链路对人类可读，便于排查"录制的是不是预期控件"；
- 与具体提供程序解耦：UIA、WeChat、浏览器可以各自填充自己的链路，存储格式保持一致。

### 5.3 为什么用独立分层窗口做高亮？

`WindowsHighlightRectangle` 用四条很窄的 `HighlightForm` 拼出边框，再加一个显示控件类型的 `LabelHighlightForm`，而不是注入目标进程或使用全屏透明遮罩：

- **零侵入**：不修改、不注入目标进程，跨 Win32/WinForms/WPF/UWP 应用都能用；
- **可交互**：遮罩会挡住鼠标点击与命中测试，边框式高亮不会；
- **视觉稳定**：透明分层窗口在部分显卡/远程桌面下有闪烁和穿透问题，细边框窗口规避了这些坑。

### 5.4 为什么后台线程 + 并发队列 + "只取最新"？

UIA 的 `FromPoint` 是 COM 调用，耗时不可控；如果放在 UI 线程会直接卡住高亮和按钮响应。当前实现：

- 全局钩子回调只做入队（`Push`），绝不阻塞；
- 后台 STA 线程（UIA COM 要求 STA）消费队列；
- 消费前 `Clear()` 掉积压坐标，只处理最新位置——鼠标快速移动时保证"高亮永远跟着当前光标"，而不是排队回放历史轨迹。

### 5.5 为什么要过滤进程？

`_ignoreProcessNames` 默认包含 Recorder 自身和 `devenv`（Visual Studio）。原因是高亮窗口本身也在屏幕上，如果不排除，工具会录到自己；把 IDE 排除则是避免开发调试时误录。过滤发生在**窗口命中测试**阶段，成本低于做完整 UIA 解析后再丢弃。

### 5.6 为什么 UI 用 Avalonia，能力却绑定 Windows？

- UI 层选择 Avalonia：声明式 XAML、跨平台潜力、编译期绑定（`AvaloniaUseCompiledBindingsByDefault`），未来做配套查看器时不必重写界面；
- 能力层绑定 Windows：UIA、Win32 全局钩子、窗口枚举都是 Windows 专有，抽象层（Mortise）刻意不依赖 Avalonia，保证框架本身可以被 WinForms/WPF/CLI 复用；
- 因此项目同时启用 `UseWindowsForms`（高亮窗口实现）与 Avalonia（主界面），两套 UI 栈共存在同一个进程内。

### 5.7 为什么存储用 JSON + `ISerializer` 抽象？

`.locator` 是纯 JSON，便于 diff、手改和跨语言消费（Python/TypeScript 的 RPA 工具可以直接读）。存储实现依赖 Tenon 的 `ISerializer` 而不是直接调 `System.Text.Json`，这样序列化策略（命名、忽略规则、转换器）集中管理，也便于以后替换为其他格式。

## 6. 已知约束与技术债

| 项 | 说明 |
| --- | --- |
| 仅支持 Windows | UIA、Win32 钩子、窗口枚举均为平台专有 |
| 回放尚未实现 | 当前只完成"识别 + 录制 + 持久化"，回放属于路线图 |
| NuGet 版本偏旧 | 目前锁定 Mortise `2024-07-30`、Tenon `2024-07-26` 的 alpha 版本；两个框架仓库已继续演进（Tenon 已转向 .NET 9 后端基础设施），升级前需要做兼容性验证 |
| 按键门控较宽松 | 实现中任意 `KeyDown` 都会置位录制门控（设计意图是 `Ctrl`），是无障碍/误触场景下的已知简化 |
| 录制状态在内存 | 元素先进入 `ConcurrentDictionary`，点击「关闭」才落盘；异常退出会丢失本次录制 |

## 7. 演进方向

1. **回放引擎**：基于 `.locator` 的元素链路重新解析元素并执行动作，复用 Mortise 的 `IAccessibleComponentAction`。
2. **提供程序扩展**：接入 Mortise 的 Chromium/浏览器提供程序，实现桌面 + Web 混合录制。
3. **升级依赖**：跟进 Mortise/Tenon 的新版本，把 alpha 锁定改为稳定版本号。
4. **导出能力**：把录制结果导出为测试框架代码（如 xUnit + FlaUI），降低从录制到自动化的门槛。

## 8. 相关链接

- 使用说明：[README.md](../README.md)
- 框架仓库：[Mortise](https://github.com/YanZhiwei/Mortise) ｜ [Tenon](https://github.com/YanZhiwei/Tenon)
- 生态仓库：[Mortise.ChromiumAccessibility](https://github.com/YanZhiwei/Mortise.ChromiumAccessibility) ｜ [mortise-lib](https://github.com/YanZhiwei/mortise-lib) ｜ [koi-rpa](https://github.com/YanZhiwei/koi-rpa)
