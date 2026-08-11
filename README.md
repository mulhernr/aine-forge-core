# Aine Forge Tester

A TypeScript/React application designed as a testing ground for agentic coding tools.

[![CI and Deploy](https://github.com/royceacho-wwt/aine-forge-tester/actions/workflows/ci.yml/badge.svg)](https://github.com/royceacho-wwt/aine-forge-tester/actions/workflows/ci.yml)


## 📋 Overview

This repository is set up as a foundation for testing agentic coding tools. It includes:

- **TypeScript + React 18** - Modern React with full type safety
- **Vite** - Fast development server and build tool
- **Vitest** - Unit testing framework with React Testing Library
- **ESLint** - Code linting and style enforcement
- **GitHub Actions** - CI pipeline with automated testing and deployment
- **GitHub Pages** - Automatic deployment on push to main

## 🏗️ Architecture

For a detailed breakdown of every component and page in `src/`, see **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

It covers:
- The entry point and application root (`main.tsx`, `App.tsx`)
- All three pages: **Home**, **Dashboard**, **GettingStarted**
- All nine reusable components with their props, state, and side-effects
- Routing, styling conventions, testing strategy, and a full component dependency map

## 😄 A Joke for Our AI Overlords

Why did the AI go to school? Because it wanted to improve its learning model! 🤖

## 🛠️ Getting Started

### Prerequisites

- Node.js 18+ 
- npm 9+

### Installation

```bash
# Clone the repository
git clone https://github.com/royceacho-wwt/aine-forge-tester.git
cd aine-forge-tester

# Install dependencies
npm install

# Start development server
npm run dev
```

### Available Scripts

| Command | Description |
|---------|----------------| 
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |
| `npm run test` | Run tests once |
| `npm run test:watch` | Run tests in watch mode |
| `npm run test:coverage` | Run tests with coverage report |

## 📁 Project Structure

```
├── .github/
│   └── workflows/
│       └── ci.yml          # CI/CD pipeline
├── docs/
│   └── ARCHITECTURE.md     # Component & page reference
├── public/
│   └── vite.svg            # Favicon
├── src/
│   ├── components/
│   │   ├── Counter.tsx     # Interactive counter component
│   │   ├── Counter.css
│   │   ├── Counter.test.tsx
│   │   ├── FeatureCard.tsx # Feature display card
│   │   ├── FeatureCard.css
│   │   ├── FeatureCard.test.tsx
│   │   ├── Header.tsx      # Page header
│   │   ├── Header.css
│   │   ├── Header.test.tsx
│   │   ├── LocationCard.tsx
│   │   ├── Navbar.tsx
│   │   ├── QuoteCard.tsx
│   │   ├── TimeCard.tsx
│   │   ├── TimeCard.test.tsx
│   │   ├── TodoList.tsx
│   │   └── WeatherCard.tsx
│   ├── pages/
│   │   ├── Dashboard.tsx   # Personal dashboard
│   │   ├── GettingStarted.tsx
│   │   └── Home.tsx        # Landing page
│   ├── test/
│   │   └── setup.ts        # Test configuration
│   ├── App.tsx             # Main application + routing
│   ├── App.css
│   ├── main.tsx            # Entry point
│   └── index.css           # Global styles
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## 🧪 Testing Scenarios

This repo is designed for testing agentic coding tools. Here are some suggested scenarios:

### Beginner
- Add a new prop to an existing component
- Update styling for a component
- Add a new test case

### Intermediate
- Create a new component with state
- Implement a form with validation
- Add a theme toggle (dark/light mode)

### Advanced
- Add React Router for navigation
- Implement data fetching with a mock API
- Add state management (Context API or Zustand)
- Create a complete CRUD feature

## 🔧 Configuration

### GitHub Pages Setup

To enable GitHub Pages deployment:

1. Go to repository Settings → Pages
2. Under "Build and deployment", select "GitHub Actions"
3. The workflow will automatically deploy on push to `main`

### Environment Variables

Create a `.env` file for local development:

```env
VITE_API_URL=http://localhost:3000
```

## 📝 Contributing

1. Create a feature branch from `main`
2. Make your changes
3. Ensure tests pass: `npm run test`
4. Ensure linting passes: `npm run lint`
5. Submit a pull request

## 📄 License

MIT

---

## 😄 A Joke for You

Why do software engineers make terrible partners?

Because they're always looking for a better solution, even when the current one is working perfectly fine! 💻

---

## ✈️ One More for the Road

Why did the AI refuse to book a flight to the cloud?

Because it was already running there and didn't want to deal with the latency of physical travel! ☁️🤖

---

## 🎭 And One More Thing...

What did the agentic coding tool say when it finished the task early?

"I guess you could say I really `git` the job done!" 🚀

---

## 🤣 One Final Joke

How many developers does it take to change a light bulb?

None, that's a hardware problem! 💡
