# Burp Suite Cheat Sheet

**WebSleuth** · Web & API Security Cheatsheets

> Use only on authorized targets (your lab, TryHackMe, HackTheBox, or systems you own).

Burp Suite is the industry-standard intercepting proxy for web application security testing. This sheet covers the **Community** workflow plus notes on **Professional** features.

---

## 1. Core tools at a glance

| Tool | Role |
|------|------|
| **Proxy** | Intercept, view, and modify browser ↔ server traffic |
| **Target** | Site map, scope definition, issue overview |
| **Repeater** | Manual request editing and resend |
| **Intruder** | Automated payload positions (fuzzing / brute in lab) |
| **Decoder** | Encode / decode / hash (URL, Base64, HTML, Hex, etc.) |
| **Comparer** | Diff two requests or responses |
| **Logger** / **Logger++** | Full traffic history (extension recommended) |
| **Extender** | Load BApp extensions |

---

## 2. Initial setup

### Browser proxy

1. Burp → **Proxy → Proxy settings** — note listener (`127.0.0.1:8080` by default).
2. Configure browser (or system) proxy to that listener, **or** use **Burp’s browser** (embedded Chromium) for zero config.
3. **Proxy → Intercept** — turn **Intercept off** while browsing to map; turn **on** when you need to edit live.

### Install Burp CA

1. With browser proxied, visit `http://burpsuite` (or **Proxy → Proxy settings → Import / export CA certificate**).
2. Install / trust the certificate in the browser or OS trust store.
3. Confirm HTTPS sites show decrypted request/response bodies in Burp.

### Project hygiene

- Save a **project file** per lab (Pro) or export site map / selected items (Community).
- Turn off intercept when not actively editing — avoids “hung” pages.

---

## 3. Scope

**Why scope matters:** keeps Intruder/Repeater/extensions focused and reduces accidental traffic to out-of-scope hosts.

1. **Target → Scope** → add the lab host (e.g. `*.thm` box IP / hostname).
2. Optionally enable **Use advanced scope control** (regex include/exclude).
3. In **Proxy → HTTP history**, enable **Show only in-scope items**.
4. Right-click a host in Site map → **Add to scope**.

**Exclude:** logout, analytics, third-party CDNs, payment providers (unless explicitly in scope).

---

## 4. Standard manual workflow

```
Browse (Intercept off) → Site map grows
        ↓
Identify interesting endpoints (auth, ID params, admin, upload, API)
        ↓
Send to Repeater → mutate one variable at a time
        ↓
Confirm finding → document request/response → impact & fix
```

### Proxy → Repeater

1. Find request in **HTTP history** or Site map.
2. Right-click → **Send to Repeater**.
3. Edit method, path, headers, body; click **Send**.
4. Compare status, length, and body across variants.

### Useful Repeater checks

| Test | Mutation |
|------|----------|
| Auth required? | Remove `Cookie` / `Authorization` |
| IDOR / BOLA | Change numeric / UUID resource id |
| Method tampering | `GET` ↔ `POST` ↔ `PUT` ↔ `DELETE` |
| Mass assignment | Add `"role":"admin"`, `"price":0` in JSON |
| Content-Type | `application/json` ↔ `x-www-form-urlencoded` |

---

## 5. Intruder attack types

Mark payload positions with `§` (Intruder auto-marks params; refine manually).

| Type | Behavior | Good for |
|------|----------|----------|
| **Sniper** | One payload set; each position fuzzed separately | Single-parameter fuzz (IDs, one header) |
| **Battering ram** | Same payload into all positions at once | Same token in multiple fields |
| **Pitchfork** | Parallel iteration of multiple sets (lock-step) | Username + matching password from paired lists |
| **Cluster bomb** | Cartesian product of payload sets | Username × password (small lists in labs) |

### Practical tips (Community)

- Community Intruder is **throttled** — keep lists small; prefer Repeater for logic bugs.
- Grep match: **Options → Grep - Match** for strings like `admin`, `error`, `Welcome`.
- Sort results by **status** or **length** to spot anomalies.
- Prefer Intruder for discovery (enum IDs, find hidden params); confirm impact in Repeater.

---

## 6. Match / replace

**Proxy → Match and replace** — rewrite requests/responses on the fly.

| Example rule | Use |
|--------------|-----|
| Remove `If-None-Match` / `If-Modified-Since` | Force full responses |
| Replace `HTTPS` → `HTTP` in Location (lab only) | Debug redirects |
| Inject header `X-Original-URL: /admin` | Test rewrite/auth bypass patterns |
| Strip security headers in responses | Observe client behavior (lab) |

Keep rules **lab-scoped** and disable when done.

---

## 7. Decoder & Comparer

| Tool | Use |
|------|-----|
| **Decoder** | Chain URL-decode → Base64-decode JWT payload; hash for comparison |
| **Comparer** | Diff two Repeater responses (e.g. user A vs user B; true vs false blind) |

JWT structure reminder: `header.payload.signature` — each part is Base64URL. Inspect claims; tampering tests belong in Repeater (see API Testing sheet).

---

## 8. Useful extensions (BApp Store)

| Extension | Purpose |
|-----------|---------|
| **Autorize** | Detect authz issues by replaying as low-priv / unauth |
| **JWT Editor** | View/edit/resign JWTs (lab key material only) |
| **Param Miner** | Guess hidden parameters / headers |
| **Logger++** | Advanced logging and filtering |
| **Turbo Intruder** | Fast custom fuzz scripts (advanced) |
| **Active Scan++** | Extra scan checks (Pro-oriented) |
| **Upload Scanner** | File upload testing helpers |

Load via **Extender → BApp Store**. Prefer extensions that help **manual** reasoning over blind automation.

---

## 9. Community vs Professional (honest notes)

| Capability | Community | Professional |
|------------|-----------|--------------|
| Proxy, Repeater, Decoder, Comparer | ✅ | ✅ |
| Intruder speed | Slow (throttled) | Fast |
| Passive / active scanner | Limited / none | Full |
| Project files & save | Limited | Full |
| CI / scan automation | — | Stronger |
| Learning web hacking | Excellent | Excellent |

**Portfolio tip:** Show deep **Repeater** methodology and clear writeups. That impresses hiring managers more than “I clicked Scan.”

---

## 10. Common manual test checklist

- [ ] Unauthenticated access to authenticated endpoints
- [ ] Horizontal privilege: user A’s token + user B’s object id
- [ ] Vertical privilege: user → admin function
- [ ] Parameter pollution / duplicate params
- [ ] HTTP verb tampering
- [ ] Mass assignment on JSON/XML bodies
- [ ] File upload: type, path, content
- [ ] CORS: arbitrary `Origin` + `Access-Control-Allow-Credentials`
- [ ] Verbose errors / stack traces
- [ ] Rate limiting on login / OTP / reset

---

## 11. Prevention notes for reports

- Enforce authorization **per object and per function** on the server.
- Prefer allowlists for methods and content types.
- Disable detailed errors in production; log server-side instead.
- Rate-limit authentication and sensitive actions.
- Treat every proxy-visible parameter as attacker-controlled.

---

Made by Shadow Mimo · Follow me on TryHackMe & HackTheBox
