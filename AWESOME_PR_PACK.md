# Awesome Lists PR Pack — Luma Free Web Tools

This document contains ready-to-submit, rule-compliant Markdown entries and PR descriptions for high-star GitHub Awesome lists, along with a strict **deduplication ledger** so already-submitted PRs are never duplicated.

---

## Deduplication Ledger (Already Submitted — DO NOT DUPLICATE)

| Target Repository | Status | Reference | Included Tool(s) |
| :--- | :--- | :--- | :--- |
| `neutraltone/awesome-stock-resources` | **Already Open / Submitted** | PR `#491` | GlyphWall |
| `neutraltone/awesome-stock-resources` | **Already Open / Submitted** | PR `#492` | OKLCH Studio |
| `awesome-css-group/awesome-css` | **Already Open / Submitted** | PR `#288` | OKLCH Studio |
| `aviaryan/awesome-no-login-web-apps` | **Already Open / Submitted** | PR `#1290` | GlyphWall, OKLCH Studio, QRForge |
| `ruanyf/weekly` | **Already Submitted** | Issue `#14911` | All 4 Luma Tools |

---

## Ready-to-Submit PRs (New Targets Only)

### 1. `punkpeye/awesome-remote-mcp-servers`
- **Status**: Ready to submit (NEW)
- **Suggested Section**: `Design` / `Developer Tools` / `Open / No-Auth Remote MCP Servers` (insert alphabetically under `G`)
- **Markdown Entry**:
```markdown
- [GlyphWall](https://glyphwall.pages.dev/mcp) - Zero-auth Streamable HTTP MCP server providing 3,072 original 24×24 CC0 1.0 SVG icons (Stroke & Solid) for Claude Code, Cursor, and VS Code.
```
- **PR Title**:
```text
Add GlyphWall (zero-auth CC0 SVG icons remote MCP server)
```
- **PR Description**:
```markdown
### Summary
Adds **GlyphWall** (`https://glyphwall.pages.dev/mcp`), a free, zero-authentication Streamable HTTP remote MCP server serving 3,072 original 24×24 CC0 1.0 SVG icons directly to AI coding agents.

