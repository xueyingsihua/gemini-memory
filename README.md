# ✉️ 信笺 · 初晴 | Gemini 向量长期记忆库（RAG）使用指南

> [!IMPORTANT]
> **隐私与分库重要提示（分享 / 自用必看）：**
> 1. 本仓库仅包含纯静态前端代码（[index.html](./index.html) 与油猴脚本 [gemini-official-sync.user.js](./gemini-official-sync.user.js)），**不包含任何个人记忆、聊天记录或密钥**。
> 2. **请把「网页程序仓库」和「私人记忆数据仓库」分开：** 用来存放 `global_profile.json`、`branches/*.json` 与 `chats/*.json` 的数据仓库**务必创建为 `Private（私有）`**！切勿把私人记忆存进公开的 GitHub Pages 代码仓库，否则所有人都能直接看到。
> 3. 你的所有 API Key 与 GitHub PAT **仅保存在当前设备的浏览器本地 `localStorage`** 中，多端同步时**绝对不会**把任何密钥推送到 GitHub。

---

## 核心组件与主要功能

1. **[index.html](./index.html)：独立初晴记忆档案馆 Web App（支持手机全屏 PWA）**
   - **双模式切换**：既可当作「记忆伴侣台」（一键读剪贴板向量入库、按相似度唤醒并生成轻量 `<!-- 过往记忆 -->` 包带回官方 Gemini App），也可以直接在「信笺对话」里作为独立 Chatbox 使用。
   - **多模型与多通道**：支持 Google Gemini 原生通道、硅基流动及 OpenAI 兼容中转站，并可为对话与向量嵌入 / Rerank 重排单独配置接口；支持图片、PDF、文本等附件上传与粘贴。
   - **人设、楼层与对话体验**：支持全局与隔间专属 AI/User 人设及显示名（含「忽略全局」开关）、流式输出与实时停止、推理强度调节、原生 / 自定义标签 CoT 折叠块、ChatGPT 式树状多版本 `🎲 重Roll` 与 User 编辑「🌿 存为新版本并重发」（`◀ 1/2 ▶`）、酒馆式楼层隐藏与上下文轮数控制，以及全局/隔间独立的本地时间戳感知。
   - **跨设备云端同步**：历史对话（`chats/*.json`）、记忆切片（`branches/*.json`）、全局底座/人设及非密钥参数配置（`global_profile.json` 中的 `syncedConfig`）自动随私有仓库多端同步。

2. **[gemini-official-sync.user.js](./gemini-official-sync.user.js)：挂在 `gemini.google.com` 官网上的免复制伴侣脚本**
   - 在官方 Gemini App 聊完后，谷歌会自动把聊天同步到 `gemini.google.com` 网页版。
   - 打开 `gemini.google.com`，点击右下角 **「✉️ 初晴记忆库」** 悬浮胶囊，点 **「⚡ 一键抓对话并归档 GitHub」**，即可免复制粘贴自动总结 + 计算向量并存入私有仓库。

---

## 👥 其他人想用怎么上手？（两种方式任选）

这个工具是纯前端运行的，所有请求都从使用者自己的浏览器直连 GitHub 私有仓库与大模型接口，互相**完全隔离、零服务端中转**。推荐按需选择：

### 方式一：直接用部署好的网页 + 自建 Private 数据仓库（最省事）
- **做法**：直接打开作者部署好的在线网页链接，按下方「第一步」创建**你自己的 Private 私有数据仓库**、GitHub PAT 和 API Key，填入网页右上角 **⚙️ 设置** 即可使用。
- **特点**：零部署成本，作者后续更新功能时你刷新网页就能直接用上；你的所有对话、记忆和密钥都只在你的浏览器与你的私有仓库之间传输，其他人（包括网页提供者）都看不到。

### 方式二：Fork 本仓库自建主页 + 自建 Private 数据仓库（最独立，推荐）
- **做法**：
  1. 点击本仓库右上角的 **Fork**，复制到你自己的 GitHub 账号下（如 `你的用户名/gemini-memory`）；不建议直接把数据写回 Fork 出来的这个仓库。
  2. 进入你 Fork 仓库的 **Settings → Pages**，在 **Build and deployment** 下将 Source 设为 `Deploy from a branch`、Branch 选 `main`（`/root`）并保存，等待约 1 分钟即可生成你自己的专属访问网址。
  3. 再**单独新建一个 `Private（私有）` 仓库**（例如 `你的用户名/gemini-memory-vault`），专门用来存记忆和聊天记录，然后在网页 ⚙️ 设置里填这个私有仓库名。
