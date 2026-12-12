<p align="left">
    <a href="architecture.md">简体中文</a>
    <span> • </span>
    <span><b>English</b></span>
</p>

# UI Recorder Architecture

This document explains the overall architecture, how the project relates to its companion repositories, and the reasoning behind the key design decisions. The README covers *how to use it*; this document covers *why it is built this way*.

## 1. Scope

UI Recorder is an **application**, not a framework. It does exactly three things:

1. Capture input events (mouse movement, clicks, key presses);
2. Resolve screen coordinates into describable, reusable UI elements;
3. Persist the result as `.locator` files for test automation / RPA tooling.

Reusable capabilities — element detection, highlighting, locator storage — live in the **Mortise** framework. Generic infrastructure (serialization, Win32 interop, object mapping) comes from **Tenon**. UIRecorder itself only owns product logic and the UI.

## 2. Repository Landscape

```mermaid
flowchart TB
    subgraph App["Application"]
        UR["UIRecorder<br/>(Avalonia + MVVM)"]
    end
    subgraph Framework["Mortise automation framework"]
        AB["Accessibility.Abstractions<br/>Accessible / Detector"]
        UIA["UiaAccessibility<br/>+ WeChat extension"]
        HL["Highlighter.Windows<br/>layered highlight windows"]
        LOC["Locator.Abstractions<br/>+ Locator.Json"]
        BR["Browser / Chromium providers"]
    end
    subgraph Infra["Tenon infrastructure"]
        TEN["Win32 hooks / window helpers<br/>serialization / mapping / extensions"]
    end
    subgraph Third["Third-party"]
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

| Repository | Role | Relationship to UIRecorder |
| --- | --- | --- |
| [YanZhiwei/UIRecorder](https://github.com/YanZhiwei/UIRecorder) | This repository — Windows desktop recording tool | — |
| [YanZhiwei/Mortise](https://github.com/YanZhiwei/Mortise) | UI/browser automation framework: element abstraction, detection, highlighting, locators, UIA and Chromium providers | **Direct dependency** (5 `Mortise.*` NuGet packages) |
| [YanZhiwei/Tenon](https://github.com/YanZhiwei/Tenon) | General .NET infrastructure: caching, locking, event bus, repositories, serialization, Win32 helpers | **Direct dependency** (`ISerializer`, global hooks, window helpers) |
| [YanZhiwei/Mortise.ChromiumAccessibility](https://github.com/YanZhiwei/Mortise.ChromiumAccessibility) | Earlier standalone Chromium automation framework | Not referenced; the capability now lives in Mortise `src/Browser` |
| [YanZhiwei/mortise-lib](https://github.com/YanZhiwei/mortise-lib) | TypeScript web automation library | Not referenced; web-side sibling implementation |
| [YanZhiwei/koi-rpa](https://github.com/YanZhiwei/koi-rpa) | Python + Playwright RPA experiment | Not referenced; separate automation sandbox |

In one line: **UIRecorder (product) → Mortise (automation framework) → Tenon (infrastructure) → FlaUI / Win32 / Windows UIA**.

## 3. Layered Architecture

```mermaid
flowchart TB
    subgraph L1["Presentation — Recorder"]
        V["Views/MainWindow.axaml<br/>element tree + Record/Close"]
        VM["MainWindowViewModel<br/>commands, hooks, queues, thread"]
        DI["ServiceCollectionExtension<br/>DI registration"]
    end
    subgraph L2["Framework abstractions — Mortise"]
        AC["Accessible<br/>UniqueId / FileName / Components"]
        AD["AccessibleDetector<br/>FromPoint / priority"]
        ST["IAccessibleLocatorStorage<br/>Add / Save / Load"]
        IR["IHighlightRectangle<br/>SetLocation / Hide"]
    end
    subgraph L3["Platform implementations"]
        UP["UiaAccessible / UiaAccessibleDetector"]
        WC["WeChatAccessibleDetector"]
        JS["JsonAccessibleLocatorStorage"]
        WH["WindowsHighlightRectangle"]
    end
    subgraph L4["Infrastructure"]
        FL["FlaUI.UIA3"]
        TK["Tenon: global hooks / windows / serialization"]
        OS["Win32 + UIA COM"]
    end

    V --> VM
    VM --> AD
    VM --> ST
    VM --> IR
    VM --> AC
    AD -.implements.-> UP
    AD -.extends.-> WC
    ST -.implements.-> JS
    IR -.implements.-> WH
    UP --> FL
    UP --> TK
    JS --> TK
    WH --> TK
    FL --> OS
    TK --> OS
