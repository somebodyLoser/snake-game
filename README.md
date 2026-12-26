# 贪吃蛇 · Snake

一个纯前端、单文件的 HTML5 小游戏，无任何依赖、无构建步骤。

## 玩法

- 方向键 / WASD / 屏幕方向按钮 / 手指滑动 控制方向
- 空格：暂停或继续
- 点击画面：暂停或继续（手机上）
- 吃到红色食物 +1 分，速度随分数略微加快
- 最高分会保存在浏览器 localStorage 里

## 特点

- 单个 `index.html`，双击即可运行
- 自适应手机与桌面，画布按屏幕尺寸计算并支持高 DPI
- Canvas 2D 渲染，蛇身 HSL 渐变，食物带呼吸光晕
- 撞墙或撞到自己即结束，可一键重开

## 本地运行

直接用浏览器打开 `index.html` 即可；或：

```
python -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 部署

推送到 GitHub 后，在仓库 Settings → Pages 里选择分支 `main` / 目录 `/ (root)`，即可用
`https://<用户名>.github.io/<仓库名>/` 在手机上直接玩。

## 文件

- `index.html` — 游戏本体（含样式与逻辑）
- `README.md` — 本文件
