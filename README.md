# To-Do App

> A browser-based task manager for creating, searching, scheduling, completing, reordering, and restoring tasks.

![TypeScript](https://img.shields.io/badge/TypeScript-5.5.3-3178C6)

## Table of Contents

1. [Overview](#overview)
2. [Demo & Screenshot](#demo--screenshot)
3. [Tech Stack](#tech-stack)
4. [Prerequisites](#prerequisites)
5. [Getting Started](#getting-started)
6. [Available Scripts](#available-scripts)
7. [Project Structure](#project-structure)
8. [Architecture & Conventions](#architecture--conventions)
9. [State Management & Data Fetching](#state-management--data-fetching)
10. [Styling & Design System](#styling--design-system)
11. [Build & Deployment](#build--deployment)
12. [Performance & Accessibility](#performance--accessibility)
13. [Browser Support](#browser-support)
14. [Troubleshooting](#troubleshooting)
15. [Roadmap](#roadmap)

## Overview

To-Do App is a small task-management application implemented with TypeScript and browser DOM APIs. It provides a single dashboard for managing pending and completed tasks, with a deleted-task view for restoration.

Features include:

- Add tasks with optional due dates.
- Search tasks and deleted tasks.
- Mark tasks complete or active.
- Rename, delete, restore, and permanently remove tasks.
- Delete all tasks or only completed tasks, with undo support.
- Reorder tasks with drag and drop.
- Display finished, pending, and deleted task counts.
- Fetch an icon suggestion for a task through Iconify's public search API.

The application is currently a private project at version `1.0.0`.

## Tech Stack

- **TypeScript 5.5.3** for application logic and type checking.
- **Vanilla browser DOM APIs** for the user interface; this project does not use React.
- **Node.js and Express 4.18.4** for the local web server and task API.
- **CORS 2.8.5** for the server's CORS middleware.
- **Tailwind CSS through the CDN** for utility classes configured inline in `index.html`.
- **Font Awesome** assets in `css/all.min.css` and `webfonts/` for icons.
- **Nodemon 3.0.1** for restarting the development server.
- **TypeScript compiler** for emitting JavaScript into `dist/`.

## Prerequisites

- Node.js 18 or newer. The project uses standard modern browser APIs and an Express server; no exact Node engine is declared in `package.json`.
- npm, which is used with the checked-in `package-lock.json`.

## Getting Started

1. Obtain the project source and enter its root directory.

2. Install dependencies.

   ```bash
   npm install
   ```

3. Compile the TypeScript source.

   ```bash
   npm run build
   ```

4. Start the server.

   ```bash
   npm start
   ```

5. Open [http://localhost:3000](http://localhost:3000).

For an automatic-reload development server, run `npm run dev` instead of `npm start`.

## Available Scripts

| Command           | Purpose                                                                 |
| ----------------- | ----------------------------------------------------------------------- |
| `npm run build`   | Compile `src/*.ts` to JavaScript in `dist/`.                            |
| `npm start`       | Start the Express server on port `3000`, unless `PORT` is set.          |
| `npm run dev`     | Run the server through Nodemon and restart it when `server.js` changes. |
| `npm run prepare` | Run the build automatically during npm install lifecycle operations.    |

## Project Structure

```text
Todo/
├── index.html             # Main dashboard markup and CDN-based Tailwind configuration
├── server.js              # Express server and /api/tasks endpoints
├── tasks.json             # File-backed task data used by the server
├── package.json           # Dependencies and npm scripts
├── package-lock.json      # Locked dependency versions
├── tsconfig.json          # TypeScript compiler settings
├── preview.png            # Application screenshot used in this README
├── css/                   # Local stylesheet, Font Awesome CSS, and image assets
├── webfonts/              # Local Font Awesome font files
├── notes/                 # Project reference material
└── src/
    ├── main.ts            # DOMContentLoaded entry point
    ├── dom.ts             # DOM references and event wiring
    ├── ui.ts              # Task list rendering and interaction UI
    ├── data.ts            # Browser storage, API synchronization, search, and ordering
    ├── api.ts             # Iconify icon lookup and icon element creation
    ├── deletedPageDom.ts  # Deleted-task popup events and DOM references
    ├── deletedPageUi.ts   # Deleted-task rendering helpers
    ├── deletedPageData.ts # Deleted-task storage, filtering, and restoration data
    └── types.ts           # Shared tuple types and enums
```

The source is organized by responsibility: DOM/event wiring, UI rendering, data synchronization, deleted-task behavior, and shared types are kept in separate modules. New task behavior should generally be placed in `data.ts` or `ui.ts`; new DOM event wiring belongs in `dom.ts` or `deletedPageDom.ts`.

## Architecture & Conventions

- `src/main.ts` starts the application after `DOMContentLoaded`.
- `src/dom.ts` owns references to dashboard elements and registers the main event handlers.
- `src/ui.ts` creates and updates task elements, including drag-and-drop behavior.
- `src/data.ts` synchronizes task changes with both browser storage and the Express API.
- `src/deletedPage*.ts` contains the deleted-task popup's DOM, UI, and data logic.
- `src/types.ts` defines the task tuple shape and enums such as `State`, `Group`, and `RemoveType`.
- TypeScript uses strict checking, ESNext modules, an `src` root directory, and `dist` as the output directory.
- Modules import compiled siblings with `.js` extensions so the emitted ES modules can be loaded by the browser.

No commit-message convention, branch strategy, path aliases, pre-commit hook, or CI policy is defined in the repository.

## State Management & Data Fetching

There is no external state-management library. The application uses:

- `localStorage.tasks` for the current task list.
- `sessionStorage.all`, `sessionStorage.completed`, and `sessionStorage.tasks` for deleted-task groups and undo/restore data.
- `tasks.json` as the server-side file store.

On page load, the client requests `GET /api/tasks`, stores the returned tasks in `localStorage`, and renders them. Create, update, delete, and reorder operations call the matching Express endpoints and update browser storage. API failures during task loading or creation now raise errors instead of being silently ignored. Restoring all deleted tasks also recreates them on the server before the deleted-task view is refreshed. Icon suggestions are fetched from Iconify at `https://api.iconify.design/search?query=...`.

The API stores each task as `[name, state, date]`, where `state` is `completed` or `uncompleted` and `date` is a date string.

## Styling & Design System

The main page uses a light, card-based dashboard built with Tailwind utility classes loaded from `https://cdn.tailwindcss.com` and an inline Tailwind theme in `index.html`. The page also loads Instrument Sans and Newsreader from Google Fonts and uses local Font Awesome assets for icons.

`css/style.css` contains a separate dark gradient stylesheet and imports `tailwindcss` and `typography.css`; the current `index.html` does not reference this stylesheet. The active page styling is therefore primarily defined inline in `index.html`, with `css/all.min.css` providing icon styles.

## Build & Deployment

`npm run build` emits compiled modules to `dist/`. The Express server serves the repository root as static content and serves `index.html` at `/`, so `dist/` must exist before opening the app locally.

The server reads and writes `tasks.json` at runtime and listens on `process.env.PORT || 3000`. This repository contains no deployment configuration or CI/CD workflow. The hosted demo link documented by the project is a separate static deployment.

## Performance & Accessibility

The HTML includes a responsive viewport, semantic `header`, `main`, `section`, `article`, and `footer` elements, labels for form controls, `aria-label` attributes for major regions, and `aria-live="polite"` on the task list. Interactive controls use buttons, and the layout uses responsive Tailwind breakpoints.

The application has no declared performance budget, automated accessibility audit, SEO configuration, or image optimization pipeline.

## Browser Support

No Browserslist configuration is present. The app targets modern browsers that support ES modules, `fetch`, `localStorage`, `sessionStorage`, drag-and-drop events, and the browser DOM APIs used by the compiled code. The TypeScript target is ES2016, but the page still requires native module support and does not include a polyfill bundle.

## Troubleshooting

### The page does not load or shows missing `dist` modules

Run `npm run build` from the project root, then restart the server with `npm start`.

### The API returns an error or tasks do not persist

Confirm the server is running from the project root and that the process can read and write `tasks.json`. The client expects the API under the same origin at `/api/tasks`.

### The development server does not restart after editing TypeScript

`npm run dev` watches `server.js` only. Run `npm run build` after TypeScript changes, and restart the server if necessary.

## Roadmap

The project notes list the following future work:

- Add a task-statistics grid for completed, pending, deleted, and all tasks.
- Allow choosing a background.
- Explore backend AI functionality.

## License

No license file or license field is included in the repository. Treat the project as unlicensed unless the maintainer adds explicit licensing terms.
