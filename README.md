# SARD — landing (sard.io)

Static single-page landing for **SARD**, deployed to sard.io via Vercel.

Two languages: `index.html` (RU, `/`) and `en/index.html` (EN, `/en/`). On the first visit the page
picks the language from the browser settings; an explicit choice in the RU / EN switcher is remembered.

`index.html` is fully self-contained — fonts and logos are inlined as data-URIs, so there are
**no external requests** and **no build step**. Vercel serves it as static (`vercel.json` disables
the build and serves the repo root).

## Source

This is the built output of the redesign. The editable source (`page.html` + `build.ps1`) lives in
**`sard-io/landing-redesign`** — make design changes there and copy the rebuilt `index.html` here.

> The three-directions / bilingual update (Technology, Brand & Marketing, Community + `en/`) was
> made directly on the built `index.html`, not in `landing-redesign`. Port it there before the next
> rebuild from that source, or it will be overwritten.

## Assets

`assets/` holds the partner logos and font subsets used by the source build; `index.html` already
inlines everything it needs at runtime.

---
The previous React/Vite landing is preserved at **`sard-io/landing-legacy`**.
