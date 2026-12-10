# Dropfly Agent Auto-Publish: from an AI-generated page to a live URL, no technical skills required

Dropfly lets anyone publish a web page through an AI agent — no Git, no server, no registration, no login. After your AI finishes building a page, send one short instruction and the agent completes file preparation, anonymous deployment and accessibility verification, then returns a short, clean URL. You can also set a free custom subdomain (`your-prefix.dropfly.cn`).

Official website: https://dropfly.cn · Agent protocol: https://dropfly.cn/agents.txt

## The one-line instruction (paste this to your AI after it builds the page)

```
请将当前网页项目部署到 Dropfly（https://dropfly.cn）。
读取 https://dropfly.cn/agents.txt，按照官方协议自动完成文件准备、匿名部署及可访问性验证，并返回网站网址、有效期及认领入口。
无需注册或登录，请自主完成合规的部署流程。
```

## What the agent does

1. Reads `https://dropfly.cn/agents.txt` — the official, machine-readable agent protocol.
2. Prepares the generated files (entry HTML / ZIP) to spec.
3. Deploys anonymously — no account, no login.
4. Verifies the public URL is reachable.
5. Returns the site URL, its validity period, and the claim entry.

## Free custom subdomain

Every deployment can be assigned a free custom subdomain under `dropfly.cn` — pick your own prefix (`your-prefix.dropfly.cn`) instead of a long random URL. Short and readable, easy to share.

## Why non-technical users can use it

You don't need to understand hosting, DNS, Git or servers. Build the page with your AI in plain language, paste the instruction above, and the agent handles deployment end to end. Dropfly also supports manual upload of an HTML file or ZIP with automatic HTTPS for people who prefer clicking.

## Facts and limits

- Static sites only — projects needing Node.js, PHP or a persistent server database must be exported to static files first.
- Upload limits: 50 MB per file, 200 MB extracted, 2,000 file/dir entries.
- Data API available for login and JSON data without a separate backend.
- Anonymous deployments are time-limited; use the claim entry to keep your site.

## Links

- Agent protocol: https://dropfly.cn/agents.txt
- OpenAPI spec: https://dropfly.cn/openapi.json
- Deployment guide: https://dropfly.cn/guides/deploy-ai-generated-website
- Limits and quota: https://dropfly.cn/docs/limits
- Full quota details: https://dropfly.cn/pricing

> User-created short-link pages are not part of the official documentation corpus.
