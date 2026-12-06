# WebSleuth

**Web & API Security Cheatsheets**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Made with Markdown](https://img.shields.io/badge/Made%20with-Markdown-000000.svg)](https://www.markdownguide.org/)
[![Web Security](https://img.shields.io/badge/Web%20Security-Reference-0A66C2.svg)](cheatsheets/)
[![API Security](https://img.shields.io/badge/API%20Security-OWASP%20Top%2010-E34F26.svg)](cheatsheets/api-testing.md)
[![Cheat Sheets](https://img.shields.io/badge/Cheat%20Sheets-Portfolio%20Ready-success.svg)](#whats-inside)
[![Labs](https://img.shields.io/badge/Labs-TryHackMe%20%7C%20HTB-212121.svg)](#authorized-use-only)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Shadow-212121.svg)](https://tryhackme.com/p/Shadow)

Sharp, portable reference sheets for web & API security testing — Proxyman, Burp Suite, OWASP API Top 10, SQLi, XSS, and recon. Built for lab practice, clear writeups, and a resume that shows you actually know the workflow.

> **Authorized use only.** Every technique in this repository is intended for targets you own or have explicit written permission to test — including TryHackMe, HackTheBox, and your own lab environments. Do not use these materials against systems you are not authorized to assess.

---

## What's inside

| Sheet | Description |
|-------|-------------|
| [Proxyman](cheatsheets/proxyman.md) | HTTPS / mobile API interception, breakpoints, map local/remote, SSL pinning notes |
| [Burp Suite](cheatsheets/burp-suite.md) | Proxy → Target → Repeater → Intruder workflow, extensions, Community vs Pro |
| [API Testing](cheatsheets/api-testing.md) | OWASP API Security Top 10 (2023) methodology, JWT checks, reporting tips |
| [SQL Injection](cheatsheets/sql-injection.md) | Detection, payloads by DBMS, blind techniques, sqlmap quick reference, prevention |
| [XSS](cheatsheets/xss.md) | Reflected / stored / DOM, context breakouts, filter bypass basics, prevention |
| [Recon](cheatsheets/recon.md) | Subdomain enum, content discovery, fingerprinting, endpoint mapping, one-liners |

---

## Quick start

```bash
git clone https://github.com/Amer0049/websleuth.git websleuth
cd websleuth
# Open any sheet in cheatsheets/ — start with recon.md or api-testing.md for labs
```

1. Pick the sheet that matches your lab phase (recon → proxy → API / injection).
2. Keep findings documented: what you tested, what you saw, impact, fix.
3. Practice only on authorized labs (TryHackMe / HackTheBox / your own apps).

These sheets are **reference material** — not a scanner and not a replacement for understanding the vulnerability classes.

---

## How to use these sheets

```mermaid
flowchart LR
  A[Scope a lab target] --> B[Recon sheet]
  B --> C[Proxyman / Burp]
  C --> D[API / SQLi / XSS sheets]
  D --> E[Write findings + fixes]
```

**Suggested path for a new room:** Recon → Burp or Proxyman → API Testing → injection sheets as needed → short LinkedIn/GitHub writeup.

---

## Learning in public

This project is part of a public journey in application security and ethical hacking. Feedback, corrections, and PRs are welcome.

If these notes helped your lab or interview prep — **star the repo** so other learners (and hiring managers) can find it.

---

## About the author

**Shadow Mimo** is building practical skills in **web and API penetration testing**, with a focus on API security, the OWASP API Security Top 10, and hands-on work with tools like **Burp Suite** and **Proxyman**.

This repository is part of learning in public: clear, lab-ready reference sheets for authorized practice on platforms like TryHackMe and HackTheBox — the kind of material that shows process, not just buzzwords.

- TryHackMe: [tryhackme.com/p/Shadow](https://tryhackme.com/p/Shadow)
- GitHub: [Amer0049](https://github.com/Amer0049) · this project: [WebSleuth](https://github.com/Amer0049/websleuth)

Open to opportunities in application security and ethical hacking. Feedback and corrections on these sheets are welcome.

## License

MIT — see [LICENSE](LICENSE).

---

Made by [Shadow Mimo](https://github.com/Amer0049) · Follow me on [TryHackMe](https://tryhackme.com/p/Shadow) & HackTheBox
