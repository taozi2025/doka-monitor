# Doka 竞品与达人监测

每日静态页面，来源仓库 `doka-growth`。

- 入口：`index.html`（按日期倒序列出）
- 单日：`<YYYY-MM-DD>.html`（自包含，图片 base64 内嵌，无外链）

## GitHub Pages 设置

Settings → Pages → Source 选 `Deploy from a branch` → 分支 `main` / 目录 `/ (root)` → Save。
约 1 分钟后访问 `https://<用户名>.github.io/<仓库名>/`。

## 更新

```bash
cd doka-growth
python3 scripts/web_report.py --all      # 重新生成 web/
cp web/*.html site/                      # 同步到发布目录
cd site && git add -A && git commit -m "update $(date +%F)" && git push
```
