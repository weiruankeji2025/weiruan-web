# 智能网页分析助手 - Tampermonkey 脚本

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-web)](https://github.com/weiruankeji2025/weiruan-web)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![官网](https://img.shields.io/badge/官网-weiruan.org-blue)](https://weiruan.org)

一个功能强大的油猴脚本，使用 AI 技术分析网页内容，提供智能摘要和相关推荐。

## 功能亮点

- 🤖 **多 AI 提供商支持**：OpenAI、Google Gemini、Claude、通义千问、智谱AI、SiliconFlow、OhMyGPT
- 📝 **智能摘要**：自动提取网页核心内容并生成简洁摘要
- 💡 **要点梳理**：总结网页的关键信息点
- 🔗 **相关推荐**：基于内容推荐相关的优质网站和资源
- 🎨 **优雅界面**：现代化设计，支持亮色/暗色主题
- 📱 **响应式设计**：浮动面板可自由拖拽，不遮挡关键内容
- ⚙️ **灵活配置**：支持自定义 API 提供商和模型选择
- 💾 **智能缓存**：分析结果缓存 1 小时，避免重复请求

分析完成后显示四部分：📝 内容摘要、💡 核心要点、📑 内容类型、🔗 相关推荐。

## 安装 / 使用

### 1. 安装 Tampermonkey

- **Chrome**：[Chrome Web Store](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- **Firefox**：[Firefox Add-ons](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- **Edge**：[Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd)
- **Safari**：[App Store](https://apps.apple.com/app/tampermonkey/id1482490089)

### 2. 安装脚本

点击 Tampermonkey 图标选择"添加新脚本"，复制 `webpage-analyzer.user.js` 的全部内容粘贴到编辑器中并保存（Ctrl+S 或 Cmd+S）。

### 3. 配置 API

访问任意网页，右上角会出现分析助手面板；点击设置按钮（⚙️），选择 AI 提供商（推荐 Gemini、SiliconFlow 或通义千问）与模型，输入对应的 API Key 后保存。

| 提供商 | 优势 | API Key 获取地址 |
|--------|------|-----------------|
| **SiliconFlow** ⭐⭐ | 国内稳定，支持最新模型，注册送免费额度 | [硅基流动](https://cloud.siliconflow.cn/account/ak) |
| **Google Gemini** ⭐⭐ | 免费额度高，速度快，稳定性好 | [Google AI Studio](https://aistudio.google.com/app/apikey) |
| **OhMyGPT** ⭐ | 统一接口，支持多种模型 | [OhMyGPT](https://www.ohmygpt.com/) |
| **通义千问** | 国内访问快，有免费额度 | [阿里云控制台](https://dashscope.console.aliyun.com/apiKey) |
| **智谱AI** | 国内访问快，新用户免费额度 | [智谱开放平台](https://open.bigmodel.cn/usercenter/apikeys) |
| **Claude** | 推理能力强，适合复杂分析 | [Anthropic Console](https://console.anthropic.com/settings/keys) |
| **OpenAI** | 功能强大，但速率限制严格 | [OpenAI Platform](https://platform.openai.com/api-keys) |

支持的模型（节选）：OpenAI gpt-4o-mini / gpt-4o 等；Gemini gemini-2.0-flash-exp 等；Claude claude-3-5-sonnet 等；通义千问 qwen-turbo / qwen-plus / qwen-max；智谱AI glm-4-flash / glm-4-plus；SiliconFlow DeepSeek-V3、Qwen2.5、GLM-4 等。

### 基本操作

点击播放按钮（▶️）开始分析当前页面；点击月亮/太阳图标切换亮色/暗色主题；点击减号（−）最小化面板；按住标题栏拖拽移动面板位置。

### 技术说明与隐私

- 脚本智能提取页面标题、URL、Meta 描述、主要文章内容（`<article>`、`<main>`、`.content` 等）与段落文本；发送内容长度自动限制为 5000 字符
- 多个 AI 提供商统一接口，自动格式转换与响应解析，指数退避重试，请求冷却与速率限制保护
- API Key 使用 Tampermonkey 本地存储，不会上传；仅在用户主动点击时才发送数据到 AI 提供商；不收集浏览数据
- 自定义配置：编辑脚本中的 `CONFIG` 对象（`API_PROVIDER`、`MODEL`、`REQUEST_COOLDOWN` 默认 15000 毫秒、`CACHE_EXPIRY` 默认 3600000 毫秒）
- 兼容性：建议 Chrome 90+、Firefox 88+、Edge 90+

### 故障排除

- **429 速率限制**：切换到 SiliconFlow / Gemini / 通义千问，或等待 1-2 分钟后重试，检查 API 配额
- **点击分析无反应**：确认已配置有效 API Key 且有余额，查看浏览器控制台（F12）错误
- **面板显示异常**：可能与其他脚本冲突，尝试禁用其他脚本或清除缓存后重试

## 相关项目

- [威软工具箱（全部工具）](https://weiruan.org/index.php/tools/)
- [weiruan-nodeseek-EnhancedAssistant](https://github.com/weiruankeji2025/weiruan-nodeseek-EnhancedAssistant) — NodeSeek 论坛增强油猴脚本
- [weiruan-music-download](https://github.com/weiruankeji2025/weiruan-music-download) — 全网音乐下载油猴脚本

## License

[MIT](LICENSE)
