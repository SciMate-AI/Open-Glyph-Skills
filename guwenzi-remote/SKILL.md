---
name: guwenzi-remote
description: 用 OpenGlyph 处理古籍和古文字的跨任务请求，例如从扫描页核读异体、写文章并交付可编辑校样。按已有材料选择 OCR、bbox 字框、DINO 检索、组字、API、CLI 或本地排印工作台。
---

# 按交付目标使用 OpenGlyph

先明确用户要拿到什么，检查已有图片、文字、回执、字体和草稿。从能直接推进目标的材料开始。自行调用可用工具、查看图片和返回值、完成成品。不要把命令清单当作交付，也不用让用户逐项选工具。

| 用户想做什么 | 先做什么 | 何时继续 |
| --- | --- | --- |
| 录出指定页原文 | `guwenzi-read` 查看原页与阅读顺序，复用文字层或 OCR 回执，缺文再识别 | 核对范围、空页、截断和特殊标记。只要初稿就交稿 |
| 查一个疑字 / 调裁框 | `guwenzi-read` 从原字、整行和 bbox 入手，核实框的归属；需要可视化调框、改绑或人工核字时开 `review-ui` | 已有证据不足再裁字、查 DINO、比较候选。未定就注明分歧 |
| 查字头上古声韵与历代考释文献 | `guwenzi-tools lexicon search/head/lit`（需已 `guwenzi-tools login`）或网页 `/lexicon/`（简繁互通、支持 IDS 与按语全文检） | 核对原站与论文原文后引用；保留中文标准引文与 BibTeX，不凭索引摘要臆断 |
| 据材料写文章 | `guwenzi-write` 先找回答问题的原文和出处，写出完整段落 | 只回查影响论点的字句。要交校样时再排正文 |
| 组字或制字 | `guwenzi-compose` 看已有整字、结构、模板或原图哪一种能保留目标形体 | 核查渲染、字形来源与字体映射，读法另记 |
| 预览或排印已有标记 | `guwenzi-compose` 用 `typeset` 直接试排 TXT、回执或草稿 | 缺字才补字形。需要人机共同修改时开 `workbench`，按保存版本导出 |

例如“把第 12 页录下来，挑一个异体写篇说明，附 Word”。先看这页已有资料，录出原文。只回查要讨论的字形和引文。根据对照结果写短文，未定处照实保留。将含 IDS 或 GlyphWiki 标记的正文试排，检查缺字，再交可编辑文档及所需字体。详见[跨任务示例](references/agent-runbook.md)。

## 怎样选工具

- 本地能完成的写作、取证整理、可视化调框和排印直接做。`agent review` 整理 OCR 回执，传入 `--image` 可用匹配的专用检测框在本地裁字。`review-ui` 在本机浏览器打开 OCR 校对与裁框工作台（点字定位框、调框/补框、本地重裁并导出校订稿）。`typeset` 可无界面运行。`workbench` 供浏览器和本机 API 共享排印草稿。`guwenzi-tools >= 0.9.1` 首次运行 `review-ui`/`workbench`/`typeset` 时会自动从魔搭社区（备源 GitHub Releases）下载并校验 `typeset-v1` 本地字库（~85 MB），也可先执行 `guwenzi-tools setup-data` 预装。见[工作台](references/local-workbench.md)。
- 需要远端能力时看实际工具表。宿主管理页面与单元就沿用它的批次和写回接口。有 API 时按 schema 调用。有终端时对照 `guwenzi-tools --help` 与 `guwenzi-tools tools --server`。同一操作选一个入口，保留回执，避免重复上传或提交。见[工具对照](references/tool-routing.md)与[命令示例](references/atomic-cli.md)。
- 单独安装此入口或只有命令行时，可用 `guwenzi-tools agent guide --list --plain` 列出主题，用 `guwenzi-tools agent guide read --plain` 读取所需一篇。另有 `compose`、`write`、[文章示例](references/article-writing.md)。

## 怎样判断完成

保留原件及机器输出，修订另存。字框要能回到正确的输入图。检索相似、构形等价、释读确定和字体可用分别判断。IDS 更细的拆分可能表达同一字。保留原 Unicode、变体、IDS、GlyphWiki 名称与字形编号。

交付用户要求的成品，指出影响使用的缺项。无法看原图时不要声称已核图。某项服务缺失时继续处理现有材料，说明哪些判断还缺证据。
