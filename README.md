# OpenGlyph Skills

让能调用工具、查看图片的大语言模型完成古文字识别、校勘、组字、写作和排印。用户说出想要的成果，模型按需读方法指引，调用当前环境里的 API 或 CLI，检查返回的文字和字图，再决定下一步。已有文字、IDS 或 GlyphWiki 标记可以直接在本机排印。

## 可以直接这样提要求

| 用户的任务 | 模型怎么做 | 交付什么 |
| --- | --- | --- |
| “把这两页竖排的字录下来，保留异体。” | 用 Omni 整页识别或逐行 OCR，保留 IDS、GlyphWiki 和普通文字。检查空页、截断和跳过的区域 | 带标记的原文、回执和缺项 |
| “看右起第三列这个字，找找有没有更像的字形。” | 对照原页和字框，取原图裁片，用 DINO 找相似形，对比部件和上下文 | 原图与候选对照、取舍理由或未定意见 |
| “把这个形组出来，给我一个能在 Word 里用的版本。” | 复用整字，或用 IDS、模板组字。预览后检查字体和映射 | 可编辑的 Word、字体包和构形依据 |
| “据这几页写篇异体字小考，给我竖排校样。” | 核查论点涉及的字形和引文，写有出处的文章。另存正文，送入本地工作台 | 文章、可读的注释、证据表和竖排 HTML |

## 四个入口 Skill

- [guwenzi-remote](guwenzi-remote/SKILL.md) 是总路由，根据目标、已有材料和工具选择起点，处理跨任务衔接。
- [guwenzi-read](guwenzi-read/SKILL.md) 处理 PDF 和图片、阅读顺序、OCR、字框、原图裁片与 DINO 检索。
- [guwenzi-compose](guwenzi-compose/SKILL.md) 处理整字复用、GlyphWiki、IDS、模板、原形字体和排印。
- [guwenzi-write](guwenzi-write/SKILL.md) 从材料和校勘记录起草文章，区分原文、作者意见和推断。

可直接使用任一专项指南。跨任务实例见[从 PDF 到文章和排印](guwenzi-remote/references/agent-runbook.md)。另见[工具对照](guwenzi-remote/references/tool-routing.md)、[命令示例](guwenzi-remote/references/atomic-cli.md)和[人机共改草稿](guwenzi-remote/references/local-workbench.md)。需要研发 OCR 与检测框对应模型时，先读 `guwenzi-read/references/ocr-bbox-alignment.md`。

## 在模型所在环境使用

将四个 `guwenzi-*` 目录连同各自的 `references/` 放在同一个 Skills 目录，重新加载。也可用 `guwenzi-tools >= 0.9.1` 一键安装（已有同名文件时加 `--force` 覆盖）：

```sh
python3 -m pip install -U 'guwenzi-tools[fonts,review]>=0.9.1'
guwenzi-tools agent install-skill --bundle --directory ~/.codex/skills
```

### 本地字库 `typeset-v1` 与离线工作台

`guwenzi-tools >= 0.9.1` 首次运行 `review-ui`、`workbench` 或 `typeset` 时会自动下载并逐文件校验 `typeset-v1` 本地字库（~85 MB，无需账号登录，默认优先国内魔搭社区、备源本仓库 GitHub Releases）到 `~/.cache/openglyph/typeset-v1`，之后纯离线使用。也可提前显式预装或手动下载：

```sh
guwenzi-tools setup-data
```

- 国内主源（魔搭社区）：https://modelscope.cn/models/QuantumPsi/OpenGlyph-Typeset-Data/resolve/master/typeset-v1.tar.gz
- 海外备源（GitHub Releases）：https://github.com/Open-Glyph/Open-Glyph-Skills/releases/download/typeset-v1/typeset-v1.tar.gz

只有终端时，模型可用 `guwenzi-tools agent guide --list --plain` 列出入口和参考页，再用 `guwenzi-tools agent guide read --plain`、`local-workbench --plain` 等按需读取。纯 `<ids>` 6 阶段组字无需 Node.js，仅 `<gw:…>` KAGE 回退需要 Node.js。

远端 OCR、检测、检索和模板处理需要相应的工具权限。只有对话能力的模型还需由宿主提供调用工具和查看图像的能力。

[MIT 许可](LICENSE)适用于本仓库。外部模型、字库、字体和软件沿用各自的许可。
