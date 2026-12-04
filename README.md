# 简讯 · BRIEF — 每日简报前端（lily-relay.top）

## 目录结构
- `index.html`：单文件响应式阅读页（零外部依赖，直接部署到 Cloudflare Pages）。
- `data/index.json`：日期索引列表（按降序存放所有可浏览的简报日期）。
- `data/latest.json`：最新一期简报数据（页面打开时默认优先读取）。
- `data/YYYY-MM-DD.json`：按日期归档的每日简报文件（如 `2026-12-05.json`）。

## 每日自动发布流程（莉莉 02:30 定时任务）
1. 生成当天日期文件 `data/2026-12-06.json`；
2. 同步覆盖写入 `data/latest.json`；
3. 将新日期追加到 `data/index.json` 的 `dates` 数组中并更新 `latest` 字段；
4. 推送至 `lily-relay.top` 仓库触发 Cloudflare Pages 自动部署（无需改动 `index.html`）。

## 本地预览注意
由于浏览器的 `file://` 安全限制会拦截 `fetch('data/latest.json')`，本地测试时请在项目根目录启动任意静态服务器查看（例如 `npx serve .` 或 `python -m http.server 8080`）。
