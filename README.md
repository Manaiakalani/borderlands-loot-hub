<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo.svg" />
    <img src="docs/assets/logo-light.svg" alt="Borderlands SHiFT Vault logo" width="96" />
  </picture>
  <h1>Borderlands SHiFT Vault</h1>
  <p><strong>SHiFT codes for the Borderlands games, ready to copy and redeem.</strong></p>
  <p>
    <a href="https://github.com/Manaiakalani/borderlands-loot-hub/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Manaiakalani/borderlands-loot-hub/ci.yml?label=CI" alt="CI" /></a>
    <a href="https://github.com/Manaiakalani/borderlands-loot-hub/releases/latest"><img src="https://img.shields.io/github/v/release/Manaiakalani/borderlands-loot-hub" alt="Latest release" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-F5B800" alt="MIT License" /></a>
  </p>
  <p>
    <a href="https://manaiakalani.github.io/borderlands-loot-hub/">Open the live vault</a> &middot;
    <a href="#getting-started">Getting started</a> &middot;
    <a href="#features">Features</a> &middot;
    <a href="#supported-games">Supported games</a> &middot;
    <a href="#data-sources">Data sources</a> &middot;
    <a href="#tech-stack">Tech stack</a>
  </p>
  <img src="docs/assets/hero.png" alt="Borderlands SHiFT Vault screenshot" width="800" />
</div>

SHiFT Vault aggregates and displays SHiFT codes for all Borderlands games, in a Borderlands-inspired dark theme with vault gold accents, so Vault Hunters can find and redeem Golden Keys and other rewards.

## Overview

