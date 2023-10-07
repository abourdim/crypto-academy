<p align="center">
  <img src="https://img.shields.io/badge/v1.0-release-00d4ff?style=for-the-badge&labelColor=0b0e1a" alt="Version">
  <img src="https://img.shields.io/badge/10,437-Lines_of_Code-00e676?style=for-the-badge&labelColor=0b0e1a" alt="Lines">
  <img src="https://img.shields.io/badge/674_KB-Single_File-ff6b35?style=for-the-badge&labelColor=0b0e1a" alt="Size">
  <img src="https://img.shields.io/badge/0-Dependencies-a855f7?style=for-the-badge&labelColor=0b0e1a" alt="Dependencies">
  <img src="https://img.shields.io/badge/MIT-License-ffd600?style=for-the-badge&labelColor=0b0e1a" alt="License">
</p>

<h1 align="center">🔐 Crypto Academy <sup>v1.0</sup></h1>

<p align="center">
  <strong>A zero-dependency, single-file, interactive cryptography education platform.</strong><br>
  Learn encryption, hashing, digital signatures, PKI, and TLS — all in your browser<br>with real Web Crypto API operations. No server. No installs. No accounts.
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-features-at-a-glance">Features</a> •
  <a href="#-learn-10-interactive-tabs">Learn</a> •
  <a href="#%EF%B8%8F-59-tools-across-3-mega-tabs">Tools</a> •
  <a href="#-88-terminal-commands">Terminal</a> •
  <a href="#-8-themes">Themes</a> •
  <a href="#-3-languages">Languages</a> •
  <a href="#%EF%B8%8F-architecture">Architecture</a>
</p>

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/crypto-academy.git
cd crypto-academy

# Open — that's it
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows

# Or use a local server
python3 -m http.server 8000
# → http://localhost:8000
```

No build step. No `npm install`. No backend. **One HTML file.**

> **GitHub Pages:** Enable Pages in repo settings → deploy from `main` → your app is live at `https://you.github.io/crypto-academy/`

---

## ✨ Features at a Glance

| | Feature | Details |
|---|---|---|
| 📚 | **10 Learning Tabs** | RSA, Signing, Hashing, AES, DH, Encoding, Passwords, CSR, Certificates, TLS |
| 🛠️ | **59 Interactive Tools** | 18 Toolkit + 13 Arcade games + 28 Lab experiments |
| 💻 | **88 Terminal Commands** | 75 direct + 13 OpenSSL subcommands across 9 categories |
| 🎓 | **3 Difficulty Modes** | 🐣 Newbie · 🧩 Explorer · 🔬 Advanced |
| 🎨 | **8 Themes** | 4 dark + 4 light — from OLED black to Soft Pastel |
| 🌍 | **3 Languages** | English · Français · العربية (full RTL) |
| 🔍 | **Universal Search** | `Ctrl+K` — searches tabs, tools, commands, docs |
| 🍞 | **Breadcrumb Navigation** | Always know where you are: `📚 Learn › 🔐 RSA Encryption` |
| ⚙️ | **Settings Panel** | Mode + Language + Theme in one slide-out panel |
| 📊 | **Progress Tracking** | Visual bar + ✓ checkmarks on explored content |
| 📖 | **Built-in Docs** | README, Changelog, Stats, Architecture — all inside the app |
| 📱 | **Mobile Responsive** | 5 breakpoints from desktop to phone |
| ⌨️ | **Keyboard Accessible** | Ctrl+K, Ctrl+L, Tab completion, arrow history |

---

## 📚 Learn: 10 Interactive Tabs

The Learn mega-tab presents 10 learning experiences as categorized cards. Click any card to dive into a full interactive lesson with real cryptographic operations via `crypto.subtle`.

### 🔐 Fundamentals

| Tab | What You Learn | Real Crypto Used |
|-----|----------------|-----------------|
| 🔐 **RSA Encryption** | Public-key encryption lifecycle — generate, encrypt, decrypt | `RSA-OAEP 2048-bit` |
| #️⃣ **Hashing Lab** | One-way functions, live hashing, avalanche effect with bit-diff counter | `SHA-256` |
| 📝 **Encoding Lab** | Data representation — Base64, Hex, URL, Binary, ASCII side by side | `TextEncoder` |

### 🔒 Symmetric Crypto

| Tab | What You Learn | Real Crypto Used |
|-----|----------------|-----------------|
| 🔒 **AES Encryption** | Symmetric encryption with password-derived keys | `AES-256-GCM` + `PBKDF2` |
| 🧪 **Password Security** | Why "password123" fails — Shannon entropy, charset impact, crack time | `Entropy analysis` |

