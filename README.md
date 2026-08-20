# user-journey-map · 用户旅程图 Skill

> v1.5.1 · 从用户调研素材一键生成**用户旅程图**，两种风格（内容模型一致，只是渲染不同）。

## 预览

**Style 2 · 拼贴风（16:9 轴线长卷）**

![拼贴风示例](preview/style2-collage.jpg)

**Style 1 · 极简风（宽表提案）**

![极简风示例](preview/style1-minimal.png)

## 两种风格
| 风格 | 定位 | 产物 |
|---|---|---|
| **极简汇报风** | 团队对齐 / 走查 / 学术汇报 | 黑白灰宽表 HTML |
| **拼贴风** | 对外提案 / 融资路演 / 愿景展示 | 16:9 轴线长卷 HTML + PNG（可进 PPT / Figma）|

## 核心机制
- **前置询问三件事**：调研素材 / 主要用途 / 阶段划分——先问再做。
- **专家团迭代循环**：内置 9 位专家（AI 提示词、视觉叙事、UX 研究、反馈分析、行为助推、趣味体验、多元视觉、Ardot 设计、设计转代码），生成各环节分步审核把关、通过才进下一步。
- **共享内容模型**：触点 · 行为(含流失) · 5Why 根因 · 情绪 · 需求过滤 · 痛点/机会点 · 核心洞察。
- **拼贴数据驱动**：`journey.json` + 人物图 → GrabCut 粗抠 → 轴线长卷 → 16:9 板；缺图有素材库 + 关键词自助 + `gen_people_ai.py` 文生图补图。

## 目录结构
```
skill-user-journey-map/
├─ SKILL.md              # 技能主文档（前置询问 / 内容模型 / 两风格流程 / 专家团）
├─ _meta.json           # 技能元信息 v1.5.1
├─ README.md            # 本文件（GitHub 首页）
├─ preview/             # 成品预览图
├─ assets/
│  ├─ html_template.html # Style 1 极简风模板
│  └─ collage/           # Style 2 拼贴风：board.css / stickers / materials（素材库+清单）
├─ references/           # 可直接跑的示例：journey.json + people/
├─ scripts/              # build_collage.py（合成）/ cutout.py（抠图）/ gen_people_ai.py（文生图补图）
└─ experts/              # 9 位专家团 agent 及其子技能
```

## 快速开始（拼贴风）
```bash
cd scripts
pip install pillow numpy opencv-python-headless --break-system-packages
python build_collage.py --journey ../references/journey.json --people ../references/people --out ./out --render
```
详见 `assets/collage/README.md`（输入 schema / 抠图方式 / 缺图自助）。

## 依赖
Python：Pillow、numpy、opencv-python-headless；字体：Noto Sans/Serif CJK；可选 wkhtmltoimage（导出 PNG）。

## 授权
`preview/`、`references/people/`、`assets/collage/materials/` 中的图片为示例参考素材，授权未逐一核实；公开发布或对外交付前请替换为自有 / 商用授权 / CC0 素材。
