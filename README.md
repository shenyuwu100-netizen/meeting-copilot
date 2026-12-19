<div align="center">

# Meeting Copilot

**Windows + macOS 原生 Rust 桌面端 · 中英双语界面 · 会议转写与总结、简历模拟面试、读屏复盘与扫码副屏**

[![Platform](https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20macOS%2013%2B%20Universal-0078D6?style=flat-square)](https://meeting.wushenyu.com)
[![Download](https://img.shields.io/badge/Download-v1.4.0%20Win%20%2F%20Mac-4F46E5?style=flat-square)](https://meeting.wushenyu.com)
[![Official Site](https://img.shields.io/badge/Homepage-meeting.wushenyu.com-10B981?style=flat-square)](https://meeting.wushenyu.com)
[![English](https://img.shields.io/badge/Global-English%20Edition-6366F1?style=flat-square)](https://meeting.wushenyu.com/en)

[中文官网](https://meeting.wushenyu.com) · [English Global Site](https://meeting.wushenyu.com/en) · [下载 Windows 版 (v1.4.0 x64)](https://meeting.wushenyu.com/download/latest) · [下载 macOS 版 (v1.4.0 Apple Silicon / Intel 通用 .dmg)](https://meeting.wushenyu.com/download/mac) · [限量首发方案与算力卡](https://meeting.wushenyu.com/buy) · [服务协议与隐私政策](https://meeting.wushenyu.com/legal)

<br />

<img src="./hero.png" alt="Meeting Copilot — AI 会议纪要、模拟面试与算法精讲助手" width="760" />

<sub>配图为早期版本示意，每次读屏的图片上限请以本文套餐表为准。</sub>

</div>

---

> 本仓库用于发布 **Meeting Copilot** 产品介绍与版本说明，并收集用户反馈。桌面客户端为闭源商业软件，使用云端服务无需自备密钥或配置代理。界面可在中文和 English 之间切换，AI 输出语言可单独选择简体中文、English、日本語、한국어、Español、Français、Deutsch 或 Português。

## 🆕 近期更新

### v1.4.0 · 实时音量诊断、回答一键追问、读屏粘贴导图与本地历史搜索（2026-12-20）

- **实时音量表与 10 秒静默诊断**。听音中实时显示播放信号强度条；若连续 10 秒未检测到声音，温和提示排查会议静音或音源选择，支持一键直达音源设置。
- **回答一键追问栏与读屏免重传追问**。实时问答完成后可一键触发「展开细节」「30 秒口播版」「结合资料举例」；截屏读题支持预设目标编程语言（Python / C++ / Java / Go / TypeScript），并可在答案下方免重传截图直接流式追问「补复杂度与边界用例」或「换语言重写」。
- **读屏支持粘贴与拖拽导入截图**。除快捷键与鼠标侧键外，截屏读题页现已支持 `Ctrl+V` / `Cmd+V` 粘贴剪贴板图片、拖拽图片与本地文件导入，与连续暂存队列无缝混用。
- **分账号本地历史持久化搜索与数字防误报**。已完成问答与读屏记录按账号本地留存（最多 60 条），支持跨重启保留、关键词检索与二次确认清空；同时消除 `P50/P95/P99`、`HTTP/1.1`、`SHA-256`、`FP16` 等常见技术标识符的数字误报。

### 此前更新

- **v1.3.6 · 热词防复读、口语同音容错与计费加固**（2026-12-19）
  新增三层热词防复读与 1.8 秒短尾保护（自动识别并单次免重复计费重解码），增强实时口语同音歧义容错与流式终态计费防护。

- **v1.3.5 · 实时问答支持续说合并**（2026-12-19）
  自动回答生成中若对方停顿后续说补充条件，客户端可中断当前回答、撤回预览并将前后两段合并单次作答，减少重复作答与重复扣费；开启资料库时提取最多 4 个脱敏术语辅助听音，修复小窗与网页伴侣乱序覆写，支持协议 2/3 双向兼容。

- **v1.3.4 · 面试模式限定音源**（2026-12-18 18:06:46，北京时间）
  在面试模式下，开始听音前必须手动选择通话应用。客户端只采集该应用的播放声，**不读取麦克风**，避免本机人声经麦克风重复录入产生回声。面试模式不提供全局播放声选项，听音中切换模式也会重新校验音源。macOS 版已移除麦克风权限声明。
- **v1.3.3 · 三步开局与扫码副屏**（2026-12-16）
  首次进入实时问答，按「选场景 → 按需导入资料 → 开始听音」操作即可。SVIP 点击顶栏「网页」或「双开」即可开启同步，手机或平板扫码就能打开网页副屏。
- **v1.3.3 · 加快实时短答全文输出**
  会议与模拟面试的语音问答先给结论，通常用 3–5 句答完，追问时优先补充新信息。该版本发布测试中，5 道样题生成完整回答用时 2.88–5.43 秒，实际用时随问题和网络状况而变。
- **v1.3.2 · 云端 GPU 常驻热识别**（2026-12-16）
  语音识别引擎在云端常驻并预热，减少每段音频开始转写前的等待。GPU 异常时自动切换到 CPU。长问题中途停顿后可合并续说内容，也能更好地识别繁体问句、口语补充和更正。

## ✨ 6 大原生桌面端亮点

- **🎧 免虚拟声卡 · 按应用采音**
  - 支持腾讯会议、飞书、Zoom、钉钉、Teams、Slack、Webex 和 Google Meet（Chrome / Edge）等。Windows 使用 WASAPI，macOS 13+ 使用 ScreenCaptureKit。
  - **采音范围以应用为单位**，无法区分同一应用里的不同参会者或同一浏览器里的多个标签页。使用网页会议时，建议先暂停其他标签页的音频。
- **🛡️ 数字核验提醒与本机资料库**
  - 可拖入 `.pdf`、`.docx`、`.txt` 或 `.md` 简历与项目文档。模拟面试支持自拟问题、按资料出题和追问。回答中缺少资料或上下文佐证的数字会标黄，便于逐项核实。
- **🧠 本地判断问句是否说完**
  - 识别未说完的半句和分条补充的条件，减少停顿时提前作答。追问和更正会沿用前文仍有效的条件。
- **🖱️ 鼠标侧键连续截图**
  - 默认用下侧键暂存、上侧键截屏并提交，可自定义按键。主窗口和置顶小窗同步显示暂存张数。普通版、VIP、SVIP 每次分别可组合 3、5、8 张截图。
- **📱 SVIP 网页伴侣 · 电脑遥控与触控翻页**
  - 手机、iPad 或 Mac 可通过网页伴侣 `/view` 同步查看内容，无需与电脑连接同一 Wi-Fi。可设置独立访问密码或断开已连接的设备。
  - 在电脑上按 `PageUp` / `PageDown` 遥控翻页，也可在手机和平板上左右滑动或使用底部翻页栏。支持深色模式与屏幕常亮。
- **⚡ 云端转写、本地离线识别与复盘导出**
  - 云端语音识别按 **¥0.05/分钟** 计费。SVIP 可使用本地离线 Whisper，免语音识别费。模拟面试问答、读屏记录与长会议分段总结均可导出为 Markdown。

---

## 📦 首批限量首发方案与透明计费（均含启动算力）

> 🔥 **体验卡与冲刺卡**
> - **¥9.9 SVIP 全功能体验卡**（含 ¥2 算力，兑换后先配好音源/导好简历再主动点击开始计时，限时 10 分钟，一机限 1 次）。
> - **¥89 VIP 7 天冲刺卡**（含 ¥6 算力，完整 VIP 权益，有效期内补 ¥210 可无缝升级 30 天 VIP 月卡并补足 ¥24 算力）。

| 方案 | 国内限量首发价 | 海外参考价 (USD) | 内含算力 & 折扣 | 设备数 | 每次读屏（不限总次） | 核心解锁权益 |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **免费版 · 总结 Copilot** | **免费** | Free | 新机首赠 ¥1 · 原价 | 1 台 | — | 会议进程直采转写、AI 分段总结与 Markdown 导出 |
| **普通·刷题版** | **¥99 / 30天** | — | 含 ¥10 · 95 折 | 1 台 | **3 张拼图** | 解锁 **Pro 模型** + 主窗口读屏（支持鼠标侧键截图） |
| **VIP · 模拟面试版（主推）** | **¥299 / 30天** | **$49 / 30d** | 含 ¥30 · 85 折 | 2 台 | **5 张拼图** | **5,000 字本机资料库（PDF/Word）** + 模拟面试双模式 & 一键追问 + 9 大进程定向听音 + **桌面置顶小窗**手动翻页 + 优先通道 |
| **SVIP · 旗舰全能版** | **¥599 / 30天** | **$79 / 30d** | 含 ¥60 · 70 折 | 3 台 | **8 张拼图** | **10 万字资料库** + **手机/iPad/Mac `/view` 双开与遥控/触控双翻页** + **本地离线 Whisper** + **Flagship 旗舰模型** |

👉 最新实时定价与购卡详见：[中文官网](https://meeting.wushenyu.com) · [English Global Site](https://meeting.wushenyu.com/en) · [中文购卡中心](https://meeting.wushenyu.com/buy) · [Global Checkout (/en/buy)](https://meeting.wushenyu.com/en/buy)

---

## 🚀 下载与快速开始（v1.4.0）

- **Windows 10/11 x64**（3,422,711 字节）
  - [MeetingCopilot-Customer-1.4.0-x64-setup.exe](https://meeting.wushenyu.com/download/latest)
  - SHA-256：`16a7b13274c41ed352942b3aa7fc1db930f8a568c75f7a6e3a27e6c75c7be067`
- **macOS 13+ Universal（Apple Silicon 与 Intel）**（8,617,723 字节）
  - [MeetingCopilot-Customer-1.4.0-macos-universal.dmg](https://meeting.wushenyu.com/download/mac)
  - SHA-256：`4fd1cc5ac3bbe8b9e50677b14982fe76229408e5c5656a06411883d8c5913447`

安装前请核对文件大小与 SHA-256。安装后使用邮箱注册或登录，新设备首次注册赠 **¥1 启动算力**。如需兑卡，可在注册时填写，或登录后进入「余额 / 升级」兑换。

### 实时问答三步开局

1. **选场景和音源**。选择会议或模拟面试。面试模式下，先打开通话应用，再在设置中手动选择该应用。
2. **按需导入资料**。拖入简历或项目文档，字数在套餐限额内会自动保存。无需资料可跳过。
3. 征得参会者同意后，**点击「开始听音」**。macOS 首次使用时按系统提示允许屏幕与系统音频录制。

---

## ⚖️ 合规与隐私声明

- 本软件定位为通用远程办公会议纪要、技术资料阅读整理、算法刷题复盘与求职模拟演练效率工具。
- **严禁将本软件用于任何国家考试、认证考试、在线监考作弊、规避防切屏/监控检测或非法偷录他人隐私**。软件不提供任何防截屏或隐藏进程反检测功能，并内置高危违规请求拦截与公开举报通道（[/report](https://meeting.wushenyu.com/report)）。
- 完整条款见：[中文《用户服务协议与隐私政策》](https://meeting.wushenyu.com/legal) · [English Terms, GDPR Privacy & 14-Day Refund Policy](https://meeting.wushenyu.com/en/legal)。

---

## 💬 反馈与建议

欢迎在 Issues 中提交新功能建议、Bug 反馈或 macOS / 会议应用兼容适配需求！