### ✍️ Authentication

| Tab | What You Learn | Real Crypto Used |
|-----|----------------|-----------------|
| ✍️ **Digital Signatures** | Sign and verify — prove authenticity and integrity | `RSASSA-PKCS1` + `ECDSA P-256` |
| 🔑 **Key Exchange** | Share secrets over insecure channels — interactive DH math | `Diffie-Hellman` / `ECDH` |

### 🏗️ PKI & Web Security

| Tab | What You Learn | Real Crypto Used |
|-----|----------------|-----------------|
| 📋 **CSR Generator** | Build Certificate Signing Requests step by step | `PKCS#10` |
| 🎫 **X.509 Certificates** | Certificate anatomy — Subject, Issuer, Extensions, validity | `X.509` |
| 🔗 **TLS Handshake** | Visualize TLS 1.3 from ClientHello to Application Data | `TLS 1.3 steps` |

Every tab adapts to your difficulty mode:
- **🐣 Newbie:** Mascot guides each step with analogies ("encryption is like a locked mailbox!")
- **🧩 Explorer:** Technical context with OpenSSL equivalent commands shown alongside
- **🔬 Advanced:** Raw hex output, DER inspection, no hand-holding

---

## 🛠️ 59 Tools Across 3 Mega-Tabs

### 🛠️ Toolkit (18 tools)

| Category | Tools |
|----------|-------|
| 🔑 **Generate** | Password Generator (entropy meter), SSH Key Generator, PBKDF2 Deriver |
| 🔍 **Inspect** | Certificate Inspector, JWT Decoder, Hash Identifier, Key Strength Calculator, ASN.1 Viewer |
| 🔄 **Convert** | PEM ↔ DER, Cert Format Converter, Key Format Converter |
| 🏗️ **Build** | CA Simulator (create Root CAs, sign certs), CSP Builder, TLS Config Generator, Chain Builder |
| 📊 **Monitor** | Cert Timeline, Expiry Checker, Protocol Scanner |

### 🎮 Arcade (13 games)

| Category | Games |
|----------|-------|
| 🏆 **Challenges** | CTF Arena (10 levels from Base64 decode to RSA), Hash Collision Hunt, Crypto Trivia |
| 💥 **Breakers** | Brute Force Lottery, Padding Oracle Attack, Frequency Analysis, Caesar Breaker |
| 🕹️ **Simulations** | MITM Simulator, Crypto Snake, Protocol Race, Handshake Hero |
| 🃏 **Quick Play** | Random Challenge, Speed Hash |

### 🔬 Lab (28 experiments)

| Category | Experiments |
|----------|-------------|
| 🎨 **Visualize** | Hash Mandala (canvas art from hashes), Entropy Visualizer, Key Space Explorer, World Map of Trust, Bit Flipper |
| 😂 **Roast** | Password Shamer, Crypto Graveyard (deprecated algorithms), Villain Gallery, Bad Certificate Museum, Excuse Generator, FUD Detector |
| 📚 **Reference** | OpenSSL Cheatsheet, Algorithm Decision Map, RFC Library, Compliance Checker, Protocol Timeline, Cipher Suite Decoder, Security Headers Guide |
| 🔐 **Core** | 10 deep-dive tools linked to learning tabs |

---

## 💻 88 Terminal Commands

Full terminal emulator with history, autocomplete, and a virtual filesystem.

```
$ help                        # 9 categories with examples
$ genrsa 4096                 # Real RSA-4096 key pair (Web Crypto)
$ hash "hello world"          # SHA-256
$ aes-encrypt "secret" pw     # AES-256-GCM
$ sign "message"              # ECDSA signature
$ jwt-decode eyJhbG...        # Decode JWT tokens
$ shame password123           # 🔥 Roast weak passwords
$ mkca MyCA                   # Create Root CA
$ mkcert site.com MyCA        # Sign certificate
$ openssl genrsa 2048         # OpenSSL-compatible syntax
$ cowsay "Encrypt all!"       # 🐮
$ matrix                      # 💊 You know what this does
```

### Command Categories

