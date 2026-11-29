# 开发与贡献 / Development

## 中文

使用 Node.js 20+、Python 3 和桌面 Zotero。从主仓库获取源码后，在项目根目录运行：

```bash
npm ci
npm run check
npm test
npm run build
```

插件构建产物为 `build/codex-bilingual-reader.xpi`，用 Zotero 的从文件安装入口加载。PDF 全流程还需要单独配置外部引擎与模型服务，单元测试不会代替真实服务测试。

`src/` 包含功能模块，`addon/` 包含 Zotero 入口和界面，`scripts/` 包含运行与构建脚本，`tests/` 包含自动测试。PDF 图表测试在具备 PyMuPDF 时运行，真实 Codex 测试需手动启用。

提交前请保持修改范围清晰，并为行为修复补充回归测试。不要提交 API 密钥、个人配置、论文、翻译缓存或生成的运行环境。请参阅 [贡献指南](https://github.com/Mengqi97/codex-bilingual-reader-for-zotero/blob/main/CONTRIBUTING.md) 与 [安全说明](https://github.com/Mengqi97/codex-bilingual-reader-for-zotero/blob/main/SECURITY.md)。

插件采用 MIT 许可证；PDFMathTranslate-next、BabelDOC 等外部项目分别遵循自己的许可证。参考与致谢见 [README](https://github.com/Mengqi97/codex-bilingual-reader-for-zotero#readme)。

## English

Use Node.js 20+, Python 3 and desktop Zotero. Clone the main repository and run the commands above. Install `build/codex-bilingual-reader.xpi` through Zotero. End-to-end PDF translation still needs the external engine and a working model service; unit tests do not substitute for live-service testing.

Modules live in `src/`, Zotero integration/UI in `addon/`, runtime/build tools in `scripts/`, and automated tests in `tests/`. PDF visual-extraction tests require PyMuPDF; the live Codex smoke is opt-in.

Keep changes focused and include regression tests for fixes. Do not commit credentials, personal settings, papers, translation caches or generated runtimes. See the contributing and security guides linked above. The plugin is MIT-licensed; external engines and referenced projects retain their own licenses.
