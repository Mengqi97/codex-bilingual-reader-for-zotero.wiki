# 模型与 API / Models and API

## 中文

全文翻译、论文问答和文章卡使用你配置的模型；划词翻译可以独立使用免密钥服务。

### 方案一：第三方 API

1. 在插件设置选择 **API** 后端。
2. 选择对应服务商；OpenAI、DeepSeek 等可使用 Chat Completions 兼容接口。自定义服务需确认接口格式，不能把聊天网页地址当作 API。
3. 填写服务商提供的 **Base URL、API Key、模型名称**。以服务商说明和设置预设为准，避免重复拼接 `/v1` 或完整接口路径。
4. 加载模型列表，或手动填写账号实际有权使用的模型 ID。
5. 点击 **测试连接**，通过后再处理论文。连接测试不发送论文正文，但服务商可能对测试请求计费。

OpenAI、DeepSeek 等服务的 API 授权与聊天网页订阅通常分开；浏览器登录不能代替 API Key。不要将密钥放进 URL、截图或 GitHub Issue。

### 方案二：Codex CLI / App Server

先在本机确认 Codex 可正常调用，再选择插件的 Codex 后端。可执行文件路径指向 `codex` 程序；**Codex 配置目录**才是含 `config.toml` 的 `.codex` 文件夹，两者不能混填。自定义 API 提供商、模型与可用权限以本机 Codex 配置及服务商为准。

问论文支持 **关闭 / 低 / 中 / 高** 推理等级；服务商或模型不支持时，应调整设置或模型。推理等级不是扩大上下文窗口的开关。

### 划词翻译服务

右侧「划词翻译 → 服务配置与连通测试」可选择必应、Google 网页、火山网页、TransMart、MyMemory、有道等服务。免密钥不代表无限或永久可用；失败不会自动回退到付费模型。

DeepLX 需要自备服务地址，Google(API) 需要 Google Cloud 密钥；CNKI、海词、金山词霸保留兼容代理入口，不是全部开箱即用。详见 [服务说明](https://github.com/Mengqi97/codex-bilingual-reader-for-zotero/blob/main/docs/SELECTION_PROVIDERS.md)。

## English

Full-document translation, Q&A and article cards use your configured model. Selection translation can use a separate keyless service.

For API mode, choose a provider, enter its Base URL, API key and exact model ID, then run the connection test. OpenAI-compatible Chat Completions services include OpenAI and DeepSeek; check your provider's format and URL requirements. A chat website URL or browser login is not an API credential. Test requests do not contain paper text but may be billable.

For Codex CLI or App Server, verify Codex works locally first. The executable path points to the program; the Codex home is the `.codex` directory containing `config.toml`. Custom providers and model availability depend on your configuration and account permissions.

Q&A offers Off / Low / Medium / High reasoning. Support varies by provider/model; reasoning level does not change the context-window size.

Selection translation defaults to keyless Bing and has its own provider configuration and test. Keyless endpoints may be rate-limited or discontinued; failures do not automatically invoke a paid model. DeepLX and Google Cloud require your own configuration. See the [provider guide](https://github.com/Mengqi97/codex-bilingual-reader-for-zotero/blob/main/docs/SELECTION_PROVIDERS.md).