SHiFT Vault is a modern web application that aggregates and displays SHiFT codes for all Borderlands games. Built with React and TypeScript, it features a custom Borderlands-inspired dark theme with vault gold accents, making it easy for Vault Hunters to find and redeem codes for Golden Keys and other rewards.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- npm, yarn, or [bun](https://bun.sh/)

### Installation

```bash
# Clone the repository
git clone https://github.com/Manaiakalani/borderlands-loot-hub.git
cd borderlands-loot-hub

# Install dependencies
npm install
# or
bun install

# Start development server
npm run dev
# or
bun dev
```

The app will be available at `http://localhost:5173`

### Available Scripts

<details>
<summary><strong>Show all 9 npm scripts</strong></summary>

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Build for production |
| `npm run build:dev` | Build for development |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |
| `npm run test` | Run tests once |
| `npm run test:watch` | Run tests in watch mode |
| `npm run test:e2e` | Playwright end-to-end suite |
| `npm run audit:ci` | Fail on any untriaged production `npm audit` advisory |

</details>


## Screenshots

<p align="center">
  <img src="docs/screenshots/desktop-hero.png" alt="SHiFT Vault desktop hero with active Borderlands codes" width="720" />
</p>

<p align="center">
  <img src="docs/screenshots/game-filter.png" alt="Filtering SHiFT codes by Borderlands 4" width="720" />
  <img src="docs/screenshots/mobile-view.png" alt="SHiFT Vault on a phone" width="280" />
</p>

## Features

- 🎮 **Multi-Game Support** - Codes for BL1, BL2, Pre-Sequel, BL3, BL4, and Tiny Tina's Wonderlands
- 🔍 **Smart Filtering** - Filter by game and code status (active, expired, unknown)
- 📋 **One-Click Copy** - Instantly copy codes to clipboard
- 🚀 **Quick Redeem** - Redeem button auto-fills your code on the SHiFT website (no manual paste needed)
- 🖱️ **Middle-Click Redeem** - Middle mouse button opens Redeem in a new tab with code pre-filled
- 🆕 **New Today Section** - Highlighted section for freshly added codes
- ⚡ **Weekly Auto-Refresh** - Automatic data refresh with 7-day cache
- 🤖 **Reddit Integration** - Daily auto-fetch from r/Borderlands4, r/Borderlands, r/borderlands3, r/Borderlandsshiftcodes
- 🎨 **Borderlands Theme** - Custom dark theme with vault gold and orange accents
- ♿ **Accessible** - ARIA labels and keyboard navigation support
- 📱 **Responsive** - Works great on desktop and mobile

## Supported Games

| Game | Short Code | Theme Color |
|------|------------|-------------|
| Borderlands (GOTY Enhanced) | BL1 | Blue |
| Borderlands 2 | BL2 | Gold |
| Borderlands: The Pre-Sequel | TPS | Purple |
| Borderlands 3 | BL3 | Orange |
| Borderlands 4 | BL4 | Green |
| Tiny Tina's Wonderlands | TTW | Pink |

## Data Sources

Codes are aggregated from multiple trusted sources:

- **[MentalMars.com](https://mentalmars.com)** - Comprehensive SHiFT code database (manual import)
- **[r/Borderlandsshiftcodes](https://reddit.com/r/Borderlandsshiftcodes)** - Community-sourced codes from Reddit
- **[r/Borderlands4](https://reddit.com/r/Borderlands4)** - Borderlands 4 community
- **[r/Borderlands](https://reddit.com/r/Borderlands)** - Main Borderlands subreddit
- **[r/borderlands3](https://reddit.com/r/borderlands3)** - Borderlands 3 community

> **Only the Reddit scraper runs on a schedule.** Reddit is the sole source that
> currently updates the site automatically. Codes are *discovered*, never
> redemption-tested, so no entry claims to be "verified": always confirm on the
> official SHiFT site.

## Project Structure

<details>
<summary><strong>Show the folder layout</strong></summary>

```
src/
├── components/          # React components
│   ├── ui/             # shadcn/ui components
│   ├── CodeCard.tsx    # Individual code display card
│   ├── CodeList.tsx    # Grid of code cards
│   ├── FilterBar.tsx   # Game and status filters
│   ├── Header.tsx      # App header with stats
│   ├── Footer.tsx      # App footer with links
│   └── NewTodaySection.tsx  # Highlighted new codes
├── config/
│   └── dataConfig.ts   # Data fetching & caching config
├── data/
│   └── shiftCodes.ts   # Type definitions and code data
├── hooks/
│   └── useShiftCodes.ts # Main data hook with caching
├── lib/
│   └── utils.ts        # Utility functions
├── pages/
│   ├── Index.tsx       # Main page
│   └── NotFound.tsx    # 404 page
├── test/               # Test files
├── App.tsx             # App entry with routing
├── main.tsx            # React DOM entry
└── index.css           # Global styles & theme
.github/
└── workflows/
    ├── ci.yml                   # Typecheck, lint, tests, build, E2E (on PRs)
    ├── deploy-pages.yml         # GitHub Pages deployment
    ├── fetch-reddit-codes.yml   # Daily Reddit fetch (the only scheduled scraper)
scripts/
├── fetch-reddit-codes.mjs       # Reddit fetch script (4 subreddits)
└── lib/shift-codes-file.mjs     # Shared validation + safe write helper
```

</details>


## Tech Stack

- **Framework:** [React 19](https://react.dev/) with TypeScript
- **Build Tool:** [Vite 7](https://vitejs.dev/) with esbuild minification
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) with custom Borderlands theme
- **UI Components:** [shadcn/ui](https://ui.shadcn.com/) (Radix primitives)
- **Icons:** [Lucide React](https://lucide.dev/)
- **State Management:** React hooks with a 7-day local cache
- **Routing:** React Router DOM (with lazy-loaded routes)
- **Testing:** Vitest + Testing Library

## Performance

- **Code splitting**: Routes lazy-loaded with `React.lazy()` + `Suspense`
- **Vendor chunking**: React and Radix UI split into cacheable chunks
- **Memoized components**: `CodeCard`, `CodeList`, `FilterBar`, `NewTodaySection` wrapped in `React.memo`
- **CSS-driven hover effects**: Uses `group-hover` instead of React state for zero re-renders
- **Capped animation stagger**: Animation delays capped to prevent long delays on large lists
- **Modern build target**: `esnext` for smaller, more efficient bundles

## Configuration

### Reddit Auto-Fetch (GitHub Actions)

<details>
<summary><strong>Show how the daily fetch works</strong></summary>

SHiFT codes are scraped daily from four Borderlands subreddits. No API keys required. Reddit blocks the unauthenticated `.json` endpoint from datacenter IPs and answers a burst of RSS requests with HTTP 429, so the run requests one feed at a time, retries rate limits, and falls through to [Arctic Shift](https://arctic-shift.photon-reddit.com) and then [PullPush.io](https://pullpush.io) when RSS returns nothing.

**Monitored Subreddits:**
- [r/Borderlands4](https://reddit.com/r/Borderlands4) - BL4 community codes
- [r/Borderlands](https://reddit.com/r/Borderlands) - Main Borderlands subreddit
- [r/borderlands3](https://reddit.com/r/borderlands3) - BL3 community codes
- [r/Borderlandsshiftcodes](https://reddit.com/r/Borderlandsshiftcodes) - Dedicated SHiFT code subreddit

**How it works:**
- GitHub Actions runs daily at 9 AM UTC
- Fetches the new feed from all four subreddits, and the hot feed only when new answered but came back nearly empty
- Extracts SHiFT codes using regex pattern matching
- Detects game type, reward, and expiration automatically. A post that names several games, or a bare `MULTI` title, is filed once per game
- Deduplicates against existing code and game rows and commits new ones to `src/data/shiftCodes.ts`
- Caps how many codes one unattended run may add, and fails the run if the feeds
  respond but nothing can be parsed or extracted (so a silent format change is
  visible rather than looking like a quiet day)
- Gates every commit behind `tsc`, `eslint`, the full test suite, and a build
- You can also trigger it manually from Actions tab

</details>

### Data Refresh Settings

Configure in `src/config/dataConfig.ts`:

| Setting | Default | Description |
|---------|---------|-------------|
| `CACHE_DURATION_MS` | 7 days | How long to cache data in browser |
| `STALE_THRESHOLD_MS` | 14 days | When to show "data may be outdated" warning |
| `BACKGROUND_CHECK_INTERVAL_MS` | 24 hours | How often to check for updates while app is open |

### Customizing the Theme

The Borderlands theme is defined in [src/index.css](src/index.css). Key CSS variables:

```css
:root {
  --primary: 45 95% 55%;      /* Vault Gold */
  --accent: 25 95% 55%;       /* Orange */
  --success: 142 70% 45%;     /* Active codes */
  --destructive: 0 72% 51%;   /* Expired codes */
  --warning: 45 95% 55%;      /* Unknown status */
}
```

## v1.5.0 Updates (November 2026)

<details>
<summary><strong>Show the notes</strong></summary>

- Added the November 11 SHiFT code `S6RJJ-6THZT-BJJTJ-TB3JT-R995J` (5 keys, every Borderlands game and Tiny Tina's Wonderlands, expires November 17, 2026).
- Filed the 100-million-sales code under Borderlands 1, 2, The Pre-Sequel, 3, and 4, and set its expiry to November 16, 2026.
- Filled game-filter gaps for the September multi-game key codes, the expired November 4 drops, 14 Borderlands 1 keys from MentalMars, and 4 Pre-Sequel PC keys.

</details>

## v1.4.0 Updates (August 2026)

<details>
<summary><strong>Show the notes</strong></summary>

- Forced `nanoid` to **3.3.18**, closing Dependabot alert #41 (`GHSA-2v37-7h3g-55p8`) in production.
- Landed the open Dependabot backlog (sonner, typescript-eslint, globals, postcss, puppeteer, jest-dom, eslint-plugin-react-refresh, @types/node).
- Added Open Graph image, sitemap lastmod, screenshots, and grouped future npm Dependabot PRs.
- Removed a dead React Query vendor chunk that no longer exists in the app.

</details>

## Contributing

Issues and pull requests are welcome, especially reports of missing or expired codes and new public sources to aggregate.

1. Open an issue or PR with the code, the Borderlands game it belongs to, the reward, and the source URL.
2. Codes are discovered, never redemption-tested: do not label an entry as "verified" unless you redeemed it yourself.
3. Run `npx tsc -b --noEmit`, `npm run lint`, `npm test`, and `npm run build` before opening a PR.

## License

This project is open source and available under the [MIT License](LICENSE).

## Disclaimer

This project is not affiliated with, endorsed by, or connected to Gearbox Software or 2K Games. Borderlands and SHiFT are trademarks of Gearbox Software. All codes are aggregated from publicly available sources.

## Useful Links

- [Official SHiFT Website](https://shift.gearboxsoftware.com/rewards) - Redeem your codes here
- [@Borderlands on Twitter](https://twitter.com/Borderlands) - Official announcements
- [r/Borderlands](https://reddit.com/r/Borderlands) - Community discussions

---

<div align="center">

**Happy Vault Hunting! 🎯**

</div>
