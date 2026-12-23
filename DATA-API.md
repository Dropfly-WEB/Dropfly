# Dropfly Data API — quick start

Add a lightweight backend to a static site: app-user login and JSON storage via `fetch`, no server required.

## What it gives you

- JSON collections (like a "table")
- JSON records (rows inside a collection)
- App-user register/login
- Basic CRUD over records

Fits guestbooks, likes, todos, signups, polls and other lightweight interactions. It is not a database: no SQL, no joins, no transactions, no file storage.

## Free tier

- 10 MiB storage (shared across projects on one account)
- 1,000 JSON records
- 1,000 app users
- Free during public beta, no credit card, no auto-charge

Over quota, a collection stays readable and deletable but stops accepting new writes until space is freed.

## Three steps to connect

1. Deploy a static site (anonymous deploy works; a temporary link is fine to start).
2. Create a collection (e.g. `messages`) and set permission `publicRead` — anyone can read, writing requires login.
3. In API settings create a Public Key and add your page's actual origin (protocol + domain + port) to the allowlist. Save — the Public Key is shown in full only once, copy it now.

## Base URL and auth

- Base URL: `location.origin + "/api/data/v1"` (the Data API — `/api/v1/` is the deploy API, a different thing)
- Identify the project with header `X-Data-Api-Key: pk_...`
- App-user writes use `Authorization: Bearer <accessToken>` (the token returned by login, not your platform account)

## Key types (easy to confuse)

- `pk_` — Data API Public Key. Identifies the project, not a secret, goes in the frontend on every request.
- `dfly_` — Agent deploy API key. Different key, different purpose. Using the wrong one returns `INVALID_PUBLIC_KEY`.

## Minimal guestbook

```html
<script>
const API = location.origin + "/api/data/v1";
const PUBLIC_KEY = "pk_replace_me";
const headers = { "Content-Type": "application/json", "X-Data-Api-Key": PUBLIC_KEY };

// read: publicRead collections allow anonymous read
async function load() {
  const r = await fetch(
    API + "/collections/messages/records?page=1&pageSize=20&sortBy=createdAt&sortOrder=desc",
    { headers }
  );
  const j = await r.json();
  // items are in j.data.items
}

// login: get an app-user token before writing
async function login(username, password) {
  const r = await fetch(API + "/auth/login", {
    method: "POST",
    headers,
    body: JSON.stringify({ username, password })
  });
  const j = await r.json();
  localStorage.setItem("app_token", j.data.accessToken);
}

// write: wrap the payload in `data`
async function post(text) {
  const token = localStorage.getItem("app_token");
  const r = await fetch(API + "/collections/messages/records", {
    method: "POST",
    headers: { ...headers, "Authorization": "Bearer " + token },
    body: JSON.stringify({ data: { text } })
  });
  const j = await r.json();
}
</script>
```

## App users

- Register: `POST /api/data/v1/auth/register` with `{ username, password, profile: { displayName, avatar } }` — password is at least 8 characters.
- Login: `POST /api/data/v1/auth/login` returns an `accessToken`.
- Usernames are unique per deployment and case-insensitive (`Tom` == `tom`).
- Set a collection to `private` to scope records per app user — a logged-in user reads/writes only their own records.

## When not to use it

- Real membership/payments, complex queries, joins or transactions — use Supabase / Firebase / CloudBase or a custom backend.
- Storing files or attachments — the Data API stores JSON only.
- Data that will quickly exceed 10 MiB / 1,000 records.

> This document is maintained by one of Dropfly's operators. API paths and quota numbers are from the official docs and pricing page, verified 2026-12-23.
