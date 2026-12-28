# Guideline Agent

An accessibility reviewer for GitHub pull requests. It checks the changed UI files, posts its findings as one PR comment with WCAG references and suggested fixes, and fails the check when it finds an issue.

[![Demo: a pull request removes an image's alt text, the Accessibility Review check fails, and the agent's comment lists the issue, its location, a suggested fix and the WCAG reference.](docs/demo.gif)](docs/demo.mp4)

[Watch the full video](docs/demo.mp4) (35 seconds, no sound)

### What the video shows

The agent reviews a real pull request in a portfolio site's repository. The pull request breaks accessibility on purpose: it removes the `alt` text from the main image on the home page.

1. **The pull request is opened.** Its description explains the deliberate mistake.
2. **The check fails.** The **Accessibility Review** check turns red after 29 seconds, while the site's other checks pass.
3. **The agent comments.** The comment is marked **Needs attention** and reports one medium-severity issue.
4. **The comment explains the issue.** It gives the file and line (`components/Hero/Pegboard.tsx:115`), what is wrong, a suggested fix and the WCAG rule (1.1.1 Non-text Content).
5. **The next steps are listed.** Fix the issue and push again. The review re-runs and updates the same comment.

## What it does

When a pull request is opened or updated, the agent:

1. Gets the list of changed files.
2. Runs the recommended [`eslint-plugin-jsx-a11y`](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) rules on JavaScript and TypeScript files.
3. Sends the changed UI files and the ESLint results to an AI model, which looks for problems static rules miss and explains who they affect.
4. Posts one comment on the pull request, and updates that same comment on every push.
5. Fails the check if there are findings.

It never edits files, commits or pushes code.

The AI layer reviews `.tsx`, `.jsx`, `.vue`, `.svelte`, `.html`, `.css`, `.scss`, `.md` and `.mdx` files. Draft pull requests are skipped.

## Install in your repository

