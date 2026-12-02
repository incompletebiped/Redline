# 🗺️ Roadmap

| | Feature | Priority | Target | Progress |
|:-:|:--|:-:|:-:|:-:|
| 📋 | [Post-launch hardening](#post-launch-hardening) | — | ? | 0/3 |
| 📋 | [Finish the rebrand](#finish-the-rebrand) | — | ? | 0/3 |
| 💭 | [Ideas](#-ideas) | — | ? | — |
| ✅ | [Shipped](#-shipped) | — | Oct–Dec 2026 | 14/14 |

<sub>✅ Done · 🔨 In progress · 📋 Planned · 💭 Idea · 🚫 Not planned · Last updated: 2026-12-02</sub>

Redline is a fork of MarkLayer. This roadmap covers the fork's own work; open items come from the 2026-10-19 handoff.

---

## 📋 Planned

### Post-launch hardening
<sub>— · ?</sub>

- [ ] Decide whether to enforce client mode on the server too (today it's enforced in the UI only)
- [ ] Decide whether comment status changes (resolve/approve) are team-only; clients can change them today
- [ ] Find out why four boards claimed for the team's hello@ address came back unowned

### Finish the rebrand
<sub>— · ?</sub>

- [ ] Replace the leftover MarkLayer icons with the navy check, or design a new mark across all favicon sizes plus `Logo`
- [ ] Rename `marklayer.app` in `apps/mcp/server.json`
- [ ] Add a Redline note to `CLAUDE.md`, which still describes upstream

## 💭 Ideas

- Run CI on pushes to `deploy/simplelocalweb` as well (today only `main` and pull requests)
- Remove the hourly demo-board cron

## ✅ Shipped

<details>
<summary>Show completed work</summary>

**December 2026**
- [x] Cover image in the README

**October 2026** · Redline by Simple Local Web
- [x] Self-hosted on Cloudflare, now at redline.simplelocalweb.com, with the logo lockup in emails
- [x] Rebranded the fork as Redline
- [x] Team-only boards: only `TEAM_EMAIL_DOMAINS` accounts can start one
- [x] Boards belong to their creator, with a way back to them from the dashboard
- [x] Display names follow the account; one click opens one page
- [x] One redline per site, with a page picker and a This page / All pages comments view
- [x] Client mode: clients get Move and Comment, plus devices, zoom and sharing; the team keeps the rest
- [x] New pages open at a 1440px desktop width
- [x] Gated proxy: it only serves sites that have a board
- [x] Dashboard Delete actually deletes
- [x] README rebranded for Redline

**Upstream base** · MarkLayer, 2026-10-16
- [x] Open-source webpage annotator with real-time collaboration, share links with no account, and an MCP endpoint per board for AI agents

</details>
