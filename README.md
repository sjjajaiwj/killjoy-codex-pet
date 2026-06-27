# Killjoy Codex Desktop Pet

**无畏契约 VALORANT 哨卫特工 — 奇乐 (Killjoy) — Q版像素桌宠**

![Preview](preview.gif)

## 文件说明

| 文件 | 说明 |
|------|------|
| `spritesheet.png` | 1536×1872 精灵表，8列×9行，192×208/格，RGBA透明 |
| `pet.json` | Codex 桌宠配置文件，含帧数、帧率、动画映射 |
| `preview.html` | 浏览器预览页，可切换9种动画 |

## 精灵表动画布局

```
  列: 1    2    3    4    5    6    7    8
行1: 🧍待机  待机  待机  待机  待机  待机  (空)  (空)    ← idle (6帧)
行2: 🏃右跑  右跑  右跑  右跑  右跑  右跑  右跑  右跑    ← walk_right (8帧)
行3: 🏃左跑  左跑  左跑  左跑  左跑  左跑  左跑  左跑    ← walk_left (8帧)
行4: 👋挥手  挥手  挥手  挥手  (空) (空) (空) (空)      ← wave (4帧)
行5: 🦘蹲下  起跳  高空  下落  落地  (空) (空) (空)     ← jump (5帧)
行6: 😢沮丧  沮丧  沮丧  沮丧  沮丧  沮丧  沮丧  沮丧    ← sad (8帧)
行7: 🤔张望  张望  问号  张望  张望  张望  (空)  (空)    ← confused (6帧)
行8: 💡思考  思考  灵感  思考  思考  思考  (空)  (空)    ← working (6帧)
行9: 🎉弹跳  弹跳  ★星星  ★星星  弹跳  弹跳  (空)  (空)  ← celebrate (6帧)
```

## Codex 配置

将 `pet.json` 和 `spritesheet.png` 放入 Codex pet 目录即可自动识别。

### pet.json 示例

```json
{
  "name": "Killjoy",
  "displayName": "奇乐 (Killjoy)",
  "sprite": {
    "file": "spritesheet.png",
    "cellWidth": 192,
    "cellHeight": 208,
    "columns": 8,
    "rows": 9
  },
  "animations": {
    "idle": { "row": 0, "frames": 6, "frameTime": 150 },
    "walk_right": { "row": 1, "frames": 8, "frameTime": 80 },
    ...
  }
}
```

## 角色设计

- 原角色: Killjoy (Klara Bohringer) / 奇乐
- 来源: VALORANT by Riot Games
- 设计元素: 绿色毛线帽 · 大圆框眼镜 · 黄色短款夹克 · 黑色紧身裤
- 画风: 像素风 Q版 chibi (2.0头身)

## 许可

角色版权归 Riot Games 所有。本项目为粉丝创作，仅供个人学习使用。
