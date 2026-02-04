## 近期畅销榜产品看板（GitHub 分享版）

本仓库包含：
- `近期畅销榜看板.html`：可视化看板（本地/网页均可打开）
- `近期畅销榜产品基础信息汇总.md`：数据来源汇总（人工整理）
- `看板使用说明.md`：使用说明
- `index.html`：GitHub Pages 默认首页（自动跳转到看板）

### 1) 直接通过 GitHub 分享（不做网页）
把仓库链接发给别人即可，对方可以下载后本地打开 `近期畅销榜看板.html`。

### 2) 通过 GitHub Pages 分享成网页链接（推荐）
步骤：
1. 新建仓库并把这些文件上传到仓库根目录
2. 打开仓库 `Settings` → `Pages`
3. `Build and deployment` 选择：
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`（或 `master`） / `/(root)`
4. 保存后等待 1-2 分钟，GitHub 会给出访问地址（通常形如 `https://你的用户名.github.io/仓库名/`）

说明：
- 本看板图表会尝试从多个 CDN 加载 ECharts；若访问者网络完全无法访问外网，图表会降级为“仅表格+筛选”。

