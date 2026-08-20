# 拼贴风（Style 2）· 用户旅程拼贴长卷

把与极简风**完全相同的内容**，渲染成一张 **16:9 拼贴长卷旅程图**：
分阶段拆解卡在上、轴线拼贴长卷在下，列列对齐、序号一一对应，情绪编码进轴线高度。
产出 `HTML`（可浏览器截图 / 导入 Figma）与 `PNG`（1920×1080，直接进 PPT）。

## 依赖

- Python：`Pillow`、`numpy`、`opencv-python-headless`（GrabCut 粗抠用）
  ```
  pip install pillow numpy opencv-python-headless --break-system-packages
  ```
- 中文字体：**Noto Sans/Serif CJK**（长卷里的中文靠它渲染）。
  Debian/Ubuntu：`apt-get install fonts-noto-cjk`
- 可选：`wkhtmltoimage`（`--render` 时把 HTML 转成 PNG；没有就自己在浏览器截图）
- 浏览器打开 HTML 时会自动加载 Google Fonts（ZCOOL 海报体/手写体）；离线截图则回退系统字体。

## 用法

```
cd scripts
python build_collage.py --journey ../references/journey.json \
                        --people  ../references/people \
                        --out     ./out [--render]
```

- `--journey`：旅程内容 JSON（schema 见下）
- `--people` ：人物图文件夹，文件名对应每个 stage 的 `image` 字段
- `--out`    ：输出目录（生成 `_cut/` 抠图、`_scroll.png` 长卷、`*_拼贴风_16x9.html`(+`.png`)）
- `--render` ：额外导出 PNG（需 wkhtmltoimage）

先跑示例验证环境：`cd scripts && python build_collage.py --journey ../references/journey.json --people ../references/people --out ./out --render`

## 人物图怎么准备

### 方式一：AI 文生图（推荐）

使用 `gen_people_ai.py`（Pollinations.ai 免费接口，无需 API key）自动生成：

```bash
python gen_people_ai.py --journey <你的journey.json> --out people [--seed-start 20260700] [--force]
```

- 每阶段生成一张 600×800 白底人物图，风格统一为「杂志拼贴插画」。
- 默认 prompt 映射了常见阶段名（browse/navigate/try/decide/pay/leave 等）；也可在 journey.json 的每个 stage 加 `"prompt_ai": "自定义英文 prompt"` 覆盖默认。
- 生成结果存为 `people/<image字段名>.jpg`，直接作为 `build_collage.py` 的 `--people` 参数。
- 已存在的图片会跳过（不覆盖），加 `--force` 强制重新生成。
- **依赖仅 Python 标准库**，无需额外安装。

### 方式二：素材库 / 自备图片

- 每个阶段一张能表达该动作的人物图，命名与 JSON 里的 `image` 一致（可无扩展名）。
- **不需要手动 PS 抠图**：脚本自动粗抠——
  - 干净/浅色背景 → `"cut": "whitekey"`（最干净）
  - 杂乱背景 → `"cut": "grabcut"` + 给个大致框 `"rect": [x0,y0,x1,y1]`（0~1 比例）
  - `"cut": "auto"`：四角接近白就 whitekey，否则 grabcut
- 想更精细可先在联网环境用 `rembg` 批量抠成透明 PNG，再用 `"cut":"whitekey"` 直接读（透明底会被当作背景键掉）。
- 边缘**故意留毛糙**，正是拼贴质感，不用扣得很细。

## journey.json schema

```jsonc
{
  "slug": "到店消费",              // 输出文件名前缀
  "title": "到店消费",
  "subtitle": "用户旅程图",
  "meta": {
    "context": "线下精品咖啡 · 到店消费",
    "sample": "N=12", "date": "2026·07",
    "segments": [ {"label":"刚需","style":"outline"},   // style: outline|fill|dash
                  {"label":"流失","style":"dash"} ]
  },
  "insights_line": "<b>...</b> · <b>...</b>",           // 底部核心洞察一行（可含 <b>）
  "stages": [
    {
      "no": "01", "name": "起念·想喝", "quote": "附近有啥好喝的？",  // quote=关键所说所想
      "emotion": 72,                    // 0~100，编码进轴线高度（越高越正向）
      "image": "browse",               // 对应 people/ 里的文件名
      "prompt_ai": null,               // 可选：自定义 AI 文生图英文 prompt（覆盖默认映射）
      "cut": "grabcut",                // whitekey | grabcut | auto
      "rect": [0.02,0.02,0.98,0.99],   // grabcut 大致前景框（可选）
      "group": false,                  // true=人群/多人，不做“保留最大连通域”
      "accent": null,                  // null | "peak"(红日) | "valley"(灰圈)；缺省自动取最高/最低
      "scale": null, "lab": null,      // 可选：人物高度 / 标签在上("up")还是下("down")，缺省自动
      "touchpoints": ["地图·点评","闻香"],
      "behaviors": [ {"type":"arr","text":"看评分挑店"},
                     {"type":"drop","text":"太长转身走"} ],  // type: arr(行为) | drop(流失)
      "pain": "……",                    // 痛点
      "opportunity": "……"             // 机会点
    }
  ]
}
```

阶段数不限于 6：卡片与长卷会按阶段数自动均分列宽、对齐。

## 产物

- `_cut/NN.png` — 每阶段抠好的透明人物（可复用/微调）
- `people/*.jpg` — AI 生成的人物原图（`gen_people_ai.py` 产出，白底 600×800）
- `_scroll.png` — 轴线拼贴长卷（透明底，可单独用）
- `<slug>_拼贴风_16x9.html` — 16:9 成品（浏览器打开字体最佳）
- `<slug>_拼贴风_16x9.png` — 1920×1080，直接进 PPT（`--render`）

## 要改风格外观

- 配色/字号/卡片密度 → 改 `assets/collage/board.css`
- 长卷（轴线弧度、红日、散点、单色调、人物大小、标签）→ 改 `scripts/build_collage.py` 里的 `build_scroll()`
- 贴纸 → 换 `assets/collage/stickers/` 里的 png（bang/pin/clip/tape/idea），或改 `build_board()` 里的 `DECOS` 位置
- 人物风格 → 改 `scripts/gen_people_ai.py` 里的 `STYLE` 常量（控制 AI 生成人物的画风、色调、构图）
