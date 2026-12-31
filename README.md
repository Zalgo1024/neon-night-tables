# AI 赌场（可作弊）

中文单机游戏大厅，18 款游戏共用总筹码与结算层。

- **唯一游戏本体**：`AI 赌场（可作弊）.html` —— 单文件离线可玩，所有玩法改动只写这个文件。
- `index.html` + `*.webp` / `city.svg` / `instruments.opus` / `src/` 是由本体生成的**线上瘦版入口**：首屏 0.83MB、游戏源码与音乐按需加载，用于微信内置浏览器等弱网环境秒开；不单独维护，改动本体后重新运行 `.workbuddy/tools/build-wechat-lite.py` 即可同步。
- 在线地址：https://zalgo1024.github.io/neon-night-tables/
