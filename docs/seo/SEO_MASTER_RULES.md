# 全站 SEO 总规范（SEO Master Rules）

- **适用站点**：逼哥机场测评 (`https://bigejichang.vip`)
- **最近更新**：2026-12-07

## 1. 信息架构与大词入口原则
- 采用 `核心行业大词 → 一级流量入口 → 二级专题集群 → 独立深度评测 → 知识库文章 → 长尾搜索文章 → 商业转化页面` 的树状语义结构。
- 严格遵循“一意图一页面”，避免多个页面争夺同一主搜索意图。
- 保留既有有效 Clean URLs（无 `.html` 后缀），禁止随意更改已收录 URL。

## 2. 页面元数据规范
- 每页必须具备唯一 `<title>`、唯一 `<meta name="description">`（80–160 汉字）、唯一 `<h1>` 与规范 `<link rel="canonical">`。
- 所有可索引页面必须输出 Open Graph 标签与有效 JSON-LD（首页 `Organization + WebSite + FAQPage`；专题聚合页 `CollectionPage + BreadcrumbList`；文章页 `Article + BreadcrumbList` + 按需 `FAQPage`）。
- 404 页面必须标注 `noindex, follow`，不得进入 `sitemap.xml`。

## 3. 内容真实性与商业披露
- 所有商业推广链接必须标注 `rel="sponsored nofollow noopener noreferrer"` 并在显著位置披露推广关系。
- 严禁编造测速数据、节点数量、搜索量、排名或承诺搜索引擎必然收录。
- 商业展示顺序与客观评测结论严格区分。

## 4. 技术 SEO 与提交通道
- `sitemap.xml` 仅包含真实存在、可索引的 Clean Canonical URLs。
- 提供 `sitemap.html` 与 `rss.xml` 辅助抓取与订阅。
- IndexNow 推送仅代表 API 接收成功（HTTP 200/202），不代表已被 Bing 收录。
