# 权限说明与安全边界

[English](permissions.md) · **简体中文** · [文档导航](README.md) · [首页](../README.md)

本页逐项说明 Codnexture（`ha.chi.codnexture`）可能使用的每一项系统权限用途、触发时机、拒绝后果以及代码层的硬拦截边界。

先说明最核心的前提：**在 Codnexture 中，`codex-app-server` 与终端命令以本应用身份运行。** 应用获得的每一项系统权限，在会话中执行的本地命令同样可以触及。启用可选高级权限前请先明确这一边界。

---

## 1. 权限一览表

| 权限 | 用途 | 何时询问 | 拒绝会怎样 |
|---|---|---|---|
| 网络（`INTERNET`、`ACCESS_NETWORK_STATE`） | 连接 OpenAI 或你配置的兼容端点、下载模块化工具链、检查 Wi-Fi 状态以匹配定时任务条件 | 不询问，安装即具备 | 无法使用 |
| 存储（`READ/WRITE_EXTERNAL_STORAGE`；`codnexture-36.apk` 另需「所有文件访问」`MANAGE_EXTERNAL_STORAGE`） | 读写共享存储中的文件（例如导出 APK、项目资源或离线包） | `targetSdk 28` 首次启动时询问；`targetSdk 36` 在需要时引导前往系统设置授权 | 仍可正常使用，但文件仅限保存在应用私有目录 |
| 通知（`POST_NOTIFICATIONS`） | 后台任务完成提醒、定时任务结果与待确认审批通知 | 首次打开 | 可正常使用，切后台后收不到完成或审批通知 |
| 实时通知（`POST_PROMOTED_NOTIFICATIONS`） | 可选。用于在 Android 16+ 原生工作岛（实况通知 / 流体云 / 超级岛）显示实时进度 | 你在设置中开启工作岛并点击授权时（API < 36 自动忽略） | 自动退回普通同卡持久进度通知，其余不受影响 |
| 锁屏生物/密码验证（`USE_BIOMETRIC`） | 在长期保存敏感开关（后台保活增强、设备协作、特权命令策略、网页调试）前进行锁屏确认 | 切换受保护开关时（系统锁屏核验，非运行时权限弹窗） | 开关仅在本次运行生效，重启应用后自动恢复默认 |
| 前台服务与唤醒锁（`FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_SPECIAL_USE`、`WAKE_LOCK`） | 在切到后台或锁屏后维持本地网关与 Codex 长任务不断连 | 不询问 | 不可拒绝；缺少它切后台数秒即会断网中断 |
| 忽略电池优化（`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`） | 防止系统省电策略冻结后台编译或长程对话 | 你在设置中点击后台运行引导时 | 锁屏或切后台后长任务与定时任务可能被系统冻结 |
| 精确闹钟与开机广播（`SCHEDULE_EXACT_ALARM`、`RECEIVE_BOOT_COMPLETED`） | 按 cron 计划唤醒执行定时任务；在已配对且显式开启时于开机后自动重连 Shizuku（默认关闭） | 不询问 | 定时任务可能延迟触发；重启后需手动重新激活 Shizuku |
| 安装应用（`REQUEST_INSTALL_PACKAGES`） | 应用内覆盖更新 Codnexture，以及安装你在手机本机编译出的 APK | 首次触发安装 APK 时由系统弹窗引导授权 | 需自行下载安装包手动安装 |
| 设置闹钟（`SET_ALARM`） | 设备工具将“定闹钟”请求交给系统时钟应用 | 不询问 | 无法代设系统闹钟 |
| 全屏通知意图（`USE_FULL_SCREEN_INTENT`） | 无线调试配对 Shizuku 时让带输入框的配对通知保持在屏幕顶部 | 不询问 | 配对通知可能收进通知栏，需手动下拉填写 |
| Shizuku（`moe.shizuku.manager.permission.API_V23`） | 可选。获取 `uid 2000` Shell 身份，用于免确认安装、自授权文件访问与可选设备协作 | 仅当你在设置中主动启用时 | 可选协作能力不可用，其余功能完全正常 |
| 写安全设置（`WRITE_SECURE_SETTINGS`） | 仅能通过 Shizuku 授予。用于重启后恢复无线调试并重连 Shizuku，以及按需开关应用自带无障碍服务 | 随 Shizuku 授权时按需赋予 | 重启后需手动激活 Shizuku，或手动前往系统设置开启无障碍 |

---

## 2. 绝不申请的高敏权限

Codnexture **永不申请**：
- 相机（`CAMERA`——拍照直接调用系统相机应用返回结果）
- 麦克风（`RECORD_AUDIO`）
- 位置信息（`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`）
- 通讯录、短信、通话记录、日历（`READ_CALENDAR`）
- 应用使用情况统计（`PACKAGE_USAGE_STATS`）
- 通知监听服务（`NotificationListenerService`）
- 实时录屏投影（`MediaProjection`）

---

## 3. 重点能力与代码级硬拦截边界

- **所有文件访问（`MANAGE_EXTERNAL_STORAGE`）**：授权后本应用与 Codex 可读写共享存储中的文件。如果你只操作应用私有工作区内的代码仓库，无需开启此权限。
- **Shizuku 与 DroidHand 设备协作（默认全关）**：
  - Shizuku 与 DroidHand 设备协作功能**默认全部关闭**，必须由用户主动开启。
  - 遇到密码输入框时自动脱敏文本。
  - **代码层硬拦截**：当前台界面属于**手机银行、支付宝 / 钱包、密码管理器、2FA 动态口令验证器或系统权限授权弹窗**时，代码层硬性禁止读屏、截屏与模拟点按。
  - 特权命令调用会在本机记录供用户检查，涉及修改系统状态或敏感操作时须在前台确认。
- **无人值守定时任务安全策略**：由 `SCHEDULE_EXACT_ALARM` 唤醒的定时任务在无人值守状态下，遇到所有高风险确认请求一律**自动拒绝**。
- **本地开发护栏**：内置恶意仓库配置预检、路径防软链逃逸检查与流式输出敏感密钥自动脱敏。

---

## 4. 安全漏洞私密报告

如发现权限绕过或隔离边界缺陷，请勿公开发布，请通过 [GitHub Security Advisories](https://github.com/chenshi723/codnexture/security/advisories/new) 保密报告，详见 [SECURITY.md](../SECURITY.md#中文)。
