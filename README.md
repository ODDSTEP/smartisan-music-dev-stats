# 锤子音乐 · 研发数据展示源

本仓库只做一件事：给「锤子音乐」App 的 **设置 → 支持开发者** 页面提供统计数据。

App 启动时会先显示内置数据（离线也有内容），随后从此仓库拉取 `dev_stats.json` 更新显示；网络失败或没响应时保留本地数据，用户也可在页面点「刷新数据」手动重拉。

## 数据文件

- `dev_stats.json`：6 个统计卡的数字 + 数据截止时间。

## 口径

数字来自《锤子音乐研发数据可视化报告（累加版）》，是可复现的静态统计，不估算、不冒充真机验证。更新数据时同步改 `dev_stats.json` 即可，App 无需升级就能拉到新值。

(raw 地址：`https://raw.githubusercontent.com/ODDSTEP/smartisan-music-dev-stats/main/dev_stats.json`)
