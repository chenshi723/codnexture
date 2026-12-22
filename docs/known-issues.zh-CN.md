# 已知问题、系统边界与机型兼容说明

[English](known-issues.md) · **简体中文** · [文档导航](README.md) · [首页](../README.md)

本页公开记录真实的平台限制、厂商后台冻结行为与第三方兼容端点常见问题。如果遇到未列出的问题，欢迎使用应用内 **设置 → 故障排查 → 到 GitHub 反馈**（或导出本地脱敏诊断包，不含密钥与聊天原文）前往 [GitHub Issues](https://github.com/chenshi723/codnexture/issues) 提交。

---

## 1. 架构与设备边界

- **不支持 32 位 ARM 与纯 x86 模拟器**：Codnexture 仅支持 **Android 8.0+（API 26+）** 与 **`arm64-v8a`**（64 位 ARM）。32 位 `armeabi-v7a` 设备与纯 x86 模拟器无法运行 64 位 `codex-app-server` 内核与 ARM64 Linux 工具链。
- **冷启动首次滚动的 Skia / HWUI 预热**：冷启动后第一次快速滑动长对话时，Android HWUI/Skia 渲染管线会一次性分配字形图集与 GPU 表面缓存（非内存泄漏），随后即稳定在 `120/144Hz`（暖滚动 `p50 3.67 ms`、`0%` 掉帧）。
- **折叠屏真机覆盖**：物理折痕感知（`Fold.java`）基于标准 `androidx.window.extensions` 并主要经过模拟折痕验证；如个别真机姿态异常，可在 **设置 → 外观** 随时关闭折叠布局。

---

## 2. `targetSdk 28` 与 `targetSdk 36` 安装包边界

- **严格 ROM 拦截**：若你的 Android 14–17 系统拦截安装 `codnexture.apk`（`targetSdk 28`），改装同一发布页的 `codnexture-36.apk`（`targetSdk 36`）即可。
- **禁止跨回降级**：在强制 `targetSdk 36` 的系统上安装 `36` 版后，系统会禁止直接覆盖降回 `28` 版；应用内自动更新会自动追踪你当前安装的对应变体。
- **共享存储访问差异**：`codnexture-36.apk` 如需让 Codex 直接读写应用私有目录以外的共享存储文件，需要在系统设置中授予「所有文件访问」（`MANAGE_EXTERNAL_STORAGE`）。

---

## 3. 各品牌手机后台冻结与保活设置

Codnexture 默认启动前台服务通知以符合原生 Android 规则，但**国内深度定制系统仍会在后台冻结或强杀进程**，导致切后台期间正在运行的 `codex-app-server` 或定时任务暂停：

| 手机品牌 / 系统 | 建议放行设置 |
|---|---|
| **联想平板（ZUI / ZUXOS）** | 主力开发验证环境，开启常规后台权限与忽略电池优化即可稳定运行。 |
| **红魔 / 努比亚 / 中兴** | **应用信息 → 应用耗电详情 → 电池优化 → 后台运行：允许**，并开启 **允许自启动**（避免约 90 秒后被系统冻结）。Android 12+ 无线配对 Shizuku 时请在通知栏回复框输入配对码。 |
| **小米 / 红米（HyperOS / MIUI）** | **应用信息 → 省电策略：无限制**，开启 **自启动**，并在多任务卡片右上角锁定 Codnexture。 |
| **OPPO / 一加 / 真我（ColorOS / OxygenOS）** | **应用信息 → 耗电管理 → 允许完全后台行为** + **允许自启动**，并在最近任务中加锁。 |
| **vivo / iQOO（OriginOS / Funtouch OS）** | **设置 → 电池 → 后台耗电管理 → 允许后台高耗电**，并在 i 管家开启 **自启动**。 |
| **华为 / 荣耀（HarmonyOS / MagicOS）** | **设置 → 应用启动管理 → 关闭自动管理**，手动打开 **允许自启动**、**允许关联启动** 与 **允许后台活动**。（注：HarmonyOS NEXT 无法安装 Android APK。） |
| **三星（One UI）** | **应用信息 → 电池 → 不受限制**，并在 **后台使用限制 → 从不休眠的应用** 中添加 Codnexture。 |
| **Google Pixel 及类原生系统** | 遵循标准 Android 后台策略，保持前台服务与忽略电池优化即可。 |

---

## 4. GPU 加速组件差异

- **骁龙（Adreno）**：Adreno GPU 驱动与 `clvk` 依赖 `/dev/kgsl-3d0`（仅限骁龙芯片）。
- **天玑 / Tensor / Mali**：部分工具支持基于厂商 Vulkan 的 `gpu-driver-mali`；Exynos 与麒麟芯片会自动屏蔽仅限骁龙的包，Blender 与 `llama.cpp` 仍可正常安装并回退 CPU 运行。

---

## 5. 第三方 OpenAI 兼容端点常见问题

- **对 `/v1/responses` 返回 `404 Not Found`**：很多第三方中转或本地模型网关仅实现了 `/v1/chat/completions`。在自定义端点设置中切为 **Chat Completions** 或开启自动 404 兼容回退即可。
- **推理档位参数报错（`400 Bad Request`）**：部分兼容端点不支持 `xhigh` / `max` 参数；Codnexture 的无损桥接支持推理档位渐进回退。
- **流式输出卡住不逐字吐出**：请确认自建反向代理关闭了响应缓冲（如 Nginx 设置 `X-Accel-Buffering: no`）。

---

## 6. 安全模式与本地脱敏诊断包

- **安全模式**：不删除任何 API Key、OAuth 凭据或聊天记录即可临时隔离自定义扩展进行排障。
- **本地脱敏诊断包**：导出诊断包时，应用会先在手机本地抹除密钥、令牌、邮箱与消息正文（且不包含完整聊天记录），再由系统分享菜单交给你亲自确认发出。
