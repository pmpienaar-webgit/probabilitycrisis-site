# Working in this repo

This is the source of **probabilitycrisis.com** — a static, self-contained site
published by GitHub Pages. **Publish = push:** whatever lands on `main` is live
within minutes. `README.md` is the tour (deploy model, page inventory, ops
history). This file is the shorter list: the standing rules a session must hold
before touching anything, written down so they do not get rediscovered the hard
way. Where this file and the README appear to disagree, the README wins.

## The ritual is enforced, not advisory

- **Before any work:** `python .github/i18n/check.py` — translations are derived
  artifacts; the manifest records the source commit each derives from. On STALE,
  translate only the `git diff` delta it names, patch the translation, bump the
  base.
- **After ANY edit:** `python .github/csp/stamp.py` — every inline script is
  SHA-256-listed in its page's CSP meta; one changed byte otherwise silently
  breaks the page in the browser.
- **Before push:** `python .github/csp/stamp.py --check` must exit 0.

A pre-push hook (`.git/hooks/pre-push` — local and unversioned; a fresh clone
must reinstall it) refuses any push while either check fails, or while the
mobile number or a dialable `tel:` link sits in tracked files. Fix what it
names; never bypass it.

The hook has a fourth limb for PDFs. `git grep` cannot read the compressed
streams inside a PDF, so the untracked script `.git/hooks/pdf_text_guard.py`
extracts the text and link addresses of every tracked PDF and refuses the push
if either carries the owner's mobile number or a dialable phone link. It fails
closed: a PDF it cannot open or read also stops the push (proven 2026-11-25 by
refusing a planted number, a planted phone link and a corrupt file). A fresh
clone must reinstall this script beside the hook.

## The push is locked on purpose

In the working clone, `remote.origin.pushurl` is set to a dummy address, so a
plain `git push` fails with "remote helper 'no-push' aborted session". The
dummy is deliberate, not a fault: it makes every push a deliberate act. The
dummy is local and unversioned; a fresh clone does not have it.

Do not push without Michael's word for that push. Push `main` only; never use
`--all`, `--mirror` or `--force`.

1. Read the dummy: `git config --get remote.origin.pushurl`. Write the value
   it prints into your reply before going on. If it prints nothing, stop and
   tell Michael: the dummy is missing.
2. Remove the dummy: `git config --unset remote.origin.pushurl`.
3. Push: `git push origin main:main`. The pre-push hook runs here.
4. Set the dummy back, the value from step 1 in double quotes and without
   angle brackets: `git config remote.origin.pushurl "<value>"`.
5. Read the dummy again with the command in step 1. It must print the value
   from step 1. If it does not, repeat step 4; if it still does not, stop and
   tell Michael.

Do steps 4 and 5 after step 2 in every case: the push passed, the hook
refused it, or GitHub rejected it. If the hook refused, fix what it names
after step 5 and start again at step 1. If GitHub rejected the push because
the branch is behind, stop after step 5 and tell Michael; do not merge, rebase
or force without his word. After a push that passed, go to "Verification is
the Actions verdict" below.

## Standing promises — published, so breaking them is outward

- **Nothing leaves the page.** The CSP is hash-based with `connect-src 'none'`:
  no external requests, no CDN, no analytics, ever. The dependency set is
  closed; adding any external resource is Michael's ruling, not a judgment call.
  Video is allowed on the three home pages only (`media-src 'self'`, the film
  in `assets/film/`); the keystone-read pages keep `media-src 'none'`.
- **Email is the one contact channel online** (ruling 2026-07-27). No mobile
  number, no dialable `tel:` links on any public surface. The hook greps for
  the number and for `tel:` followed by a digit.
- **GitHub Pages sends no custom headers.** HSTS/XFO/nosniff were consciously
  declined (2026-08-22, DNS/MX risk not worth it for a brochure site) — do not
  "fix" this with a proxy without a ruling.

## Deliberate divergences — do not "fix" silently

- The Afrikaans copy runs ahead of the EN canon in places (recorded in the
  README); back-porting is tabled for Michael.
- The zh keystone-read carries extra mailto/copy logic — WeChat kills `mailto:`.
- The zh OG card's footer clears the legibility floor by 2 where Latin clears by
  20. Shrink any card dimension or footer size and zh breaks first; re-probe
  before shipping.

## Verification is the Actions verdict, not silence

Pages deploys have failed transiently before. After a push: check the run
verdict via the Actions API, then live-verify the changed bytes off the wire.
Silence is not success.

## A clean audit says what it saw — by hand; no hook checks this

A default accessibility audit (Lighthouse, say) scores only what is drawn at
load. Here it misses every `[data-reveal]` block below the first screenful
(held at opacity 0 until scrolled to) and three of a keystone-read page's
four screens. No score counts until the set-up that gave it has flagged the
ten contrast failures on the home page of 12 July 2026 (`3da76ed`), where a
default run flags none (proven 2026-12-08). Follow `.github/a11y/AUDIT.md`,
and report with the score what was not examined.
