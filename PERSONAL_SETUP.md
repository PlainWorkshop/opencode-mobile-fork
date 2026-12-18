# 个人 iOS 安装记录

状态：Xcode 已对连接的 iPhone 构建成功；用户报告已安装，运行和模拟器构建尚未验证。此副本使用免费 Apple ID。

## 标识与签名

- 主 App Bundle ID：`com.felix.personalopencode.a7d39c2e`；是否可注册需由 Apple 验证。
- 自动签名，未写入 Team ID；在 Xcode 中选择个人 Team。免费个人团队可能有设备、App ID 数量及有效期限制，安装的 App 通常需每 7 天重新签名。
- 本版本不配置 App Group、额外钥匙串共享组、关联域名或推送。个人 Team 仍由 Xcode 自动提供，不能将 Apple ID 密码、验证码或签名密钥放入仓库。
- 项目由 `ios/Project.swift` 生成；重新生成后应检查 Xcode 的 Team 设置是否仍然存在。

## 构建（尚未验证）

在 `ios/` 下先运行 `scripts/ensure-project.sh`；本机建议将 `TMPDIR` 和 `KEEL_CACHE_DIR` 指向专用空目录，避免脚本清理其他缓存。之后：

```sh
xcodebuild -project OpenCode.xcodeproj -scheme OpenCode -configuration Debug \
  -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

依赖可能需要网络和较多磁盘空间；不要传 `IPHONEOS_DEPLOYMENT_TARGET`。浅克隆缺少历史，Debug 版本号可能显示基线 `0.557.0`。

## 真机步骤

1. 在 Xcode → Settings → Accounts 中自行登录 Apple ID，不向助手提供密码或验证码。
2. 用数据线连接 iPhone，解锁并确认“信任此电脑”；设备需运行 iOS 26 或更新版本。
3. 在 iPhone 的设置 → 隐私与安全性 → 开发者模式中开启开发者模式，按提示重启并确认。
4. 打开 `ios/OpenCode.xcodeproj`，选中 OpenCode target → Signing & Capabilities，启用自动签名，选择自己的 Personal Team，检查 Bundle Identifier。
5. 在 Xcode 顶部设备选择器选择自己的 iPhone，按 Run。若系统要求，在 iPhone 的设置 → 通用 → VPN 与设备管理中信任对应开发者；具体提示随系统版本而异。
6. 遇到签名、设备或系统版本错误时保留完整错误信息，避免分享账号凭据。

## 已知限制

- 分享扩展、通知服务扩展、Widgets 扩展未打包：系统分享入口、推送处理、控制中心控件及实时活动展示不可用。通用链接 `opencode.ai` 不再自动打开本 App。
- 推送功能在个人版明确关闭；上游通知 relay URL 仍留在构建配置中，但未验证其他网络路径。反馈配置仍指向上游服务，使用反馈功能可能向官方发送内容。
- 会话目录在 App Group 不可用时回退到本 App 缓存；服务器凭据继续使用 App 私有钥匙串。实际持久化和 Siri 等行为未做真机验证。
- 源码仍保留未编入工程的上游扩展定义和文件，便于以后比较；不要将其误认为已签名或可用。
