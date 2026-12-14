# Luma Free Web Tools

[![100% Free](https://img.shields.io/badge/Price-100%25%20Free-16a34a?style=flat-square)](#the-4-tools)
[![Zero Login](https://img.shields.io/badge/Auth-Zero%20Login-0284c7?style=flat-square)](#the-4-tools)
[![CC0 1.0](https://img.shields.io/badge/Icons-CC0%201.0%20Public%20Domain-7c3aed?style=flat-square)](https://glyphwall.pages.dev/)
[![Offline Client-Side](https://img.shields.io/badge/Privacy-Offline%20%2F%20Client--Side-ea580c?style=flat-square)](#industry-pain-points-vs-luma)
[![118 Languages](https://img.shields.io/badge/i18n-118%20Languages-334155?style=flat-square)](#the-4-tools)

**Four fast, zero-login, client-side web tools for developers, designers, and local AI builders — no accounts, no watermarks, no expiring links, no attribution walls.**

> **Repository Scope**: This is an official **pure-documentation showcase repository**. Every tool runs live on the web with zero installation required.

---

## The 4 Tools

| Tool | What It Does | Live URL |
| :--- | :--- | :--- |
| **GlyphWall** | **3,072 original 24×24 CC0 1.0 SVG icons** (Stroke & Solid), online duotone [**Composer** (`<mask>` cutout rings)](https://glyphwall.pages.dev/composer), and a **zero-auth Streamable HTTP [MCP server](https://glyphwall.pages.dev/mcp)** for AI coding agents. | [glyphwall.pages.dev](https://glyphwall.pages.dev/) |
| **AbyssWeights** | **Local LLM VRAM & hardware matcher**. Enter your GPU VRAM or Apple Silicon unified memory to instantly see which open-weight LLMs & quantizations fit (including KV-cache overhead), copy runnable commands, and export a **GPU Scorecard**. | [abyss-weights.pages.dev](https://abyss-weights.pages.dev/) |
| **OKLCH Studio** | **Perceptually uniform OKLCH 50–950 color scale generator** with real-time **APCA & WCAG 2.1** contrast matrices and 1-click Tailwind CSS / CSS Variables export. | [oklchstudio.pages.dev](https://oklchstudio.pages.dev/) |
| **QRForge** | **100% offline, permanent static QR code generator** (Wi-Fi, vCard, URL, Text) with custom logo/colors and clean vector SVG / PNG export. Zero tracking servers, zero expiry. | [qrforge-6t9.pages.dev](https://qrforge-6t9.pages.dev/) |

---

## Industry Pain Points vs. Luma

| Common Industry Trap | What Usually Goes Wrong | The Luma Way |
| :--- | :--- | :--- |
| **Icon Attribution & Paywall Walls** (e.g., Flaticon) | Free downloads require backlinks/attribution, lock SVG behind paid tiers, or force account sign-ups. | **[GlyphWall](https://glyphwall.pages.dev/)**: 3,072 original 24×24 SVGs under **CC0 1.0** — commercial use with zero attribution, zero login, plus a free [duotone composer](https://glyphwall.pages.dev/composer) & [zero-auth MCP](https://glyphwall.pages.dev/mcp). |
| **14-Day QR Code Expiry Trap** | "Free" QR generators silently wrap your URL in a redirector that expires in 14 days and demands a monthly ransom after you print 5,000 flyers. | **[QRForge](https://qrforge-6t9.pages.dev/)**: Encodes data directly in your browser (100% client-side static ISO/IEC 18004 QR). **Permanent forever**, works offline, zero redirect servers. |
| **Muddy HSL Color Scales** | Naive HSL/RGB lightness ramps turn yellows muddy, make blues neon, and fail accessibility contrast checks across shades. | **[OKLCH Studio](https://oklchstudio.pages.dev/)**: Pure math OKLCH 50–950 scales with consistent perceived lightness, live **APCA + WCAG 2.1** audit, and instant Tailwind v4 / CSS tokens. |
| **Blind GGUF Downloads & VRAM Crashes** | Downloading a 24 GB model only to hit CUDA OOM because KV-cache and context length were ignored. | **[AbyssWeights](https://abyss-weights.pages.dev/)**: Instant VRAM + RAM + KV-cache fit check across 50+ open-weight LLMs with exact hardware tiers and copyable local runtime commands. |

---

## GlyphWall MCP — 1-Line Setup (Zero Auth)

Give your AI coding agent direct access to **3,072 CC0 SVG icons** over Streamable HTTP — **no API key, no npm install, no local process**.

- **Endpoint**: `https://glyphwall.pages.dev/mcp`

### Claude Code (1-line CLI)

```bash
claude mcp add --transport http glyphwall https://glyphwall.pages.dev/mcp
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "glyphwall": {
      "url": "https://glyphwall.pages.dev/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "glyphwall": {
      "type": "http",
      "url": "https://glyphwall.pages.dev/mcp"
    }
  }
}
```

---

## Figma Community Freebie

- **[GlyphWall 300-Icon Free Pack on Figma Community](https://www.figma.com/community/file/1714067484931600045)** — 300 hand-tuned 24×24 vector icons ready to duplicate directly into any Figma design system (CC0 1.0).

---

## Long-Tail Guides & Hardware References

### GlyphWall (SVG Icons & Composer)
- [Free Flaticon Alternative (CC0, No Attribution)](https://glyphwall.pages.dev/free-flaticon-alternative)
- [React SVG Icons Guide](https://glyphwall.pages.dev/react-svg-icons)
- [Tailwind CSS Icons Guide](https://glyphwall.pages.dev/tailwind-icons)
- [Minimal UI Icons Library](https://glyphwall.pages.dev/ui-icons)
- [Duotone SVG Icon Composer](https://glyphwall.pages.dev/composer)

### AbyssWeights (Local LLM VRAM Guides)
- [RTX 4060 (8GB VRAM) Best Local LLMs](https://abyss-weights.pages.dev/rtx-4060-8gb)
- [RTX 3060 (12GB VRAM) Best Local LLMs](https://abyss-weights.pages.dev/rtx-3060-12gb)
- [RTX 4070 (12GB VRAM) Best Local LLMs](https://abyss-weights.pages.dev/rtx-4070-12gb)
- [RTX 4090 (24GB VRAM) Best Local LLMs](https://abyss-weights.pages.dev/rtx-4090-24gb)
- [Apple Mac M4 (16GB Unified Memory) Local LLMs](https://abyss-weights.pages.dev/mac-m4-16gb)
- [Apple Mac M4 Pro (48GB Unified Memory) Local LLMs](https://abyss-weights.pages.dev/mac-m4-pro-48gb)

### OKLCH Studio (Color Systems & Contrast)
- [Tailwind CSS OKLCH Color Scale Generator](https://oklchstudio.pages.dev/tailwind-color-scale)
- [APCA & WCAG 2.1 Contrast Checker](https://oklchstudio.pages.dev/apca-wcag-contrast-checker)

### QRForge (Permanent Offline QR Codes)
- [Offline Wi-Fi QR Code Generator](https://qrforge-6t9.pages.dev/wifi-qr-code)
- [Vector SVG QR Code Generator](https://qrforge-6t9.pages.dev/svg-qr-code)
- [Offline vCard Contact QR Code Generator](https://qrforge-6t9.pages.dev/vcard-qr)

---

## 中文简介

**Luma Free Web Tools** 是一套面向开发者、设计师与本地 AI 玩家的 **4 款免费、免登录、纯前端离线可用**网页工具（均支持 118 种语言）：

1. **[GlyphWall](https://glyphwall.pages.dev/)** — 3,072 个原创 24×24 **CC0 1.0** 免费商用 SVG 图标（免署名），内置[双色图标拼接器 `/composer`](https://glyphwall.pages.dev/composer) 与免鉴权远程 MCP（`https://glyphwall.pages.dev/mcp`），Claude Code 一行命令即可接入，另提供 [Figma 社区 300 图标免费包](https://www.figma.com/community/file/1714067484931600045)。
2. **[AbyssWeights](https://abyss-weights.pages.dev/)** — 本地大模型显存与硬件匹配器，输入显卡 VRAM 或 Mac 统一内存即可计算含 KV-Cache 的可运行开源模型清单，并支持一键生成显卡本地 AI 战绩卡。
3. **[OKLCH Studio](https://oklchstudio.pages.dev/)** — 基于 OKLCH 感知均匀色彩空间的 50–950 色阶生成器，实时校验 APCA 与 WCAG 2.1 对比度，一键导出 Tailwind / CSS 变量。
4. **[QRForge](https://qrforge-6t9.pages.dev/)** — 纯浏览器本地生成的永久静态二维码工具（支持 Wi-Fi / vCard / 矢量 SVG），无中转短链、永不过期、告别“14 天到期收费”陷阱。

---

## License

- **GlyphWall Icons**: [CC0 1.0 Universal (Public Domain)](https://creativecommons.org/publicdomain/zero/1.0/) — free for personal and commercial use with zero attribution required.
- **Documentation**: Free to share and reference.