```

- **Presentation**: Avalonia + CommunityToolkit.Mvvm. The ViewModel depends only on abstractions (`Accessible`, `IAccessibleLocatorStorage`, `IHighlightRectangle`) and never instantiates platform types; implementations are injected in `App.OnFrameworkInitializationCompleted`.
- **Abstractions**: `Accessible` describes a complete recording (unique ID, file name, provider, platform, version, element chain), `AccessibleDetector` describes "element from point", and `IAccessibleLocatorStorage` describes "store and retrieve locators".
- **Implementations**: the UIA provider (with the WeChat extension), JSON locator storage, and Windows highlight windows.
- **Infrastructure**: FlaUI handles UIA COM interop; Tenon handles global hooks, window hit testing and serialization.

## 4. Key Flows

### 4.1 Hover highlighting

```mermaid
sequenceDiagram
    participant Hook as Global mouse hook
    participant Q as Concurrent queues
    participant Thread as Background STA thread
    participant Win32 as Win32 / Tenon
    participant UIA as UiaAccessibleDetector
    participant HL as WindowsHighlightRectangle

    Hook->>Q: MouseMove(x, y)
    Thread->>Q: TryPop (drain stale points, keep latest)
    Thread->>Win32: Window.Get(hwnd) / GetProcessId
    alt self or devenv
        Thread->>HL: Hide()
    else target application
        Thread->>UIA: FromPoint(x, y)
        UIA-->>Thread: AccessibleComponent + BoundingRectangle
        Thread->>HL: SetLocation(rect, ControlType)
    end
