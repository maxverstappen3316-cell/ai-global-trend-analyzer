# AI Global Trend Analyzer

以世界地图为主视图的全球热点分析网站。双击 `index.html` 即可预览，也可以把它放在 GitHub Pages 的发布目录中。无需 npm、构建命令、后端或 API 密钥。

**预览时请保持联网。** 页面通过 CDN 加载 Tailwind CSS、Apache ECharts 和世界地图数据。界面、图标、业务逻辑及 40 条示例事件都在单个 HTML 中。

> 标有 `DEMO` 的事件、热度、历史曲线和 AI 摘要均为模拟内容。新增的战争冲突、国际事务和灾害救援条目用于展示重要公共议题，不能当作实时战况、灾情预警或新闻事实。来源链接用于了解相关机构或项目，不能用来证实示例事件。页面没有调用实时新闻或 AI 服务。

## 使用方式

| 功能 | 操作与效果 |
| --- | --- |
| 世界地图 | 悬停红点查看地区、标题、热度和趋势。热度越高，点越大。达到 8,000 的点带扩散光圈。 |
| 热点详情 | 点击红点打开详情，排行自动滚动到对应卡片。电脑从右侧滑出，手机从底部弹出。 |
| 排行定位 | 默认按热度降序。点击卡片主体定位并高亮地图点位，点击右侧箭头直接查看详情。可切换为按时间排序。 |
| 地图操作 | 用加减按钮缩放，用定位按钮复位。鼠标拖动平移，在全屏地图内可用滚轮缩放。手机可在放大或全屏后拖动。 |
| 搜索和分类 | 支持 `AI科技`、`战争冲突`、`国际事务`、`商业经济`、`社会民生`、`灾害救援`、`科技开源` 和全部。输入标题、地区、国家、洲别、标签或摘要中的关键词，地图、排行、概览和折线图一起更新。 |
| 搜索提交 | 输入时只做本地筛选。按回车或点击放大镜后，会在全部分类中复查一次。如果当前分类没有结果但其他分类有结果，页面提供“查看全部分类”。整张地图都没有匹配时，才会在当前窗口打开百度搜索。空输入、中文输入法组字过程中不会跳转。 |
| 概览 | 依次显示当前热点数、单条热度最高的地区、当天新增数、去重后的大洲数。日期和时间使用浏览器本地时区。 |
| 趋势图 | 默认显示近 7 天总热度，可切换近 14 天或 30 天。悬停或轻触查看单日数值。今日总热度等于筛选后各条热度之和。 |
| 快捷操作 | 首次按 `Tab` 可选择跳到排行。按 `/` 聚焦搜索框，用 `Tab` 选择红点或卡片，按 `Enter` 激活，按 `Esc` 关闭详情或退出全屏。支持系统的减少动态效果设置。 |

## 项目文件

```text
ai-global-trend-analyzer/
├── index.html     # 完整的单页网站
├── README.md      # 使用、部署与数据接入说明
└── .gitignore     # 排除本地配置和临时文件
```

## 发布到 GitHub Pages

### 1. 创建空仓库

在 GitHub 新建名为 `ai-global-trend-analyzer` 的空仓库。使用 GitHub Free 时请选择 **Public**。创建时不要生成 README、`.gitignore` 或许可证文件，避免远端出现另一份初始提交。

### 2. 初始化、提交并推送

在包含上述三个文件的目录中打开终端。确认 `index.html` 会位于仓库根目录。把命令中的 `YOUR_USERNAME` 替换为 GitHub 用户名或组织名。如果另取仓库名，也请修改命令和访问地址中的仓库名。

```shell
git init -b main
git add -- index.html README.md .gitignore
git status --short
git commit -m "Add AI Global Trend Analyzer dashboard"
git remote add origin https://github.com/YOUR_USERNAME/ai-global-trend-analyzer.git
git push -u origin main
```

首次使用 Git 且尚未配置提交身份时，在 `git init` 后、`git commit` 前执行以下两条命令，填写自己的提交姓名和邮箱。它们只设置当前仓库。

```shell
git config user.name "YOUR_NAME"
git config user.email "YOUR_EMAIL"
```

### 3. 选择 Pages 发布目录

1. 打开仓库的 **Settings → Pages**。
2. 在 **Build and deployment** 下将 **Source** 设为 **Deploy from a branch**。
3. 在 **Branch** 选择 `main`，目录选择 `/(root)`，点击 **Save**。
4. 在 **Actions** 查看部署状态。成功后打开 **Settings → Pages → Visit site**，或访问以下地址。

```text
https://YOUR_USERNAME.github.io/ai-global-trend-analyzer/
```

对于名称为 `YOUR_USERNAME.github.io` 的用户主页仓库，默认访问地址是 `https://YOUR_USERNAME.github.io/`。

页面右上角的 GitHub 按钮在标准 `github.io` 域名下会自动指向对应仓库。本地预览默认打开 GitHub 首页。使用自定义域名时，可以在 `index.html` 中填写 `GITHUB_REPO`。

```js
const GITHUB_REPO = 'https://github.com/YOUR_USERNAME/ai-global-trend-analyzer';
```

后续更新只需提交修改并推送到 `main`。

```shell
git add -- index.html README.md .gitignore
git commit -m "Update hotspot data and dashboard"
git push
```

## 如何替换真实数据

### 保持单文件结构

