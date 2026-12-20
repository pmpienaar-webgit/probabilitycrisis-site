# probabilitycrisis-site

**The live practice website** — deploys to https://probabilitycrisis.com via GitHub Pages on every push to `main`. Load-bearing repo (root `MAP.md`).

## Operating knowledge
- **Publish = push.** No separate deploy step. Live in ~90s; CDN caches 10 min (hard-refresh to verify).
- **The push is locked on purpose.** The working clone's push address is a dummy, so a plain `git push` fails. The steps to push are in `CLAUDE.md`, under "The push is locked on purpose"; follow them there, in full. On this point `CLAUDE.md` is the fuller text and governs.
- **Transient deploy failures are a known GitHub Pages behaviour** (build succeeds, "Deploy to GitHub Pages" step fails — 3 occurrences 2026-07-03/04). Remedy: empty commit to retrigger. Watchers should check the RUN VERDICT via the Actions API, not just poll content — silence is not success.
- **Source of truth chain:** **this repo is the source of truth, and the only copy of the pages.** The deploy mirrors that used to sit in `Prob Crisis\Website\` were retired on 2026-11-26: the pages need `assets\` to render, so a page-only copy cannot be faithful. `Prob Crisis\Website\WHERE THE SITE LIVES.md` names the one HTML master of each PDF.
- **PDFs are compiled artifacts** — edit the HTML source, re-render via Chrome headless `--print-to-pdf` (ABSOLUTE paths — relative output paths fail silently), then copy here. `what-i-do.pdf` = the boutique edition (house standard: dark full-bleed cover, cream full-bleed body). `profile.pdf` = the one-pager (30-Second-Gate + Barrage certified). The pre-push hook reads the text inside every tracked PDF before a push (see `CLAUDE.md`).
- **Standing promises this site carries** (audited by the Adversarial Barrage): "The first half hour is free. No pitch." (permanent policy) · "Nothing leaves the page unless you choose to send it." (the Keystone Read makes zero network calls — re-verify the zero-external-request property on every substantive change).
- **DNS**: zone on Google nameservers; MX = Google Workspace (live email — never touch); A records → GitHub Pages IPs; CNAME file pins the domain.

## Ship ritual
- **CSP hashes:** every inline `<script>` is allow-listed by SHA-256 in a `<meta http-equiv="Content-Security-Policy">` tag. After ANY edit, run `python .github/csp/stamp.py`; before pushing, `python .github/csp/stamp.py --check` must exit 0. The policy lives in that script (`connect-src 'none'` — the browser enforces that nothing leaves the page).
- `_config.yml` exists only to make Jekyll serve `.well-known/security.txt`; the pages carry no front matter.

## Contents
`index.html` (Hybrid cut, the lead) · `keystone-read.html` (the instrument) · `profile.pdf` · `overview.pdf` · `what-i-do.pdf` · `assets/seal-email.png` (feeds the email-signature seal variant) · `assets/film/` (the keystone film and its poster, shown on the three home pages; the CSP allows video, `media-src 'self'`, on the home pages only) · `assets/arch-*` (the arch picture that opens the contact section of the three home pages; a generated picture, credited under the seal at the foot of the contact section and on the last page of `overview.pdf`) · `CNAME` · `robots.txt`

## Translations
`index.html` is the canonical English source, forever; `index.zh.html` (Simplified Mandarin) and `index.af.html` (Afrikaans) are derived artifacts, never edited independently of it — the same holds for `keystone-read.zh.html` / `keystone-read.af.html` against `keystone-read.html`. The manifest at `.github/i18n/manifest.json` records the exact source commit each translation derives from. **Run `python .github/i18n/check.py` before any site work** — it flags drift between the source and each translation's recorded base. On STALE: `git diff <base>..HEAD -- index.html`, translate only the delta, patch the translation, then bump `base` in the manifest to the new hash.

Two recorded, deliberate divergences (2026-07-25 — the drift-check cannot see either; do not "fix" them silently):
1. **The af door runs slightly ahead of the English canon**, from Michael's native walk-through: it adds *kleiner besighede* (audience), *in die beplanning* (where-he-works list), *of onsekerheid* (counterparty composite), *en bevestig* (stakeholder lens), *kennis-sintese en samewerking* (AI lens), *op die kruispad tussen besluit en impak* (hero subhead), *Strategiese* (procurement symptom). A back-port of these into `index.html`/`index.zh.html` is tabled as a decision for Michael; until taken, the af wording wins on the af page only.
2. **`keystone-read.zh.html` carries sanctioned extra script logic** in its mailto/toast handler: WeChat's in-app browser kills `mailto:`, so the zh instrument copies the address *and* the composed read together and says so in the toast. Behavioural divergence is intentional there and only there; every other script difference across the six pages is string-table translation only.
