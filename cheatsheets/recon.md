# Web & API Recon Cheat Sheet

**WebSleuth** · Web & API Security Cheatsheets

> Use only on authorized targets (your lab, TryHackMe, HackTheBox, or systems you own). Never run enumeration against assets outside your scope.

Reconnaissance builds the map: hosts, tech stack, endpoints, and attack surface — before deeper testing.

---

## 1. Scope first

- Confirm IP / domain / wildcards in scope (HTB/THM lab IP, engagement letter, your lab).
- Note **out of scope**: third-party SaaS, payment providers, unrelated subdomains.
- Rate-limit aggressive scans on shared platforms; prefer accuracy over noise.

---

## 2. Passive vs active

| Passive | Active |
|---------|--------|
| Certificate transparency, DNS history, public JS | Port scans, content discovery, crawling |
| Search engine dorks (lab-appropriate) | Directory brute force |
| Wayback / archived paths | Authenticated spidering |

Start passive when learning OSINT; on boxed labs, active enum is expected and allowed.

---

## 3. Subdomain enumeration

```bash
# Amass (passive/active depending on flags)
amass enum -d example.com -o amass.txt

# subfinder
subfinder -d example.com -o subs.txt

# assetfinder
assetfinder --subs-only example.com | tee asset.txt

# Combine & resolve
cat amass.txt subs.txt asset.txt | sort -u > all_subs.txt
httpx -l all_subs.txt -o live.txt
```

On single-host labs (typical THM/HTB), skip broad subdomain blasting — focus on the assigned host.

---

## 4. Port & service discovery (nmap)

```bash
# Fast top ports
nmap -sV -sC -T4 -oA scan_quick TARGET

# Full TCP (lab; can be slow)
nmap -p- -T4 -oA scan_full TARGET

# UDP top (when relevant)
nmap -sU --top-ports 50 -T4 TARGET

# Scripts for HTTP
nmap -p 80,443,8080,8000,3000 --script http-title,http-headers,http-methods TARGET
```

Replace `TARGET` with your lab IP/hostname only.

---

## 5. Tech fingerprinting

```bash
whatweb https://TARGET
httpx -u https://TARGET -tech-detect -status-code -title
wappalyzer # browser extension during manual browse
curl -I https://TARGET
```

Note: language/framework, server, CDN, auth cookies, security headers (`CSP`, `HSTS`, `X-Frame-Options`).

---

## 6. Content & endpoint discovery

### ffuf

```bash
# Directories
ffuf -u https://TARGET/FUZZ -w /usr/share/wordlists/dirb/common.txt -mc 200,204,301,302,307,401,403

# Extensions
ffuf -u https://TARGET/FUZZ -w wordlist.txt -e .php,.js,.json,.bak,.old -mc 200,403

# Virtual hosts (lab)
ffuf -u https://TARGET -H "Host: FUZZ.TARGET" -w subs.txt -mc 200

# API-ish
ffuf -u https://TARGET/api/FUZZ -w /usr/share/wordlists/api/api-endpoints.txt -mc 200,401,403,500
```

### gobuster

```bash
gobuster dir -u https://TARGET -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 40
gobuster vhost -u https://TARGET -w subs.txt
```

### feroxbuster / dirsearch

```bash
feroxbuster -u https://TARGET -w wordlist.txt -x php,html,json
dirsearch -u https://TARGET -e php,js,txt
```

Filter noise (`-fs` size filter in ffuf) when soft-404s appear.

---

## 7. Crawling & JS endpoint mining

```bash
# Authenticated crawl: use Burp / ZAP while clicking the app
# Then export site map

# hakrawler / gospider (lab URLs)
echo https://TARGET | hakrawler -d 2

# Extract URLs from JS
cat bundle.js | grep -Eo 'https?://[^"'\'' ]+' | sort -u
cat bundle.js | grep -Eo '/api/[a-zA-Z0-9_./-]+' | sort -u
```

Look for hidden admin paths, feature flags, and old `/v1` routes.

---

## 8. Wordlists (Kali common paths)

| Path | Use |
|------|-----|
| `/usr/share/wordlists/dirb/common.txt` | Quick dirs |
| `/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt` | Deeper dirs |
| `/usr/share/seclists/` | SecLists (install if needed): Discovery, Fuzzing, APIs |
| `/usr/share/wordlists/rockyou.txt` | Passwords (auth labs) |

Install SecLists if missing: `sudo apt install seclists` (Kali).

---

## 9. Useful one-liners

```bash
# Live hosts from list
cat hosts.txt | httpx -silent -status-code -title

# Interesting statuses only
ffuf -u https://TARGET/FUZZ -w common.txt -mc 200,401,403 -fs 0

# Quick headers + methods
curl -sI https://TARGET
curl -s -X OPTIONS -i https://TARGET/api | head

# Cookies
curl -sI https://TARGET | grep -i set-cookie

# robots & sitemap
curl -s https://TARGET/robots.txt
curl -s https://TARGET/sitemap.xml | head
```

---

## 10. API-specific recon

- Hit `/openapi.json`, `/swagger.json`, `/v3/api-docs`, `/graphql`.
- Diff mobile vs web API hosts.
- Note auth: `Authorization: Bearer`, API keys in headers, signed URLs.
- GraphQL: introspection (see API Testing sheet).
- Save a clean endpoint inventory (method, path, auth, params) — gold for later BOLA testing.

---

## 11. Organize findings

```text
recon/
  nmap/
  urls.txt
  endpoints.csv
  tech.md
  notes.md
```

Track: in-scope hosts, open ports, interesting paths, credentials found in lab, questions for deeper testing.

---

## 12. Defensive / reporting angle

Good recon reports for portfolio writeups include:

- Attack surface summary (ports, apps, APIs)
- Unnecessary services exposed
- Debug/docs endpoints left enabled (`swagger` in prod-like configs)
- Missing security headers (informational)

Remediation themes: shrink surface, inventory APIs, disable unused methods/services, put admin interfaces behind strong auth / VPN in real environments.

---

Made by Shadow Mimo · Follow me on TryHackMe & HackTheBox
