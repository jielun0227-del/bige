# SEO 升级变更日志（SEO Changelog）

## 2026-12-07（V3.0 全站 SEO 大词入口升级）
- **商业链接更新**：将全站极连云（Jilianyun）跳转推广链接统一更新为 `https://haozevpn02.jlyvipaff.com/#/?code=PeduYWnr`（覆盖 `rankings.html` 与 `articles/jilianyun-review.html`）。
- **新增 2 篇高意图内容（Markdown + HTML）**：
  - `src/content/wiki/ai-tools-proxy-node-guide.md` → `articles/wiki-ai-tools-proxy-node-guide.html`
  - `src/content/compare/iepl-vs-iplc-vs-cn2-gia.md` → `articles/compare-iepl-vs-iplc-vs-cn2-gia.html`
- **首页大词入口重构**：升级 `index.html` Title、Description、H1，新增核心大词专题集群与二级场景直达区，修复侧边栏页脚品牌名并加入 HTML Sitemap / RSS 页脚入口。
- **全站结构化数据（JSON-LD）覆盖**：为全部 69 个规范 HTML 页面注入有效 JSON-LD（`Organization`、`WebSite`、`CollectionPage`、`Article`、`BreadcrumbList`、`FAQPage`）。
- **全站内链与性能升级**：为所有文章页补齐上下游专题延伸阅读模块，为非首屏图片启用 `loading="lazy"`。
- **技术 SEO 补全**：新建 `404.html`、`sitemap.html`、`rss.xml`，重建 `sitemap.xml`（69 个规范 Clean URLs）。
- **文档归档**：创建 `docs/seo/` 全套规范与配置文档及 `docs/reports/full_site_seo_upgrade_report.md`。

## 2026-12-05
- 新增 `dns-leak-and-fake-ip` 与 `clash-mihomo-vs-singbox` 两篇技术文章，扩展 Sitemap 至 66 URLs。

## 2026-11-26
- 修复 `sitemap.xml` 路由与 Canonical 不一致问题；新增 `links.html` 友情链接页及 2 篇 Wiki/Compare 文章。
