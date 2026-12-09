# EquityGrid

EquityGrid is a web-based equity research and market tracking application built with React and TypeScript. It brings together live-style market data, interactive stock charts, curated news, an AI research assistant, and a paper trading portfolio in a single monochrome interface.

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Tech Stack](#tech-stack)
4. [Project Structure](#project-structure)
5. [Getting Started](#getting-started)
6. [Environment Variables](#environment-variables)
7. [Available Scripts](#available-scripts)
8. [Architecture Notes](#architecture-notes)
9. [Contributing](#contributing)
10. [License](#license)

---

## Overview

EquityGrid is designed to give users a focused workspace for exploring stocks and the broader market. It combines data visualisation, research tools, and a risk-free simulated portfolio so users can learn and test ideas without using real money.

---

## Features

- **Market Pulse Bar**: A persistent summary of overall market movement and key indices.
- **Interactive Stock Charts**: Explore price history for individual securities with interactive controls.
- **AI Research Chat**: Ask questions about companies and markets through a conversational assistant.
- **Paper Portfolio**: Simulate buying and selling positions and track performance without real capital.
- **Latest News**: A news feed relevant to the markets and tracked securities.
- **Authentication**: A dedicated sign-in and sign-up page.
- **Animated UI**: Animated numbers, an ambient backdrop, and monochrome illustrations for a consistent visual identity.
- **Currency Utilities**: Shared helpers for formatting and handling currency values.

---

## Tech Stack

| Layer            | Technology                          |
| ---------------- | ----------------------------------- |
| Language         | TypeScript                          |
| Frontend         | React                               |
| Build Tool       | Vite                                |
| Runtime / Package Manager | Bun                        |
| Backend          | Node-style server (`server.ts`)     |
| Styling          | CSS (`src/index.css`)               |

---

## Project Structure

```
.
├── .env.example            # Template for required environment variables
├── .gitignore
├── bun.lock                # Bun dependency lockfile
├── index.html              # Vite HTML entry point
├── metadata.json           # Application metadata
├── package.json            # Dependencies and scripts
├── server.ts               # Backend server entry point
├── tsconfig.json           # TypeScript configuration
├── vite.config.ts          # Vite configuration
└── src/
    ├── App.tsx             # Root application component
    ├── main.tsx            # React entry point
    ├── index.css           # Global styles
    ├── types.ts            # Shared TypeScript types
    ├── components/
    │   ├── AboutSection.tsx
    │   ├── AiResearchChat.tsx
    │   ├── AmbientBackdrop.tsx
    │   ├── AnimatedNumber.tsx
    │   ├── AuthPage.tsx
    │   ├── EquityGridLogo.tsx
    │   ├── InteractiveStockChart.tsx
    │   ├── LatestNewsSection.tsx
    │   ├── MarketPulseBar.tsx
    │   ├── MonochromeIllustrations.tsx
    │   └── PaperPortfolioPanel.tsx
    ├── data/
    │   ├── marketData.ts   # Market and stock data
    │   ├── newsData.ts     # News content
    │   └── researchData.ts # Research content for the AI assistant
    └── utils/
        └── currency.ts     # Currency formatting helpers
```

### Directory Guide

| Path              | Purpose                                                        |
| ----------------- | -------------------------------------------------------------- |
| `src/components/` | Reusable UI components, one feature or visual element per file |
| `src/data/`       | Static or seed data used by the interface                      |
| `src/utils/`      | Small helper functions shared across components                |
| `src/types.ts`    | Central location for shared type definitions                   |
| `server.ts`       | Server-side logic, including any API routes                    |

---

## Getting Started

### Prerequisites

- [Bun](https://bun.sh) (a `bun.lock` file is included, so Bun is the expected package manager)
- A recent version of Node.js, if your setup requires it

### Installation

1. Clone the repository:

   ```bash
   git clone <your-repository-url>
   cd <project-directory>
   ```

2. Install dependencies:

   ```bash
   bun install
   ```

3. Create your environment file:

   ```bash
   cp .env.example .env
   ```

4. Open `.env` and fill in the required values (see below).

5. Start the development server:

   ```bash
   bun run dev
   ```

6. Open the local URL printed in your terminal.

---

## Environment Variables

Environment variables are defined in `.env.example`. Copy it to `.env` and provide your own values. Never commit your `.env` file.

| Variable        | Description                                                        |
| --------------- | ------------------------------------------------------------------ |
| `<VARIABLE_NAME>` | Replace this row with the variables listed in `.env.example`     |

> Note: If you are using an AI provider for the research chat, you will need to supply that provider's API key here.

---

## Available Scripts

Check `package.json` for the exact script names. Typical scripts for this setup are:

| Command             | Description                              |
| ------------------- | ---------------------------------------- |
| `bun run dev`       | Start the development server             |
| `bun run build`     | Create a production build                |
| `bun run preview`   | Preview the production build locally     |

---

## Architecture Notes

- **Frontend and backend are separate concerns.** The React application lives in `src/`, while `server.ts` handles server-side responsibilities such as protecting API keys and proxying requests.
- **Component-driven design.** Each major feature (chart, portfolio, news, chat, authentication) is isolated in its own component for easier maintenance.
- **Data layer.** Market, news, and research data are kept in `src/data/`, making it straightforward to swap static data for live API sources later.
- **Shared types.** All cross-component types are centralised in `src/types.ts` to keep the codebase consistent.

---

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes with clear messages.
4. Push the branch and open a pull request.

Please keep changes focused and follow the existing code style.

---

## License

Specify your license here (for example, MIT). If no license is chosen, all rights are reserved by default.

---

## Disclaimer

EquityGrid is intended for educational and informational purposes only. Nothing in the application constitutes financial advice. The paper portfolio uses simulated funds and does not execute real trades.
