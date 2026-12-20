# FileTypeGuard

这是 [FileTypeGuard](https://github.com/yibie/FileTypeGuard) 的个人源码维护版。查看[个人版变更记录与构建说明](docs/PERSONAL.md)。

**Your files, always opening your way.**

A lightweight macOS utility that locks your file type associations and automatically restores them when third-party apps change them without your permission.

![FileTypeGuard Demo](pics/demo1.png)

## 分支与上游贡献

- [`main`](https://github.com/WFacai/FileTypeGuard/tree/main) 是此 Fork 的默认分支，提供已验证的个人版源码。
- [`dev`](https://github.com/WFacai/FileTypeGuard/tree/dev) 用于日常开发、集成和验证。通过验证的改动再合入 `main`。

下列功能分支分别向原作者的 `yibie/FileTypeGuard:main` 提交独立的 PR。

| PR 源分支 | 改动 |
| --- | --- |
| `codex/macos27-startup` | [#11 修复 macOS 27 启动卡死](https://github.com/yibie/FileTypeGuard/pull/11) |
| `fix/url-scheme-handler-deprecation` | [#12 更新 URL Scheme 查询接口](https://github.com/yibie/FileTypeGuard/pull/12) |
| `codex/prevent-repeated-authorization` | [#13 防止重复授权弹窗](https://github.com/yibie/FileTypeGuard/pull/13) |
| `codex/split-view-toolbar-alignment` | [#14 对齐主窗口工具栏和详情布局](https://github.com/yibie/FileTypeGuard/pull/14) |
| `codex/native-rule-editor` | [#15 让规则编辑窗口支持缩放及原生控件](https://github.com/yibie/FileTypeGuard/pull/15) |

## The Problem

Many apps silently hijack your default file associations during installation or updates. You set Preview as your PDF reader, then one day Adobe Acrobat takes over. You fix it, and it happens again. FileTypeGuard puts an end to this.

## How It Works

1. **Lock** — Tell FileTypeGuard which app should open each file type
2. **Monitor** — It watches for changes to your file associations in real time
3. **Restore** — When a change is detected, it instantly reverts to your preference
4. **Notify** — You get a system notification about what happened

## Features

- **File type protection** — Lock any file extension to your preferred app
- **Auto-restore** — Detects and reverts unauthorized changes within seconds
- **Real-time monitoring** — Watches the Launch Services database + polling fallback
- **Event logging** — Full history of all changes and restorations
- **System notifications** — Get notified when associations are restored (with throttling)
- **Visual file type picker** — Browse common file types by category or enter custom extensions
- **Localized** — English, Japanese, Simplified Chinese, Traditional Chinese
- **Zero dependencies** — Pure Swift + SwiftUI, no third-party libraries

## Build from source

This fork is distributed as source code. See the [personal edition notes](docs/PERSONAL.md) for the build instructions, verified environment, and changelog. For the original project's published binaries, see [upstream releases](https://github.com/yibie/FileTypeGuard/releases).

## Usage

1. **Add a protection rule** — Go to the "Protected Types" tab, click +, select a file type and your preferred app
2. **View logs** — The "Logs" tab shows all detected changes and restoration results
3. **Configure** — The "Settings" tab lets you adjust monitoring interval, notifications, auto-recovery, and more

## Architecture

```
FileTypeGuard/
├── App/                          # App entry point, coordinator
├── Core/
│   ├── Configuration/            # JSON-based config persistence
│   ├── LaunchServices/           # macOS Launch Services API wrapper
│   ├── Logging/                  # Event logging and querying
│   ├── Monitor/                  # File association change detection
│   ├── Notification/             # System notification delivery
│   └── Protection/               # Detection, recovery, retry logic
├── Features/
│   ├── Main/                     # Navigation split view
│   ├── ProtectedTypes/           # Rule list, file type picker, app picker
│   ├── Logs/                     # Log viewer with search and filters
│   └── Settings/                 # Preferences UI
├── Models/                       # Data models (FileType, ProtectionRule, LogEntry, etc.)
└── Resources/
    ├── Localizable.xcstrings     # String catalog (en, ja, zh-Hans, zh-Hant)
    └── Assets.xcassets/          # App icon
```

**Stack:** Swift 5.9 · SwiftUI · MVVM · macOS 13+

## Note

This app requires the App Sandbox to be disabled in order to access the Launch Services API. This fork provides source code for local builds.

## License

MIT

## Contributing

Issues and pull requests are welcome.
