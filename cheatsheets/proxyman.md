# Proxyman Cheat Sheet

**WebSleuth** · Web & API Security Cheatsheets

> Use only on authorized targets (your lab, TryHackMe, HackTheBox, or systems you own).

Proxyman is a macOS (and iOS) HTTP/HTTPS debugging proxy. It shines for inspecting mobile app APIs and composing/replaying requests without a heavy desktop suite.

---

## 1. Setup & certificate trust

### Install & start

1. Install Proxyman from [proxyman.io](https://proxyman.io) or Homebrew (`brew install --cask proxyman`).
2. Launch Proxyman — it starts a local proxy (default `127.0.0.1:9090`).
3. Confirm traffic appears under **Tools → Proxy Info**.

### Trust the Proxyman CA (macOS)

1. **Certificate → Install Certificate on this Mac**
2. Open **Keychain Access → System → Certificates**
3. Find **Proxyman CA**, set **Trust → Always Trust**
4. Restart browsers if needed

### iOS (physical device or simulator)

| Step | Action |
|------|--------|
| 1 | iPhone and Mac on the same Wi‑Fi |
| 2 | **Certificate → Install Certificate on iOS…** (follow on-screen QR / guide) |
| 3 | On device: Settings → Wi‑Fi → (i) → Configure Proxy → Manual → Mac IP + port `9090` |
| 4 | Visit `http://proxy.man/ssl` (or the URL Proxyman shows) → download profile |
| 5 | Settings → General → VPN & Device Management → install profile |
| 6 | Settings → General → About → Certificate Trust Settings → enable **Proxyman CA** |

### Android (emulator / rooted device notes)

| Context | Notes |
|---------|-------|
| Emulator (API 28+) | User-installed CAs are ignored by many apps; use a system CA install (requires root / emulator image tweaks) or Proxyman’s Android helper docs |
| Physical device | Same Wi‑Fi, manual proxy to Mac IP:`9090`, install CA from `http://proxy.man/ssl` |
| Network security config | Apps targeting API 24+ may block user CAs unless `networkSecurityConfig` allows them |

**Tip:** Prefer a dedicated lab device / emulator so you don’t leave a proxy or untrusted CA on a daily-driver phone.

---

## 2. Capturing & filtering traffic

### Core UI

- **Left sidebar:** domains / apps
- **Middle:** request list
- **Right:** request / response detail (Headers, Query, Body, Cookies, JSON tree)

### Useful filters

| Goal | How |
|------|-----|
| One host only | Click domain in sidebar, or filter bar: `host:api.example.com` |
| JSON APIs | Filter `content-type:json` or path contains `/api` |
| Hide noise | Right-click domain → **Ignore** (analytics, CDN, fonts) |
| Method | Filter `method:POST` |
| Status | Filter `status:401` or `status:5*` |

### Compose / repeat

- **Compose** a new request from scratch (method, URL, headers, body).
- **Repeat** a captured request; edit and resend.
- Duplicate requests to compare variants (auth on/off, ID changes).

---

## 3. Map Local & Map Remote

| Feature | Purpose | Typical use |
|---------|---------|-------------|
| **Map Local** | Serve a local file instead of the real response | Swap JSON to simulate roles, errors, empty states |
| **Map Remote** | Redirect a URL/host to another URL/host | Point prod hostname to a staging/lab API |

**Workflow**

1. Right-click a request → **Tools → Map Local…** (or Map Remote).
2. Choose matching rule (exact URL, wildcard, regex).
3. For Map Local: pick a file (`.json`, `.html`, etc.) or edit inline.
4. Confirm the matched request shows a mapped badge in the list.

**Lab tip:** Map Local a `/me` or `/user` response to `"role":"admin"` and see whether the client UI trusts the client-side claim (often yes — good finding for defense-in-depth notes).

---

## 4. Breakpoints (modify requests & responses)

1. **Tools → Breakpoint** (or right-click → Breakpoint).
2. Add rules: URL pattern, method, request and/or response.
3. When a match hits, Proxyman pauses so you can edit headers/body.
4. Click **Execute** to continue, or **Abort**.

**Common edits**

- Strip or swap `Authorization` / cookies
- Change object IDs in path or JSON body (`/users/12` → `/users/13`)
- Add properties (`"isAdmin": true`) to test mass assignment
- Soften client-side checks by altering response JSON before the app parses it

---

## 5. SSL / TLS pinning notes

If you see **handshake failures**, empty responses, or the app refuses to connect only when Proxyman is on, the app may use **certificate pinning**.

| Approach | Notes |
|----------|-------|
| Lab / debug builds | Prefer apps that disable pinning in debug flavors |
| Frida / objection | Common on rooted/jailbroken lab devices to bypass pinning (authorized lab only) |
| Android network security config | Debug overrides can trust user CAs |
| iOS | Jailbreak + SSL Kill Switch / Frida scripts in lab environments |

Document pinning as a finding when assessing a mobile app: pinning raises the bar for MITM but is not a substitute for server-side authz.

---

## 6. Suggested workflow: testing a mobile app API

1. **Prepare lab device** — proxy + trusted CA; confirm browser HTTPS works through Proxyman.
2. **Baseline capture** — walk primary flows (login, list, detail, update, delete).
3. **Map the API** — note base URL, versioning (`/v1`), auth scheme (Bearer JWT, cookies, API key).
4. **Filter noise** — ignore analytics / crash reporters.
5. **Replay with mutations**
   - Remove auth → expect `401`
   - Swap tokens between two lab accounts
   - Change resource IDs (BOLA / IDOR)
   - Add privileged fields in JSON (mass assignment)
6. **Map Local** — tamper responses to see client trust boundaries.
7. **Breakpoint** — intercept live writes (POST/PUT/PATCH/DELETE) for precise edits.
8. **Record evidence** — request/response pairs, account A vs B, impact statement.
9. **Report** — endpoint, auth context, steps, impact, remediation (server-side checks).

---

## 7. Quick reference

| Task | Where |
|------|--------|
| Proxy port | Tools → Proxy Info (default `9090`) |
| Install CA | Certificate menu |
| Ignore domain | Right-click → Ignore |
| Map Local / Remote | Right-click request → Tools |
| Breakpoint | Tools → Breakpoint Rules |
| Export | File → Export (HAR useful for sharing with Burp / ZAP) |
| Clear session | Edit → Clear Session |

---

## 8. Prevention / defensive notes (for reports)

- Enforce **authorization on every object access** server-side (never trust client JSON for role/price/owner).
- Use short-lived tokens; bind sessions to device where appropriate.
- Prefer certificate pinning **plus** proper API authz — pinning alone is not access control.
- Log and rate-limit sensitive API operations.

---

Made by Shadow Mimo · Follow me on TryHackMe & HackTheBox