### Verification
- **Transport**: Streamable HTTP (`https://glyphwall.pages.dev/mcp`)
- **Auth**: None required (no API key, no login)
- **Quick test (Claude Code)**: `claude mcp add --transport http glyphwall https://glyphwall.pages.dev/mcp`
- **Web showcase**: https://glyphwall.pages.dev/
```

---

### 2. `punkpeye/awesome-mcp-servers`
- **Status**: Ready to submit (NEW)
- **Suggested Section**: `Art & Culture` or `Design` / `Developer Tools` (insert alphabetically under `G`; match repository emoji legend for cloud/remote `☁️`)
- **Markdown Entry**:
```markdown
- [GlyphWall](https://glyphwall.pages.dev/mcp) ☁️ - Zero-auth remote MCP server for searching and fetching 3,072 original 24×24 CC0 1.0 SVG icons in Stroke and Solid styles.
```
- **PR Title**:
```text
Add GlyphWall remote MCP server (3,072 CC0 SVG icons)
```
- **PR Description**:
```markdown
### Summary
Adds **GlyphWall** (`https://glyphwall.pages.dev/mcp`), a hosted, zero-auth Streamable HTTP MCP server giving AI coding assistants instant access to 3,072 original CC0 1.0 SVG icons without attribution or API keys.

### Details
- **Endpoint**: `https://glyphwall.pages.dev/mcp`
- **License**: CC0 1.0 Public Domain for all icons
- **Homepage**: https://glyphwall.pages.dev/
- **Documentation**: https://github.com/lauanthoy-cyber/luma-free-web-tools
```

---

### 3. `LisaDziuba/Awesome-Design-Tools` (`awesome-design-tools`)
- **Status**: Ready to submit (NEW)
- **Suggested Sections**:
  - `Icon Tools` (for GlyphWall — submit as its own PR)
  - `Color Picker Tools` (for OKLCH Studio — submit as a separate PR if repo prefers 1 tool per PR)
- **Markdown Entry — GlyphWall**:
```markdown
- [GlyphWall](https://glyphwall.pages.dev/) — 3,072 original 24×24 CC0 SVG icons (Stroke & Solid) with an online duotone SVG composer and zero-auth MCP server. No login or attribution required.
```
- **Markdown Entry — OKLCH Studio**:
```markdown
- [OKLCH Studio](https://oklchstudio.pages.dev/) — Perceptually uniform OKLCH 50–950 color scale generator with live APCA & WCAG 2.1 contrast matrices and Tailwind CSS export.
```
- **PR Title**:
```text
Add GlyphWall to Icon Tools
```
- **PR Description**:
```markdown
### Summary
Adds **GlyphWall** (`https://glyphwall.pages.dev/`) under **Icon Tools**.

- 3,072 original 24×24 CC0 1.0 SVG icons (no attribution, no login)
- Built-in online duotone icon composer with automatic `<mask>` cutout rings (`/composer`)
- Free Figma Community 300-icon pack & zero-auth MCP endpoint for developers
```

---

### 4. `awesome-local-ai` / `awesome-ollama` (Local LLM & Ollama Ecosystem Lists)
- **Status**: Ready to submit (NEW)
- **Suggested Section**: `Hardware Calculators` / `VRAM & Sizing Tools` / `Web Utilities` (insert alphabetically under `A`)
- **Markdown Entry**:
```markdown
- [AbyssWeights](https://abyss-weights.pages.dev/) - Client-side local LLM VRAM and unified memory matcher across 50+ open-weight models with KV-cache sizing, quantization fit checks, and copyable Ollama / llama.cpp run commands.
```
- **PR Title**:
```text
Add AbyssWeights (local LLM VRAM & quantization matcher)
```
- **PR Description**:
```markdown
### Summary
Adds **AbyssWeights** (`https://abyss-weights.pages.dev/`), a free, zero-login web calculator that matches consumer GPUs (RTX 3060/4060/4070/4090, etc.) and Apple Silicon unified memory (M1–M4) against 50+ open-weight LLMs and GGUF/MLX quantizations, accounting for KV-cache overhead.

### Highlights
- 100% free, zero login, runs client-side
- Dedicated hardware reference pages (e.g., `/rtx-4060-8gb`, `/mac-m4-16gb`)
- Copyable local runtime commands and shareable GPU Scorecard
```

---

## Reference Archive (Already Submitted — Keep for Tracking Only)

> Do **not** open duplicate PRs for the repositories below.

### `neutraltone/awesome-stock-resources` — Already Submitted (`#491`, `#492`)
- **PR `#491` (GlyphWall)**: `https://glyphwall.pages.dev/` under Icons.
- **PR `#492` (OKLCH Studio)**: `https://oklchstudio.pages.dev/` under Colors.

### `awesome-css-group/awesome-css` — Already Submitted (`#288`)
- **PR `#288` (OKLCH Studio)**: `https://oklchstudio.pages.dev/` under Color Tools.

### `aviaryan/awesome-no-login-web-apps` — Already Submitted (`#1290`)
- **PR `#1290`**: Submitted GlyphWall, OKLCH Studio, and QRForge.
- *Optional future follow-up (only after `#1290` is resolved)*: Add **AbyssWeights** (`https://abyss-weights.pages.dev/`) under AI / Developer Utilities.

### `ruanyf/weekly` — Already Submitted (`#14911`)
- **Issue `#14911`**: Submitted all 4 Luma Free Web Tools to 阮一峰科技爱好者周刊.

---

## Pre-Submission Checklist

- [ ] Check the Deduplication Ledger above before opening any PR.
- [ ] Respect alphabetical ordering and exact bullet/dash style (`-` vs `*`, `-` vs `—`) of the target `README.md`.
- [ ] Submit one logical addition per PR unless the repo explicitly allows batching.
- [ ] Verify every URL returns HTTP `200` and contains zero tracking parameters (`?utm_*`).
