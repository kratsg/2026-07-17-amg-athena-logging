# Connecting C++ Messages to Python Logging

Slides for the **AMG talk** (2026-07-17) by Giordon Stark (UC Santa Cruz / SCIPP): a 10-minute presentation on the ColumnarToolWrapperPython C++ message logging bridge in ATLAS ColumnarAnalysis/AnalysisBase, which reroutes C++ tool messages (MsgStream / ANA_MSG_* macros) through ATLAS's asg::MessagePrinterOverlay extension point into Python's standard logging module on the "atlas" logger.

**▶ View the deck:** https://kratsg.github.io/2026-07-17-amg-athena-logging/

The talk covers how the bridge works, the logging levels, routing options (console, files, handlers, Rich formatting), and the differences between standalone (AnalysisBase/ColumnarAnalysis) and Athena (Gaudi's IMessageSvc) builds.

## What's here

| Path                            | What it is                                                    |
| ------------------------------- | ------------------------------------------------------------- |
| `presentation.html`             | The deck (reveal.js 5.1, loaded from CDN — no build step)      |
| `styles.css`                    | Dark "log-stream" theme (CSS variables, `pt` font sizing)      |
| `logging-bridge-research.md`    | Source of truth: verified C++ message flow and level mapping    |
| `scripts/`                      | Overflow checker + in-browser text editor (Node/Puppeteer)     |
| `pixi.toml`                     | Environment + tasks (`check`, `screenshots`, `pdf`, `serve`)   |
| `.github/workflows/deploy.yml`  | Auto-publishes to GitHub Pages on push to `main`               |

## View it

- **Online:** the GitHub Pages link above (always reflects `main`).
- **Locally:** open `presentation.html` in a browser (reveal.js comes from a
  CDN, so you need a network connection), or `pixi run serve`.
- **Speaker notes:** press **`S`** in the browser for speaker view. Every slide
  has notes, including the topic flow and transition reminders.
- **Backup slides:** press the down arrow on the final slide (full C++→Python
  level map; lifecycle and safety details; per-tool filtering).

## Edit it

```bash
pixi install && pixi run install   # one-time: node env + puppeteer/decktape

# after editing presentation.html / styles.css:
pixi run check         # flag any slide whose content exceeds 1280x720
pixi run screenshots   # capture every slide for visual review
pixi run pdf           # export slides.pdf
pixi run edit          # click-to-edit text in the browser, saves back to HTML
```

## Deploy

Pushing to `main` publishes `presentation.html` (as `index.html`) +
`styles.css` to GitHub Pages and stamps the build (`<short-sha> · <date>` in
the bottom-left corner; reads `dev` locally). One-time setup: repo **Settings →
Pages → Source: GitHub Actions**.

## Credits

Slides AI-assisted by Claude (Anthropic). Built with
[reveal.js](https://revealjs.com).
