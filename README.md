<p align="center">
  <img src="assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-antd-pro

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-antd-pro)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-antd-pro)
![License](https://img.shields.io/github/license/Trapar-waves/react-antd-pro)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-antd-pro)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-antd-pro/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[中文](./readme/README-CN.md) | [日本語](./readme/README-JP.md) | [Русский язык](./readme/README-RU.md)

> Enterprise React admin template with Ant Design Pro, TanStack Query, and Rsbuild.

![React Ant Design Pro](assets/readme/hero.svg)

![React Ant Design Pro preview](assets/readme/preview.jpeg)

## 🚀 Live demo

[trapar-waves.github.io/react-antd-pro](https://trapar-waves.github.io/react-antd-pro/)

![Features](assets/readme/headers/features.svg)

- **Modern Framework:** Built on React 19, supporting component-based development and hooks pattern.
- **Enterprise UI:** Integrates Ant Design 5 basic components + Ant Design Pro business components (including ProTable/ProForm, etc.).
- **Type Safety:** Full TypeScript development with complete type systems covering API type definitions and state type checks.
- **Rapid Build:** Uses Rsbuild instead of traditional webpack, achieving cold start of development server in 2 seconds.
- **Intelligent Routing:** File-based routing with TanStack Router, auto-generating route configurations (supports nested routes).
- **State Management:** Adopts lightweight Zustand instead of complex Redux, providing composable atomic state solutions.
- **Data Fetching:** Wrapped Axios instance + TanStack Query (v5) for automatic request caching/retry/pagination.
- **Styling Solution:** Integrated Tailwind CSS v4 + CSS Modules, supporting theme configuration and responsive design.
- **Debugging Tools:** Built-in TanStack DevTools (Query/Router) and Rsbuild build analysis panel.
- **Animation Enhancement:** Implements transition animations (e.g., route switching, component show/hide) via Motion library.

![Tech Stack](assets/readme/headers/tech-stack.svg)

- **Base Framework:** `React` — Core for component-based development.
- **UI Component Library:** `Ant Design` & `Ant Design Pro` — Enterprise-level basic components & business component library (ProTable/ProForm).
- **State Management:** `Zustand` — Lightweight state management solution.
- **Routing:** `TanStack Router` — File-based routing + type-safe config.
- **Data Fetching:** `Axios` & `TanStack Query` — HTTP client wrapper & server state management (auto-cache/retry).
- **Build Tool:** `Rsbuild` — Modern build tool based on webpack.
- **Styling Solution:** `Tailwind CSS` & `CSS Modules` — Atomic CSS framework & local scoped component styles.
- **Type System:** `TypeScript` — Static type checking.
- **Debugging Tools:** `TanStack DevTools` — Query/Router debugging panel.
- **Animation:** `Motion` — Declarative animation library (route/component transitions).

See the [package.json](./package.json) for a full list of dependencies.

![Getting Started](assets/readme/headers/getting-started.svg)

### Prerequisites

- Node.js >= 24
- pnpm, npm, or bun

### Installation

```bash
pnpm create trapar-waves
```

Alternative package managers:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

Then pick the `react-antd-pro` template, install dependencies with `pnpm install`, and start with `pnpm dev`.

![Project Structure](assets/readme/headers/project-structure.svg)

```
├── public/             # Static assets
├── mock/               # Mock data for development
├── src/                # Source code
│   ├── api/            # API layer (Axios instance, type definitions)
│   ├── hooks/          # Custom React hooks
│   ├── layout/         # Application layout components
│   ├── pages/          # Page-level components
│   ├── routes/         # TanStack Router file-based routes
│   ├── store/          # Zustand state management
│   ├── themes/         # Theme configuration
│   ├── global.css      # Global styles and Tailwind imports
│   ├── index.tsx       # Entry point
│   └── router.ts       # Router configuration
├── rsbuild.config.ts   # Rsbuild configuration
├── tsconfig.json       # TypeScript configuration
├── eslint.config.js    # ESLint configuration
└── package.json        # Project dependencies and scripts
```

## 🧹 Checklist

- [ ] Update `name` and `description` in `package.json`
- [ ] Replace the page title and favicon
- [ ] Change the copyright holder in `LICENSE`
- [ ] Delete `release.yml` (it publishes to npm) and any `pages.yml` you do not need
- [ ] Set `BASE_PATH` when deploying under a sub-path
- [ ] Remove the demo data

## 🧭 Which template?

| Template | Choose it when you need |
|---|---|
| React Tailwind | the smallest React + Tailwind base |
| React Mantine Tailwind | ready-made Mantine components plus Tailwind utilities |
| React TanStack | type-safe routing and server-state caching |
| React Ant Design Pro | an enterprise admin or dashboard shell |
| React Three MapLibre | 3D maps on MapLibre |
| React VisGL MapLibre | large-scale geospatial visualisation with Deck.gl |
| Vue Tailwind | a minimal Vue 3 base |
| CLI Template | a Node CLI with bundling and colored logs |
| LLM Template | a typed AI app with tests |

![Contributing](assets/readme/headers/contributing.svg)

Contributions are welcome and greatly appreciated! Please follow these steps to contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

![License](assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Author

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub Profile:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Links

- **Repository:** https://github.com/Trapar-waves/react-antd-pro
- **Issues:** https://github.com/Trapar-waves/react-antd-pro/issues
- **Website:** https://trapar-waves.github.io/website/
- **Docs:** https://trapar-waves.github.io/website/docs/

---

Named after the trapar waves of Eureka Seven — we just build templates that ride them.
