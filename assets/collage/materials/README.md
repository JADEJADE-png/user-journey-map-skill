# 拼贴风素材库

## 用途

存放经过用户同意入库的人物/场景图片，供后续旅程图自动匹配复用，减少重复找图的成本。

## 入库规则

- **必须征得用户同意**：每次旅程图完成后，skill 会列出本次使用的图片，询问用户是否同意加入素材库。
- 入库后图片复制到 `materials/` 目录，同时在 `materials_index.json` 登记标签。
- 入库图片**不绑定特定项目**，任何后续旅程图都可以检索复用。

## 索引文件

`materials_index.json` 记录每张图片的元信息，单条条目结构：

```json
{
  "id": "m001",
  "file": "walking_street_female_01.png",
  "tags": {
    "scene": "street",
    "action": "walking",
    "emotion": "neutral",
    "gender": "female",
    "age_group": "young"
  },
  "source": "user_upload",
  "added_date": "2026-07-03",
  "usage_count": 0
}
```

## 标签体系

| 维度 | 可选值 |
|------|--------|
| scene | indoor_office, indoor_home, indoor_cafe, indoor_shop, outdoor_street, outdoor_park, outdoor_transit, digital_screen |
| action | walking, standing, sitting, typing, talking, browsing, waiting, paying, entering, leaving |
| emotion | happy, neutral, frustrated, confused, excited, anxious, relieved, bored |
| gender | male, female, unspecified |
| age_group | child, young, middle, senior, unspecified |

## 检索优先级

当旅程图需要某阶段的配图时：

1. 先查 `materials_index.json` — 按 scene + action + emotion 三重匹配
2. 匹配到 → 直接复用
3. 未匹配到 → 触发 AI 图像提示词工程师生成提示词
4. 用户用提示词生成图片 → 跑完旅程图 → 询问是否入库