You need a GitHub repository with Actions enabled and an API key from [Groq](https://console.groq.com/keys) or [OpenAI](https://platform.openai.com/api-keys).

### 1. Add the workflow

Run this from the root of the repository you want reviewed:

```bash
mkdir -p .github/workflows
curl -fsSL https://raw.githubusercontent.com/navajyoth-puthalath13/Guideline-Agent/main/.github/workflows/accessibility-review.yml -o .github/workflows/accessibility-review.yml
```

The workflow downloads and builds the agent on each run, so there is no package to add to your project.

### 2. Update two lines

Open the new file and find the **Run accessibility review agent** step.

Change the model. Groq has shut down the one in the file:

```diff
-          OPENAI_MODEL: llama-3.3-70b-versatile
+          OPENAI_MODEL: openai/gpt-oss-120b
```

Run the agent from your repository root. Without this it cannot read your files, so the ESLint checks find nothing and the AI sees only the diff:

```diff
-          npm start --silent > accessibility-review.json
+          (cd "$GITHUB_WORKSPACE" && node .github/actions/a11y-agent/dist/cli.js) > accessibility-review.json
```

### 3. Add your API key

In your repository, go to **Settings → Secrets and variables → Actions → New repository secret** and add `GROQ_API_KEY`.

To use OpenAI, add `OPENAI_API_KEY` instead and change the step's `env`:

```diff
-          GROQ_API_KEY: ${{ secrets.GROQ_API_KEY }}
-          OPENAI_MODEL: openai/gpt-oss-120b
+          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
+          OPENAI_MODEL: gpt-4.1-mini
```

`GITHUB_TOKEN` is provided by Actions. You don't need to create it.

### 4. Open a pull request

Commit the workflow and open a pull request that changes a UI file. To see a finding, remove the `alt` from an image. The **Accessibility Review** comment appears when the run finishes.

| Comment status | Meaning | Check |
| --- | --- | --- |
| Passed | No issues found | Passes |
| Needs attention | At least one issue found | Fails |
| Skipped | The review did not run, often because of an API key or model error | Passes |

A skipped review still shows a green check, so read the comment before relying on it.

To stop a failed check from being merged, make `a11y-review` a required status check in your branch protection rules. To make reviews advisory, delete the **Fail PR check if accessibility issues were found** step.

## Run it locally

Requires Node.js 20 or later.

```bash
git clone https://github.com/navajyoth-puthalath13/Guideline-Agent.git
cd Guideline-Agent
npm ci
npm run build
```

Create your settings file, then open `.env` and add your API key:

```bash
cp .env.example .env
```

Git ignores `.env`, so your key stays on your computer. Never put a key in `.env.example` or the workflow file.

To try it, create a small file with a deliberate mistake and review it. Git ignores this file too:

```bash
echo 'export const Test = () => <img src="/logo.png" />;' > dummy-a11y-test.tsx
npm start --silent -- --files dummy-a11y-test.tsx
```

The report should include a `jsx-a11y/alt-text` finding.

### Review files in another project

Run the agent from inside that project. ESLint ignores files outside the current folder. The `.env` file is also read from the current folder, so put one there or export the variables first, and keep it out of git.

```bash
cd /path/to/your-project
node /path/to/Guideline-Agent/dist/cli.js --files src/Button.tsx,src/Modal.tsx
```

### Review a pull request

Check out the pull request's branch, set `GITHUB_TOKEN` to a token that can read the repository, then run:

```bash
node /path/to/Guideline-Agent/dist/cli.js --repo owner/repo --pr 123
```

This prints the report in your terminal. Only the GitHub workflow posts comments.

## Configuration

| Variable | Purpose |
| --- | --- |
| `OPENAI_API_KEY` | Uses OpenAI. Takes priority if a Groq key is also set. |
| `GROQ_API_KEY` | Uses Groq. |
| `OPENAI_MODEL` | Model name, for either provider. Always set this when using Groq, because the built-in default has been shut down. The OpenAI default is `gpt-4.1-mini`. |
| `OPENAI_BASE_URL` | Another endpoint that supports the OpenAI chat completions API and JSON output. Set its key as `OPENAI_API_KEY`. |
| `GITHUB_TOKEN` | Reads the pull request. Not needed with `--files`. |
| `GITHUB_REPOSITORY`, `PR_NUMBER` | Alternatives to `--repo` and `--pr`. |

## Output

The agent prints JSON. This example is shortened:

```json
{
  "summary": { "deterministicFindingCount": 1, "aiFindingCount": 1 },
  "deterministicFindings": [
    {
      "id": "ESLINT-A11Y-001",
      "source": "eslint-plugin-jsx-a11y",
      "ruleId": "jsx-a11y/alt-text",
      "severity": "error",
      "filePath": "src/Avatar.tsx",
      "lineNumber": 12,
      "column": 7,
      "message": "img elements must have an alt prop."
    }
  ],
  "aiFindings": [
    {
      "id": "A11Y-001",
      "severity": "medium",
      "wcagReference": "WCAG 2.2 1.1.1 Non-text Content",
      "filePath": "src/Avatar.tsx",
      "lineNumber": 12,
      "relatedRuleIds": ["jsx-a11y/alt-text"],
      "componentName": "Avatar",
      "description": "The image has no alternative text.",
      "impact": "Screen reader users may hear the file name instead.",
      "suggestedFix": "Add alt text, or alt=\"\" if the image is decorative.",
      "confidence": 0.86
    }
  ]
}
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Comment says **Skipped** | Open the run in the **Actions** tab and read the **Run accessibility review agent** step. |
| `401 Invalid API Key` | The key is wrong or expired. Create a new one and update the repository secret. |
| Model not found or decommissioned | Set `OPENAI_MODEL` to a model your provider [currently supports](https://console.groq.com/docs/models). |
| No ESLint findings on a pull request | Check that you made the second edit in [step 2](#2-update-two-lines). |
| No comment on a pull request from a fork | GitHub does not give fork pull requests your secrets or write access, so the review cannot run. |

## Limitations

- AI findings can be wrong or incomplete. Use them alongside keyboard and screen reader testing.
- Changed code is sent to the AI provider you configure. Check that this is acceptable for private repositories.
- Only the first 12,000 characters of each file and of each diff are sent to the AI model.

## Coming soon

Custom guidelines: add your own design system or project rules and have pull requests checked against them. Today the agent reviews accessibility only.

## License

[MIT](LICENSE)
