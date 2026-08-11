# Architecture

This document describes every component and page that lives under `src/`, how they relate to each other, and the key design decisions behind the application.

---

## Table of Contents

1. [High-Level Overview](#high-level-overview)
2. [Entry Point](#entry-point)
3. [Application Root – `App.tsx`](#application-root--apptsx)
4. [Pages](#pages)
   - [Home](#home-srcpageshometsx)
   - [Dashboard](#dashboard-srcpagesdashboardtsx)
   - [GettingStarted](#gettingstarted-srcpagesgettingstarted tsx)
5. [Components](#components)
   - [Navbar](#navbar-srccomponentsnavbartsx)
   - [Header](#header-srccomponentsheadertsx)
   - [Counter](#counter-srccomponentscountertsx)
   - [FeatureCard](#featurecard-srccomponentsfeaturecardtsx)
   - [LocationCard](#locationcard-srccomponentslocationcardtsx)
   - [TimeCard](#timecard-srccomponentstimecardtsx)
   - [WeatherCard](#weathercard-srccomponentsweathercardtsx)
   - [QuoteCard](#quotecard-srccomponentsquotecardtsx)
   - [TodoList](#todolist-srccomponentstodolisttsx)
6. [Styling Conventions](#styling-conventions)
7. [Routing](#routing)
8. [Testing](#testing)
9. [Component Dependency Map](#component-dependency-map)

---

## High-Level Overview

```
main.tsx
  └── App.tsx  (BrowserRouter, basename /aine-forge-tester/)
        ├── Navbar          (always rendered)
        ├── Route "/"       → Home
        ├── Route "/dashboard" → Dashboard
        ├── Route "/getting-started" → GettingStarted
        └── <footer>        (always rendered)
```

The app is a **React 18 + TypeScript** single-page application bundled with **Vite**. Navigation is handled by **React Router v6** (`BrowserRouter`). Each route maps to a *page* component that composes one or more *reusable components*.

---

## Entry Point

### `src/main.tsx`

| Detail | Value |
|--------|-------|
| Purpose | Bootstraps the React tree |
| Renders | `<App />` wrapped in `<React.StrictMode>` |
| Side-effects | Imports `index.css` (global reset / base styles) |

```tsx
ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
```

---

## Application Root – `App.tsx`

| Detail | Value |
|--------|-------|
| File | `src/App.tsx` |
| Router | `BrowserRouter` with `basename="/aine-forge-tester/"` |
| Always-on UI | `<Navbar>` (top) and a `<footer>` (bottom) |
| Routes | `/` → `<Home>`, `/dashboard` → `<Dashboard>`, `/getting-started` → `<GettingStarted>` |
| Styles | `App.css` |

`App.tsx` is the single place where routes are declared. Adding a new page requires:
1. Creating the page component under `src/pages/`.
2. Importing it in `App.tsx`.
3. Adding a `<Route>` inside the existing `<Routes>` block.
4. Optionally adding a `<NavLink>` in `Navbar.tsx`.

---

## Pages

Pages live in `src/pages/`. They are **route-level components** – they own state that is scoped to the page and compose reusable components to build the full view.

---

### Home (`src/pages/Home.tsx`)

**Route:** `/`

**Purpose:** Landing page that showcases the project's key features and provides an interactive demo.

**State:**
| State variable | Type | Description |
|----------------|------|-------------|
| `features` | `Array<{id, title, description, icon}>` | Static list of four feature highlights (TypeScript, React 18, Vite, Testing) |

**Renders:**
- `<Header title="Aine Forge Tester" subtitle="…" />` – page heading
- A `features-grid` of `<FeatureCard>` instances (one per feature)
- `<Counter initialValue={0} />` – interactive demo

**Styles:** `Home.css`

---

### Dashboard (`src/pages/Dashboard.tsx`)

**Route:** `/dashboard`

**Purpose:** A personal-dashboard overview page that aggregates several information widgets.

**State:**
| State variable | Type | Description |
|----------------|------|-------------|
| `location` | `{ city: string; country: string } \| null` | Simulated geolocation data (hardcoded to San Francisco, USA) |
| `weather` | `{ temp: number; condition: string; icon: string } \| null` | Randomly selected mock weather entry |
| `todos` | `Array<{ id: number; text: string; completed: boolean }>` | Mutable to-do list; pre-seeded with three items |

**Side-effects (useEffect):**
- On mount: sets `location` to a hardcoded value (placeholder for a real Geolocation API call).
- On mount: picks a random entry from a mock weather array (placeholder for a real weather API call).

**Todo handlers:**
| Handler | Behaviour |
|---------|-----------|
| `addTodo(text)` | Appends a new item with an auto-incremented `id` |
| `toggleTodo(id)` | Flips the `completed` flag of the matching item |
| `deleteTodo(id)` | Removes the item with the given `id` |

**Renders:**
- `<Header title="Personal Dashboard" subtitle="…" />`
- `<LocationCard>` (conditional on `location` being non-null)
- `<TimeCard>` (self-contained live clock)
- `<WeatherCard>` (conditional on `weather` being non-null)
- `<QuoteCard>` (static hardcoded quote)
- `<TodoList>` (controlled by Dashboard state + handlers)

**Styles:** `Dashboard.css`

---

### GettingStarted (`src/pages/GettingStarted.tsx`)

**Route:** `/getting-started`

**Purpose:** Static informational page that explains how to use the repository as a testing ground for agentic coding tools.

**State:** None (fully static markup).

**Sections:**
1. **Suggested Test Scenarios** – six scenario cards (Add Component, Implement Form, Data Fetching, Add Routing, Theme Toggle, Unit Tests).
2. **Quick Start Commands** – `npm run dev`, `build`, `test`, `lint`.
3. **Project Structure** – a `<pre>` block showing the `src/` directory tree.

**Styles:** `GettingStarted.css`

---

## Components

Reusable components live in `src/components/`. Each component has a matching `.css` file for its styles. Components with test coverage also have a `.test.tsx` file.

---

### Navbar (`src/components/Navbar.tsx`)

**Purpose:** Top navigation bar rendered on every page.

**Props:** None.

**Behaviour:**
- Uses `<NavLink>` from React Router to highlight the active route with the `active` CSS class.
- Links: 🏠 Home (`/`), 📊 Dashboard (`/dashboard`), 📚 Getting Started (`/getting-started`).

**Styles:** `Navbar.css`

**Tests:** None (as of initial implementation).

---

### Header (`src/components/Header.tsx`)

**Purpose:** Reusable page-level heading block used at the top of each page.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `title` | `string` | ✅ | Main heading text |
| `subtitle` | `string` | ❌ | Optional sub-heading; omitted when not provided |

**Styles:** `Header.css`

**Tests:** `Header.test.tsx` ✅

---

### Counter (`src/components/Counter.tsx`)

**Purpose:** Interactive increment/decrement counter used as a live demo on the Home page.

**Props:**
| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `initialValue` | `number` | `0` | Starting count value |
| `step` | `number` | `1` | Amount added/subtracted per click |

**State:**
| Variable | Type | Description |
|----------|------|-------------|
| `count` | `number` | Current counter value |

**Controls:**
- **−** button – decrements by `step`
- **Reset** button – resets to `initialValue`
- **+** button – increments by `step`

The current value is exposed via `data-testid="counter-value"` for test targeting.

**Styles:** `Counter.css`

**Tests:** `Counter.test.tsx` ✅

---

### FeatureCard (`src/components/FeatureCard.tsx`)

**Purpose:** Displays a single feature highlight with an emoji icon, title, and description. Used in a grid on the Home page.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `title` | `string` | ✅ | Feature name |
| `description` | `string` | ✅ | Short description |
| `icon` | `string` | ✅ | Emoji icon rendered with `role="img"` and `aria-label={title}` |

**Styles:** `FeatureCard.css`

**Tests:** `FeatureCard.test.tsx` ✅

---

### LocationCard (`src/components/LocationCard.tsx`)

**Purpose:** Displays a city and country label. Used in the Dashboard to show the user's (simulated) location.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `city` | `string` | ✅ | City name |
| `country` | `string` | ✅ | Country name |

**Styles:** `LocationCard.css`

**Tests:** None.

---

### TimeCard (`src/components/TimeCard.tsx`)

**Purpose:** Self-contained live clock that updates every second. Used in the Dashboard.

**Props:** None.

**State:**
| Variable | Type | Description |
|----------|------|-------------|
| `time` | `string` | Formatted time string (`HH:MM:SS AM/PM`) |
| `date` | `string` | Formatted date string (e.g. `Monday, January 1, 2024`) |

**Side-effects:** A `setInterval` (1 000 ms) is started on mount and cleared on unmount via the `useEffect` cleanup function.

**Styles:** `TimeCard.css`

**Tests:** `TimeCard.test.tsx` ✅

---

### WeatherCard (`src/components/WeatherCard.tsx`)

**Purpose:** Displays a weather summary. Used in the Dashboard with mock data.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `temp` | `number` | ✅ | Temperature in °F |
| `condition` | `string` | ✅ | Weather condition label (e.g. `"Sunny"`) |
| `icon` | `string` | ✅ | Emoji weather icon |

**Styles:** `WeatherCard.css`

**Tests:** None.

---

### QuoteCard (`src/components/QuoteCard.tsx`)

**Purpose:** Displays an inspirational quote with attribution. Used in the Dashboard.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `text` | `string` | ✅ | Quote body |
| `author` | `string` | ✅ | Quote author |

**Styles:** `QuoteCard.css`

**Tests:** None.

---

### TodoList (`src/components/TodoList.tsx`)

**Purpose:** A fully controlled to-do list widget. State is owned by the parent (`Dashboard`); this component is purely presentational + event-driven.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `todos` | `Todo[]` | ✅ | Array of `{ id, text, completed }` items |
| `onAdd` | `(text: string) => void` | ✅ | Called when the user submits a new task |
| `onToggle` | `(id: number) => void` | ✅ | Called when a checkbox is toggled |
| `onDelete` | `(id: number) => void` | ✅ | Called when the delete button is clicked |

**Internal state:**
| Variable | Type | Description |
|----------|------|-------------|
| `inputValue` | `string` | Controlled value of the new-task text input |

**Behaviour:**
- Pressing **Enter** in the input or clicking **Add** calls `onAdd` (only if the trimmed value is non-empty) and clears the input.
- Shows a progress summary: `X of Y completed`.
- Renders an empty-state message when `todos` is empty.

**Styles:** `TodoList.css`

**Tests:** None.

---

## Styling Conventions

- Every component has a **co-located CSS file** with the same base name (e.g. `Counter.tsx` → `Counter.css`).
- Global / reset styles live in `src/index.css`.
- Application-level layout styles live in `src/App.css`.
- CSS class names follow a **BEM-inspired** flat naming scheme (e.g. `.counter`, `.counter-display`, `.counter-button`).
- No CSS preprocessor or CSS-in-JS library is used; plain CSS only.

---

## Routing

| Path | Component | Notes |
|------|-----------|-------|
| `/` | `Home` | Default route |
| `/dashboard` | `Dashboard` | Personal dashboard widgets |
| `/getting-started` | `GettingStarted` | Static guide page |

The router `basename` is set to `/aine-forge-tester/` to match the GitHub Pages deployment path. All `<NavLink>` and `<Link>` `to` props should use **relative paths** (e.g. `to="/dashboard"`) — the basename is prepended automatically by React Router.

---

## Testing

Tests use **Vitest** + **React Testing Library**. Test files are co-located with the component they test (e.g. `Counter.test.tsx` sits next to `Counter.tsx`).

| File | Coverage |
|------|----------|
| `Counter.test.tsx` | Increment, decrement, reset, initial value |
| `FeatureCard.test.tsx` | Renders title, description, icon |
| `Header.test.tsx` | Renders title; subtitle is optional |
| `TimeCard.test.tsx` | Clock renders and updates |

Global test setup is in `src/test/setup.ts`.

Run tests with:

```bash
npm run test          # single run
npm run test:watch    # watch mode
npm run test:coverage # with coverage report
```

---

## Component Dependency Map

```
App.tsx
├── Navbar
├── Home
│   ├── Header
│   ├── FeatureCard  (×4)
│   └── Counter
├── Dashboard
│   ├── Header
│   ├── LocationCard
│   ├── TimeCard
│   ├── WeatherCard
│   ├── QuoteCard
│   └── TodoList
└── GettingStarted
    └── (no sub-components; pure JSX)
```
