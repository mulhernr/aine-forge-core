# Test Commands

This document lists the npm commands used to run the tests for the Aine Forge Tester project.

## Running Tests

### Run Tests Once

To run the test suite a single time:

```bash
npm run test
```

This command runs all tests using Vitest and exits after completion.

### Run Tests in Watch Mode

To run tests in watch mode, which automatically re-runs tests when files change:

```bash
npm run test:watch
```

This is useful during development as it provides immediate feedback when you modify code or tests.

### Run Tests with Coverage Report

To run tests and generate a code coverage report:

```bash
npm run test:coverage
```

This command runs all tests and produces a coverage report showing which parts of the codebase are covered by tests.

## Quick Reference

| Command | Purpose |
|---------|---------|
| `npm run test` | Run tests once and exit |
| `npm run test:watch` | Run tests in watch mode (re-run on file changes) |
| `npm run test:coverage` | Run tests and generate coverage report |

## Testing Framework

The project uses **Vitest** as the testing framework, which is configured in the project dependencies.
