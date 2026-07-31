<p align="center">
  <h1 align="center">OAuth 2.0 · Authorization Code + PKCE</h1>
  <p align="center">
    <img src="https://img.shields.io/badge/OAuth-2.0-blue" alt="OAuth 2.0">
    <img src="https://img.shields.io/badge/PKCE-S256-green" alt="PKCE S256">
    <img src="https://img.shields.io/badge/JWT-RS256-orange" alt="JWT RS256">
  </p>
</p>

---

A hands-on OAuth 2.0 playground with three servers: an **Authorization Server**, a **Client App**, and a **Resource Server**. Implements the Authorization Code grant with PKCE (S256) and RS256-signed JWT access tokens.

Built to understand OAuth internals: token exchange, scope validation, JWKS key distribution, and the PKCE challenge-verifier handshake.

> **Credits:** Original project by [@haris-bit](https://github.com/haris-bit/oauth-code-project).

---

## Bugs Found & Fixed

The original repo had two bugs that broke the entire flow:

1. **`invalid_grant` — PKCE validation fails**  
   `base64url()` in the auth server replaced `/` with `=` instead of `_`, so the recomputed code challenge never matched the stored one. Every token exchange was rejected.  
   → Fixed by changing `.replace(/\//g, "=")` → `.replace(/\//g, "_")`.

2. **`insufficient_scope` — JWT payload never reaches middleware**  
   `jose`'s `jwtVerify()` returns `{ payload }` (lowercase L), but the resource server destructured it as `{ payLoad }` (capital L). `req.user` was always `undefined`, so the scope check failed on every request.  
   → Fixed by matching the property name: `{ payload }`.

It was fun taking this up as a challenge to solve without the help of LLMs, not something I do daily.

---

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌────────────────┐
│  Client App  │────▶│ Auth Server  │     │ Resource Server│
│  :4000       │◀────│  :3000       │────▶│  :5000         │
└──────────────┘     └──────────────┘     └────────────────┘
```

## Quick Start

```bash
# Terminal 1 — Auth Server
cd auth-server && npm install && node index.js

# Terminal 2 — Resource Server
cd resource-server && npm install && node index.js

# Terminal 3 — Client App
cd client-app && npm install && node index.js
```

Open **http://localhost:4000** and click **Login**.
