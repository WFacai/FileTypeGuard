# FileTypeGuard

这是 [FileTypeGuard](https://github.com/yibie/FileTypeGuard) 的个人源码维护版。它可以监控文件类型和 URL 协议的默认应用，并在关联偏离保护规则时尝试恢复。

## 个人版改动

- 修复 macOS 27 启动卡死，保留 Dock 显示切换与菜单栏入口。
- 避免保存规则与后台恢复重复提交授权请求。macOS 仍可能要求你确认默认应用变更。
- 更新 URL Scheme 查询接口，并对齐主窗口的原生工具栏和详情布局。
- 添加与编辑规则时可缩放窗口、拖动分隔线，并使用原生分类菜单和按钮。
- 简化菜单栏退出文案。

## 从源码构建

此 Fork 提供源码。已验证的环境为 Apple silicon、macOS 27.3、Xcode 27.3 和 XcodeGen 2.49.1。取得源码后，在仓库根目录执行：

```sh
xcodegen generate
open FileTypeGuard.xcodeproj
```

在 Xcode 中选择 `FileTypeGuard → My Mac`，按 `⌘R` 构建并运行。更多说明见[个人版变更记录与构建说明](docs/PERSONAL.md)。原作者发布的安装包可在[上游 Releases](https://github.com/yibie/FileTypeGuard/releases)找到。

## 验证

- ARM64 Debug 和 Release 均构建通过，66 项 XCTest 全部通过。
- 恢复引擎测试使用模拟关联服务；新版在 macOS 上的实际授权流程仍待复测。

![FileTypeGuard Demo](pics/demo1.png)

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

FileTypeGuard 的文件关联功能依赖 macOS 的 Launch Services。

## License

MIT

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
