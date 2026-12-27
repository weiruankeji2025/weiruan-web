> 🌐 [中文](README.md) | **English**

# Smart Web Page Analyzer — Tampermonkey Script

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-web)](https://github.com/weiruankeji2025/weiruan-web)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Website-weiruan.org-blue)](https://weiruan.org)

A userscript that uses AI to analyze web page content, providing smart summaries and related recommendations.

## Features

- 🤖 **Multiple AI providers**: OpenAI, Google Gemini, Claude, Qwen (通义千问), Zhipu AI (智谱AI), DeepSeek, SiliconFlow, OhMyGPT
- 🔄 **Dynamic model lists**: opening settings automatically fetches each provider's latest models (OhMyGPT needs no key; others use your saved key; Zhipu has no list endpoint, so a built-in list is used). If fetching fails it falls back to a built-in list, so retired models don't require a script update
- 📝 **Smart summaries**: extracts the page's core content and generates a concise summary
- 💡 **Key points**: summarizes the page's key information
- 🔗 **Related recommendations**: recommends quality related sites and resources based on the content
- 🎨 **Polished UI**: modern design with light/dark themes
- 📱 **Responsive**: the floating panel is draggable and doesn't block key content
- ⚙️ **Flexible configuration**: custom API provider and model selection
- 💾 **Smart caching**: analysis results are cached for 1 hour to avoid repeat requests

After analysis, four sections are shown: 📝 content summary, 💡 key points, 📑 content type, 🔗 related recommendations.

## Installation / Usage

### 1. Install Tampermonkey

- **Chrome**: [Chrome Web Store](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- **Firefox**: [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- **Edge**: [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd)
- **Safari**: [App Store](https://apps.apple.com/app/tampermonkey/id1482490089)

### 2. Install the script

Click the Tampermonkey icon, choose "Add a new script", paste the full contents of `webpage-analyzer.user.js` into the editor, and save (Ctrl+S or Cmd+S).

### 3. Configure the API

Visit any web page; the analyzer panel appears at the top right. Click the settings button (⚙️), choose an AI provider (Gemini, SiliconFlow or Qwen recommended) and a model, enter the corresponding API key, and save.

| Provider | Strengths | Get an API key |
|--------|------|----------------|
| **SiliconFlow** ⭐⭐ | Stable in China, latest models, free credit on signup | [SiliconFlow](https://cloud.siliconflow.cn/account/ak) |
| **Google Gemini** ⭐⭐ | Generous free quota, fast, stable | [Google AI Studio](https://aistudio.google.com/app/apikey) |
| **OhMyGPT** ⭐ | Unified endpoint, many models | [OhMyGPT](https://www.ohmygpt.com/) |
| **Qwen (通义千问)** | Fast access in China, free quota | [Alibaba Cloud console](https://dashscope.console.aliyun.com/apiKey) |
| **Zhipu AI (智谱AI)** | Fast access in China, free quota for new users | [Zhipu open platform](https://open.bigmodel.cn/usercenter/apikeys) |
| **DeepSeek** | Low price, fast access in China | [DeepSeek open platform](https://platform.deepseek.com/api_keys) |
| **Claude** | Strong reasoning, good for complex analysis | [Anthropic Console](https://console.anthropic.com/settings/keys) |
| **OpenAI** | Powerful, but strict rate limits | [OpenAI Platform](https://platform.openai.com/api-keys) |

Built-in fallback models (checked 2026-12; settings can refresh to each provider's live list):

| Provider | Default model | Fallback list (excerpt) |
|--------|----------|------------------|
| OpenAI | `gpt-5.4-mini` | gpt-6-luna / gpt-6-sol / gpt-6.1-sol / gpt-5.5 / gpt-4.1-mini |
| Google Gemini | `gemini-3.5-flash-lite` | gemini-3.8-flash / gemini-3.6-flash / gemini-3.1-flash-lite / gemini-4-hydrogen |
| Claude | `claude-sonnet-5-5` | claude-haiku-5-5 / claude-opus-5-5 / claude-fable-5-2 |
| Qwen (Bailian) | `qwen3.7-plus` | qwen3.8-flash / qwen3.8-max / qwen4-max |
| Zhipu AI | `glm-4.7-flash` | glm-5.3-flash / glm-5.4 / glm-5.3 / glm-4.7 |
| DeepSeek | `deepseek-flash` | deepseek-v4-pro |
| SiliconFlow | `deepseek-ai/DeepSeek-V4.1-Flash` | DeepSeek-V4-Pro / DeepSeek-V3.2 / Qwen3.6-35B-A3B / Qwen3-8B |
| OhMyGPT | `anthropic/claude-sonnet-5-5` | anthropic/claude-haiku-5-5 / openai/gpt-5.5 / openai/gpt-5.4-nano / zhipu/glm-5.3-flash, etc. (IDs must carry the vendor prefix; dynamic fetching preferred) |

> Retired models saved by old versions (e.g. gemini-2.0-flash-exp, the claude-3-5 series, unprefixed OhMyGPT models) are automatically migrated to that provider's default model on upgrade.

### Basic operation

Click the play button (▶️) to analyze the current page; the moon/sun icon toggles light/dark theme; the minus button (−) minimizes the panel; drag the title bar to move it.

### Technical notes and privacy

- The script extracts the page title, URL, meta description, main article content (`<article>`, `<main>`, `.content`, etc.) and paragraph text; sent content is capped at 5,000 characters
- Unified interface across AI providers with automatic format conversion and response parsing, exponential-backoff retries, request cooldown and rate-limit protection
- Model lists are fetched dynamically at runtime (`/models`); the built-in list is only an offline fallback. Unit test: `node tests/endpoint.test.js`
- API keys use Tampermonkey local storage and are never uploaded; data is sent to the AI provider only when you actively click; no browsing data is collected
- Custom configuration: edit the `CONFIG` object in the script (`API_PROVIDER`, `MODEL`, `REQUEST_COOLDOWN` default 15000 ms, `CACHE_EXPIRY` default 3600000 ms)
- Compatibility: Chrome 90+, Firefox 88+, Edge 90+ recommended

### Troubleshooting

- **429 rate limit**: switch to SiliconFlow / Gemini / Qwen, wait 1–2 minutes, or check your API quota
- **Clicking analyze does nothing**: confirm a valid API key with balance is configured; check the browser console (F12)
- **Panel displays abnormally**: it may conflict with other scripts — try disabling them or clearing the cache

## Changelog

### v1.1.0 (2026-12-21)
- Fixed a Gemini-breaking bug: the endpoint now includes `/{model}:generateContent` (previously requests hit the model-list endpoint and never returned a generation)
- Model lists for all eight providers updated to current mainstream models (table above); DeepSeek provider added; Qwen switched to the Bailian OpenAI-compatible endpoint
- OhMyGPT uses vendor-prefixed model IDs and prefers fetching `/v1/models` dynamically; other providers with list endpoints also support dynamic fetching and manual refresh
- Saved retired models auto-migrate to the default; OpenAI's new models use `max_completion_tokens`, and `temperature` (rejected by new models) is dropped uniformly
- Added unit tests `tests/endpoint.test.js` (endpoint construction / dynamic-list parsing / list hygiene)
- ⚠️ Not verified live: no API keys for the providers, so no real calls were made; model IDs were checked against each provider's public docs/lists as of 2026-12, and dynamic fetching can further correct them

## Related projects

- [WeiRuan Toolbox (all tools)](https://weiruan.org/index.php/tools/)
- [weiruan-nodeseek-EnhancedAssistant](https://github.com/weiruankeji2025/weiruan-nodeseek-EnhancedAssistant) — NodeSeek forum enhancement userscript
- [weiruan-music-download](https://github.com/weiruankeji2025/weiruan-music-download) — music download userscript

## License

[MIT](LICENSE)
