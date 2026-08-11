# Running Tests

This guide explains how to run the unit tests for the Aine Forge Tester project.

## Prerequisites

Before running tests, ensure you have:

- **Node.js** 18 or higher
- **npm** 9 or higher
- Dependencies installed via `npm install`

## Running Tests

### Run Tests Once

To run the entire test suite once:

```bash
npm run test
```

This will execute all test files and display the results.

### Run Tests in Watch Mode

To run tests in watch mode (re-runs tests automatically when files change):

```bash
npm run test:watch
```

This is useful during development as it provides immediate feedback when you modify code or tests.

### Run Tests with Coverage Report

To run tests and generate a coverage report:

```bash
npm run test:coverage
```

This will show you what percentage of your code is covered by tests.

## Test Framework

The project uses **Vitest** as the test runner with **React Testing Library** for component testing.

Test files are located in the `src/` directory and follow the naming convention `*.test.tsx` or `*.test.ts`.

## Example Test Files

- `src/components/Counter.test.tsx` - Tests for the Counter component
- `src/components/FeatureCard.test.tsx` - Tests for the FeatureCard component
- `src/components/Header.test.tsx` - Tests for the Header component

## Quick Verification

To verify that tests are working correctly, run:

```bash
npm run test
```

All tests should pass with a summary showing the number of tests passed.

## Troubleshooting

### Tests Fail with Module Errors

If you encounter module resolution errors, try reinstalling dependencies:

```bash
rm -rf node_modules package-lock.json
npm install
```

### Tests Hang or Timeout

If tests appear to hang, you can interrupt with `Ctrl+C` and try running with:

```bash
npm run test -- --reporter=verbose
```

## Next Steps

- Review the test files in `src/components/` to understand the testing patterns
- Check the [HEALTHCHECK.md](./HEALTHCHECK.md) for other development commands
- Refer to the [README.md](../README.md) for project overview
