# 本地工作台（排印 `workbench` 与校对裁框 `review-ui`）

`guwenzi-tools` 提供两个互补的**本机离线浏览器工作台**，均只监听 `127.0.0.1` 回环地址，无需账号，不上传原件：

- **`guwenzi-tools review-ui`（本地校对与裁框工作台）**：用于已有 OCR/Omni 回执与页面图时，在浏览器中**对照原图/去噪图核字、点字定位检测框（未对齐时虚线标示 OCR 粗位置）、拖动/增删/分类字框、手动绑定字与框、改字/编 IDS**，并离线导出重裁字图与校订回执。
- **`guwenzi-tools workbench`（本地排印工作台）**：用于已有正文、OCR JSON、校订稿或 `review-ui` 导出的 `reviewed_result.json` 时，**预览横排/竖排、渲染生僻字与 IDS/GlyphWiki 字体、导出 Word/HTML/PDF 与字体包**。

---

## 获取本地字库（`typeset-v1`）

本地渲染 `<ids>…</ids>`、`<gw:…>` 与扩展区生僻字需要 `typeset-v1` 数据包（压缩包 84.8 MiB，解压约 100 MiB，含 GlyphWiki 字形库、霞鹜文楷 `capture-kai.ttf` 与 KAGE 引擎；无需登录任何账号）：

- **自动下载（`guwenzi-tools >= 0.9.1` 默认开启）**：安装 `pip install -U 'guwenzi-tools[fonts,review]'` 后，首次运行 `review-ui`、`workbench` 或 `typeset` 时会自动下载并逐文件校验 SHA-256 到 `~/.cache/openglyph/typeset-v1`（优先国内**魔搭社区**，失败自动切换 **GitHub Releases**），之后永久离线使用。
- **显式预装命令**（推荐给 Agent / CI 提前就位）：
  ```sh
  guwenzi-tools setup-data                    # 自动双源下载并校验到 ~/.cache/openglyph/typeset-v1
  guwenzi-tools setup-data --mirror github    # 可选指定 modelscope 或 github，或 --url 自定义镜像
  ```
- **公开直链**（纯离线机手动下载解压到 `~/.cache/openglyph/`，或用 `--glyph-data` / `OPENGLYPH_TYPESET_DATA` 指定；完全禁网可加 `--no-download` 或设 `OPENGLYPH_NO_AUTO_DOWNLOAD=1`）：
  - 国内魔搭：`https://modelscope.cn/models/QuantumPsi/OpenGlyph-Typeset-Data/resolve/master/typeset-v1.tar.gz`
  - GitHub Releases：`https://github.com/Open-Glyph/Open-Glyph-Skills/releases/download/typeset-v1/typeset-v1.tar.gz`
- 纯 `<ids>` 6 阶段 `han_engine` 组字无需 Node.js；仅 `<gw:…>` KAGE 回退需要本机装有 Node.js。

---

## 本地校对与裁框工作台（`review-ui`）

```sh
# 直接打开 omni 输出目录（自动发现 result.json、denoised.png 及原图路径）
guwenzi-tools review-ui work/ocr

# 指定回执 JSON、原图和工作区；加 --no-browser 供 AI 读取本机 URL 后交给用户
guwenzi-tools review-ui work/ocr/result.json --image scan.png --workspace work/review-ui --no-browser
```

启动后首行输出 JSON，其中 `session["result"]["url"]` 是带临时会话 Token 的本机链接（`http://127.0.0.1:PORT/#TOKEN`）。

- **可视化核对与调框**：点击校对稿中的字，左侧画布自动标亮并平滑滚动到对应的检测框（基于几何锚点 + Omni-2 上下文对齐），并在检视区展示裁片预览；若该字未匹配到检测框，画布以**虚线框**标示 OCR 粗定位参考，并支持一键「按粗位置建框并绑定」。点击画布上的字框也会反向标亮并滚入对应的校对字。若本机已安装 `typeset-v1` 字库（默认 `~/.cache/openglyph/typeset-v1`，或通过 `--glyph-data` / `--font-pack` 指定），右侧校对稿会自动用 6 阶段 `han_engine` 与本地字库按真实字形渲染 `<ids>…</ids>`、`<gw:…>` 与生僻扩展区汉字，并支持顶栏一键切换「排印字形 / 原始标记」（复制时始终保留无损原码）。
- **导出产物**：工作区保留原始回执副本 `source.json`、可编辑草稿 `draft.json` 与 `history/` 修订历史。点击导出（或调用 `POST /api/export`）会在 `exports/r<版号>-<id>/` 下写出：
  - `text.txt` 与 `reviewed_result.json`（`openglyph.ocr-review.v1` 格式，可直接传给 `guwenzi-tools typeset` 或 `guwenzi-tools workbench` 排印）；
  - `crops/*.png`（按修改后的字框从原图或去噪图本地无损裁切）与 `box_manifest.json`；
  - `crops.json`（含 `source_asset_id` 时可供 `batch crop` 远端补裁）与打包好的 `review-export.zip`。
