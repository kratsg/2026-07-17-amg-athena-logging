# CLAUDE.md — working on this repo

This repo is a **reveal.js talk**: "Connecting C++ Messages to Python Logging"
(AMG, 2026-07-17, Giordon Stark). It is public and auto-deploys to GitHub
Pages. `README.md` has the audience-facing overview; this file is for whoever
edits it next.

It is a **10-minute presentation** — slides + speaker notes, no live demo. The
goal is to explain how C++ tool messages from the ColumnarToolWrapperPython
bridge flow through ATLAS's asg::MessagePrinterOverlay into Python's logging
module on the "atlas" logger, and how users can configure levels, handlers,
formatters (Rich, etc.), and file routing entirely in Python. The bridge is
standalone-only (AnalysisBase/ColumnarAnalysis); Athena routes messages through
Gaudi's IMessageSvc instead.

## How to work on it

- It's already scaffolded. **Don't re-scaffold.** Edit `presentation.html`
  incrementally (one or a few slides at a time), never rewrite the whole file.
- Facts on the slides were verified against `logging-bridge-research.md` and
  live ColumnarAnalysis 25.2.49 runs. Verify before changing any number or
  claim: **every statement on the slides must trace back to the research file.**

## The edit → verify loop (do this every change)

1. Edit `presentation.html` / `styles.css`.
2. `pixi run check` — must report **no overflow** (slides are fixed 1280×720).
3. `pixi run screenshots` and **look at every changed slide**.
4. Known gotcha: the puppeteer-downloaded Chrome can fail macOS signature
   validation if the installer's extractor mangles it ("Killed: 9"). Fix by
   downloading the zip from `storage.googleapis.com/chrome-for-testing-public`
   and unzipping manually into `~/.cache/puppeteer/chrome/<version>/`.
   decktape needs `--chrome-path` pointed at that binary (see pixi task).

## Conventions (match these)

- **Theme:** dark "log-stream" — gunmetal background (`#0f141a`), terminal-green
  (`#66d98c`) for Python/logging side, cyan (`#56c8f2`) for C++ side, amber
  (`#f2b34c`) for WARNING accents and caveats, soft red (`#f2655a`) for ERROR.
  All in `styles.css` CSS variables.
  **Font sizes in `pt`**, never px/em/rem (fixed-size slides).
- **Fonts:** Space Grotesk (headings), Inter (body), JetBrains Mono (code/tool
  names) via Google Fonts `@import`.
- **Recurring motif:** `.terminal` boxes (verified live outputs with level-colored
  spans), `.codebox` (C++/Python snippets), `.card` grids, `.callout` strips,
  `.flow` diagrams for the message journey.
- **reveal 5.1** from CDN, Notes plugin only, `slideNumber: 'c/t'`,
  fixed 1280×720, `transition: 'fade'`. No Chart.js.
- **Vertical stack:** the final horizontal position is a stack — `#close` on
  top, backups (`#backup-levels`, `#backup-lifecycle`, `#backup-pertool`)
  below via down-arrow.
  `.reveal .slides section.stack { padding: 0 }` is load-bearing: without it,
  nested slides double-pad and clip off-canvas.
- **Build stamp:** fixed bottom-left `id="buildstamp"` reads `dev` locally;
  `deploy.yml` rewrites it at publish time. Keep the `id` and the `dev`
  default so the sed anchor keeps working.
- **Em-dash policy (humanized):** prose uses commas/colons/semicolons/periods.
  Em-dashes only in window-chrome labels and metadata, not sentences.
- **Speaker notes:** every slide has an `<aside class="notes">`, conversational
  first-person spoken cadence. Keep notes updated if slide content changes.
- **Verified outputs:** `.terminal` blocks on slides must **never be reworded**
  — they come from the research report's "Verified live output" blocks. Quote
  exactly.
- **Honesty tone:** deployed vs. pending features are kept accurate. Don't
  inflate; Athena uses Gaudi (not the bridge), AnalysisBase/ColumnarAnalysis
  uses it standalone.

## Commits & deploy

- Commit/push to **`main`**. Conventional Commits.
- End commit messages with `Assisted-by: Claude (Anthropic)`.
- Pushing `main` auto-deploys via `.github/workflows/deploy.yml`. Verify the
  run is green. Pages source: **Settings → Pages → GitHub Actions** (one-time).
