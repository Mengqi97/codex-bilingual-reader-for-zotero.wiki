# 文章卡 / Article cards

## 中文

文章卡把一篇论文整理为 **研究领域 → 研究问题 → 解决方法**，并列出主要结论、局限和证据页码。按问题切换查看相关领域与方法，避免全部连线挤在一起。

### 如何生成

1. 为论文准备已下载、可提取文字的原 PDF。
2. 配置并测试自己的模型服务。
3. 在右侧进入「文章卡/知识图」，生成文章卡。不必先全文翻译：有长期语料时优先复用，没有时可使用原 PDF 索引。
4. 对照证据页码检查结果，按需要保存 JSON、Markdown 或 Zotero 子笔记。

![文章卡：领域、问题与方法](https://raw.githubusercontent.com/Mengqi97/codex-bilingual-reader-for-zotero/main/docs/assets/article-card-preview.png)

### 适合用来做什么

- 回顾读过的论文，快速找回它研究的问题和方法。
- 整理相关工作，为人工比较多篇论文提供结构化材料。
- 沿证据页码核对总结，辅助准备组会和阅读笔记。

这是**单篇论文内部关系**，不是自动把多篇论文合成一个知识图。生成结果可能出错，应以英文原文和实际证据为准。人工维护的 `card-v1.user.json` 不会被重新生成覆盖。长期材料的保存方式见 [研究档案说明](https://github.com/Mengqi97/codex-bilingual-reader-for-zotero/blob/main/docs/RESEARCH_ARCHIVE.md)。

## English

Article cards organize one paper into research domains → questions → methods, plus findings, limitations and evidence pages. Switch research questions to focus the connections.

Prepare a downloaded, text-extractable original PDF and a working model service, then generate from the article-card tab. Full-document translation is not required: archived corpora are preferred when available, with an original-PDF index as a fallback. Verify the evidence and save JSON, Markdown or a Zotero child note as needed.

Cards help revisit papers, prepare reading notes and organize material for manual comparisons. They describe within-paper relationships, not an automatically synthesized cross-paper knowledge graph. Check generated content against the original paper. Regeneration preserves the manually maintained `card-v1.user.json`.
