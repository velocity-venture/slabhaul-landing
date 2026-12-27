# SlabHaul landing site

Static marketing site for slabhaul.ai, owned by M.O. Eckel III, Velocity Venture Holdings LLC. Hosted on Cloudflare Pages. The Flutter app lives in the sibling `velocity-venture/slabhaul` repository; its domain is slabhaulapp.com.

## Start and finish
1. Confirm the requested task and work on one track per session. Before writing code, propose a 3 to 7 step plan and wait for approval. Ask M.O. when unclear.
2. Install dependencies with `npm ci` if needed. Run `npm run check` before finishing; it runs `scripts/write-public-config.mjs` and builds the Tailwind styles. Local builds need the public `SUPABASE_URL` and `SUPABASE_ANON_KEY` environment variables.
3. Branch from latest `main` as `feature/<track-letter>-<short-kebab>`; rebase if `main` advances. Use conventional commits and one logical change per PR. Open PRs only. Never push to or merge into `main`, including overnight. Approved PRs are squash-merged.
4. Include build results and manual checks in the PR, plus screenshots or short clips for UI changes. Do not delete or weaken checks to make them pass. Log out-of-scope problems in `OVERNIGHT-LOG.md` under "Deferred findings." At the end of an overnight session, record the date, branch, work shipped, deferred work, blockers, and next steps there.

## Where to look
| Task | Read |
|---|---|
| Homepage and styling | `index.html`, `src/styles.css`, `tailwind.config.js`; generated CSS is `assets/css/styles.css` |
| Brand and marketing copy | `docs/codex/MASTER_PLAN.md`, section 2 only; this April 2026 document is historical for pricing and launch posture |
| Privacy and AI disclosures | `privacy.html`, `docs/anthropic-disclosure-handoff.md` |
| Terms, community rules, account deletion, support | `terms.html`, `community-content.html`, `delete-account.html`, `support.html` |
| Deployment and public configuration | `docs/ar13-cloudflare-public-config-redeploy.md`, `scripts/write-public-config.mjs`, `config.example.js` |
| Domains, redirects, app links, search | `CNAME`, `_redirects`, `.well-known/assetlinks.json`, `sitemap.xml`, `robots.txt` |
| Brand images | `assets/images/` |

## Guardrails
These rules require an explicit override from M.O. in the active session. Current decisions in `DECISIONS.md` on the main branch of `velocity-venture/slabhaul` supersede older documents here.
- **Product claims:** Paid launch is February 1, 2027, at $8.99/month or $59.99/year with a 7-day free trial. Do not advertise Founding Angler or promote Tournament Mode. Never claim SlabHaul is tournament-legal. Use only verified product claims.
- **Deployment:** Cloudflare Pages project `slabhaul-landing` deploys production from `main`, building with `npm run build` and serving the repository root. Do not trigger production deployments or change Cloudflare settings without M.O.'s approval.
- **Secrets:** Cloudflare Pages supplies public Supabase values during production builds. Get local credentials from the approved secret store; never put service-role keys in browser code. Do not hardcode the Supabase project ref. Never print or commit secrets, `.env` files, or the generated runtime configuration file. If a secret appears in code or a committed file, stop, report it, and do not push.
- **Privacy:** Keep exact user locations private. Public bait reports show only a lake and a general area, without coordinates. Use Supabase PKCE or a one-time exchange code for auth handoff between the two domains. Update privacy disclosures and require fresh consent before introducing a new AI provider.
- **Scope:** Work only on this site and relevant SlabHaul references. Keep court and confidential information out. Stop and ask before touching or referencing unrelated projects, including BenchBook.AI, The BenchMark Standard, FlightForge, Walk With HIM, Sayada.ai, WarrantWorks TN, Tipton County court projects, and Open Brain.
- **Permissions:** Use `--dangerously-skip-permissions` only for an overnight session that M.O. explicitly started.
- **Writing:** Use short, direct American English and an energetic angler-to-angler tone. No em dashes, filler, or emojis in code comments, commits, PRs, or published copy; emojis are allowed in `OVERNIGHT-LOG.md` and chat.

Changing this file requires M.O.'s approval.
