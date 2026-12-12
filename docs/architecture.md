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

### 5.1 三个仓库如何协作：依赖倒置 + 组合根

拆分的真正目的不是"分成三个仓库"，而是让每一层都**可以单独替换**。落到代码上只有两条规则：

1. 依赖方向永远指向抽象——UIRecorder 的 ViewModel 只认识 `Accessible`、`AccessibleDetector`、`IAccessibleLocatorStorage`；
2. 只有组合根认识具体类型——`App` 与 `ServiceCollectionExtension` 在启动时决定装配哪个实现。

```mermaid
flowchart LR
    subgraph P["UIRecorder · 产品"]
        VM["MainWindowViewModel<br/>录制 / 高亮 / 保存"]
        CR["Composition Root<br/>App + ServiceCollectionExtension"]
    end
    subgraph A["Mortise.Abstractions · 契约"]
        AC["Accessible"]
        AD["AccessibleDetector"]
        ST["IAccessibleLocatorStorage"]
        IR["IHighlightRectangle"]
    end
    subgraph I["Mortise 实现包"]
        UIA["UiaAccessibility"]
        WX["UiaAccessibility.WeChat"]
        JSON["Locator.Json"]
        HL["Highlighter.Windows"]
    end
    TEN["Tenon · 基础设施<br/>钩子 / 窗口 / 序列化"]

    VM ==>|编译期只依赖| AC
    VM ==>|编译期只依赖| AD
    VM ==>|编译期只依赖| ST
    VM ==>|编译期只依赖| IR
    CR -.->|运行时装配| UIA
    CR -.->|运行时装配| JSON
    CR -.->|运行时装配| HL
    UIA -.实现.-> AD
    WX -.实现.-> AD
    JSON -.实现.-> ST
    HL -.实现.-> IR
    UIA --> TEN
    JSON --> TEN
    HL --> TEN
```

实线是编译期依赖，虚线是运行期装配。各关注点的"换掉它要付多少代价"，可以直接从这张图读出来：

| 关注点 | 编译期抽象 | 当前实现 | 替换成本 |
| --- | --- | --- | --- |
| 元素识别 | `AccessibleDetector` | `UiaAccessibleDetector`（+ 微信扩展） | 组合根换一行注册，录制逻辑不改 |
| 定位符存储 | `IAccessibleLocatorStorage` | `JsonAccessibleLocatorStorage` | 新增实现包，`ViewModel` 与文件格式不变 |
| 高亮绘制 | `IHighlightRectangle` | `WindowsHighlightRectangle` | 换实现即可（例如非 Windows 宿主） |
| 序列化 | `ISerializer` | `Tenon.Serialization.Json` | 替换序列化实现，模型不动 |
| 定位符模型 | `Accessible` / `AccessibleComponent` | `UiaAccessible`（承载 UIA 语义） | 新提供程序实现自己的 `Accessible` 子类 |

> 注意：图中是设计目标。当前 `MainWindowViewModel` 直接 `new WindowsHighlightRectangle()`，没有走 `IHighlightRectangle`，属于已知的耦合泄漏（见 §6）。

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

### 5.8 松耦合的收益、代价与边界

**收益：每一个都能落到具体场景。**

| 收益 | 具体体现 | 现实例子 |
| --- | --- | --- |
| 可替换 | 换识别器/存储/高亮只需新增实现包 | 想把定位符改存 SQLite，只加 `Locator.Sqlite`，录制流程不动 |
| 独立演进 | 各仓库独立发版、独立 CI，不必同步提测 | Mortise 已长出 Chromium 能力，UIRecorder 无需跟随 |
| 按需引用 | 不需要 FlaUI/WinForms 的项目不会被迫引入 | 纯 Web 工具只引用 Browser 相关包 |
| 多宿主复用 | 同一框架可被 WinForms/WPF/CLI/Web 宿主使用 | `Samples/WindowsHighlightSample` 就是第二个宿主 |
| 影响面可控 | 改动范围可预测，评审时容易界定 blast radius | 见下方影响矩阵 |
| 易测试 | 抽象可替换为 Fake | 用内存 storage + 假 detector 即可单测录制/去重逻辑 |
| 并行开发 | 仓库与包边界天然是团队/任务边界 | UI 重构与 UIA 升级可以同时进行 |

**变更影响矩阵**——这张表比任何口号都能说明"松耦合"值多少钱：

