# 偏轨 Off-Rail

> 你被送进公元 79 年之前三十年的庞贝。火山必喷，城里没人相信。

三天作品：单文件 HTML 互动游戏，AI 判定写进机制。

## 结构

- `index.html` 入口（最终交付物，自包含、禁 CDN）
- `src/` 开发期源码，构建时会被内联进 index.html
- `assets/` 图片与音频（构建时转 base64 内联）
- `docs/` 策划与分工文档

## 部署

Cloudflare Pages，项目名 `offrail`。
