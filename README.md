# today-claude-drawing

```yaml
skill: claude-drawing
repo: https://github.com/AlibabaDamo888/today-claude-drawing
for: Today (todayai.cn) local skill
category: visual
what: "用代码一笔一笔画图（不调用任何生图模型）：内置 83 种画风——水墨、水彩、油画、浮世绘、像素、黏土定格、蓝晒、黑板板书、赛博朋克、等轴 2.5D、单线画、报童拼贴…只依赖 numpy + Pillow，可复现、可做「逐步画出」的动画。"
use_when:
  - "「画一张水墨山水」「想要不靠 AI 生图的可复现插画」"
  - "做「一幅画被画出来」的过程动画"
  - "配图需要固定风格且能改参数"
not_for:
  - "照片级写实/带文字准确的商业海报"
  - "要人物一致性的漫画连载"
  - "视频渲染（只出图 + 分阶段快照）"
triggers:
  - "用代码画一张"
  - "水墨风插画"
  - "不要生图模型的插画"
  - "画个像素风咖啡店"
  - "有过程感的画"
skill_path: ~/.today/skills/user/claude-drawing/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-claude-drawing.git ~/.today/skills/user/claude-drawing
commands:
  - "读 references/upstream-skill.md 的完整流程（cloveric/claude-drawing-skill）"
input: "想画什么 + 画风（或让 AI 按题材选）"
output: "Python 绘图脚本 + 成图（jpg/png），可选过程快照"
runtime: "Python 3 + numpy + Pillow（本机已装）；lib/ 4.5MB，共 84 个风格模块"
upstream: https://github.com/cloveric/claude-drawing-skill
upstream_stars: "795"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [cloveric/claude-drawing-skill](https://github.com/cloveric/claude-drawing-skill)（2026-12-28：795 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-claude-drawing.git ~/.today/skills/user/claude-drawing
```

说「用水墨风画一张：夜雨孤舟」；或「用像素风画一家雨夜咖啡店」。脚本直接用 `scripts/lib/` 里的模块。

## 实测（2026-12-28，Today Linux 沙箱）

「lib/ 已搬入；实测：`pixel_rainy_cafe.py` 风格（lib/pixelart.py）用本机 python3 跑通，输出 220KB JPG；numpy、Pillow 可用」。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/lib/anime.py
scripts/lib/artdeco.py
scripts/lib/aurora.py
scripts/lib/ballpoint.py
scripts/lib/bauhaus.py
scripts/lib/blackfigure.py
scripts/lib/bluebook.py
scripts/lib/blueprint.py
scripts/lib/canvasboard.py
scripts/lib/cartoon.py
scripts/lib/cave.py
scripts/lib/chalk.py
scripts/lib/clay.py
scripts/lib/codex.py
scripts/lib/colorpencil.py
scripts/lib/colortown.py
scripts/lib/comic.py
scripts/lib/constructivism.py
scripts/lib/core.py
scripts/lib/crayon.py
scripts/lib/crt.py
scripts/lib/cyanotype.py
scripts/lib/cyberpunk.py
scripts/lib/delft.py
scripts/lib/dreamhills.py
scripts/lib/drybrush.py
scripts/lib/editorial.py
scripts/lib/flatvector.py
scripts/lib/flexoki.py
scripts/lib/gouache.py
scripts/lib/grading.py
scripts/lib/grainbook.py
scripts/lib/graphite.py
scripts/lib/illuminated.py
scripts/lib/inkpaint.py
scripts/lib/isometric.py
scripts/lib/jiangnan.py
scripts/lib/letterpress.py
scripts/lib/lineart.py
scripts/lib/lineprinter.py
scripts/lib/linocut.py
scripts/lib/lowpoly.py
scripts/lib/macpaint.py
scripts/lib/morph.py
scripts/lib/mosaic.py
scripts/lib/newscollage.py
scripts/lib/nocturne.py
scripts/lib/notebook.py
scripts/lib/obsidianui.py
scripts/lib/oilpaint.py
scripts/lib/oilpastel.py
scripts/lib/overlay.py
scripts/lib/panel.py
scripts/lib/papercut.py
scripts/lib/pastelui.py
scripts/lib/pastelvignette.py
scripts/lib/patch.py
scripts/lib/pencilbook.py
scripts/lib/penwash.py
scripts/lib/perler.py
scripts/lib/petroglyph.py
scripts/lib/pixelart.py
scripts/lib/poetichalloween.py
scripts/lib/popart.py
scripts/lib/rubberhose.py
scripts/lib/shadowpuppet.py
scripts/lib/silhouette.py
scripts/lib/sketchbook.py
scripts/lib/soft3d.py
scripts/lib/spotillo.py
scripts/lib/stainedglass.py
scripts/lib/stencil.py
scripts/lib/sticker.py
scripts/lib/stitch.py
scripts/lib/storybook.py
scripts/lib/sunlitgreen.py
scripts/lib/synthwave.py
scripts/lib/thermal.py
scripts/lib/tomb.py
scripts/lib/twilight.py
scripts/lib/ukiyoe.py
scripts/lib/vhs.py
scripts/lib/watercolor.py
scripts/lib/xray.py
```

## 致谢

- 上游：[cloveric/claude-drawing-skill](https://github.com/cloveric/claude-drawing-skill)

## 许可证

MIT，见 `LICENSE`。
