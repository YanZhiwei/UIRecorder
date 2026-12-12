<p align="left">
    <a href="README.md">简体中文</a>
    <span> • </span>
    <span><b>English</b></span>
</p>

<h1 align="center">UI Recorder</h1>

<p align="center">
    <em>A Windows desktop UI recording and element inspection tool built on UI Automation</em>
</p>

<p align="center">
    <a href="https://github.com/YanZhiwei/UIRecorder/blob/dev/LICENSE.txt">
        <img src="https://img.shields.io/github/license/YanZhiwei/UIRecorder?style=flat-square" alt="License">
    </a>
    <img src="https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square" alt=".NET 8">
    <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square" alt="Windows">
    <img src="https://img.shields.io/badge/UI%20Automation-UIA3-2F6F4E?style=flat-square" alt="UIA3">
</p>

UI Recorder is a Windows desktop tool built with .NET 8 and Avalonia for **inspecting, highlighting and recording UI elements**. It resolves elements under the mouse cursor through UI Automation (UIA3), highlights their bounds in real time while hovering, and lets you add an element to the recording by holding `Ctrl` and clicking it. Recorded elements are persisted as reusable `.locator` JSON files for UI test automation, RPA or replay tooling.

## Features

- **Live highlighting** — identifies the element under the cursor and draws its bounding box together with the control type.
- **One-click recording** — hold `Ctrl` and click a target element to add it to the recording.
- **Hierarchy tree** — groups recorded elements by application (locator file) in a tree view.
- **Persistent locators** — recordings are serialized into `.locator` JSON files containing the provider, platform version and the full element chain.
- **Process filtering** — automatically skips Recorder itself and Visual Studio (`devenv`) to avoid accidental captures.
- **Pluggable providers** — built on the `Mortise.Accessibility` abstraction; ships with a UIA provider plus extra support for the WeChat desktop client.

## Screenshot

![UI Recorder Screenshot](screenshots/UIRecorder-Screenshot.jpg "UI Recorder Screenshot")

## Getting Started

1. Launch the `Recorder` app (the window stays small so it can sit next to the target application).
2. Click **录制** (Record) to start listening to mouse and keyboard events.
3. Move the mouse over a control in the target application and watch the highlight follow it.
4. Hold `Ctrl` and left-click the element you want to record; it appears in the tree on the left.
5. Click **关闭** (Close) to save the recording into the `.locators` folder and exit.

## Locator Files

Each target application maps to a single `.locator` file named after its process, e.g. `Calculator.locator`:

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
        "name": "One",
        "controlType": "Button",
        "id": "num1Button"
      }
    ]
  }
]
```

The `components` array stores the complete element chain from the top-level window down to the target control, which lets replay or test frameworks locate the element again.

## How It Works

```mermaid
flowchart LR
    A[Mouse move] --> B[Global hook captures position]
    B --> C[Win32 window hit test]
    C --> D[Resolve element via UIA3]
    D --> E[Draw highlight rectangle]
    F[Ctrl + left click] --> G[Record element chain]
    G --> H[Write .locators JSON]
```

- Mouse and keyboard events are captured on a background STA thread through the global hooks provided by `Tenon.Infra.Windows.Win32`.
- Element resolution is handled by `Mortise.UiaAccessibility`, while highlighting is drawn by `WindowsHighlightRectangle`.
- Recordings are serialized into the local `.locators` folder by `Mortise.Accessibility.Locator.Json`.

## Architecture

The project spans three layers: **UIRecorder** (this repository — application and UI), [Mortise](https://github.com/YanZhiwei/Mortise) (UI/browser automation framework: element abstraction, UIA detection, highlighting, locator storage) and [Tenon](https://github.com/YanZhiwei/Tenon) (general infrastructure: Win32 hooks, serialization, object mapping).

Layering, sequence diagrams, repository dependencies and the rationale for each design decision are documented in [docs/architecture.en.md](docs/architecture.en.md).

## Project Layout

```
UIRecorder/
├── Recorder/                       # Avalonia main application
│   ├── ViewModels/                 # Recording/saving commands and hook logic
│   ├── Views/                      # Main window (element tree, Record/Close buttons)
│   ├── Models/Node.cs              # Tree node model for locators
│   ├── Extensions/                 # Dependency injection registration
│   └── .locators/                  # Bundled sample locator files
├── Samples/
│   └── WindowsHighlightSample/     # WinForms sample for the highlight capability
├── docs/                           # Architecture documentation
└── screenshots/                    # Documentation screenshots
```

## Building from Source

Requirements: Windows 10/11 and the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```bash
git clone https://github.com/YanZhiwei/UIRecorder.git
cd UIRecorder
dotnet build UIRecorder.sln
dotnet run --project Recorder
```

> Highlighting and global hooks rely on Win32 APIs, so the tool runs on Windows only.

## Tech Stack

| Component | Purpose |
| --- | --- |
| Avalonia 11 + CommunityToolkit.Mvvm | Cross-platform UI and MVVM foundation |
| FlaUI.UIA3 | Low-level UI Automation interop |
| Mortise.Accessibility.* | Element detection, highlighting and locator abstractions |
| Tenon.Infra.Windows.Win32 | Global keyboard/mouse hooks and window helpers |

## Roadmap

- [x] UIA element inspection and live highlighting
- [x] Element locator recording with JSON persistence
- [x] WeChat desktop client support
- [ ] Action replay
- [ ] Additional accessibility providers
- [ ] Script export (code generation)

## Contributing

Contributions of any kind are welcome:

1. Fork this repository.
2. Create a feature branch: `git checkout -b feature-branch`.
3. Commit your changes: `git commit -am "Add some feature"`.
4. Push the branch: `git push origin feature-branch`.
5. Open a Pull Request.

## License

Released under the [MIT License](LICENSE.txt).

## Contact

- Email: [yan.zhiwei@hotmail.com](mailto:yan.zhiwei@hotmail.com)
- Issues: <https://github.com/YanZhiwei/UIRecorder/issues>