| 变更 | 需要修改 | 完全不用改 |
| --- | --- | --- |
| 定位符从 JSON 换成 SQLite | Mortise 新增实现包 + 组合根一行注册 | ViewModel、UIA 检测、高亮、现有 `.locator` 消费方 |
| 增加浏览器录制 | Mortise 的 Browser 提供程序 + 组合根注册 | UIRecorder 的录制/高亮/保存流程 |
| 替换 UI 框架（如 Avalonia → WinUI） | 只改 `Recorder` 的 Views 与 DI | Mortise、Tenon、定位符文件格式 |
| 升级 FlaUI / UIA3 | 只改 `Mortise.UiaAccessibility` | UIRecorder 的业务代码 |
| 替换序列化实现 | 只改 `Tenon.Serialization.*` | 定位符模型与存储接口 |
| 新增 CLI / 批处理入口 | 新增宿主项目，复用 Mortise | 现有界面与录制实现 |

**代价：松耦合不是免费的。**

- **发布链路变长**：跨仓库改动要走"提 PR → 发 NuGet → 本仓库升级 → 回归"流程；alpha 阶段尤其明显，本仓库锁定 2024-07 的包就是版本对齐滞后的证据。
- **跨包调试**：需要源码链接或本地 DLL 引用；`Recorder.csproj` 里被注释掉的 `HintPath` 引用正是这种临时工作流留下的痕迹。
- **抽象可能泄漏**：`Accessible.Record(object component)` 用 `object` 接收提供程序原生元素，类型安全较弱；`AccessibleComponent.NativeElement` 也把原生对象带进了领域模型。这是"通用抽象"与"强类型"之间的现实折中。
- **过度设计风险**：如果某个能力确定只有一个消费者且不会变化，抽象层就是纯成本。当前判断是：元素识别、存储与高亮都至少有"桌面 / 浏览器 / 其他宿主"三种变化可能，因此值得抽象。

**边界：松耦合 ≠ 无耦合。** 以下耦合是有意保留的：

- `.locator` 的 JSON Schema 是跨仓库、跨语言（C# / Python / TypeScript）的稳定契约，修改需要版本化；
- `Accessible` 的字段形状（`UniqueId` / `FileName` / `Components`）带有 UIA 语义，这是领域模型与实现的有意靠近；
- 组合根必须认识具体类型——这是依赖注入的必要代价，也是整个设计里唯一"允许知道全部实现"的地方。

## 6. 已知约束与技术债

| 项 | 说明 |
| --- | --- |
| 仅支持 Windows | UIA、Win32 钩子、窗口枚举均为平台专有 |
| 回放尚未实现 | 当前只完成"识别 + 录制 + 持久化"，回放属于路线图 |
| NuGet 版本偏旧 | 目前锁定 Mortise `2024-07-30`、Tenon `2024-07-26` 的 alpha 版本；两个框架仓库已继续演进（Tenon 已转向 .NET 9 后端基础设施），升级前需要做兼容性验证 |
| 按键门控较宽松 | 实现中任意 `KeyDown` 都会置位录制门控（设计意图是 `Ctrl`），是无障碍/误触场景下的已知简化 |
| 录制状态在内存 | 元素先进入 `ConcurrentDictionary`，点击「关闭」才落盘；异常退出会丢失本次录制 |
| 高亮实现被直接引用 | `MainWindowViewModel` 直接 `new WindowsHighlightRectangle()`，绕过了 `IHighlightRectangle`；理想做法是在组合根注册接口，便于替换与测试 |
| FlaUI 冗余引用 | `Recorder.csproj` 引用 `FlaUI.UIA3`，但产品代码未直接使用（经 Mortise 传递即可满足），属于可直接清理的依赖 |

## 7. 演进方向

1. **回放引擎**：基于 `.locator` 的元素链路重新解析元素并执行动作，复用 Mortise 的 `IAccessibleComponentAction`。
2. **提供程序扩展**：接入 Mortise 的 Chromium/浏览器提供程序，实现桌面 + Web 混合录制。
3. **升级依赖**：跟进 Mortise/Tenon 的新版本，把 alpha 锁定改为稳定版本号。
4. **导出能力**：把录制结果导出为测试框架代码（如 xUnit + FlaUI），降低从录制到自动化的门槛。

## 8. 相关链接

- 使用说明：[README.md](../README.md)
- 框架仓库：[Mortise](https://github.com/YanZhiwei/Mortise) ｜ [Tenon](https://github.com/YanZhiwei/Tenon)
- 生态仓库：[Mortise.ChromiumAccessibility](https://github.com/YanZhiwei/Mortise.ChromiumAccessibility) ｜ [mortise-lib](https://github.com/YanZhiwei/mortise-lib) ｜ [koi-rpa](https://github.com/YanZhiwei/koi-rpa)
