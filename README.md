# 锤子音乐 · 研发数据展示源

本仓库只做一件事：给「锤子音乐」App 的 **设置 → 支持开发者** 页面提供统计数据。

App 启动时会先显示内置数据（离线也有内容），随后从此仓库拉取 `dev_stats.json` 更新显示；网络失败或没响应时保留本地数据，用户也可在页面点「刷新数据」手动重拉。

## 数据文件

- `dev_stats.json`：6 个统计卡的数字 + 数据截止时间（锤子音乐 App 设置页线上取数，口径保持不变）。
- `history.json`：从本仓库历次提交中的 `dev_stats.json` 提取的真实历史快照（26 条，不含指标缺失条目）。
- `index.html`：开发数据展示页（在线版：https://oddstep.github.io/smartisan-music-dev-stats/ ），风格与 LyricForge-dev-stats 一致。

## 口径

数字来自《锤子音乐研发数据可视化报告（累加版）》，是可复现的静态统计，不估算、不冒充真机验证。更新数据时同步改 `dev_stats.json` 即可，App 无需升级就能拉到新值；GitHub Actions 会在 `dev_stats.json`/`history.json` 变化后自动重渲染 `index.html`，也可以手动执行 `python3 scripts/gen_page.py`。页面配置见 `stats_config.json`，渲染脚本只读取已有统计，不重算、不改写数字。

(raw 地址：`https://raw.githubusercontent.com/ODDSTEP/smartisan-music-dev-stats/main/dev_stats.json`)
