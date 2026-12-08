# Accessibility audit — the procedure

The rule is the last section of `CLAUDE.md`: a default audit scores only what
is drawn at load, so no score counts until the set-up that gave it has passed
the control in step 1. This file is the how. It is done by hand; no hook
checks it.

Save the control page and every audit report in a scratch folder outside this
repository. A file saved here can ride the next push and be served.

## The set-up

Use the same set-up on every page named below.

Open the page in Chrome. In DevTools, open the Rendering panel. Emulate
`prefers-reduced-motion: reduce` there. Reload: the page reads that setting
once, at load. In the console, count the blocks still hidden:

    [...document.querySelectorAll('[data-reveal]')]
      .filter(e => getComputedStyle(e).opacity === '0').length

Go on only at 0. Then run Lighthouse: mode Snapshot, category Accessibility,
device Desktop or Mobile.

## The steps

1. **Prove the set-up, once each time you set up.** Save the home page of
   12 July 2026 (`git show 3da76ed:index.html`) as `control.html`; it needs no
   other file. Run the set-up on it. Lighthouse 13 must flag ten contrast
   failures (nine in gold text, one paragraph), the worst at 2.57:1. This
   set-up flagged all ten on 2026-12-08, where the default flagged none. A
   set-up that flags fewer has missed part of the page: its scores do not
   count.
2. **Audit.** Run the set-up on each page you were asked about.
3. **On a keystone-read page** the set-up covers only the first screen,
   `#kr-intro`: reduced motion does not show the other three. Bring each up
   and run Lighthouse again. `#kr-quiz` comes after the start button. `#kr-out`
   comes after the last answer to the first question. `#kr-read` comes after
   any other first answer and one answer to each question that follows.
4. **Report** with the score the Lighthouse version (at the foot of its
   report) and what was not examined: hover and focus states, menus, text over
   pictures. The control proves the set-up on a home page; the keystone-read
   pages have no known-bad sample.
