# FileTypeGuard 个人维护版

这个 Fork 延续 [FileTypeGuard](https://github.com/yibie/FileTypeGuard) 的原生 macOS 界面与文件关联保护设计，提供 Swift 源码供自行构建。维护版当前验证环境为 Apple silicon、macOS 27.3、Xcode 27.3、Swift 6.4.4 和 XcodeGen 2.49.1。

## 变更记录

| 项目 | 变更及验证 |
| --- | --- |
| 启动兼容性 | 过滤 `MenuBarExtra` 的相同值回写，避免 SwiftUI 场景循环更新。此前在 macOS 27.3 验证了启动退出、Dock 切换和从菜单栏打开窗口。[上游 PR #11](https://github.com/yibie/FileTypeGuard/pull/11) |
| 菜单栏文案 | 退出项简化为「退出」。菜单的打开和退出功能保留。 |
| 主窗口布局 | 保护类型和日志使用原生工具栏，调整详情标题、分隔线和设置页布局。已在个人版运行验证，独立提交的 ARM64 Release 构建通过。[上游 PR #14](https://github.com/yibie/FileTypeGuard/pull/14) |
| URL Scheme 查询 | 通过 `NSWorkspace` 查询默认应用和候选应用，替换已弃用的读取接口。[上游 PR #12](https://github.com/yibie/FileTypeGuard/pull/12) |
| 关联授权 | 添加规则与后台恢复共用异步写入入口，一次只发送一个请求。每个扩展名使用首选 UTI，回读滞后时只复查，拒绝后抑制同一次偏离的自动重发。已通过 8 项模拟测试；新版 PDF 授权仍待实机复测。[上游 PR #13](https://github.com/yibie/FileTypeGuard/pull/13) |
| 规则编辑窗口 | 支持窗口缩放和拖动左右分隔线。分类改为原生下拉菜单，类型卡片使用 SwiftUI `Button`。ARM64 Release 编译通过，键盘和完整缩放交互仍待系统化验证。[上游 PR #15](https://github.com/yibie/FileTypeGuard/pull/15) |

上表记录个人版集成的改动。链接指向各项改动独立审查的上游 PR。

## 从源码构建

在仓库根目录用 XcodeGen 生成工程，再用 Xcode 打开：

```sh
xcodegen generate
open FileTypeGuard.xcodeproj
```

在 Xcode 选择 `FileTypeGuard → My Mac`，按 `⌘R` 编译运行。源代码构建可使用本机签名。公开分发的 Developer ID 签名、公证和安装包是独立流程，此 Fork 提供源码；历史发布脚本包含上游账号与签名配置。

XcodeGen 2.49.1 可能忽略 `project.yml` 的 `localizations` 键并重写 `FileTypeGuard/App/Info.plist`。生成后用 `git diff -- FileTypeGuard/App/Info.plist` 检查，保留 `$(MARKETING_VERSION)` 和 `$(CURRENT_PROJECT_VERSION)` 两个动态值。

个人版整合验证使用 XcodeGen 生成的工程完成 ARM64 Debug 和 Release 构建，66 项 XCTest 全部通过。配置测试使用临时目录，恢复引擎使用模拟关联服务。

```sh
swift test
```

## 分支与本地产物

- `main` 可用作个人版稳定基线，`personal` 用于集成和验证。提交给上游的改动从上游 `main` 分出独立功能分支。
- 提交范围包括应用源码、资源、测试、工程生成配置和维护文档。生成的 `.xcodeproj`、本地工具 `skills/`、构建目录和安装包通过 `.gitignore` 排除。
