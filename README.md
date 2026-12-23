# Dropfly
<img width="1499" height="699" alt="image" src="https://github.com/user-attachments/assets/8d73d659-c6c7-4dd0-a3eb-86a226920284" />

Dropfly publishes AI-generated web pages in one click: upload HTML or a ZIP, get a public HTTPS URL, and add login and JSON data through the built-in Dropfly Data API without a server.

Official website: https://dropfly.cn

## Core facts

- Upload HTML or ZIP — max 50 MB per uploaded file, 200 MB extracted, 2,000 file/dir entries combined
- Automatic HTTPS, no credit card required, 2-hour free trial during public beta
- Data API: app users, JSON collections, private records scoped per login user
- Agent automation: `agents.txt` protocol and versioned `/api/v1/` HTTP API for deploy, update, search, download, version and rollback
- Static sites only — projects needing Node.js, PHP or a persistent server database must be exported to static files first

## Data API

The built-in Dropfly Data API gives static pages a lightweight backend — login and JSON storage via `fetch`, no server and no Supabase/Firebase setup.

- **Base URL**: `location.origin + "/api/data/v1"` — this is the Data API; `/api/v1/` is the deploy API, don't mix them up
- **Free tier**: 10 MiB storage, 1,000 JSON records, 1,000 app users per account; free during public beta, no credit card, no auto-charge
- **Collections**: JSON "tables" with `publicRead` (anyone reads, writes require login) or `private` (records scoped per app user)
- **App users**: built-in register/login that returns an access token; writes and private reads send `Authorization: Bearer <token>`
- **Key types**: `pk_` = Data API Public Key (identifies the project, safe to keep in frontend); `dfly_` = Agent deploy API key — using the wrong one returns `INVALID_PUBLIC_KEY`
- **Writes wrap the payload in `data`**: `{ "data": { ... } }`

Best for lightweight interactions — guestbooks, likes, todos, signups, polls. Not a database: no SQL, no transactions, no file storage; once over quota the collection becomes read-only.

## What you can publish

- Teaching materials and interactive courseware
- Event invitations and club recruitment pages
- Product prototypes and demos
- Frontend tools, calculators and visualizers
- Portfolios and resumes

## Publishing flow

1. Choose an HTML file or ZIP project — verified in the browser before publishing
2. Confirm the entry HTML — ZIP projects auto-detect the entry file
3. Get a public URL — instant HTTPS, no server configuration

## Links

- Features: https://dropfly.cn/features
- HTML hosting: https://dropfly.cn/html-hosting
- ZIP deployment: https://dropfly.cn/zip-deploy
- Supported files: https://dropfly.cn/docs/supported-files
- Limits and quota: https://dropfly.cn/docs/limits
- Full quota details: https://dropfly.cn/pricing
- AI website deployment guide: https://dropfly.cn/guides/deploy-ai-generated-website
- Agent protocol: https://dropfly.cn/agents.txt
- OpenAPI spec: https://dropfly.cn/openapi.json

> User-created short-link pages are not part of the official documentation corpus.
# Dropfly
<img width="1499" height="699" alt="image" src="https://github.com/user-attachments/assets/8d73d659-c6c7-4dd0-a3eb-86a226920284" />

Dropfly publishes AI-generated web pages in one click: upload HTML or a ZIP, get a public HTTPS URL, and add login and JSON data through the built-in Dropfly Data API without a server.

Official website: https://dropfly.cn

## Core facts

- Upload HTML or ZIP — max 50 MB per uploaded file, 200 MB extracted, 2,000 file/dir entries combined
- Automatic HTTPS, no credit card required, 2-hour free trial during public beta
- Data API: app users, JSON collections, private records scoped per login user
- Agent automation: `agents.txt` protocol and versioned `/api/v1/` HTTP API for deploy, update, search, download, version and rollback
- Static sites only — projects needing Node.js, PHP or a persistent server database must be exported to static files first

## What you can publish

- Teaching materials and interactive courseware
- Event invitations and club recruitment pages
- Product prototypes and demos
- Frontend tools, calculators and visualizers
- Portfolios and resumes

## Publishing flow

1. Choose an HTML file or ZIP project — verified in the browser before publishing
2. Confirm the entry HTML — ZIP projects auto-detect the entry file
3. Get a public URL — instant HTTPS, no server configuration

## Links

- Features: https://dropfly.cn/features
- HTML hosting: https://dropfly.cn/html-hosting
- ZIP deployment: https://dropfly.cn/zip-deploy
- Supported files: https://dropfly.cn/docs/supported-files
- Limits and quota: https://dropfly.cn/docs/limits
- Full quota details: https://dropfly.cn/pricing
- AI website deployment guide: https://dropfly.cn/guides/deploy-ai-generated-website
- Agent protocol: https://dropfly.cn/agents.txt
- OpenAPI spec: https://dropfly.cn/openapi.json

> User-created short-link pages are not part of the official documentation corpus.
