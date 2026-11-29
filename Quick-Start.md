# 快速开始 / Quick start

## 中文

1. 从 [Releases](https://github.com/Mengqi97/codex-bilingual-reader-for-zotero/releases/latest) 下载 `codex-bilingual-reader.xpi`，不需要下载源码或解压 XPI。
2. 在 Zotero 打开 **工具 → 附加组件 / 插件**，点击齿轮，选择 **从文件安装附加组件…**，选中 XPI。菜单名称随 Zotero 版本略有不同；若提示重启，请重启。
3. 打开 **工具 → Codex 中英对照设置…**，或右侧面板的 **翻译设置**。
4. 先选一篇已下载、可选中文字的 PDF，尝试右侧 **划词翻译**。默认必应免密钥；选区会发送给所选翻译服务。
5. 需要全文翻译、问答或文章卡时，再按 [模型配置](Models-and-API) 填好服务并测试。生成保排版 PDF 还要准备 [PDF 引擎](Bilingual-Translation)。

已有 Codex CLI、运行中的 Ollama（已下载模型）或 PaperLingo 配置时，可以先尝试设置中的 **快速开始**。自动检测不能代替模型登录、下载或服务商授权。

### 使用入口

- **右侧插件面板**：双语翻译、划词翻译、问论文、文章卡/知识图。
- **论文右键菜单 / 工具菜单**：启动全文翻译。
- **翻译任务**：位于「双语翻译」里的「翻译设置」旁边。
- **阅读日志**：右侧按钮，或「工具 → 论文阅读记录…」。首次需主动开启记录。

更新时下载新的 XPI，通过同一个安装入口覆盖安装，按 Zotero 提示重启。请勿删除 Zotero 数据目录来更新插件。

## English

1. Download `codex-bilingual-reader.xpi` from [Releases](https://github.com/Mengqi97/codex-bilingual-reader-for-zotero/releases/latest). Do not unzip it; source code is not required.
2. In Zotero, open **Tools → Add-ons / Plugins**, use the gear menu and **Install Add-on From File…**, then select the XPI. Restart if prompted.
3. Open the plugin's settings from Tools or **翻译设置** in its right-hand pane.
4. Open a downloaded, text-selectable PDF and try **划词翻译**. Keyless Bing is the default; selected text is sent to the chosen service.
5. For full-document translation, Q&A or article cards, [configure a model service](Models-and-API). Preserved-layout PDF output also requires the [PDF engine](Bilingual-Translation).

Quick setup can discover an existing Codex CLI, a running Ollama with a downloaded model, or PaperLingo settings. It does not create accounts, log in or download a model for you.

The right-hand pane provides translation, selection translation, Q&A and article cards. Translation tasks are beside translation settings. Reading history is available from **阅读日志** or Tools and must be enabled explicitly.

To update, install the new XPI through the same menu and restart if requested. Do not delete your Zotero data directory.