- **浏览器和 AI 共享草稿（回环 API）**：与 `workbench` 相同的乐观锁机制（读取 `revision`，保存用 `PUT /api/review`，冲突返回 HTTP 409）：

```python
import httpx

base, token = session["result"]["url"].split("/#", 1)
with httpx.Client(base_url=base, headers={"Authorization": "Bearer " + token},
                  trust_env=False, timeout=120) as api:
    state = api.get("/api/review").raise_for_status().json()["result"]
    draft = state["draft"]
    # 读取用户调整后的字框与文字，或直接触发本地裁片与校订稿导出
    exported = api.post("/api/export", json={"revision": draft["revision"], "crop_source": "original"}).raise_for_status().json()["result"]
```

---

## 本地排印工作台（`workbench`）

本地排印工作台用于已经有文字、OCR JSON、校订稿（含 `review-ui` 导出的 `reviewed_result.json`）、IDS 或 GlyphWiki 标记的情况。它不重新识别图片，也不替代来源和逐字台账。

## 命令行

```sh
guwenzi-tools typeset result.json --preview --output review
guwenzi-tools workbench result.json --workspace proof
guwenzi-tools typeset proof/draft.json --output delivery
```

离线包解压后，在装有 Python 3.12 和 Node.js 的电脑上启动，无需账号或远端服务。浏览器只连接回环地址，正文不会上传，工作台也不会调用 OCR 或 DINO。

```sh
python3.12 start.py workbench result.json --workspace proof
python3.12 start.py typeset result.json --preview --output review
```

有源码安装时，`openglyph-workbench` 与 `guwenzi-tools workbench` 使用同一入口。

预览先检查 `unresolved`、`warnings` 和 `glyphs`。缺字或未闭合标记会留在原位置并给出提示。正式导出会拒绝缺失字体，不会用空格、图片或相近字替代。

支持 UTF-8 文本、含 `text` 或 `result.text` 的 JSON、DSH 回执、OCR 校订稿和本地草稿。`<ids>⿰木木</ids>`、`<ids>⿰&u6728;水</ids>`、`<gw:ebag_s030-067>` 和带版本的字名会保留原标记。`⟦gwz:…⟧` 需要用 `--font-pack FONT MAP` 绑定已有字体。

HTML 预览保留横排或竖排方向。Word 和打印目前采用横排。PDF 需要本机 WeasyPrint 和 Pango。导出包保留标记原文、草稿、映射、字体哈希和使用说明。

## 浏览器和 AI 共用一份草稿

```sh
guwenzi-tools workbench result.json --workspace proof --no-browser
```

启动后从标准输出读取首行 JSON，示例中的 `session` 是这行 JSON 解析后的对象。`session["result"]["url"]` 是本机地址。链接带有临时会话信息，只在本机使用。浏览器可以拖入 TXT 或 JSON，修改文字、标题、方向、字号和行距，点击字形清单定位原文，再保存或导出。

AI 试排不写入草稿。需要写入时先读取当前 `revision`，用 `PUT /api/document` 保存，收到 HTTP 409 后重新读取并合并。导出使用保存后的版本号。

```python
import httpx

base, token = session["result"]["url"].split("/#", 1)
with httpx.Client(base_url=base, headers={"Authorization": "Bearer " + token},
                  trust_env=False, timeout=120) as api:
    doc = api.get("/api/document").raise_for_status().json()["result"]["document"]
    change = {"revision": doc["revision"], "writing_mode": "vertical-rl"}
    proof = api.post("/api/preview", json=change).raise_for_status().json()["result"]
    if not proof["unresolved"]:
        saved = api.put("/api/document", json=change).raise_for_status().json()["result"]["document"]
        exported = api.post("/api/export", json={"revision": saved["revision"]}).raise_for_status().json()["result"]
```

工作区保存原稿、修订历史和每次导出。正文仍然要保留来源图、字形记录和文章证据。工作台只解决可编辑预览和排印交付。
