# Contributing to Crypto Academy

Thanks for your interest in contributing! 🔐

## Architecture

Single-file application — everything lives in `index.html`:

```
index.html (10,437 lines)
├── <style>     ~2,300 lines   CSS (8 themes, 16 animations, 5 breakpoints)
├── <body>      ~700 lines     HTML structure
└── <script>    ~7,400 lines   JavaScript (state, crypto, terminal, tools, i18n)
```

## How to Contribute

### 1. Fork & Clone

```bash
git clone https://github.com/YOUR_USERNAME/crypto-academy.git
cd crypto-academy
```

### 2. Develop

```bash
open index.html   # just open it — no build needed
```

### 3. Test

- Try all 3 difficulty modes
- Switch between all 8 themes
- Test in all 3 languages (check RTL for Arabic)
- Run terminal commands
- Check mobile view (DevTools → responsive mode)
- Verify search (`Ctrl+K`)

### 4. Submit PR

```bash
git checkout -b feature/your-feature
git add index.html
git commit -m "feat: description"
git push origin feature/your-feature
```

## Code Style

- **Zero dependencies** — keep it that way
- **Vanilla JS** — no frameworks, no build tools
- CSS variables for colors: `var(--accent)`, `var(--bg-card)`, etc.
- Fonts: `var(--font-display)`, `var(--font-body)`, `var(--font-mono)`
- Use `$('id')` helper for `document.getElementById`
- Terminal commands → `execCmd()`, output via `tLine(cmd, type, text)`
- Tools → `MEGA_TOOLS.toolkit/arcade/lab` with `{id, icon, name, desc, render(), init()}`
- i18n strings → `I18N.en/fr/ar` object

## Commit Convention

```
feat:     new feature
fix:      bug fix
docs:     documentation
style:    CSS/formatting
refactor: code restructure
i18n:     translation changes
a11y:     accessibility
theme:    theme additions
```

## Good First Issues

- New terminal commands (add to `execCmd()`)
- New glossary terms (add to `GLOSSARY_I18N` + `TERM_DEFS`)
- New translations (add language to i18n objects)
- New tool cards (add to `MEGA_TOOLS`)
- New themes (add CSS variables + settings option)
- Accessibility (aria attributes, focus management)
