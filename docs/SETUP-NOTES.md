# Setup Notes: Prerequisites for Running Aine Forge Core Locally

This document outlines the prerequisites and initial setup steps required to run the Aine Forge Core project on your local machine.

## System Requirements

### Operating System
- **macOS** 10.15 or later
- **Windows** 10 or later (with WSL2 recommended for best experience)
- **Linux** (Ubuntu 18.04 or later, or equivalent)

### Required Software

#### Node.js and npm
This project requires **Node.js 18 or higher** and **npm 9 or higher**.

**Why these versions?**
- Node.js 18+ provides modern JavaScript features and improved performance
- npm 9+ includes better dependency resolution and security features

**Check your current versions:**

```bash
node --version
npm --version
```

**Install or Update:**

- **macOS** (using Homebrew):
  ```bash
  brew install node@18
  ```

- **Windows** (using Chocolatey):
  ```bash
  choco install nodejs
  ```

- **Linux** (Ubuntu/Debian):
  ```bash
  curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
  sudo apt-get install -y nodejs
  ```

- **All Platforms** (using nvm - Node Version Manager):
  ```bash
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
  nvm install 18
  nvm use 18
  ```

#### Git
You'll need Git to clone the repository.

**Check if installed:**

```bash
git --version
```

**Install if needed:**

- **macOS**: `brew install git`
- **Windows**: Download from [git-scm.com](https://git-scm.com)
- **Linux**: `sudo apt-get install git`

### Optional but Recommended

- **Code Editor**: VS Code, WebStorm, or your preferred IDE
- **Git GUI Client**: GitHub Desktop, GitKraken, or similar (optional)
- **Terminal/Shell**: bash, zsh, or PowerShell (Windows)

## Initial Setup Steps

### 1. Clone the Repository

```bash
git clone https://github.com/mulhernr/aine-forge-core.git
cd aine-forge-core
```

### 2. Install Dependencies

```bash
npm install
```

This command reads `package.json` and installs all required packages into the `node_modules/` directory.

**Expected output:**
```
added XXX packages in Xs
```

### 3. Verify Installation

Run the following to ensure everything is set up correctly:

```bash
npm run lint
npm run test
```

Both commands should complete without errors.

## Project Technology Stack

This project uses:

- **React 18** - UI library
- **TypeScript** - Type-safe JavaScript
- **Vite** - Fast build tool and dev server
- **Vitest** - Unit testing framework
- **ESLint** - Code quality and style enforcement
- **React Router** - Client-side routing

## Common Issues and Solutions

### Issue: `npm: command not found`
**Solution**: Node.js/npm is not installed or not in your PATH. Reinstall Node.js or check your PATH environment variable.

### Issue: `Permission denied` when running npm commands
**Solution** (macOS/Linux):
```bash
sudo chown -R $(whoami) ~/.npm
```

### Issue: `node_modules` folder is very large
**Solution**: This is normal. The folder can be safely deleted and regenerated with `npm install`. Consider adding it to `.gitignore` (already done in this project).

### Issue: Port 5173 already in use
**Solution**: Vite will automatically use the next available port. Check the terminal output for the actual URL.

## Next Steps

Once setup is complete:

1. **Start Development Server**: `npm run dev`
2. **Read the Main README**: See [README.md](../README.md) for project overview
3. **Check Healthcheck Guide**: See [HEALTHCHECK.md](./HEALTHCHECK.md) for running and testing the application
4. **Explore the Code**: Start with `src/main.tsx` and `src/App.tsx`

## Getting Help

- Check the [HEALTHCHECK.md](./HEALTHCHECK.md) guide for running and verifying the application
- Review the [README.md](../README.md) for project structure and available commands
- Check the `.github/workflows/ci.yml` for CI/CD pipeline details
- Open an issue on GitHub if you encounter problems

## Environment Variables

For local development, you may need to create a `.env` file in the project root:

```env
VITE_API_URL=http://localhost:3000
```

Refer to the main README for more details on environment configuration.
