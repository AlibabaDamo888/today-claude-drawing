---
name: claude-drawing
description: "用代码一笔一笔画图（不调用任何生图模型）：内置 83 种画风——水墨、水彩、油画、浮世绘、像素、黏土定格、蓝晒、黑板板书、赛博朋克、等轴 2.5D、单线画、报童拼贴…只依赖 numpy + Pillow，可复现、可做「逐步画出」的动画。用户说「用代码画一张」时用。"
metadata:
  version: "today.1"
  today:
    category: visual
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# claude-drawing（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「画一张水墨山水」「想要不靠 AI 生图的可复现插画」
- **用**：做「一幅画被画出来」的过程动画
- **用**：配图需要固定风格且能改参数
- **不用**：照片级写实/带文字准确的商业海报
- **不用**：要人物一致性的漫画连载
- **不用**：视频渲染（只出图 + 分阶段快照）

## 怎么做

1. 选画风：看上游 SKILL.md 的画风表（83 种，每种有 lib 模块与范例）。
2. 写一个小 Python 脚本 `sys.path.insert(0,'scripts/lib'); from <模块> import <类>`，按该画风的接口调参即可（接口速查在 references/upstream-skill.md 第二节）。
3. 运行：`python3 my_draw.py out.jpg`，numpy+Pillow 就够；要动画就给分阶段快照（上游第四节）。
4. 回来检查：构图、留白、点睛色是否服从意图；不行就改参数，别换画风。

## 规则

- 先定「这幅画要让人一眼看到什么」，再选画风；不要堆风格。
- 固定随机种子，保证可复现。
- 长宽比与成图尺寸按用途给（配图 3:4 / 封面 16:9）。