```

### 4.2 Recording and saving

```mermaid
sequenceDiagram
    participant User
    participant VM as MainWindowViewModel
    participant Det as AccessibleDetector
    participant Acc as Accessible
    participant Store as IAccessibleLocatorStorage
    participant Disk as .locators/*.locator

    User->>VM: Click "Record"
    VM->>VM: Install hooks, start STA worker
    User->>VM: Hold Ctrl + left-click an element
    VM->>Det: FromPoint(coordinates)
    Det-->>VM: AccessibleComponent
    VM->>Acc: Record(nativeElement) — build element chain
    VM->>Store: Add(accessible) — group by FileName, dedupe
    VM->>VM: Sync to TreeView
    User->>VM: Click "Close"
    VM->>Store: Save()
    Store->>Disk: Serialize to JSON
    VM->>VM: Send CloseWindowMessage and exit
```

## 5. Design Decisions and Rationale

### 5.1 Why split into UIRecorder / Mortise / Tenon?

| Decision | Rationale |
| --- | --- |
| Separate framework (Mortise) from app (UIRecorder) | Element abstraction, UIA detection, highlighting and locator storage are valuable to other tools too. UIRecorder is just the first consumer; a CLI or test-framework adapter can follow |
| Split Mortise into `Abstractions` + implementations | Callers compile against abstractions only; `UiaAccessibility`, `Locator.Json` and `Highlighter.Windows` are opt-in, so FlaUI and WinForms are not dragged into projects that do not need them |
| Put generic pieces in Tenon | Serialization, object mapping and Win32 hooks are unrelated to accessibility and can be reused by other projects, avoiding a copy of Win32 interop in every repository |

### 5.2 Why is a locator a chain of elements instead of a single selector?

UIA rarely offers a stable unique identifier: `AutomationId` may repeat, `Name` changes with localization. `Accessible.Components` therefore stores the **full control stack** from the top-level window to the target, each level recording `className / name / controlType / id`. Reasons:

- If one level fails to match, resolution can fall back level by level — far more reliable than a single selector;
- The chain is human-readable, making it easy to verify "did I record the right control?";
- It is provider-agnostic: UIA, WeChat and browsers each fill their own chain while the storage format stays the same.

### 5.3 Why layered windows for highlighting?

`WindowsHighlightRectangle` assembles a border from four thin `HighlightForm` windows plus a `LabelHighlightForm` for the control type, instead of injecting into the target process or using a full-screen transparent overlay:

- **Non-invasive**: no process injection; works across Win32/WinForms/WPF/UWP apps;
- **Interactive**: an overlay would swallow clicks and hit testing; a border does not;
- **Visually stable**: transparent layered windows flicker or pass clicks through on some GPUs / RDP sessions; thin border windows avoid that.

### 5.4 Why a background thread, concurrent queues, and "latest wins"?

UIA `FromPoint` is a COM call with unpredictable latency; running it on the UI thread would freeze highlighting and buttons. The current design:

- Global hook callbacks only enqueue (`Push`) and never block;
- A background STA thread (UIA COM requires STA) consumes the queues;
- Before consuming, stale points are `Clear()`ed so only the newest position is processed — fast mouse movement always highlights *the current* cursor position instead of replaying a backlog.

### 5.5 Why filter processes?

`_ignoreProcessNames` defaults to Recorder itself and `devenv` (Visual Studio). The highlight windows live on screen too, so without filtering the tool would record itself; excluding the IDE prevents accidental captures while debugging. Filtering happens during **window hit testing**, which is cheaper than a full UIA lookup followed by a discard.

### 5.6 Why Avalonia for UI but Windows-only capabilities?

- Avalonia gives declarative XAML, cross-platform potential and compiled bindings (`AvaloniaUseCompiledBindingsByDefault`), so a future viewer does not need a UI rewrite;
- UIA, Win32 global hooks and window enumeration are Windows-only, and Mortise deliberately does not depend on Avalonia, so the framework can be reused from WinForms/WPF/CLI hosts;
- That is why the project enables both `UseWindowsForms` (highlight windows) and Avalonia (main window) in the same process.

### 5.7 Why JSON plus the `ISerializer` abstraction?

`.locator` files are plain JSON: easy to diff, hand-edit and consume from other languages (Python/TypeScript RPA tools can read them directly). Storage depends on Tenon's `ISerializer` rather than calling `System.Text.Json` directly, so serialization policy (naming, ignore rules, converters) stays centralized and the format can be swapped later.

## 6. Known Constraints and Technical Debt

| Item | Notes |
| --- | --- |
| Windows only | UIA, Win32 hooks and window enumeration are platform-specific |
| Replay not implemented | Only detect + record + persist today; replay is on the roadmap |
| Outdated NuGet pins | Currently pinned to Mortise `2024-07-30` and Tenon `2024-07-26` alpha builds; both frameworks have moved on (Tenon now targets .NET 9 backend infrastructure), so upgrades need compatibility verification |
| Loose key gating | Any `KeyDown` sets the recording gate (the intent is `Ctrl`) — a known simplification for accessibility/accidental-input cases |
| In-memory recording state | Elements go into a `ConcurrentDictionary` and are only written on "Close"; a crash loses the session |

## 7. Evolution

1. **Replay engine**: re-resolve elements from the `.locator` chain and execute actions via Mortise's `IAccessibleComponentAction`.
2. **More providers**: plug in Mortise's Chromium/browser providers for mixed desktop + web recording.
3. **Dependency upgrade**: adopt newer Mortise/Tenon releases and replace alpha pins with stable versions.
4. **Export**: generate test-framework code (e.g. xUnit + FlaUI) from recordings to lower the barrier from recording to automation.

## 8. Related Links

- Usage guide: [README.en.md](../README.en.md)
- Framework repositories: [Mortise](https://github.com/YanZhiwei/Mortise) · [Tenon](https://github.com/YanZhiwei/Tenon)
- Ecosystem: [Mortise.ChromiumAccessibility](https://github.com/YanZhiwei/Mortise.ChromiumAccessibility) · [mortise-lib](https://github.com/YanZhiwei/mortise-lib) · [koi-rpa](https://github.com/YanZhiwei/koi-rpa)
