# Contributing to Aine Forge Tester

Thank you for your interest in contributing to this project! This document provides guidelines and instructions for getting started.

## Installing Dependencies

To set up your development environment:

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone https://github.com/mulhernr/aine-forge-core.git
   cd aine-forge-core
   ```

2. **Install dependencies** using npm:
   ```bash
   npm install
   ```

This will install all required dependencies listed in `package.json`, including:
- React and React DOM
- React Router
- TypeScript
- Vite (build tool)
- Vitest (testing framework)
- ESLint (linting)
- Testing libraries

## Running Tests

We use **Vitest** as our testing framework. Here are the available test commands:

### Run tests once
```bash
npm run test
```
This executes all tests in the repository and exits.

### Run tests in watch mode
```bash
npm run test:watch
```
This runs tests in watch mode, re-running them whenever files change. Useful during development.

### Run tests with coverage report
```bash
npm run test:coverage
```
This generates a coverage report showing which parts of the code are tested.

## Before Submitting a Pull Request

1. **Run tests** to ensure all tests pass:
   ```bash
   npm run test
   ```

2. **Run linting** to check code style:
   ```bash
   npm run lint
   ```

3. **Build the project** to verify it compiles:
   ```bash
   npm run build
   ```

All checks should pass before submitting your pull request.

## Development Workflow

- Start the development server with `npm run dev`
- Make your changes
- Write or update tests as needed
- Ensure tests and linting pass
- Submit a pull request

## Questions?

If you have questions or need help, feel free to open an issue on GitHub.
