# 双语翻译 / Bilingual translation

## 中文

### 选择输出方式

- **保排版双语 PDF（默认）**：尽量保留原文图片、表格、公式和页面布局，输出可选中文字的中英对照文件，作为独立附件导入。可配置中文在左或右。
- **双语阅读页**：连续 HTML 阅读，支持上下对照、左右并排、仅译文、仅原文，左侧提供目录与原文页码提示。纯文本模式不依赖 PDF 引擎；补充原图需要可用的本地 PDF/PyMuPDF 环境。它不是原 PDF 排版的逐像素复制。

### PDF 引擎安装

先在设置中按顺序执行自动检测／安装与本地检查。**模型连接成功不等于 PDF 引擎配置成功**，两者需分别检查。

Windows 自动安装会下载外部运行环境，首次可能约 600 MB。手动安装前，点击设置中的「手动下载后放哪里？」查看当前机器的完整路径和结构。配置目录可通过 **帮助 → 故障排除信息 → 配置文件夹 / Profile Directory → 打开文件夹** 找到。

典型 Windows 手动解压结构如下，不能只移动一个 `pdf2zh.exe`，也不要多嵌套一层同名文件夹：

```text
<Zotero 配置目录>/codex-bilingual-runtime/
├─ scripts/                         # 插件部署的启动脚本
└─ .tools/
   └─ pdf2zh-next-staging-2.9.0-babeldoc-0.6.4/
      └─ pdf2zh/
         ├─ pdf2zh.exe
         ├─ runtime/pythonw.exe
         └─ site-packages/
```

不同下载版本的内部结构可能变化，请优先使用插件显示的说明。包含 `prefs.js`、`extensions` 的是配置目录；包含 `zotero.sqlite`、`storage` 的是数据目录。

macOS 可使用 PDFMathTranslate-next 的 uv 安装方式：

```bash
python3 -m pip install uv
uv tool install --python 3.12 pdf2zh-next
```

还需要 Node.js。使用本地 Codex 时需安装并登录 Codex。安装后重新打开 Zotero，运行 **自动检测/配置 macOS PDF 环境** 和本地检查。PDFMathTranslate-next/BabelDOC 是单独安装、遵循其自身许可证的外部引擎。

### 任务与速度

选中论文后从右侧或右键菜单启动；多选支持批量队列。打开「翻译设置」旁的 **翻译任务**，查看排队、运行、耗时、已处理片段、日志和失败原因，也可取消任务。符合恢复条件的任务可点击 **继续**，复用已有检查点；不保证源文件或配置变化后仍可复用。

PDF 版面分析、模型请求和生成输出是不同阶段；已完成片段数不是已完成 PDF 页数。支持模型请求并发，但并发过高可能触发服务商限流。以 DeepSeek API 为经验参考，普通 8 页论文通常约 10 分钟，并非速度保证。

只有服务商返回标准 `usage` 才能统计实际 Token；Codex CLI 不提供权威用量。手动单价计算的是估算费用，不代替服务商账单。

**页面宽度调整**是独立的后处理，主要裁减双语拼接中缝和页边空白，不需要重新翻译。使用预览检查是否裁掉图表；HTML 两栏比例则可拖动分隔线调整，双击恢复等宽。

## English

Preserved-layout bilingual PDF is the default: translated output is imported as a separate attachment, with selectable text and figures/formulas/layout retained where possible. Choose the translation side in settings. The optional continuous HTML reader offers stacked, side-by-side, source-only and translation-only views, an outline and source-page hints; it does not reproduce the original PDF layout exactly.

PDF output needs a separately installed engine in addition to a working model connection. Use automatic setup/detection and its local preflight. On Windows, manual-install help shows the exact runtime path and required folder structure; keep the complete distribution, not only the executable. The profile directory is available from Zotero's troubleshooting information and is distinct from its data directory.

On macOS, install Node.js and PDFMathTranslate-next using the uv commands above, then run the plugin's macOS environment detection. Codex mode additionally needs a working local login. External engines retain their own licenses.

Select one or more papers to start translation. **翻译任务**, beside translation settings, shows the queue, elapsed time, completed fragments and logs, with cancellation and eligible checkpoint resumption. Fragment counts are not page counts; layout analysis and PDF generation are separate stages. Concurrency can improve throughput but provider limits apply. An ordinary eight-page PDF often takes around ten minutes with DeepSeek API, as a reference rather than a guarantee.

Actual token counts require provider-reported `usage`. Manually calculated costs are estimates, not invoices. PDF page-width trimming is an independent post-processing action to reduce margins and the center gap; check the preview for clipping. HTML column proportions can be changed by dragging the divider, without retranslating.
