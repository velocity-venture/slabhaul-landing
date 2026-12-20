# AGENTS.md

This file is read automatically by Codex and other coding agents at the start of every session in this repository.

Repository owner: M.O. Eckel III, Velocity Venture Holdings LLC.
Project: slabhaul-landing, the marketing and legal site for the SlabHaul app (the app is the sibling repo `slabhaul`).
Stack: static HTML pages, Tailwind CSS 3, hosted on Cloudflare Pages. Canonical marketing domain `slabhaul.ai`; canonical app domain `slabhaulapp.com`.

---

## 1. First steps for every session

1. Read this file.
2. For anything about pricing, launch dates or what the app does, the app repo is the source of truth: `slabhaul/AGENTS.md` section 3 and `slabhaul/DECISIONS.md`. `docs/codex/MASTER_PLAN.md` here dates from 2026-04-26; where it disagrees with those, they win.
3. If this checkout has a `DECISIONS.md` (kept local, not committed), read its newest entries; it records site decisions such as privacy-page wording.
4. Before changing anything, propose a short plan in chat and wait for approval.
5. Build: `npm ci && npm run build`. The build writes `config.js` from the Cloudflare Pages environment (`SUPABASE_URL`, `SUPABASE_ANON_KEY`) and compiles `src/styles.css` to `assets/css/styles.css`.

## 2. Product facts the site must match

- Paid launch on iOS and Android on Monday, February 1, 2027. `$8.99`/month or `$59.99`/year, 7-day free trial.
- Founding Angler tier: not offered.
- No tournament-legal or tournament-verified claims anywhere.
- Do not invent product claims. Copy states only what the app does today.

If the site shows any other price, trial length or a tournament-legal claim, treat it as a defect.

## 3. Writing rules for site copy and commits

1. No em dashes. Use commas, semicolons, colons, periods or parentheses.
2. American English spelling.
3. Plain, direct copy with no chatbot phrasing. Site tone: energetic, direct, angler-to-angler. Short sentences, active voice.
4. No emojis in commit messages, PR titles or production copy.

## 4. Branches, commits and PRs

- Branch from latest `main`; rebase if `main` advances. No merges to `main` from an agent: feature branches and PRs only.
- Conventional commits. Each PR covers one change and includes screenshots of any page it changes, at phone and desktop widths.
- Privacy, terms, delete-account and support pages are legal pages: change their wording only on an explicit request, and list every wording change in the PR.

## 5. Secrets

- The only values the site uses are the public Supabase URL and anon key, supplied by Cloudflare Pages at build time. Never commit `config.js` with real values, `.env` files, or any service-role, RevenueCat or AI provider key. If you find one, stop and report it. Do not push.

## 6. Out of scope

Other Velocity Venture and court projects (BenchBook.AI, The BenchMark Standard, FlightForge, Walk With HIM, Sayada.ai, WarrantWorks TN, Tipton County court projects, Open Brain). If a request crosses into one, stop and ask.

## 7. When in doubt

Ask first about pricing, product claims, legal-page wording, deploys and anything hard to undo. For layout or naming choices inside the approved plan, make the reasonable choice and say so in the PR.
