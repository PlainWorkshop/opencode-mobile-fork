# 个人 iOS 设置进度

- 上游 `dev`：`4336aa02e4174c05d1c0fdbc519bc9d23b1c8f4e`；完整克隆因网络中断失败，改为浅克隆，本地分支 `personal/setup`。
- 免费 Apple ID、暂不做功能需求。移除扩展 target 与嵌入，移除主 App 共享能力；主 App 用 `PERSONAL_FREE` 停用分享发布、控件同步及推送，保留应用内会话目录回退。选择专用条件而非重写共享实现，保留上游对照。
- 生成工程成功，entitlements plist 与 `git diff --check` 通过。`xcodebuild -list` 触发依赖解析期间空间从约 21 GiB 降至 13 GiB；停止解析，未尝试构建。不得擅自清理缓存。
- 下一步：确认空间安排，检查生成 target 后再做 Debug 模拟器构建；验证运行与私有钥匙串，之后由用户登录 Xcode 并操作真机签名。构建设置改变需真机或 1 MB 栈测试。
- 后续：代理重试成功解析依赖，包括 TCA 1.26.2 和 WebRTC 154.0.0；此前的 RuneBridge 报错不再出现。模拟器构建在依赖图阶段被五个 Swift 宏信任确认阻止，用户选择在 Xcode 逐个确认；尚未编译 App 或验证真机。先前 30 GiB 是保守估算，不是实测要求。
- 用户完成宏确认并选好个人 Team。修正 `ShareInboxClient.liveValue` 引起的循环引用后，Xcode 选择 iPhone 的构建显示 Build Succeeded；尚未验证安装、运行或模拟器构建。
- 用户报告已安装到 iPhone；运行情况尚未验证。按用户要求准备上传个人私有仓库，不包含构建缓存及签名凭据，上游保持不变。