在 `index.html` 搜索 `// 替换为真实数据源`，将 `const hotspots = [...]` 中的示例对象换成实际数据。以下对象用于说明结构。

```js
{
  id: 101,
  title: '示例事件标题',
  region: '北京',
  country: '中国',
  continent: '亚洲',
  lng: 116.4074,
  lat: 39.9042,
  heat: 8900,
  trend: '升温',
  category: 'AI科技',
  summary: '经过核对的事件摘要。',
  time: '2026-12-18T09:30:00+08:00',
  url: 'https://example.org/news/101',
  source: '来源名称',
  tags: ['人工智能', '研究'],
  aliases: ['AI', '生成式人工智能']
}
```

| 字段 | 要求 |
| --- | --- |
| `id` | 每条事件使用唯一的数字或字符串，用于地图和列表联动。 |
| `title`、`region`、`country`、`summary` | 字符串。搜索会匹配标题、地区、国家、洲别、分类、摘要和标签。 |
| `continent` | 使用统一的大洲名称，例如 `亚洲`、`南美洲`，便于去重统计。 |
| `lng`、`lat` | 数字，十进制度。先经度后纬度，西经和南纬使用负值。 |
| `heat` | 非负整数。示例采用 0 到 10,000 的量表。低于 5,000 为低，5,000 至 7,999 为中，8,000 及以上为高。 |
| `trend` | `暴涨`、`升温`、`平稳`、`降温` 之一。 |
| `category` | `AI科技`、`战争冲突`、`国际事务`、`商业经济`、`社会民生`、`灾害救援`、`科技开源` 之一。`全部` 只用于筛选。 |
| `time` | 日期时间字符串，推荐带时区的 ISO 8601 格式。示例内的 `eventTime()` 仅用于生成相对时间。 |
| `url`、`source` | 真实报道的完整 HTTP(S) 地址与来源名称，建议使用 HTTPS。 |
| `tags` | 字符串数组。省略时以分类和地区作为标签。 |
| `aliases` | 可选字符串数组。用于补充简称、英文地名和常用搜索词，例如 `俄乌战争`、`Gaza` 或 `Middle East`。 |

### 接入公开 JSON 接口

如需每次打开页面时读取最新数据，可把 `const hotspots = [...]` 改为 `let hotspots = []`。在 `DOMContentLoaded` 回调内的 `initSparklines()` 后、首次 `applyFilters()` 前添加以下代码。回调已声明为 `async`。

```js
try {
  const response = await fetch('https://example.org/api/hotspots', {
    signal: AbortSignal.timeout(10000)
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const rows = await response.json();
  if (!Array.isArray(rows)) throw new Error('接口应返回事件数组');
  hotspots = rows;
} catch {
  const notice = document.createElement('p');
  notice.setAttribute('role', 'alert');
  notice.textContent = '热点数据读取失败，请检查网络并刷新页面。';
  document.querySelector('main').prepend(notice);
}
```

将示例 URL 换成允许跨域访问的 HTTPS 接口，并在数据进入页面前检查字段、坐标范围和 ID 唯一性。接口需要鉴权时，由服务端保管密钥。公开的 HTML、前端 JavaScript 和 Git 仓库都不适合存放密钥。

### 接入真实历史热度

`historyFor(rows, days)` 根据当前筛选结果生成模拟曲线。仅替换事件数组后，过去日期仍然使用模拟值。接入历史数据时，按事件 ID 和日期汇总热度，让函数按从早到晚的顺序返回 `days` 个 `{ label, value }` 对象。`label` 为月日文本，`value` 为数值。最后一天对应今天，倒数第二天用于计算较昨日的变化。

四张概览卡片上的小折线是装饰。正式展示历史数据时，可以替换 `initSparklines()` 的示例路径，或移除 `.sparkline`。核对事件、摘要、链接与历史数据后，再更新地图的 `DEMO` 标识、详情提示、页面描述和页脚声明。

## 常见问题

- **地图无法加载**　确认网络能访问 `cdn.jsdelivr.net` 或 `unpkg.com`，再点击地图上的“重试”。世界地图数据支持跨域读取，无需本地服务器。若自行改用本地 JSON，建议通过 HTTP 预览。
- **发布后返回 404**　检查 `main` 根目录是否直接包含小写的 `index.html`，并确认 Pages 使用 `/(root)`。不要在仓库根目录外再套一层项目文件夹。
- **图表和列表数量不一致**　排行统计事件条数，趋势图统计热度之和。切换分类或清空关键词即可查看相应范围。

## 依赖与开源说明

前端使用 Tailwind CSS 2.2.19 预编译样式、Apache ECharts 5.6.0 和原生 JavaScript。世界边界来自 Natural Earth 的 `world-atlas` 2.0.2 数据包，浏览器在本地把 `countries-50m.json` 转换为 GeoJSON。

Copyright © 2026 AI Global Trend Analyzer contributors。本站原创代码采用 [MIT 许可证](https://opensource.org/license/mit)（`SPDX-License-Identifier: MIT`）。第三方依赖和地理数据沿用各自的许可条款。

参考资料包括 [GitHub Pages 发布源配置](https://docs.github.com/zh/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)、[GitHub Pages 网站类型](https://docs.github.com/zh/pages/getting-started-with-github-pages/what-is-github-pages) 和 [World Atlas 数据说明](https://github.com/topojson/world-atlas)。
