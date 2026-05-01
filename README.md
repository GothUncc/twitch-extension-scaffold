# Twitch Extension Scaffold

**Production-ready boilerplate for building Twitch extensions.**
EBS (Node.js + Express) · React + Vite frontend · Real-time PubSub · Docker-ready.

→ **[Get the scaffold on Gumroad — $25](https://gothuncc.gumroad.com/l/gtaay)**

---

## The problem

Building a Twitch extension means fighting through outdated documentation until you hit one of a handful of non-obvious gotchas that aren't in Twitch's official docs. This scaffold solves all of them upfront.

### The #1 mistake that causes mysterious 401s

```js
// What every tutorial shows you — causes "invalid signature" on every request
const secret = process.env.TWITCH_EXTENSION_SECRET;

// What actually works — Twitch base64-encodes the secret in the dev console
const secret = Buffer.from(process.env.TWITCH_EXTENSION_SECRET, 'base64');
```

### The PubSub rate limit that silently drops your messages

Twitch enforces 1 PubSub message per second per channel. Exceed it and messages are dropped with no error. The scaffold includes a per-channel queue that drains at 1100ms intervals.

### The Vite config that makes your assets 404 on the CDN

Twitch CDN serves assets from a path like `/extensions/abc123/1.0.0/viewer.html`. Without `base: './'` in your Vite config, every asset reference is absolute and 404s after upload.

### The Cloudflare caching problem

If you proxy your EBS through Cloudflare, API responses get cached and every viewer sees the same state regardless of their JWT. Every dynamic endpoint needs `Cache-Control: no-store`.

---

## What's included

```
ebs/                          Node.js + Express EBS
  src/
    middleware/auth.js        JWT verification + role guards (viewer / mod / broadcaster)
    lib/pubsub.js             Rate-limited PubSub broadcaster
    db/index.js               libSQL (SQLite) setup
    db/migrate.js             Safe additive migration runner — reruns on every start
    routes/health.js          Health check
    routes/example.js         Example viewer + mod endpoints with PubSub broadcast

extension/                    React + Vite extension frontend
  src/
    viewer/main.jsx           Viewer panel — auth, EBS fetch, PubSub listener
    config/main.jsx           Live Config panel — broadcaster dashboard
    shared/api.js             Typed EBS client
  vite.config.js              Multi-entry build + mkcert HTTPS + base: './'
  viewer.html / config.html

docker-compose.yml            One-command deploy
README.md                     Setup guide that explains the gotchas, not just the happy path
```

---

## Built from a production extension

This scaffold is derived from a live Twitch extension running on a real channel. Every documented gotcha is something that burned real development time. The JWT decode, the PubSub queue, the Vite config, the cache header — all are solved and explained.

---

## Get it

**[Download on Gumroad — $25](https://gothuncc.gumroad.com/l/gtaay)**

One-time purchase · MIT license · Zip file, no DRM
