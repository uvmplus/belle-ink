# Contributing to Belle Ink

Thank you for your interest in improving **Belle Ink**!

## Reporting Issues

When filing an issue, please include:
- Obsidian version and operating system
- Light (`宣纸松烟`) or Dark (`夜墨青岚`) mode
- Steps to reproduce and a screenshot if the issue is visual

## Local Development

1. Clone this repository or symlink `theme.css` and `manifest.json` into `<YourVault>/.obsidian/themes/Belle Ink/`.
2. Enable **Belle Ink** in **Settings → Appearance → Themes**.
3. Edit `theme.css` — Obsidian hot-reloads changes automatically.

## CSS Guidelines

- Keep all text/background color pairs at `>= 4.5:1` contrast (WCAG AA) in both Light and Dark modes.
- Avoid `!important` and `:has()` selectors; prefer clean specificity and CSS variables.
- Test changes in both Live Preview and Reading View.
