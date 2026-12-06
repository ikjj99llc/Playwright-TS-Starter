# npm Scripts Prompt

Copy this prompt and give it to the AI assistant in this project. Fill in the choices you know; write **"please choose what fits this project"** when you are unsure.

---

Using the workspace context of the active `#codebase`:

## What I need

Help me add useful npm scripts to this project's `package.json`. Explain each script in plain language so I know how to run it.

## Instructions

1. Read `package.json`, the lockfile, `playwright.config.ts`, `tsconfig.json`, the tests, and relevant project documentation before recommending or changing scripts.
2. Base scripts on commands and tools that are already installed and configured. Do not invent dependencies, files, scripts, browser projects, or test tags. Do not install packages unless I explicitly ask.
3. Use npm script names that are clear and consistent. Use `npm run <name>` to run custom scripts; use `npm test` only if a `test` script is defined.
4. For Playwright scripts, use the project's Playwright Test runner and respect the configured test directory, browser projects, and reporters. Add only the script variations I request or that I approve.
5. If suggesting a script that filters by a test tag, check that matching tests exist first. If suggesting a script for a browser project or report, confirm it matches the current Playwright configuration.
6. If a desired script depends on a missing tool, unclear behavior, or a project decision, explain the gap and ask me before making that change. Do not disguise a missing command with a fallback.
7. Keep changes focused on `package.json`. Do not change tests, configuration, dependencies, lockfiles, or application code unless I approve and the script cannot work without it.
8. Validate the resulting `package.json` and run the smallest relevant checks that are available without causing unintended test side effects. Report any checks you could not run.
9. At the end, list the scripts added or changed, show the exact command to run each one, and summarize the files changed.

## Scripts I want

Choose any that apply, and remove the rest:

- **Run all Playwright tests:** [Yes or no]
- **Run tests with a visible browser:** [Yes or no]
- **Open Playwright's interactive test UI:** [Yes or no]
- **Debug Playwright tests:** [Yes or no]
- **Run a specific browser project:** [Yes or no. Which configured project(s)?]
- **Run tests by tag:** [Yes or no. Which existing tag(s)?]
- **Open the latest HTML report:** [Yes or no]
- **Check TypeScript types without emitting files:** [Yes or no]
- **Other script:** [Describe the command or outcome]

## Preferences

- **Script names:** [Choose names, or let the assistant use clear conventional names]
- **Run tests in a particular mode or browser:** [Optional]
- **Anything the assistant should avoid:** [Optional]

## Example request

> Please add scripts to run all Playwright tests, run them with a visible browser, open the interactive Playwright UI, show the latest HTML report, and check TypeScript types without creating output files. Use the existing configuration and dependencies. Tell me the command for each script and run the relevant validation.
