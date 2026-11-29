# 常见问题 / Troubleshooting

## 中文

### 安装后看不到入口

确认插件在附加组件管理器中启用，按提示重启 Zotero，选中有本地 PDF 的论文，再查看右侧插件面板或工具菜单。多选时只显示适用的批量翻译与问答入口。请从 Release 下载 XPI，不要选择源码 ZIP。

### 模型连接成功，但 PDF 翻译失败

模型和 PDF 引擎是两项独立配置。先运行引擎自动检测与本地检查，核对启动器、引擎、Node/Python 路径；手动解压时保留完整目录结构。问答和纯文本划词翻译无需保排版引擎。

### API 报 401、403、404、429

- **401/403**：检查 API Key、账号权限和模型授权，不要贴出密钥。
- **404**：核对 Base URL、接口格式和模型 ID，避免重复接口路径。
- **429**：可能是速率限制或额度不足；查看服务商账单与限流说明，降低并发后重试。

Codex 返回 usage limit 时，先在本机核对它实际使用的账号／API 提供商和配置目录；浏览器聊天额度与 API 余额不是同一个概念。`config.toml` 解析失败时按报错位置修复文件，再测试。

### 任务很慢或看起来卡住

打开「翻译任务」查看所处阶段、最近日志与完成片段数。版面分析和最终 PDF 生成不等于模型翻译阶段；某些阶段没有新的翻译片段。网络延迟、推理强度、文档复杂度、限流和重试都会增加时间。需要停止时用任务取消；进程已退出但界面仍显示运行时，先刷新任务状态。可恢复的任务再点「继续」。

### 划词没有译文

确认当前服务和网络状态，执行该服务的连通测试，再缩小选区重试。免密钥服务可能限流或失效，可以手动切换服务；不会自动调用付费模型。扫描 PDF 需先 OCR，插件不内置 OCR。

### 中文、选中文字或排版异常

先确认使用的是新生成的可选文字 PDF，而非旧的图像输出。复杂公式、表格、字体或扫描件仍可能有兼容问题。保留原 PDF，记录出错页码并提交最小可公开复现示例；不要把私人论文直接附在公共 Issue。

### 如何反馈

在 [Issues](https://github.com/Mengqi97/codex-bilingual-reader-for-zotero/issues) 提供 Zotero／插件／系统版本、功能入口、复现步骤、脱敏错误与截图。遮住 API Key、私人文件路径和不便公开的论文内容。不要上传 `auth.json` 或完整 `prefs.js`。

## English

- **No entry point:** confirm the add-on is enabled, restart if prompted, select a paper with a local PDF and check the right-hand pane/Tools. Install the Release XPI, not the source ZIP.
- **Model test passes but PDF fails:** the external PDF engine requires separate setup and preflight. Check all paths and retain the complete engine distribution.
- **401/403:** inspect credentials and model permissions. **404:** inspect Base URL, API format and model ID. **429:** inspect rate limits/credit and reduce concurrency.
- **Codex errors:** verify its actual account/provider and config directory locally. Fix any reported TOML error before retrying.
- **Slow or stalled task:** check the task stage, latest logs and completed fragments; layout analysis and final rendering are separate from model requests. Cancel from the task UI, refresh stale status, then resume only when eligible.
- **No selection translation:** test the provider, check the network and try a smaller selection. Keyless endpoints can stop working; switch providers manually. Scanned PDFs need OCR first.
- **Font/layout/selection issue:** check that you opened the new selectable PDF rather than an older rasterized output. Complex documents can still fail. Preserve the original and supply a minimal public example if possible.

Report issues with Zotero/plugin/OS versions, reproduction steps and redacted errors. Never attach credentials, `auth.json`, full `prefs.js` or private documents.
