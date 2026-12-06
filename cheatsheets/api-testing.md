# API Testing Cheat Sheet

**WebSleuth** · Web & API Security Cheatsheets

> Use only on authorized targets (your lab, TryHackMe, HackTheBox, or systems you own).

Methodology aligned to the **OWASP API Security Top 10 (2023)**. Focus: how to test, what evidence to capture, and how to describe impact for a report.

---

## 1. Prep: find and understand the API

### Discover the surface

| Source | What to look for |
|--------|------------------|
| Mobile / SPA traffic | Proxyman or Burp while using the app |
| JS bundles | `/api/`, base URLs, hardcoded paths |
| Docs | `/swagger`, `/swagger-ui`, `/openapi.json`, `/api-docs`, `/graphql` |
| Well-known | `/.well-known/`, `/v1`, `/v2`, `/rest`, `/gateway` |
| Wordlists | `ffuf` / `gobuster` on common API paths |

### Specs

- **OpenAPI / Swagger** — import into Burp, Postman, or Schemathesis for coverage.
- **GraphQL** — try introspection query (often disabled in prod; may work in labs):

```graphql
query {
  __schema {
    types { name kind fields { name } }
  }
}
```

Document: base URL, versioning, auth scheme, pagination style, error format.

---

## 2. OWASP API Top 10 (2023) — test notes

### API1: Broken Object Level Authorization (BOLA / IDOR)

**What:** Access object `{id}` belonging to another user.

**How to test**

1. Create two lab accounts (A and B).
2. As A, capture `GET/PUT/DELETE /resource/{idA}`.
3. Replay with `{idB}` (or B’s UUID) using **A’s** token.
4. Also try ids in body, headers, and nested JSON — not only the path.

**Example**

```http
GET /api/v1/invoices/1002 HTTP/1.1
Authorization: Bearer <token_user_A>
```

Change `1002` → `1003` (B’s invoice). Sensitive data returned ⇒ BOLA.

**Report:** endpoint, parameter, A/B proof, data exposed, fix = server-side ownership check on every access.

---

### API2: Broken Authentication

**What:** Weak token handling, credential stuffing surface, auth bypass.

**How to test**

- Replay without token / with expired token / with garbage token.
- Password reset / OTP: reuse tokens, brute small OTP space (lab rate limits).
- JWT: see §3 below.
- Session fixation / token in URL / tokens in logs or `Referer`.

**Report:** which control failed (expiry, binding, validation), exploitability, remediation (short TTL, rotation, lockout, secure storage).

---

### API3: Broken Object Property Level Authorization

**What:** Excessive data exposure **or** mass assignment (user can set privileged properties).

**How to test**

- Compare API JSON to what the UI shows — extra fields (`ssn`, `isAdmin`, internal ids)?
- On `POST/PUT/PATCH`, add properties the UI never sends:

```json
{
  "email": "user@lab.test",
  "role": "admin",
  "isVerified": true,
  "balance": 99999
}
```

- Try changing read-only fields (`id`, `ownerId`, `price`).

**Report:** property name, before/after, whether it persisted, fix = allowlist of writable fields + response filtering.

---

### API4: Unrestricted Resource Consumption

**What:** Missing rate limits, huge payloads, expensive queries.

**How to test**

- Rapid replay of login / OTP / search (observe lockout / `429`).
- Pagination: `?limit=999999`, deep pages.
- GraphQL: nested/complex queries (lab only; avoid DoS on shared platforms — stay gentle).
- Large body / file upload sizes.

**Report:** endpoint, observed limit (or lack), business impact, recommend rate limits, quotas, timeouts, max depth/size.

---

### API5: Broken Function Level Authorization (BFLA)

**What:** Low-priv user can call admin/privileged functions.

**How to test**

- Map admin endpoints from JS, swagger, or guessed paths (`/admin`, `/internal`, `/manage`).
- Call them with a normal user token.
- Change HTTP method (`GET` → `DELETE`) on sensitive routes.
- Role claim tampering in JWT (lab).

**Report:** function, required vs actual role, fix = deny-by-default RBAC on each route.

---

### API6: Unrestricted Access to Sensitive Business Flows

**What:** Abuse of legitimate flows (scalping, spam, coupon abuse) without extra controls.

**How to test**

- Automate purchase / signup / invite / redeem flows in lab.
- Skip UI steps; call the final API directly.
- Parallelize requests (race) where quantity is limited.

**Report:** flow abused, missing controls (CAPTCHA, velocity, unique constraints), business impact.

---

### API7: Server Side Request Forgery (SSRF)

**What:** Server fetches a user-supplied URL.

**How to test**

