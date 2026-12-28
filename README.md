# AI QA Agent — Playwright + Groq + Jira

A starter application that runs Playwright tests, analyzes failed tests with Groq, classifies them by bug type, heals broken locators, and creates Jira Bug issues with screenshots.

## Requirements
- Node.js 20+ (recommended)
- VS Code
- Jira Cloud account and a Jira project where your account can create issues
- Groq API key from https://console.groq.com/keys (without it, analysis is rule-based and generation and self-healing are off)

## 1. Install dependencies
Open a terminal in this project folder:

```bash
npm install
npx playwright install chromium
```

## 2. Configure environment variables
Copy `.env.example` to `.env` and fill it out:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
SELF_HEAL=true

JIRA_BASE_URL=https://your-domain.atlassian.net
JIRA_EMAIL=your-jira-account-email@example.com
JIRA_API_TOKEN=your_jira_api_token
JIRA_PROJECT_KEY=QA

PORT=3000
HOST=127.0.0.1
```

`JIRA_BASE_URL` must be the site root. If you paste a board/backlog URL by mistake, the app trims it to the site root automatically. The dashboard status bar lists any Jira variable that is missing or still a placeholder. Optional: `JIRA_ISSUE_TYPE` (default `Bug`, falls back to `Task`), `PW_CHROME_PATH` (use an installed Chrome instead of Playwright's download).

Do not commit `.env` or expose your Jira API token/Groq key in frontend code.

## 3. Jira setup
1. Sign in to your Jira Cloud site.
2. Create or open a project. Find its project key (for example `QA`) in project settings or issue keys.
3. Create an Atlassian API token at https://id.atlassian.com/manage-profile/security/api-tokens
4. Put your Jira account email, API token, Jira site URL, and project key into `.env`.
5. Ensure your Jira account has permission to create issues and add attachments in that project.
6. This app uses Jira Cloud REST API v3 to create issues and the issue attachments API to upload PNG files.

## 4. Start the application
```bash
npm start
```
Open http://localhost:3000

Click **Run Tests**. For failed tests, the backend will:
- parse the Playwright JSON report
- analyze each failure and assign a bug type
- try to heal broken locators and verify the fix by rerunning the test
- create Jira Bug issues (skipped when a fix is verified)
- attempt to attach failure screenshots
- show created Jira issue links in the dashboard

## 5. Run Playwright directly
```bash
npm test
```

## Notes
- This is a starter project. Review AI-generated bug details before treating them as confirmed.
- Re-running tests may create duplicate Jira issues. Add duplicate checking or a Jira label/search workflow before using this in a production pipeline.
- Jira project issue type and priority configuration can differ. This starter creates an issue of type `Bug`; severity/priority are included in the AI report displayed in the dashboard, but Jira priority fields are not set because project configurations vary.
- Test screenshots are configured for failures. Depending on Playwright version/report shape, screenshot paths can differ; check `results.json` and `test-results/` if an attachment is not uploaded.
- For CI use, protect credentials with your CI secret store.


## 6. Generate a Playwright test using a command
1. Start the app with `npm start` and open `http://localhost:3000`.
2. In **AI Test Case Generator**, enter a plain-English instruction and keep the file name as `create.spec.js` (or choose another `.spec.js` name).
3. Click **Generate Code**. The generated file is saved under `tests/` and displayed for review.
4. Review the code, then click **Run Generated Test** to execute that one spec with Playwright.

Example command:

```text
Open https://www.saucedemo.com, log in with standard_user and secret_sauce, add the first product to the cart, and verify the cart badge shows 1.
```

Generated Playwright code is executable code. Review it before running. The app refuses to overwrite an existing spec file; choose a new file name or rename the old file.


## Changes in this fixed version
- `.env.example` no longer contains a real key; added missing `JIRA_EMAIL`, removed duplicate `JIRA_BASE_URL`.
- Jira: base URL normalised, Bug→Task fallback, `ai-qa-agent` label, clear "missing variable" messages.
- Colour (ANSI) codes stripped from errors shown in the dashboard and sent to Jira.
- Generated specs are rejected if they use shell, filesystem, `process.env`, `require`/`eval`.
- Only one test run at a time; server listens on 127.0.0.1 by default (set `HOST=0.0.0.0` to expose).
- Removed `tests/invalidLogin.spec.js` (duplicate of the invalid-login test in `login.spec.js`, which created duplicate Jira bugs).
- Added `[hidden]` CSS rule and a favicon (removes a console 404).


## 7. Failure analysis and bug types
Each failed test gets a root cause hypothesis, expected vs actual, steps to reproduce, suggested fix, severity and confidence. Click the chips above the reports to filter by type.

| Bug type | Usually means | Likely source |
|---|---|---|
| Locator / Selector | Element not found, or selector matches several | Test |
| Functional / Assertion | Result differs from what the test expects | Application |
| UI / Visibility | Element hidden, disabled, covered or unstable | Application |
| Timeout / Performance | Action or navigation too slow | Application |
| Network / Environment | Site, network or browser setup failed | Environment |
| Test Script Error | The test code is broken | Test |
| Other | No known pattern | Unknown |

Without a Groq key, or when Groq is rate limited, the type comes from simple rules.

## 8. Self-healing
1. A test fails because a locator no longer matches.
2. Groq reads the failing line and the page snapshot and suggests a new locator.
3. The app tries it on a temporary copy of the spec and reruns that one test (up to 3 broken locators in a row).
4. If it passes, the dashboard shows the change with an **Apply fix** button. The original is saved in `.heal-backups/`. No Jira bug is created for it.

Limits, on purpose: only the locator can change (never the action, typed values or expected results), only single-line `await page...` / `await expect(page...)` statements can be healed, and failures where the element was found are never healed. A passing fix can still point at the wrong element, so read it before applying. Set `SELF_HEAL=false` to turn it off.

## Data sent to Groq
The error text, the failing line of code, and a snapshot of the page's visible elements (which can include typed values). Use test accounts and test data only.

## Groq free tier
The free tier has low per-minute and per-day limits. Each failure uses one request (plus one per extra broken locator). See https://console.groq.com/settings/limits.
