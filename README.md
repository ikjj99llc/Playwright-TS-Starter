# Playwright & TypeScript Test Automation Suite

Welcome to your automated test suite! This repository contains an end-to-end (E2E) testing framework built with **Playwright**, **TypeScript**, and the **Page Object Model (POM)** pattern. 

This guide provides step-by-step instructions for downloading required applications, setting up your environment on Windows or macOS, configuring environment variables (`.env`), running tests locally via Visual Studio Code, and setting up your own GitHub ecosystem (Repositories, Projects, and GitHub Actions) to take full ownership and scale your test automation suite.

---

## Table of Contents
1. [Prerequisites & Software Installation](#1-prerequisites--software-installation)
   * [Windows Instructions](#a-windows-installation)
   * [macOS Instructions](#b-macos-installation)
2. [Configuring Environment Variables (.env)](#2-configuring-environment-variables-env)
3. [Setting Up Your Environment & Repository](#3-setting-up-your-environment--repository)
4. [Local Development Setup in VS Code](#4-local-development-setup-in-vs-code)
5. [Running Tests & Viewing Reports](#5-running-tests--viewing-reports)
6. [Configuring GitHub Actions for CI/CD](#6-configuring-github-actions-for-cicd)
7. [Setting Up GitHub Projects (Kanban Board)](#7-setting-up-github-projects-kanban-board)
8. [Repository Structure](#8-repository-structure)
9. [Technology Stack](#9-technology-stack)
10. [Project Architecture](#10-project-architecture)

---

## 1. Prerequisites & Software Installation

Before getting started, ensure the following applications are installed on your computer. Follow the section specific to your operating system.

### A. Windows Installation

#### 1. Node Version Manager (NVM) & Node.js
* Download and run `nvm-setup.exe` from the official release page: [github.com/coreybutler/nvm-windows/releases](https://github.com/coreybutler/nvm-windows/releases).
* Open a fresh **Command Prompt (CMD)** window and execute:
```cmd
:: Install the latest LTS version of Node.js
nvm install lts

:: Set your system to use the active LTS version
nvm use lts

:: Verify installation (Node version should display)
node -v
npm -v
```

#### 2. Visual Studio Code & Git
* **VS Code:** Download and install from [code.visualstudio.com](https://code.visualstudio.com/).
* **Git:** Download and install from [git-scm.com](https://git-scm.com/).
* **GitHub Desktop (Optional):** Download from [desktop.github.com](https://desktop.github.com/).

---

### B. macOS Installation

#### 1. Node Version Manager (NVM) & Node.js
* Open **Terminal** (`Cmd + Space`, type `Terminal`, press Enter) and run the NVM installation script:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```
* Close and reopen your Terminal window, then run:
```bash
# Install the latest LTS version of Node.js
nvm install lts

# Set your system to use the active LTS version
nvm use lts

# Verify installation (Node version should display)
node -v
npm -v
```

#### 2. Visual Studio Code & Git
* **VS Code:** Download and install from [code.visualstudio.com](https://code.visualstudio.com/).
* **Git:** Xcode command line tools usually provide Git. Verify or install by running `xcode-select --install` in Terminal.
* **GitHub Desktop (Optional):** Download from [desktop.github.com](https://desktop.github.com/).

---

### Recommended VS Code Extensions (Both OS)
Open VS Code, click the **Extensions** icon on the left sidebar (`Ctrl+Shift+X` on Windows or `Cmd+Shift+X` on Mac), and install:
1. **Playwright Test for VS Code** (published by Microsoft) – Adds test runner UI, play buttons, and debugging.
2. **GitHub Copilot** (published by GitHub) – Optional AI assistant for rapidly scaffolding tests.

---

## 2. Configuring Environment Variables (.env)

Environment variables store sensitive data (like user login credentials, API tokens, and environment-specific base URLs) outside of the main code base so credentials are never checked into source control.

[Back to Table of Contents](#table-of-contents)

### Setting Up Your Local `.env` File

1. Locate the `.env.example` template file in the root of the project directory.
2. Create a copy of `.env.example` in the same directory and rename the new file `.env`.
   * **Windows CMD:**
     ```cmd
     copy .env.example .env
     ```
   * **macOS Terminal:**
     ```bash
     cp .env.example .env
     ```
3. Open the newly created `.env` file in VS Code and fill in the missing secrets/values:

```env
# Base URL for the application under test
BASE_URL=https://www.saucedemo.com/

# Test User Credentials
TEST_USER_STANDARD=standard_user
TEST_PASSWORD=secret_sauce
```

> ⚠️ **Security Note:** The `.env` file is included in `.gitignore` and must **never** be pushed to GitHub. Always use `.env.example` to track required variable keys for your team.

---

## 3. Setting Up Your Environment & Repository

If you are transferring this codebase to your own company GitHub account:

1. **Create a GitHub Account or Organization:**
   * Go to [github.com](https://github.com) and create an account or sign into your organization.
2. **Create a New Private Repository:**
   * Click **New Repository** -> Name your repository (e.g., `company-web-automation`).
   * Set visibility to **Private**.
3. **Connect Your Local Codebase:**
   * Open your Command Prompt (Windows) or Terminal (macOS) in the project root folder and execute:

* **Windows (CMD):**
```cmd
git init
git remote add origin https://github.com/YOUR_ORGANIZATION_OR_USERNAME/YOUR_REPO_NAME.git
git add .
git commit -m "Initial commit of Playwright automation framework"
git branch -M main
git push -u origin main
```

* **macOS (Terminal):**
```bash
git init
git remote add origin https://github.com/YOUR_ORGANIZATION_OR_USERNAME/YOUR_REPO_NAME.git
git add .
git commit -m "Initial commit of Playwright automation framework"
git branch -M main
git push -u origin main
```
---

[Back to Table of Contents](#table-of-contents)

## 4. Local Development Setup in VS Code

Once the codebase is cloned to your computer:

1. **Open the project in VS Code:**
   * Select **File > Open Folder...**, and choose the project directory.
   * Open the integrated terminal inside VS Code (`Ctrl + ~` on Windows or `Cmd + ~` on Mac).

2. **Install Dependencies & Browser Binaries:**
   Run the following commands in the VS Code terminal:

   * **Install Node Dependencies:**
     ```bash
     npm ci
     ```

   * **Install Playwright Browser Engine Binaries:**
     ```bash
     npx playwright install
     ```

---

## 5. Running Tests & Viewing Reports

### Terminal Execution Commands

* **Run all tests in headless mode (background execution):**
  ```bash
  npx playwright test
  ```

* **Run tests in headed mode (visible browser window):**
  ```bash
  npx playwright test --headed
  ```

* **Run a specific test file:**
  ```bash
  npx playwright test tests/checkout/e2e-happy-path-checkout.test.ts
  ```

* **Run tests by tag (e.g., `@happypath` or `@smoke`):**
  ```bash
  npx playwright test --grep "@smoke"
  ```

* **Open the Interactive HTML Test Report:**
  View full test results, video recordings, trace files, and screenshots:
  ```bash
  npx playwright show-report
  ```

### VS Code Testing Interface
1. Click the **Testing (Flask)** icon on the left sidebar of VS Code.
2. Hover over any test or suite and click the green **Play** button to execute it directly inside the editor.

---
[Back to Table of Contents](#table-of-contents)

## 6. Configuring GitHub Actions for CI/CD

Automated scheduled nightly runs and pull-request triggers are handled by GitHub Actions.

### 1. Configure GitHub Secrets (for `.env` variables)
Because `.env` files are not pushed to GitHub, you must store your secrets in GitHub:
1. Navigate to your repository on **GitHub.com**.
2. Go to **Settings > Secrets and variables > Actions**.
3. Click **New repository secret** for each required variable (e.g., `BASE_URL`, `TEST_USER_STANDARD`, `TEST_PASSWORD`).

### 2. GitHub Actions Workflow Configuration
Ensure the workflow file at `.github/workflows/nightly-smoke-tests.yml` maps your GitHub secrets to environment variables if necessary. The workflow is already configured to run nightly smoke tests on Saturdays at 10:00 AM UTC (3:00 AM MST):

```yaml
name: Nightly Smoke Tests

on:
  schedule:
    # Runs at 10:00 AM UTC (3:00 AM MST) only on Saturday
    - cron: '0 10 * * 6'  

permissions:
  contents: read

jobs:
  test:
    timeout-minutes: 60
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - name: Install dependencies
        run: npm ci
      - name: Install Playwright Browsers
        run: npx playwright install --with-deps
      - name: Run smoke tests
        run: npx playwright test --grep '@smoke' --grep-invert '@wip|@bug'
      - name: Upload Playwright HTML report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: nightly-playwright-report
          path: playwright-report/
          retention-days: 10

```

3. To run cloud tests on-demand: Go to **GitHub.com** -> **Actions** tab -> Select **Playwright Test Automation Suite** -> Click **Run workflow**.

---

## 7. Setting Up GitHub Projects (Kanban Board)

To track test automation features, maintenance tasks, and bug reports:

1. In your GitHub Organization or account, go to the **Projects** tab and click **New Project**.
2. Select **Board** layout.
3. Configure columns:
   * 🎯 **Backlog / Planned Tests**
   * 🚧 **In Progress**
   * 🔍 **Monitoring (Nightly Runs)**
   * 🐛 **Bugs & Maintenance Spotted**
   * ✅ **Resolved / Completed**
4. Go to Project Settings -> **Linked repositories** -> Select your test automation repository.
5. Log issues in your repository to track maintenance or feature requests, and assign them directly to your board columns.

---
[Back to Table of Contents](#table-of-contents)

## 8. Repository Structure

```text
├── .github/
│   └── workflows/
│       └── playwright.yml                 # GitHub Actions CI/CD configuration
├── docs/                                  # Project documentation        
├── fixtures/                              # Shared Playwright fixtures; keep flat initially
├── pages/                                 # Page Object Model (POM) classes
│   └── components/                        # Reusable UI component objects
├── tests/                                 # End-to-end tests, grouped by SauceDemo feature
│   ├── auth/                              # Login and authentication scenarios
│   ├── cart/                              # Shopping cart scenarios
│   ├── checkout/                          # Checkout scenarios
│   └── inventory/                         # Product catalog scenarios
├── utils/                                 # Shared constants and test helpers
│   └── TestConstants.ts                   # Test constants and expected values
├── .env.example                           # Template for environment variables
├── .gitignore                             # Git ignore file
├── package-lock.json                      # npm lock file
├── package.json                           # Project dependencies and scripts
├── playwright.config.ts                   # Core Playwright configuration & browsers
├── README.md                              # Handover documentation & setup guide
└── tsconfig.json                          # TypeScript compiler rules

```

Keep test files under the feature folder they exercise. Use `pages/components/` for UI objects that are reusable across page objects; page-specific elements and actions should remain with their page object. The `fixtures/` and `utils/` folders do not need additional subdivisions yet—add them only when their contents become large enough to benefit from grouping. Keep global constants in `utils/TestConstants.ts` when introduced.

## 9. Technology Stack

- Playwright Test for browser automation, assertions, and HTML reports
- TypeScript with strict type checking
- Node.js and npm for the development environment and dependencies

## 10. Project Architecture

- `tests/` contains feature-organized Playwright tests. Current coverage includes a locked-out login scenario and a successful checkout flow.
- `pages/` contains page objects that encapsulate page locators and actions. `BasePage` holds interactions shared across pages.
- `pages/components/` is reserved for reusable UI components.
- `utils/TestConstants.ts` centralizes SauceDemo test data and expected values.
- `playwright.config.ts` defines the base URL, HTML reporter, failure artifacts, and browser projects.
- `docs/business-plans.md` contains supplementary prompts and samples.

[Back to Table of Contents](#table-of-contents)