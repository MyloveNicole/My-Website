# VALORANT Field Guide

An unofficial, responsive fan-made website that introduces VALORANT and provides separate guides for gameplay, agents, and maps. It is built with plain HTML, CSS, and JavaScript—there is no build step or package installation.

> VALORANT, its characters, names, and game artwork belong to Riot Games. This fan project is not endorsed by or affiliated with Riot Games.

## Contents

- [Project pages](#project-pages)
- [Features](#features)
- [Project structure](#project-structure)
- [Run locally](#run-locally)
- [Data and artwork](#data-and-artwork)
- [Accessibility and motion](#accessibility-and-motion)
- [Maintenance notes](#maintenance-notes)

## Project pages

| Page | File | What it contains |
|---|---|---|
| Home | [`index.html`](index.html) | Intro, game overview, essential facts, compact links to the gameplay, agent, and map guides, and official resources. |
| How to play | [`gameplay.html`](gameplay.html) | Round objectives and flow, the Spike, economy, abilities, gunplay, representative weapon groups, and game modes. |
| Agents | [`agents.html`](agents.html) | Searchable playable-agent directory, role filters, biographies, portraits, and expandable ability details. |
| Maps | [`maps.html`](maps.html) | Tactical map catalog with artwork, layouts, and descriptions. The ranked map pool can rotate and is not presented as a live queue list. |

Every page shares the same stylesheet and JavaScript. The navigation links connect the pages, and the **Replay intro** link is available throughout the site.

## Features

- A full-screen VALORANT-themed intro that runs once per browser tab/session, with a replay control, title/button interaction, skip button, and Escape-key dismissal.
- Responsive layouts for desktop and mobile, including a collapsible mobile navigation menu.
- Animated navigation underline, page transition, and scroll-based content reveals.
- Reduced-motion support for visitors who prefer fewer animations.
- Agent roster populated from the community data API, with search, role filters, and ability dossiers.
- Map catalog populated from the community data API, with local artwork and tactical layouts.
- Interactive round planner that combines agent role, side, and team economy into a tactical recommendation.
- Keyboard-friendly mobile navigation with Escape, outside-click, and focus management.
- Accessible landmarks, descriptive image text, keyboard focus styling, live loading statuses, and retry controls for API failures.
- Links to Riot’s official site, news, support, agent, and map resources.

## Project structure

```text
cadiz/
├── index.html                 # Home page
├── gameplay.html              # Gameplay guide
├── agents.html                # Agent directory
├── maps.html                  # Map catalog
├── README.md
├── css/
│   └── style.css              # Shared layout, responsive styles, and animations
├── js/
│   └── script.js              # Intro, navigation, API data, filters, and scroll behavior
└── images/
    ├── agents/                # Local agent portraits
    └── maps/                  # Local map splash art and tactical layouts
```

The image folders contain 30 agent portraits and 13 map splash/layout pairs. Filenames are generated from the API display names; map splash images use the `-splash.jpg` suffix and tactical layouts use the `-layout.png` suffix.

## Run locally

The site is static, but the live agent and map directories use browser `fetch()` requests. Run it from a local web server rather than opening the HTML files directly.

### XAMPP

1. Put the project folder inside XAMPP’s `htdocs` directory. For example:

   ```text
   C:\xampp\htdocs\cadiz
   ```

2. Start **Apache** from the XAMPP Control Panel.
3. Open the site at:

   ```text
   http://localhost/cadiz/
   ```

No database, Node.js, npm install, or compilation is required. If the agent or map directory does not load, check the internet connection and try the page’s **Try again** control.

## Data and artwork

- Agent and map descriptions, agent roles, and ability data are requested at runtime from the public [VALORANT-API](https://valorant-api.com/) community data service.
- Agent portraits and map images/layouts used by the pages are stored locally under `images/`.
- Ability icons, Google Fonts, and live API data may require an internet connection.
- API content and the game can change between patches. Weapon costs, map queues, and other current details should be checked against Riot’s official resources.
- The site does not provide game installation, matchmaking, accounts, or live match data.

## Accessibility and motion

The site includes a skip-to-content link, semantic page landmarks, keyboard-operable controls, visible keyboard focus, and status announcements for directory loading. Intro and page transitions honor `prefers-reduced-motion`; scroll reveals are also disabled for visitors who request reduced motion.

## Maintenance notes

- Shared visual styles and responsive behavior live in `css/style.css`.
- Shared page behavior and data loading live in `js/script.js`.
- The dynamic asset paths are built from agent/map names in `js/script.js`; keep local image filenames aligned with the API display names when updating artwork.
- Validate JavaScript syntax after editing with:

  ```powershell
  node --check .\js\script.js
  ```

There is currently no automated test suite or build command configured.