| Category | Count | Key Commands |
|----------|-------|-------------|
| `help crypto` | 15 | `genrsa`, `encrypt`, `decrypt`, `sign`, `verify`, `hash`, `hmac`, `aes-*` |
| `help generate` | 5 | `passgen`, `rand`, `ssh-keygen`, `dh`, `pbkdf2` |
| `help inspect` | 9 | `cert-inspect`, `hash-id`, `jwt-decode`, `whatis`, `entropy` |
| `help convert` | 8 | `b64encode`/`decode`, `hexencode`/`decode`, `urlencode`/`decode` |
| `help pki` | 5 | `csr`, `mkca`, `mkcert`, `cert-timeline`, `chain-verify` |
| `help network` | 4 | `tls-check`, `tls-config`, `sec-headers`, `csp-build` |
| `help fun` | 13 | `shame`, `graveyard`, `villain`, `cowsay`, `matrix`, `fortune` |
| `help system` | 12 | `ls`, `cat`, `echo`, `rm`, `clear`, `history`, `whoami` |
| `help openssl` | 13 | `genrsa`, `rsa`, `req`, `x509`, `dgst`, `enc`, `rand`, `s_client` |

**Terminal features:** Tab autocomplete (67 commands indexed) · ↑/↓ command history · Ctrl+L clear · Copy-on-hover for output · Virtual filesystem (`ls`, `cat`, `rm`) · Try-catch error handling

---

## 🎨 8 Themes

Switch themes in ⚙️ Settings. Theme persists across session via `sessionStorage`.

### Dark Themes

| Theme | Description | Colors |
|-------|-------------|--------|
| 🌙 **Dark** | Default deep blue — the original look | `#0b0e1a` `#00d4ff` `#ff6b35` |
| 🖥️ **OLED Black** | Pure `#000` background — saves battery on OLED screens | `#000000` `#00d4ff` `#ff6b35` |
| 🐸 **Hacker** | Green-on-black matrix vibes | `#0a0f0a` `#00ff41` `#00cc33` |
| 🌅 **Solarized** | Warm muted tones, easy on eyes | `#002b36` `#2aa198` `#cb4b16` |

### Light Themes

| Theme | Description | Colors |
|-------|-------------|--------|
| ☀️ **Light** | Clean white for classrooms | `#f0f2f5` `#0077cc` `#d4500a` |
| ☁️ **Soft Pastel** | Lavender & mint — gentle and calm | `#f3effb` `#7c4dff` `#ff6e40` |
| 📄 **Paper** | Warm cream & sepia — like a book | `#f5f0e8` `#8b5e3c` `#c0553a` |
| 🧊 **Frost** | Ice blue — cool and minimal | `#eaf4fb` `#1b8fd4` `#d45b1b` |

> Terminal stays dark in all light themes for readability.

---

## 🌍 3 Languages

Full internationalization — every UI element translates.

| | English | Français | العربية |
|---|---------|----------|---------|
| Direction | LTR | LTR | **RTL** (full mirror) |
| UI strings | ✅ All | ✅ All | ✅ All |
| Learn cards | ✅ 10 names + descriptions | ✅ Translated | ✅ Translated |
| Breadcrumbs | ✅ | ✅ | ✅ |
| Settings panel | ✅ | ✅ | ✅ |
| Mega-tab labels | ✅ | ✅ | ✅ |
| Glossary terms | ✅ 69 × 3 | ✅ | ✅ |
| Concept cards | ✅ 12 × 3 | ✅ | ✅ |
| Term tooltips | ✅ 66 × 3 | ✅ | ✅ |
| Mascot entries | ✅ 51 | ✅ | ✅ |
| Tab content | ✅ All 10 | ✅ All 10 | ✅ All 10 |

---

## 🍞 Breadcrumb Navigation

Always visible below the mega-tab bar. Updates as you navigate and is fully translated.

```
📚 Learn                              ← on the Learn grid
📚 Learn › 🔐 RSA Encryption          ← inside a learning tab
🛠️ Toolkit                            ← browsing tools
🛠️ Toolkit › 🔑 Password Generator    ← tool open
🎮 Arcade › 🐍 Crypto Snake           ← playing a game
📖 Docs › 📜 Changelog                ← reading docs
```

Click any breadcrumb segment to navigate back.

---

## 🔍 Universal Search

Press `Ctrl+K` or click 🔍 Search to open.

- **Indexes:** 10 tabs + 59 tools + 28 terminal commands + 6 docs panels
- **Real-time** fuzzy matching with highlighted results
- **Category badges:** `tab` `toolkit` `arcade` `lab` `cmd` `docs`
- **Keyboard:** ↑/↓ navigate · Enter open · Esc close

---

## ⚙️ Settings Panel

One `⚙️` button in the header opens a slide-out panel with:

| Section | Options |
|---------|---------|
| 🎓 **Difficulty** | Newbie · Explorer · Advanced (with descriptions) |
| 🌍 **Language** | English · Français · العربية |
| 🎨 **Theme** | 8 themes with color preview swatches |

