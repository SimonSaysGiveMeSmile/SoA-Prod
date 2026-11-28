<p align="center">
  <img alt="Son of Anton" src="desktop/media/logo.png" width="420">
</p>

<h1 align="center">SoA-Prod</h1>

<p align="center">
  <b>Son of Anton</b> — a sci-fi terminal for AI coding sessions, with a pocket-sized mobile companion.
</p>

<p align="center">
  <a href="#desktop-"><img alt="Desktop: Electron" src="https://img.shields.io/badge/desktop-Electron_28-4BB4E6?style=flat-square"></a>
  <a href="#mobile-"><img alt="Mobile: PWA" src="https://img.shields.io/badge/mobile-PWA-8A2BE2?style=flat-square"></a>
  <a href="#license">   <img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-green?style=flat-square"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-macOS_%7C_Linux_%7C_Windows-lightgrey?style=flat-square">
</p>

<p align="center">
  <img alt="Son of Anton desktop app: a TRON-style sci-fi terminal emulator running a Claude Code session, with system monitor, active agents and tasks panels" src="desktop/media/screenshot.png" width="820">
</p>

Son of Anton (SoA-Prod) is a sci-fi desktop terminal emulator (an Electron fork of eDEX-UI) that runs Claude Code and other AI coding sessions with voice input, live agent widgets and a phone companion PWA that mirrors the terminal, for developers who want to keep coding from their phone.

---

## What is this?

**SoA-Prod** is the combined home of two apps that ship together:

| | What it is | Where it lives |
|---|---|---|
| 🖥️ **Desktop** | TRON-styled terminal emulator (eDEX-UI fork) wired into Claude Code, with voice input, an input composer, agent permission modes, and a live mobile bridge. | [`desktop/`](desktop/) |
| 📱 **Mobile**  | No-build Progressive Web App that pairs to the desktop over LAN via QR code and mirrors the active terminal session on your phone. | [`mobile/`](mobile/) |

One repo, two surfaces, one session — scan, pair, keep coding from the couch.

---

## Install

### From a release (recommended for users)

