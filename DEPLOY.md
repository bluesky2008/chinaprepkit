# ChinaPrepKit 1 分钟零成本上线指南

本压缩包已包含完整的 **SEO + GEO（AI 搜索引擎优化）** 静态站点文件：
- `index.html`：主应用（含 8 国语言 + 阿拉伯语 RTL + Open Graph + `WebApplication` & `FAQPage` JSON-LD + URL 参数直达 + 静态 GEO 问答区）
- `robots.txt`：同时放行 Google/Bing 与 ChatGPT/Perplexity/Claude 等 AI 检索爬虫
- `sitemap.xml`：主站与各核心工具直达链接站点地图
- `llms.txt`：专为 AI 搜索引擎准备的结构化事实与权威来源清单

## 上线步骤（Cloudflare Pages 免费部署）
1. 解压本压缩包得到文件夹。
2. 如先用免费二级域名测试（如 `chinaprepkit.pages.dev`），可直接在 `index.html`、`robots.txt`、`sitemap.xml`、`llms.txt` 中批量替换 `https://chinaprepkit.com` 为你的实际域名；正式绑定 `chinaprepkit.com` 时无需修改。
3. 打开 `index.html` 搜索 `PARTNER_LINKS`，填入你自己的 Trip.com / eSIM 联盟推广链接。
4. 登录 Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Direct Upload**，直接拖入解压后的整个文件夹点部署即可。
5. 上线后打开 **Google Search Console** 验证站点并提交 `sitemap.xml`。