All settings apply instantly. Theme persists via `sessionStorage`.

---

## 📊 Progress Tracking

- Green progress bar below mega-tabs: `X/63 explored`
- ✓ checkmarks appear on visited Learn cards and opened tools
- Session-based via `sessionStorage` — resets on browser close

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+K` | Open universal search |
| `Escape` | Close search / help / modals |
| `Ctrl+L` | Clear terminal (when focused) |
| `Tab` | Autocomplete terminal command |
| `↑` / `↓` | Terminal command history |
| `Enter` | Execute terminal command |

---

## 📱 Mobile Responsive

5 breakpoints for fluid adaptation:

| Breakpoint | Adaptation |
|------------|------------|
| `> 900px` | Full desktop layout |
| `≤ 900px` | Compact tabs, reduced padding |
| `≤ 700px` | Stacked layouts, scroll tabs, full-width buttons |
| `≤ 600px` | Terminal size buttons hidden |
| `≤ 480px` | Icon-only mode, 2-column tool grid |

---

## 🏗️ Architecture

### Technology Stack

| Component | Implementation |
|-----------|---------------|
| **Cryptography** | Web Crypto API (`crypto.subtle`) — RSA-OAEP, ECDSA P-256, AES-256-GCM, SHA-*, HMAC, PBKDF2, DH |
| **UI** | Vanilla HTML / CSS / JS — zero frameworks, zero dependencies |
| **Typography** | Google Fonts: Fredoka (headings), JetBrains Mono (code), Space Grotesk (body) |
| **Storage** | `sessionStorage` — progress tracking + theme persistence |
| **Canvas** | Hash Mandala, World Map of Trust |
| **Audio** | Web Audio API — Sound of Encryption |
| **File I/O** | Blob API — PEM export, session export |
| **i18n** | Custom `I18N{}` + `LANG_MC{}` + `TERM_DEFS{}` + `GLOSSARY_I18N{}` objects |
| **Theming** | CSS custom properties on `:root` with `[data-theme]` overrides |

### File Structure

```
index.html                          # Single file — 10,437 lines, 674 KB
├── <style>    ~2,300 lines         # CSS: variables, 8 themes, 16 animations, 5 breakpoints
├── <body>     ~700 lines           # HTML structure
│   ├── Header                      # Logo + v1.0 badge + ⚙️ Settings + ❓ Help
│   ├── Mega-tab row                # 📚 Learn · 🛠️ Toolkit · 🎮 Arcade · 🔬 Lab · 📖 Docs · 🔍
│   ├── Progress bar                # X/63 exploration tracker
│   ├── Breadcrumb                  # 📚 Learn › 🔐 RSA Encryption
│   ├── 15 Sections                 # 10 learning + Learn + Toolkit + Arcade + Lab + Docs
│   ├── Settings panel              # Slide-out: mode + language + theme
│   ├── Terminal                    # Toggle + resize + output + input
│   ├── Search overlay              # Ctrl+K modal
│   └── Help panel                  # Glossary (69) + Concepts (12) + Paths (4)
└── <script>   ~7,400 lines         # JavaScript
    ├── State & config              # mode, tab, lang, vfs, theme, encKeys
    ├── Tab content                 # 10 tab renderers + updateContent()
    ├── Terminal engine             # execCmd (75) + runOpenSSL (13) + vfs
    ├── Crypto operations           # Web Crypto API wrappers
    ├── i18n system                 # I18N{}, LANG_MC{}, TERM_DEFS{}, GLOSSARY_I18N{}
    ├── 59 tool definitions         # MEGA_TOOLS{} — render() + init()
    ├── Learn mega-tab              # renderLearn(), openLearnTab(), categories
    ├── Docs mega-tab               # renderDocs(), 6 panels
    ├── Settings                    # toggleSettings(), setTheme(), 8 themes
    ├── Breadcrumb                  # updateBreadcrumb(), i18n-aware
    ├── Search engine               # SEARCH_INDEX, tabs+tools+cmds+docs
    ├── Progress tracker            # trackProgress(), sessionStorage
    └── Help system                 # Glossary, concepts, tooltips, paths
```

### Virtual Filesystem

The terminal maintains a virtual filesystem for generated crypto artifacts:

```javascript
vfs['private.pem']             // PEM string
vfs['private.pem.keypair']     // CryptoKeyPair (hidden from ls)
vfs['ciphertext.bin']          // ArrayBuffer
vfs['hash.txt']                // Hex string
vfs['MyCA.pem']                // CA certificate PEM
vfs['MyCA._ca']                // CA keypair (internal)
```

### Function Patching Chain

`switchTab` is monkey-patched 4× for layered behavior:

```
switchTab (base — activates section)
 → _origSwitchTab    (i18n — re-applies translations)
   → _termOrigTab    (tooltips — re-links clickable terms)
     → _mtOrigSwitch (mega-tabs — clears selection)
       → _progOrigSwitch (progress — tracks visit)