- **特点**：完全独立可控，不担心原仓库改动或下线；之后如果想跟进作者的新功能，只需在自己 Fork 的仓库主页点一下 **Sync fork** 即可一键同步更新。

---

## 第一步：准备 API Key、Private 数据仓库与 Token (PAT)

### 1. 准备对话与向量 API Key
- **Google Gemini**：打开 [Google AI Studio](https://aistudio.google.com/app/apikey) 登录谷歌账号，点击 **Create API key** 复制 `AIzaSy...` 密钥。
- 也可以在 **⚙️ 设置 → 1 / 1B** 中切换为 **硅基流动（SiliconFlow）** 或 **OpenAI 兼容 / 中转站**，并可为向量 Embedding / Rerank 单独指定服务商与密钥。

### 2. 创建 GitHub 私有数据仓库与 Token (PAT)
1. 登录 GitHub，点击右上角 `+` → **New repository**：
   - 仓库名可自定义，例如 `gemini-memory-vault`（记住完整名称 `你的用户名/仓库名`，如 `alice/gemini-memory-vault`）。
   - **Visibility 务必选择 `Private（私有）`**，勾选 **Add a README file** 后点击创建。
2. 生成访问令牌（PAT，供网页读写你自己的仓库文件）：
   - 打开 GitHub **Settings** → 拉到最底部进入 **Developer settings** → **Personal access tokens** → **Tokens (classic)**。
   - 点击 **Generate new token (classic)**，Note 随便填写，Expiration 按需选择（长期自用可选 `No expiration`），下方权限勾选 **`repo`**，拉到底部点击生成。
   - 复制生成的 `ghp_...` 字符串并妥善保存。

---

## 第二步：配置使用、手机全屏 PWA 与多端同步

### 1. 本地打开或网页访问
直接双击本地的 `index.html`、或打开部署好的 GitHub Pages 网址，点击右上角 **⚙️ 设置**：
- 填写你的对话 / 向量 API Key 与接口模型设置；
- 填写刚才生成的 **GitHub PAT** 与 **Private 私有仓库名**（如 `alice/gemini-memory-vault`）；
- 点击 **「🔌 测试连接并初始化目录」** 或 **「💾 保存配置并同步 GitHub」**，系统会自动在私有仓库里初始化 `global_profile.json`、`branches/{分支名}.json` 与 `chats/{分支名}.json`。

### 2. 添加到手机主屏幕（PWA 全屏 App）
用手机浏览器（iOS 推荐 Safari，安卓推荐 Edge / Chrome）打开你的 GitHub Pages 专属网址，在浏览器菜单中选择 **「添加到主屏幕」**，即可像原生 App 一样全屏运行在手机桌面上。

### 3. 换新设备时的多端同步
在另一台电脑或手机上打开同一个网页时，**不需要把所有设置重配一遍**：
- 只需在右上角 **⚙️ 设置** 中填入你的 **GitHub PAT** 和同一个 **Private 私有仓库名**，点 **「🔌 测试连接并初始化目录」**（或直接保存）；
- 网页会自动从云端拉取你的全部分支、人设/称呼、非密钥配置、记忆切片以及历史对话记录，你只需要在本设备补填一次 API Key 即可继续聊天。

---

## 第三步：安装官网免复制脚本 `gemini-official-sync.user.js`

如果你想实现 **「在官方 Gemini App 聊完 → 打开官网一键导入记忆，不用手动复制粘贴」**：

1. 在浏览器安装 **篡改猴 (Tampermonkey)** 扩展（电脑 Chrome / Edge，或手机端狐猴浏览器、Via、Kiwi、Safari Stay 均支持）。
2. 打开篡改猴面板 → **添加新脚本**，将 [gemini-official-sync.user.js](./gemini-official-sync.user.js) 的代码全部复制进去并保存（`Ctrl + S`）。
3. 打开 [https://gemini.google.com](https://gemini.google.com)，页面右下角会出现 **「✉️ 初晴记忆库 [main]」** 悬浮按钮：
   - 首次点开后展开底部的 `⚙️ 配置`，填入同样的 **API Key**、**GitHub PAT** 与 **私有仓库名** 并保存。
   - 聊完天点击 **「⚡ 一键抓对话并归档 GitHub」**，会自动提炼摘要、打 `#标签`、算向量并存入当前分支私有库。
   - 开启新对话时点击 **「🔮 唤醒并填入」**，会把最相关的记忆直接填入官网输入框中。
