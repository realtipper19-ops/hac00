# AGENTS.md

## Architecture
Static single-page site. Everything (markup, styles, countdown script) lives in `public/index.html`. `netlify.toml` publishes the `public/` directory with no build command.

## Conventions
- Keep it a single self-contained HTML file; no framework or bundler.
- The Telegram invite URL appears in three places (two anchor `href`s and `targetLink` in the script) — update all three together.
- The countdown's on-screen starting value is set from `totalTime` in JS; change only `totalTime` to adjust the delay.
- Page language is Hindi (`lang="hi"`) with mixed English/Hindi copy.
