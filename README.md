# Official Homebrew Tap — Affinity Smart AI (`affinity-ops/tap`)

Official Homebrew tap for open-source macOS & Linux tools by **Patrick Matthews / [Affinity Smart AI (ASAI)](https://affinitysmartai.co.uk)**:

| Package | Type | Description |
| :--- | :--- | :--- |
| **[`mac-deck-studio`](https://github.com/affinity-ops/mac-deck-studio)** | macOS Cask (`arm64` & `x64`) | Free native macOS Stream Deck visual studio, 24 Addon Packs (Adobe, Final Cut, DaVinci, Logic, OBS v5, Home Assistant, Elgato/WLED/Hue Studio Lights, CoreMIDI, OSC), iPad/Browser Web PWA + QR pairing, Echo Show 5 Android suite & MCP server. |
| **[`lankinetix`](https://github.com/affinity-ops/lankinetix-cli)** | CLI Formula (macOS & Linux) | Local-first, zero-cloud LAN & Wi-Fi forensics CLI, TLS Companion L2 Bridge (`:8787`), and read-only MCP server with permanent Hardware Safe-Mode for EPOS/printers. |

---

## 1. Mac Deck Studio (macOS App Cask)

### Install

```bash
brew install --cask --no-quarantine affinity-ops/tap/mac-deck-studio
```

*(Note: `--no-quarantine` skips macOS Gatekeeper quarantine for unsigned open-source GitHub Release builds.)*

Or tap once first:

```bash
brew tap affinity-ops/tap
brew install --cask --no-quarantine mac-deck-studio
```

- **Source, Hosted Addon Packs & Android APKs:** https://github.com/affinity-ops/mac-deck-studio
- **Bundled MCP Server (`mac-deck-mcp.js`):** `/Applications/Mac Deck Studio.app/Contents/Resources/mac-deck-mcp.js`

---

## 2. LanKinetix CLI & MCP Server

### Install

```bash
brew install affinity-ops/tap/lankinetix
```

### Quick Start

```bash
lankinetix scan           # Dual-stack IPv4 ARP + IPv6 neighbor discovery (Hardware Safe-Mode)
lankinetix --bridge       # Start TLS + HMAC-SHA256 Companion L2 Bridge (:8787) with ANSI QR
lankinetix mcp            # Local read-only MCP server for Claude Desktop / Cursor / Antigravity
```

### MCP Config (Claude Desktop / Cursor / Windsurf / Antigravity)

Because Homebrew places `lankinetix` directly on your `$PATH`, your MCP configuration is just:

```json
{
  "mcpServers": {
    "lankinetix": {
      "command": "lankinetix",
      "args": ["mcp"]
    }
  }
}
```

### Full Native LanKinetix GUI Apps

Want 3D/2D network topology, 2.4/5/6 GHz Wi-Fi 7 channel analysis, 1 Hz walk-test surveys, architectural floorplan iso-contour heatmaps, and white-label client A4 handover PDFs?

- **Website & Downloads:** https://lankinetix.com
- **Source & Issues:** https://github.com/affinity-ops/lankinetix-cli
- **Live Sample Handover Report:** https://lankinetix.com/sample-audit-report.html