- Find params: `url`, `callback`, `webhook`, `next`, `image=`, `fetch=`.
- Point to a lab collaborator / local listener you control (e.g. Burp Collaborator in Pro, or your lab HTTP server).
- Try internal names only in **your** lab (`http://127.0.0.1`, metadata IPs) — never scan third-party infra.

**Report:** parameter, evidence of outbound fetch, impact (cloud metadata risk in real apps), fix = allowlist destinations, block link-local/metadata.

---

### API8: Security Misconfiguration

**What:** Verbose errors, open admin panels, bad CORS, default creds, unnecessary HTTP methods.

**How to test**

- Trigger 4xx/5xx — stack traces? SQL? paths?
- CORS: send `Origin: https://evil.lab` and check `Access-Control-Allow-Origin` + credentials.
- OPTIONS / TRACE; directory listing; swagger left enabled in “prod-like” labs.
- Security headers absence (informational).

**Report:** misconfig, evidence, harden config, disable debug, tighten CORS.

---

### API9: Improper Inventory Management

**What:** Shadow/old API versions still live (`/v1` after `/v2`), undocumented endpoints.

**How to test**

- Compare versions; test deprecated hosts.
- Content discovery for `/api/v0`, `/internal`, `/beta`.
- Older mobile app traffic against current backend.

**Report:** undocumented/old endpoint, risk, recommend inventory + decommission process.

---

### API10: Unsafe Consumption of APIs

**What:** Your API trusts data from third-party APIs without validation.

**How to test** (often design review + lab mocks)

- Map outbound integrations.
- If you can influence third-party data in a lab (mock server), inject unexpected types / oversized fields.
- Check whether redirects / URLs from partners are fetched blindly (SSRF-ish).

**Report:** trust boundary, missing validation/schema checks, recommend schema validation and least privilege toward dependencies.

---

## 3. JWT reference checks (authorized labs)

Decode payload (Base64URL) — inspect `alg`, `sub`, `role`, `exp`.

| Check | Idea | Notes |
|-------|------|-------|
| Missing verification | Alter claims (`role`→`admin`) without valid sig | Server must verify signature |
| `alg: none` | Header `{"alg":"none"}`, strip signature | Classic misconfig; many frameworks block this now |
| Algorithm confusion | `RS256` → `HS256` using public key as HMAC secret | Lab/educational; needs specific weak setup |
| Weak secret | Crack HS256 secret with wordlist (lab tokens only) | `hashcat` / `jwt_tool` in authorized contexts |
| `kid` injection | Manipulate key id path/header if server loads keys unsafely | Reference only; depends on implementation |

**Tooling:** [jwt.io](https://jwt.io) (inspect), Burp **JWT Editor**, `jwt_tool`.

Never use cracked/production tokens outside authorized scope.

---

## 4. Example mutation patterns

```http
# Strip auth
GET /api/orders/55 HTTP/1.1
Host: lab.example
# (no Authorization header)

# Horizontal privilege
GET /api/orders/56 HTTP/1.1
Authorization: Bearer <alice_token>

# Mass assignment
PATCH /api/users/me HTTP/1.1
Content-Type: application/json

{"displayName":"Alice","role":"admin"}

# Verb tampering
DELETE /api/users/56 HTTP/1.1
Authorization: Bearer <alice_token>
```

---

## 5. Reporting template (short)

| Field | Content |
|-------|---------|
| Title | e.g. BOLA on `GET /api/invoices/{id}` |
| Severity | Impact × likelihood (data type, auth bypass, etc.) |
| Asset / endpoint | Method + path |
| Preconditions | Roles / tokens needed |
| Steps | Numbered, reproducible |
| Evidence | Request/response (redact secrets) |
| Impact | Confidentiality / integrity / business |
| Remediation | Concrete server-side fix |
| References | OWASP API Top 10 item |

---

## 6. Tester tips

- Two accounts minimum for authz testing.
- Mutate **one** thing per request so results are clear.
- Prefer **Repeater** over spray-and-pray scanners for logic bugs.
- Save HAR / screenshots for portfolio writeups (lab data only).
- Map findings to OWASP names — recruiters recognize them.

---

## 7. Prevention summary

| Control | Helps against |
|---------|----------------|
| Per-object authz checks | BOLA |
| Strong token design + expiry | Broken auth |
| Allowlisted writable properties | Mass assignment |
| Rate limits & quotas | Resource consumption |
| Deny-by-default RBAC | BFLA |
| Allowlisted outbound URLs | SSRF |
| Hardened configs / no debug | Misconfiguration |
| API inventory & versioning | Improper inventory |
| Schema validation on ingress | Unsafe consumption / property issues |

---

Made by Shadow Mimo · Follow me on TryHackMe & HackTheBox
