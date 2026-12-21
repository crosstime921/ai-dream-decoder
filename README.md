# 梦境解析 · DreamLens v2（真 AI 版）

昨晚的梦，别醒来就忘。

输入你的梦境描述，DreamLens 调用真大模型逐段解析：综合解读、意象拆解、
情绪与现实映射、一句话建议，还能继续追问、生成梦境画提示词和分享卡片。
没填 Key 时自动回退到本地词典解析，开箱就能用。

## v2 新功能

- **真 AI 解析**：接入 DeepSeek / 通义千问 / 豆包（火山方舟）或任意
  OpenAI 兼容接口，流式逐字输出，结构化中文解析
  （综合解读 → 意象拆解 → 情绪与现实映射 → 一句话建议 → 梦境画提示词中英双语）
- **追问对话**：解析完可继续聊，带完整上下文多轮对话，同样流式输出；
  内置快捷问题（与压力的关系、最关键的细节、反复做同一个梦怎么办）
- **梦境日记**：每次解析自动存入浏览器本地，可回看、展开、删除单条
- **分享卡片**：一键生成竖版梦境卡片图（梦境节选 + 核心解读 + 日期），
  下载 PNG 发朋友圈 / 小红书 / X
- **无 Key 回退**：保留 v1 的 36 类意象词典 + 情绪基调 + 幸运指数 +
  梦境画提示词，零成本先体验
- **贴心的错误提示**：Key 错误、额度不足、模型未开通、CORS 被拦，
  都给出中文原因和解决办法，不白屏

## 快速开始

直接用浏览器打开 `index.html`，或者部署到 GitHub Pages / 任意静态托管。
单文件、零外部依赖、移动端可用。

### 解锁真 AI 解析（填你自己的 Key）

点页面上方「⚙ 设置 AI 服务商与 Key」，选服务商、粘贴 API Key、保存即可。
这几家新用户都有免费/低成本额度，解析一次通常只要几分钱：

| 服务商 | 获取 Key | 说明 |
|---|---|---|
| DeepSeek（推荐） | [platform.deepseek.com](https://platform.deepseek.com) | 注册后在「API Keys」创建；充值几元能用很久 |
| 通义千问（阿里云百炼） | [bailian.console.aliyun.com](https://bailian.console.aliyun.com) | 新用户赠免费额度，在「API-KEY」管理中创建 |
| 豆包（火山方舟） | [console.volcengine.com/ark](https://console.volcengine.com/ark) | 新用户赠免费额度，需先在控制台开通对应模型 |
| 自定义 | 任意 OpenAI 兼容接口 | 填 Base URL（如 `https://api.openai.com/v1`）和模型名即可，也支持本地 Ollama 等 |

预设接口：DeepSeek `https://api.deepseek.com/v1`（`deepseek-chat`）、
通义 `https://dashscope.aliyuncs.com/compatible-mode/v1`（`qwen-plus`）、
豆包 `https://ark.cn-beijing.volces.com/api/v3`（`doubao-1-5-pro-32k-250115`）。

### 隐私说明

- **API Key 只保存在你这台设备的浏览器 localStorage 里**，
  不会上传到任何服务器（除了你选择的服务商本身），
  也绝不会写进本项目代码或仓库。换设备或清浏览器数据后需重新填写。
- 梦境日记同样只存本地浏览器，不联网同步。
- 真 AI 解析时，梦境文本会发送给你选择的服务商处理，
  请遵循该服务商的隐私政策；介意的话可用无 Key 的本地词典模式，完全离线。

## 说明

解析融合荣格分析心理学、睡眠科学与东方解梦传统，仅供娱乐与自我觉察，
不做吉凶预言，不构成医疗或心理诊断建议。
反复出现的噩梦如果影响生活，请考虑和专业人士聊聊。

## License

MIT
