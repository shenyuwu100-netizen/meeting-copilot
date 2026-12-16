<div align="center">

# Meeting Copilot

**3.2 MB 纯原生 Rust 双平台桌面端（Windows + macOS · 中英双语）：9 大会议进程直采、PDF/Word 简历模拟面试、反数字幻觉标黄与三屏读屏助手**

[![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20macOS%2013%2B%20Universal-0078D6?style=flat-square)](https://meeting.wushenyu.com)
[![Download](https://img.shields.io/badge/Download-v1.3.1%20Win%20%2F%20Mac-4F46E5?style=flat-square)](https://meeting.wushenyu.com)
[![Official Site](https://img.shields.io/badge/Homepage-meeting.wushenyu.com-10B981?style=flat-square)](https://meeting.wushenyu.com)
[![English](https://img.shields.io/badge/Global-English%20Edition-6366F1?style=flat-square)](https://meeting.wushenyu.com/en)

[中文官网](https://meeting.wushenyu.com) · [English Global Site](https://meeting.wushenyu.com/en) · [下载 Windows 版 (v1.3.1 x64)](https://meeting.wushenyu.com/download/latest) · [下载 macOS 版 (v1.3.1 M芯片/Intel 通用 .dmg)](https://meeting.wushenyu.com/download/mac) · [限量首发方案与算力卡](https://meeting.wushenyu.com/buy) · [服务协议与隐私政策](https://meeting.wushenyu.com/legal)

<br />

<img src="./hero.png" alt="Meeting Copilot — Windows 桌面端 AI 会议纪要、模拟面试与算法精讲助手" width="760" />

</div>

---

> **说明**：本仓库为 **Meeting Copilot** 官方产品介绍、版本发布说明与用户需求反馈仓库（闭源商业软件，不含源代码）。内置 **中文 / English 双语界面一键切换**，且支持 **8 种 AI 输出语言（简体中文 / English / 日本語 / 한국어 / Español / Français / Deutsch / Português）**独立切换；新设备首次注册即赠 **¥1 启动算力**，所有正式月卡与冲刺卡均自带启动算力，**无需自备 OpenAI API Key 或配置代理，开通即用**。

## ✨ 6 大原生 Rust 工程亮点（区别于 200 MB 网页壳子）

- **🎧 免虚拟声卡 · WASAPI 进程级定向采音（9 大海内外会议目标）**
  - 一键自动定位 **腾讯会议 / 飞书 / Zoom / 钉钉 / Teams / Slack / Webex / Google Meet (Chrome & Edge)** 或任意活跃应用进程，**戴耳机也能只采对方播放声、不录进自己声音、零回声**，且音频全程走内存管道永不落盘。
- **🛡️ 代码级「反数字幻觉」标黄核验 + PDF/Word 简历纯本机库**
  - 直接拖拽导入 **`.pdf` / `.docx` / `.txt` / `.md`** 简历与项目文档（原文仅存本机硬盘），模拟面试支持**自出题 + AI 读资料自动出题 + 面试官一键深挖追问**；回答中凡未在资料与上下文印证过的数字自动标黄提醒「请核实数字」，杜绝瞎编数据。
- **🧠 本地语义防抢答状态机 + 30 秒去重**
  - 2,600+ 行本地语义状态机自动识别未说完的半句与数据条件列表，避免停顿 1 秒就提前抢答；智能分辨换题与保留上下文引用，过滤 ASR 杂音。
- **🖱️ 鼠标侧键自动瞬隐连截（最多 8 图一次拼题 · 不限总次数）**
  - 普通 / VIP / SVIP 全读屏档位标配 **鼠标下侧键暂存、上侧键自动瞬隐自身 160ms 截屏并提交**（可自定义改键），每次读屏上限 3 / 5 / 8 张拼图，总使用次数不限。
- **📱 SVIP 手机 / iPad / Mac 独立网页伴侣 `/view`（中英双语 + 遥控/触控双翻页 + 防息屏护眼）**
  - 走**公网加密 SSE**（学校/公司隔离 Wi-Fi 或手机 5G 均秒连），离线生成二维码（自动同步双语参数 `?lang=en`）+ 12 位口令 + 独立访问密码 + 一键踢人。
  - 电脑 `PageUp` / `PageDown`（小键盘使用前关闭 `NumLock`，可改键）可全局遥控手机/平板代码翻页；手机与平板自身也支持**左右滑动手势、底部固定拇指翻页栏、暗黑护眼模式与防息屏常亮**。
- **⚡ 3.2 MB 极速原生客户端 + 超低语音成本 + macOS 13+ 原生通用版正式上线**
  - 云端语音仅 **¥0.05/分钟**（同类竞品 1/6），SVIP 更内置**本地常驻离线 Whisper（0 语音费）**；模拟面试问答、读屏记录与长会议分段总结均支持**一键导出结构化 Markdown 复盘手册**；
  - **v1.3.0 正式发布 macOS 13+ Universal 通用版（Apple Silicon M 芯片 & Intel 原生支持）**：内置原生 `ScreenCaptureKit` 免虚拟声卡系统/定向进程采音（无需安装 BlackHole 等虚拟声卡）与 `CoreGraphics` 全局键盘/鼠标侧键快捷键，同时所有核心指令模板均已迁移至服务端加固运行。

---

## 📦 首批限量首发方案与透明计费（均含启动算力）

> 🔥 **先试后买阶梯**：
> - **¥9.9 满血 SVIP 全功能体验卡**（含 ¥2 算力，兑换后先配好音源/导好简历再主动点击开始计时，限时 10 分钟，一机限 1 次）；
> - **¥89 VIP 7 天冲刺卡**（含 ¥6 算力，完整 VIP 权益，有效期内补 ¥210 可无缝升级 30 天 VIP 月卡并补足 ¥24 算力）。

| 方案 | 国内限量首发价 | 海外参考价 (USD) | 内含算力 & 折扣 | 设备数 | 每次读屏（不限总次） | 核心解锁权益 |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **免费版 · 总结 Copilot** | **免费** | Free | 新机首赠 ¥1 · 原价 | 1 台 | — | 会议进程直采转写、AI 分段总结与 Markdown 导出 |
| **普通·刷题版** | **¥99 / 30天** | — | 含 ¥10 · 95 折 | 1 台 | **3 张拼图** | 解锁 **Pro 模型** + 主窗口读屏（标配鼠标侧键瞬隐截屏） |
| **VIP · 模拟面试版（主推）** | **¥299 / 30天** | **$49 / 30d** | 含 ¥30 · 85 折 | 2 台 | **5 张拼图** | **5,000 字本机资料库（PDF/Word）** + 模拟面试双模式 & 一键追问 + 9 大进程定向听音 + **桌面置顶小窗**手动翻页 + 优先通道 |
| **SVIP · 旗舰全能版** | **¥599 / 30天** | **$79 / 30d** | 含 ¥60 · 70 折 | 3 台 | **8 张拼图** | **10 万字资料库** + **手机/iPad/Mac `/view` 双开与遥控/触控双翻页** + **本地离线 Whisper** + **Flagship 旗舰模型** |

👉 最新实时定价与购卡详见：[中文官网](https://meeting.wushenyu.com) · [English Global Site](https://meeting.wushenyu.com/en) · [中文购卡中心](https://meeting.wushenyu.com/buy) · [Global Checkout (/en/buy)](https://meeting.wushenyu.com/en/buy)

---

## 🚀 3 步快速开始（v1.3.1 双平台正式版）

1. 按系统下载对应安装包（已内置正式服务器地址，零源码闭源分发）：
   - **Windows 10/11 (x64 · 3.22 MB)**：[MeetingCopilot-Customer-1.3.1-x64-setup.exe](https://meeting.wushenyu.com/download/latest)
     - SHA-256：`b4d5f27fbb65ab55bd4362f677e55f6d9d8717c76e312e28017deed00ee75104`
     - 首次运行如遇 Windows SmartScreen 提示，点「更多信息」→「仍要运行」即可。
   - **macOS 13+ Universal (M 芯片 & Intel 通用 · 8.09 MB)**：[MeetingCopilot-Customer-1.3.1-macos-universal.dmg](https://meeting.wushenyu.com/download/mac)
     - SHA-256：`1ee9786ea6e189155ea1ab36c8480e3d5f4d540b7bb0174642aa6d5d3c37af7f`
     - 首次打开未公证应用时，请右键点击图标选「打开」（或在「系统设置 → 隐私与安全性」点「仍要打开」），听音时按引导允许「屏幕录制与系统音频录制」权限即可。
2. 打开客户端右上角可随时切换 **中文 / EN**，使用个人邮箱注册登录（新设备自动到账 **¥1 启动算力**，一机限注册 1 个账号）
3. 点击右上角「余额 / 升级」粘贴卡密或下单，体验卡支持准备就绪后再主动点击开始计时

---

## ⚖️ 合规与隐私声明

- 本软件定位为通用远程办公会议纪要、技术资料阅读整理、算法刷题复盘与求职模拟演练效率工具；
- **严禁将本软件用于任何国家考试、认证考试、在线监考作弊、规避防切屏/监控检测或非法偷录他人隐私**；软件不提供任何防截屏或隐藏进程反检测功能，并内置高危违规请求拦截与公开举报通道（[/report](https://meeting.wushenyu.com/report)）；
- 完整条款见：[中文《用户服务协议与隐私政策》](https://meeting.wushenyu.com/legal) · [English Terms, GDPR Privacy & 14-Day Refund Policy](https://meeting.wushenyu.com/en/legal)。

---

## 💬 反馈与建议

欢迎在 Issues 中提交新功能建议、Bug 反馈或 macOS / 会议应用兼容适配需求！