Signed, notarized **macOS** DMGs are published on this repo's
[Releases page](https://github.com/SimonSaysGiveMeSmile/SoA-Prod/releases/latest).

| Platform | File |
|---|---|
| macOS (Apple Silicon) | `Son-of-Anton-macOS-arm64.dmg` |
| macOS (Intel) | `Son-of-Anton-macOS-x64.dmg` |

1. Download the DMG matching your Mac.
2. Open it, drag **Son of Anton** into `/Applications`.
3. Launch it — in-app auto-update (`electron-updater`) takes it from there.

> **Windows and Linux:** no prebuilt installers yet. Build from source — it's a
> one-command setup (see below) and the same app.

### From source (all platforms)

Requires Node.js ≥ 18, npm, Python 3 + a C toolchain (for the `node-pty` native
build), and git.

```bash
git clone https://github.com/SimonSaysGiveMeSmile/SoA-Prod.git
cd SoA-Prod
npm run install:all    # root + desktop (outer) + desktop/src (inner) — macOS
npm start              # launches the Electron app
```

Linux and Windows need platform-specific native-dep rebuilds:

```bash
npm run install:linux       # on Linux
npm run install:windows     # on Windows
```

Then `npm start` the same way.

If Electron complains about `node-pty` on first launch, from inside `desktop/`:

```bash
./node_modules/.bin/electron-rebuild -f -w node-pty
```

### Build your own installers

```bash
npm run build:mac        # .dmg  (signs + notarizes if Apple env vars are set)
npm run build:linux      # .AppImage
npm run build:windows    # .exe
```

The mobile PWA is built and copied into the package automatically — on macOS it
lands in `Son of Anton.app/Contents/Resources/mobile/`.

---

## Desktop 🖥️

Electron 28 sci-fi terminal that runs Claude Code inside a cyberpunk HUD.

**Highlights**
- **Claude Code integration** — live token/context display, active-agent panel, todo widget, session state. No API keys; it reads the terminal.
- **Tab status indicator** — per-tab dot: 🟢 generating, 🔴 needs approval, 🟠 done, 🔵 idle.
- **Agent permission modes** — *Ask Everything / Default / YOLO* via a toolbar shield.
- **Voice input** — Picovoice wake word + Whisper, on-device macOS SFSpeech, direct Whisper push-to-talk, or Web Speech fallback. Real-time 32-bar visualizer. Toggle with Caps Lock.
- **Input composer** — `Ctrl+Space` opens a multi-line editor docked to the bottom for composing long prompts. `Shift+Enter` sends.
- **Mobile bridge** — spins up HTTP+WS on `7330+`, rotates a session token, serves the mobile PWA, and streams a live terminal snapshot (~250 ms) + `term-data` patches.

Once the app is running, open a terminal tab and run `claude` — the side
panels start populating automatically. No API key, no config: the widgets
parse terminal output.

Full feature list, keyboard shortcuts, and setup notes:
[`desktop/README.md`](desktop/README.md) • [`desktop/docs/QUICKSTART.md`](desktop/docs/QUICKSTART.md) • [`desktop/docs/MOBILE_BRIDGE.md`](desktop/docs/MOBILE_BRIDGE.md)

---

## Mobile 📱

A tiny PWA (vanilla ES modules, service worker, zero build step) that turns your phone into a second head for the desktop terminal.

**What it gives you**
- Mirrors the active desktop tab — live ANSI-coloured output, rendered in a minimal HTML renderer.
- Switch tabs, open new ones, type, send hotkeys (`Ctrl+C`, arrows, …) back to the desktop.
- **SYSTEM view** — CPU / RAM / network / clock cards.
- **Aggressive reconnect** — exponential backoff + visibility/online hooks + heartbeat.
- Installable to home screen (PWA manifest + offline shell cache).

**Pair it**

1. On the desktop, tap the **MOBILE LINK** tile and hit **PAIR**.
2. Scan the QR code — it encodes `http(s)://<lan-ip>:7330+/?t=<token>`.
3. Phone loads `index.html`, opens `ws://…/ws?t=<token>`, persists the token in `localStorage` — future PWA opens reconnect without re-scanning.

Shipped DMG users don't install the mobile app separately: it lives inside the
desktop bundle and the QR-scanned URL points straight at it.

**Iterate on the mobile UI (contributors)**

From the repo root:

```bash
npm run dev:mobile                              # serves dist/ on :5173 (mock bridge)
SOA_BRIDGE=ws://<lan-ip>:7330 npm run dev:mobile # proxy /ws + /api to a running desktop
```

On macOS, grab your LAN IP with `ipconfig getifaddr en0`.

**Wire protocol (WebSocket)**

```json
{ "v": 1, "t": "<type>", "d": { ... } }
```

- **Server → client:** `hello`, `snapshot`, `patch`, `term-data`, `notice`, `pong`, `bye`
- **Client → server:** `input` (kinds: `term-keys`, `term-resize`, `switch-tab`, `new-tab`, `close-tab`, `move-tab`, `hotkey`, `voice-toggle`, `shell-command`), `ping`, `request`

Full details: [`mobile/README.md`](mobile/README.md)

---

## How it fits together

```
 ┌──────────────────────────────┐           ┌──────────────────────────────┐
 │  Desktop  (Electron 28)      │  QR pair  │  Mobile  (PWA)               │
 │  ┌────────────────────────┐  │ ────────▶ │  ┌────────────────────────┐  │
 │  │ Renderer  (ui.html)    │  │           │  │ app.js + xterm-ish UI  │  │
 │  │  • Claude Code widgets │  │    WS     │  │  • terminal mirror     │  │
 │  │  • voice / composer    │  │ ◀──────▶  │  │  • tab switcher        │  │
 │  └────────────────────────┘  │  /ws?t=   │  │  • system cards        │  │
 │  ┌────────────────────────┐  │           │  └────────────────────────┘  │
 │  │ Main process           │  │           └──────────────────────────────┘
 │  │  • node-pty + tabs     │  │
 │  │  • mobileBridge/       │  │   HTTP+WS on 7330+ · LAN (optionally Cloudflare Tunnel / ngrok fallback)
 │  │  • SessionStore + QR   │  │
 │  └────────────────────────┘  │
 └──────────────────────────────┘
```

**Pairing flow, end to end**

1. User hits **PAIR** on the desktop.
2. Main process starts HTTP+WS on `7330+`, rotates a token via `SessionStore`.
3. `mobile:qr` IPC produces a PNG encoding `http(s)://…/?t=<token>` (LAN or tunnel).
4. Phone scans → loads `mobile/dist/index.html` → opens `ws://` (or `wss://` on tunneled origins).
5. Server replies `hello` + full `snapshot`; desktop renderer snapshots every ~250 ms while paired and streams `term-data` patches between snapshots.
6. Every `input` event from the phone is replayed on the desktop — terminal socket writes, tab actions, `toggleMic()`, etc.

---

## Repository layout

```
SoA-Prod/
├── desktop/          # Electron app (son-of-anton-public)
│   ├── src/          # main + renderer; widgets loaded via <script> in ui.html
│   ├── docs/         # QUICKSTART · MOBILE_BRIDGE · MACOS_SETUP · ISSUES
│   └── CLAUDE.md     # agent rules + release workflow
├── mobile/           # PWA (son-of-anton-mobile) — no build step
│   ├── dist/         # shipped files: index.html, app.js, sw.js, styles.css, sounds.js, …
│   └── scripts/      # tiny dev + build helpers
├── .gitignore
└── README.md         # you are here
```

Both subtrees were imported with full git history via `git subtree` from:

- [`SimonSaysGiveMeSmile/son-of-anton-public`](https://github.com/SimonSaysGiveMeSmile/son-of-anton-public) → `desktop/`
- [`SimonSaysGiveMeSmile/son-of-anton-mobile`](https://github.com/SimonSaysGiveMeSmile/son-of-anton-mobile) → `mobile/`

To pull future updates from either source:

```bash
git subtree pull --prefix=desktop https://github.com/SimonSaysGiveMeSmile/son-of-anton-public main
git subtree pull --prefix=mobile  https://github.com/SimonSaysGiveMeSmile/son-of-anton-mobile main
```

---

## Contributing

We love PRs. Here's the short version:

**Good first tasks**
- 🐛 Browse open issues labelled `good first issue` or `help wanted`.
- 📱 Mobile: add a widget card (battery, temperature, network graph).
- 🎙️ Desktop: wire a new voice backend or improve the waveform visualizer.
- 🧪 Tests: desktop uses Jest (`npm test` in `desktop/`). Mobile tests are welcome — there's no harness yet.

**Workflow**

1. **Fork** this repo and create a feature branch:
   ```bash
   git checkout -b feat/<short-name>
   ```
2. **Touch the right subtree.** Desktop-only change? Edit under `desktop/`. Mobile-only? Under `mobile/`. Anything crossing the bridge (`desktop/src/main/mobileBridge/` ↔ `mobile/dist/`) should bump the protocol `v` if the wire format changes.
3. **Follow local conventions.** Read `desktop/CLAUDE.md` before moving files — widget `<script>` load order in `ui.html` matters, and `require()` in renderer-loaded scripts has sharp edges (see `desktop/.claude/mistakes.md`).
4. **Keep it tight.** One logical change per PR. No drive-by refactors.
5. **Run it.** Desktop: `npm start`. Mobile: `npm run dev`. Verify the golden path end-to-end — if the change touches pairing, scan and mirror a real session.
6. **Commit style.** Match the existing log: imperative subject under ~70 chars, body explains *why*, not *what*.
   ```
   Stream tab-title updates through mobile bridge

   Phone tab strip was stuck on initial titles because SessionBridge
   only forwarded term-data patches. Emit a title event on rename.
   ```
7. **Open a PR** against `main`. Describe what changed, why, and how you tested. Screenshots or short clips for UI changes.

**Code of conduct** — be kind. We're building weird terminals for fun. No tolerance for harassment.

**Security** — found a vulnerability? Don't open a public issue. Email the maintainer listed in `desktop/package.json` or DM [@SimonSaysGiveMeSmile](https://github.com/SimonSaysGiveMeSmile) on GitHub.

---

## License

GPL-3.0. See [`LICENSE`](LICENSE).

Son of Anton is a modified fork of [eDEX-UI](https://github.com/GitSquared/edex-ui) (v2.2.8). The desktop shell was adapted starting in 2025; the mobile companion and mobile-bridge integration were added in 2025–2026 and are original work. Modifications are documented in the git history.

## Credits

- **eDEX-UI** by [Gabriel 'Squared' SAILLARD](https://gaby.dev) — the desktop's ancestor.
- **Son of Anton** character inspiration from *Silicon Valley* (HBO).
- Everyone who pairs their phone, finds a bug, and sends a PR. 🫶
