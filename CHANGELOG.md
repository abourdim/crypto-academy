# 📜 Changelog — Crypto Academy

All notable changes to this project are documented here.

---

## v1.0 — Release (Feb 8, 2026)

### 📚 Learn Mega-Tab
- Replaced 10-button tab bar with categorized Learn card grid
- 4 categories: Fundamentals, Symmetric Crypto, Authentication, PKI & Web Security
- Each card shows icon, name, description, crypto tech tag, and color accent bar
- ✓ checkmark on visited cards
- ← Back to Learn button returns to grid

### ⚙️ Settings Panel
- Slide-out panel from right (⚙️ button in header)
- Difficulty mode selector with descriptions (Newbie / Explorer / Advanced)
- Language switcher with RTL note (EN / FR / AR)
- Theme switcher with color preview swatches (8 themes)

### 🎨 8 Themes
- 🌙 Dark (default deep blue)
- ☀️ Light (white, classroom-friendly)
- 🖥️ OLED Black (pure #000)
- 🐸 Hacker (green-on-black)
- 🌅 Solarized (warm muted)
- ☁️ Soft Pastel (lavender/mint)
- 📄 Paper (cream/sepia book feel)
- 🧊 Frost (ice blue, cool minimal)
- Terminal stays dark in all light themes
- Theme persists via sessionStorage

### 🍞 Breadcrumb Navigation
- Always visible below progress bar
- Updates for Learn tabs, Toolkit/Arcade/Lab tools, Docs panels
- Clickable segments for back-navigation
- Fully translated (EN/FR/AR)

### 🌍 i18n Expansion
- ~35 new strings × 3 languages (EN, FR, AR)
- Learn card names + descriptions translated
- Category titles, mega-tab labels, back button, settings panel all translated
- Breadcrumb labels translated
- Learn grid re-renders on language switch

### 🏷️ Version Badge
- v1.0 badge next to logo in header

### UI Declutter
- Header reduced to: Logo + v1.0 + ⚙️ + ❓
- Mode/Language buttons moved into Settings panel
- Tab bar hidden (replaced by Learn mega-tab)
- Navigation reduced from 15+ buttons to 6 mega-tabs

---

## v0.9 — Pre-release builds (Feb 7–8, 2026)

### Build 15 — Search, Mobile, Progress, Shortcuts
- 🔍 Universal search (Ctrl+K) — indexes tabs, tools, commands
- 📱 Mobile responsive — 5 breakpoints (900/700/600/480px)
- 📊 Progress tracking — bar + ✓ indicators (X/63)
- ⌨️ Keyboard shortcuts — Ctrl+K, Ctrl+L, Tab autocomplete
- 📋 Terminal copy fix — event delegation

### Build 14 — Docs Mega-Tab
- 📖 4th mega-tab with 6 panels (README, Changelog, Stats, Architecture, Design, Shortcuts)
- Searchable via Ctrl+K

### Build 13 — Terminal v2.0
- 💻 88 commands (75 direct + 13 OpenSSL) in 9 categories
- Categorized `help` system + `help all`
- GUI → Terminal bridge for Toolkit tools
- Welcome banner + try-catch error handling

### Build 12 — 59 Tools
- 🛠️ 18 Toolkit + 🎮 13 Arcade + 🔬 28 Lab tools
- Category grid navigation with inline workspaces
- All tools client-side with Web Crypto API

### Build 11 — Tooltips + i18n Fix
- 🔗 66 term tooltips with hover/click + MutationObserver
- 🐛 Fixed FR/AR translation gaps in card content

### Build 10 — Internationalization
- 🌍 EN/FR/AR with full RTL support
- 69 glossary terms × 3 languages
- 12 concept cards × 3 languages
- 66 tooltips × 3 languages
- 51 mascot entries × 3 languages

### Build 9 — 6 New Tabs
- Hashing, AES, Key Exchange, Encoding, Passwords, TLS
- 69-term glossary + 12 concept cards
- Per-tab accent colors + expanded help panel

### Builds 1–8 — Foundation
- 4 original tabs (Encryption, Signing, CSR, Certificates)
- 3 difficulty modes with mascot system
- Terminal emulator with virtual filesystem
- Sticky header with compact scroll behavior
- Command copy boxes with syntax highlighting

---

## Stats

| Metric | Value |
|--------|-------|
| Total lines of code | 10,437 |
| File size | 674 KB |
| Learning tabs | 10 |
| Interactive tools | 59 (18 + 13 + 28) |
| Terminal commands | 88 (75 + 13) |
| Themes | 8 (4 dark + 4 light) |
| Languages | 3 (EN, FR, AR) |
| Glossary terms | 69 × 3 |
| Concept cards | 12 × 3 |
| Tooltip definitions | 66 × 3 |
| Mascot entries | 51 |
| CSS animations | 16 |
| Breakpoints | 5 |
| Dependencies | 0 |
| Build sessions | 15 |
| Build time | 1 day |
