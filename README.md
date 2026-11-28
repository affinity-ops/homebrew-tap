# Homebrew Tap for LanKinetix (ASAI)

Official Homebrew tap for **[LanKinetix CLI, L2 Desktop Bridge & Local Read-Only MCP Server](https://github.com/affinity-ops/lankinetix-cli)** on macOS (Apple Silicon & Intel) and Linux (`x64` & `arm64`).

## Install

```bash
brew install affinity-ops/tap/lankinetix
```

Or tap first:

```bash
brew tap affinity-ops/tap
brew install lankinetix
```

## Quick Start

```bash
lankinetix scan           # Dual-stack IPv4 ARP + IPv6 neighbor discovery (Hardware Safe-Mode)
lankinetix --bridge       # Start TLS + HMAC-SHA256 Companion L2 Bridge (:8787) with ANSI QR
lankinetix mcp            # Local read-only MCP server for Claude Desktop / Cursor / Windsurf
```

### MCP Config (Claude Desktop / Cursor / Windsurf)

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

## Full Native GUI Apps

Want 3D/2D network topology, 2.4/5/6 GHz Wi-Fi 7 channel analysis, 1 Hz walk-test surveys, architectural floorplan iso-contour heatmaps, and white-label client A4 handover PDFs?

- **Website & Downloads:** https://lankinetix.com
- **Source & Issues:** https://github.com/affinity-ops/lankinetix-cli
- **Live Sample Handover Report:** https://lankinetix.com/sample-audit-report.html
