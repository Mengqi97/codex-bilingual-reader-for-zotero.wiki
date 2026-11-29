# 阅读记录与隐私 / Reading history and privacy

## 中文

### 阅读足迹

从右侧「阅读日志」或「工具 → 论文阅读记录…」打开，主动勾选「记录阅读活动」。默认关闭，不追补过去记录。

- 热力图展示近 365 天，每篇每天累计活跃阅读满 1 分钟计入；不足一分钟仍显示在日志。
- 只统计前台 Zotero 内嵌 PDF；切换应用、非 PDF 页面或持续两分钟没有键鼠活动时暂停。
- 同一论文条目下的原文／双语 PDF 合并统计；跨午夜按本机日期拆分。
- 可选日期查看论文和时长，导出当天 Markdown 日志，或备份／导入 JSON。

统计是阅读活动近似值，不代表读完或理解了论文。阅读记录不调用 AI，不消耗 Token。

### 数据在哪里？

| 内容 | 本机位置 |
| --- | --- |
| 插件设置和 API Key | Zotero 配置目录中的本机首选项；请勿公开 `prefs.js` |
| PDF 运行环境 | `<Zotero 配置目录>/codex-bilingual-runtime/` |
| 长期研究材料 | `<Zotero 数据目录>/zotero-research-archive/` |
| 阅读记录 | 上述研究目录中的 `reading-history-v1.json` |
| 双语 PDF 和子笔记 | 对应 Zotero 论文条目下 |

插件配置目录与 Zotero 数据目录不是同一个目录。长期材料含论文正文或译文，阅读 JSON 含标题、条目键和日期等个人信息；备份前请确认保存位置安全。

### 换电脑与同步

阅读记录可手动备份 JSON，再在另一台电脑导入。重复导入不会重复累加同一记录，不同设备的时间会累加。长期研究档案请单独备份，API 密钥与本机运行环境在新电脑重新配置。

Zotero 文献同步不会自动同步这些插件本地档案；PDF 附件和笔记是否同步取决于 Zotero 自身的同步设置。不要把两台机器的运行目录直接混用，也不要把整个配置目录公开上传。

### 哪些内容会发给服务商？

全文翻译发送文档片段；划词翻译发送选区；问答发送参与证据和问题；文章卡发送用于总结的论文材料。使用前确认有权向所选服务提交文档。阅读记录本身保存在本机，不自动上传。

## English

Reading history is opt-in, available from **阅读日志** or Tools. It tracks active foreground Zotero PDF reading, pauses outside PDF tabs or after two idle minutes, and merges original/bilingual attachments under the same paper item. A paper contributes to the 365-day heatmap after one daily minute; shorter visits remain in the log. Activity is approximate and does not imply completion. No AI calls or tokens are used for recording.

Settings and API keys live in the local Zotero profile. PDF runtime files live under its `codex-bilingual-runtime` directory. Research archives live in `<Zotero data directory>/zotero-research-archive/`; reading history is `reading-history-v1.json` there. These directories are different. Archives may contain full paper text; history backups contain titles and item identifiers.

Export/import JSON to move reading history between computers; repeated imports are idempotent. Back up research archives separately and configure credentials/runtime on the new machine. Zotero library sync does not automatically synchronize these local plugin archives. Attachment/note sync depends on Zotero's own settings.

Translation, Q&A and card generation submit relevant document material to the selected provider. Ensure you have permission to send it. Reading activity itself is not automatically uploaded. Never publish API keys or your Zotero profile.
