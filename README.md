# 润泽说 道可道之黄帝阴符经

> 三章通释（v1.0.0）：不与天争机，不与物争盗。

《黄帝阴符经》三百余字，三章三十一句。本书以唐李筌三百字本为底，参敦煌残卷，逐句解读：原句｜字源｜深解｜体系联动｜和合对照｜跨典互参。

## 读法

- 阅读版（单文件，断网可读）：`book/阴符经·阅读版.html`
- 母本（Markdown）：`book/润泽说 道可道之黄帝阴符经·通释.md`
- 线上：<https://q1z2q3-debug.github.io/daokedao-yinfujing/>

## 三辨

1. **五贼**：体为五行，用在相克裁制；相生为德，相克为贼；害中含恩，裁而后成。
2. **三盗**：天地、万物、人互为盗，循环取资，非掠夺；取而有还，用而有时。
3. **杀机**：天地杀机是代谢，人之杀机是私意造对立；杀是革故，非屠戮。

> 识天地自然之杀机，不启一己私欲之杀机；知万物互资之盗机，不生强取掠夺之盗心。

## 构建

```bash
python3 scripts/build_html.py
cp "book/阴符经·阅读版.html" docs/book.html
```

排版件 `scripts/daokedao_book.py` 与《坛经》共用；规格见系列 `润泽说-系列书管线/SPEC.md`。

## 许可

CC BY-NC-SA 4.0。底本为公有领域文本，解读文字版权归作者。
- 代码许可：本仓 `tools/`、`scripts/`、`app/` 内的构建代码与脚本采用 [MIT 许可](LICENSE-CODE)；正文内容、注释、译文、图版仍依根级 [CC BY-NC-SA 4.0](LICENSE)。

## 资产规程

- **安装包只走 Release**：APK 不入库、不经 GitHub Pages 分发；下载链接一律指向本仓 GitHub Release 资产，`apk/versions/` 仅作本地历代归档，不提交二进制。
- **图片一律 WebP**：位图优先导出 `.webp`；`.jpg/.png` 大图不进单文件 HTML 与 APK 包体。
- **不嵌 base64 大图**：单文件 HTML 与 APK 内只允许小图标／内联 SVG 走 base64，整幅插图外置为 WebP 或构建期资源。