```

---

## 🎨 Design System

### Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Cyan | `#00d4ff` | Primary accent, links, highlights |
| Orange | `#ff6b35` | Secondary accent, warnings |
| Purple | `#a855f7` | Tertiary accent, certificates |
| Green | `#00e676` | Success, signing, toolkit |
| Red | `#ff5252` | Error, danger |
| Yellow | `#ffd600` | Caution, terminal prompts |
| Pink | `#ff6b9d` | Arcade, key exchange |

### Typography

| Font | Usage |
|------|-------|
| **Fredoka** | Headings, buttons, tabs, navigation |
| **Space Grotesk** | Body text, descriptions, paragraphs |
| **JetBrains Mono** | Terminal, code blocks, crypto output |

### Per-Tab Accent Colors

Each of the 10 learning tabs has its own gradient accent used for the card bar, step indicators, and active states.

### 16 CSS Animations

`float` · `tmFadeIn` · `tmSlideIn` · `sectionIn` · `mascotIn` · `mascotBounce` · `btnPulse` · `btnPulseGreen` · `btnPulseOrange` · `chainSlide` · `arrowBounce` · `confettiFall` · `slideUp` · `glow` · `shake` · `typewriter`

---

## 📊 Stats

```
Lines of code ........... 10,437
File size ............... 674 KB
Learning tabs ........... 10
Tools ................... 59  (18 Toolkit + 13 Arcade + 28 Lab)
Terminal commands ........ 88  (75 direct + 13 OpenSSL)
Themes .................. 8   (4 dark + 4 light)
Languages ............... 3   (EN, FR, AR)
Glossary terms .......... 69  × 3 languages
Tooltip definitions ..... 66  × 3 languages
Concept cards ........... 12  × 3 languages
Mascot entries .......... 51
CSS animations .......... 16
Media breakpoints ....... 5
Difficulty modes ........ 3
i18n strings ............ ~120 per language
Dependencies ............ 0
Build sessions .......... 15
Build time .............. 1 day
```

---

## 📁 Repository Structure

```
crypto-academy/
├── index.html                    # The entire app (10,437 lines, 674 KB)
├── docs/
│   └── index.html                # Visual documentation page
├── README.md                     # This file
├── CHANGELOG.md                  # Full version history (v1.0)
├── CONTRIBUTING.md               # How to contribute
├── LICENSE                       # MIT
├── .gitignore                    # OS / editor / node ignores
└── .github/
    └── workflows/
        └── pages.yml             # GitHub Pages auto-deploy
```

---

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for full version history with all 15 build sessions.

### v1.0 Highlights

- 📚 Learn mega-tab with categorized card grid (replaces tab bar)
- ⚙️ Settings panel (mode + language + theme)
- 🍞 Breadcrumb navigation (fully translated)
- 🎨 8 themes (4 dark + 4 light) with persistence
- 🏷️ v1.0 version badge
- 🌍 ~35 new i18n strings × 3 languages for all navigation
- 🔍 Universal search with docs + tools + commands
- 📖 Docs mega-tab (README, Changelog, Stats, Architecture, Design, Shortcuts)
- 💻 88 terminal commands with autocomplete and virtual filesystem
- 📱 Mobile responsive with 5 breakpoints
- 📊 Progress tracking with visual bar

---

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

```bash
git checkout -b feature/your-feature
# Edit index.html — everything is in one file
open index.html  # test locally
git commit -m "feat: add your feature"
git push origin feature/your-feature
# → Open PR
```

### Ideas for Contributions

- 🌐 New languages (Spanish, German, Chinese, Japanese, etc.)
- 🎨 New themes
- 🎮 New arcade games or CTF levels
- 🛠️ New toolkit tools
- ♿ Accessibility improvements (aria attributes, focus management)
- 🌙 Light/dark auto-detect from `prefers-color-scheme`
- 🏆 Achievement / badge system

---

## 📄 License

[MIT](LICENSE) — use it, fork it, teach with it.

---

<p align="center">
  <strong>🔐 Learn cryptography by doing.</strong><br>
  Built February 7–8, 2026 — 15 sessions, 1 day, 1 HTML file, 10,437 lines.<br>
  <em>Zero dependencies. Zero excuses.</em>
</p>
