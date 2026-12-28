<div align="center">

<a href="docs/demo.mp4"><img src="docs/demo.gif" alt="Demo: a pull request removes an image's alt text, the Accessibility Review check fails, and the agent's comment lists the issue, its location, a suggested fix and the WCAG reference." width="840" /></a>

# Guideline Agent

**An AI reviewer that catches accessibility issues in your pull requests and explains how to fix them.**

[![Demo](https://img.shields.io/badge/Demo-Watch_video-2563EB?style=flat-square)](docs/demo.mp4)
&nbsp;[![Setup](https://img.shields.io/badge/Setup-5_steps-111827?style=flat-square)](#set-it-up-in-your-repository)
&nbsp;[![Runs on](https://img.shields.io/badge/Runs_on-GitHub_Actions-7C3AED?style=flat-square&logo=githubactions&logoColor=white)](.github/workflows/accessibility-review.yml)
&nbsp;[![License](https://img.shields.io/badge/License-MIT-16A34A?style=flat-square)](LICENSE)

</div>

---

Guideline Agent runs on GitHub Actions. When a pull request is opened or updated, it checks the changed UI files, posts its findings in **one comment** with WCAG references and suggested fixes, and fails the check if it finds an issue.

## 🔗 Links

- **[Demo video](docs/demo.mp4)**: 35 seconds, no sound
- **[Setup](#set-it-up-in-your-repository)**: add it to your own repository
- **[Run it locally](#run-it-locally)**: review files from your terminal
- **[Troubleshooting](#troubleshooting)**: what to do if a review is skipped

## What the video shows

The agent reviews a real pull request that removes the `alt` text from an image on purpose:

1. A pull request is opened with the mistake in it.
2. The **Accessibility Review** check fails.
3. The agent comments with the file and line, what is wrong, how to fix it and the WCAG rule.
4. After a fix is pushed, the review runs again and updates the same comment.

## How it works

Each review has two parts. The recommended [`eslint-plugin-jsx-a11y`](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) rules catch common mistakes in JavaScript and TypeScript files. An AI model then looks for problems those rules miss and explains who they affect.

The AI reviews `.tsx`, `.jsx`, `.vue`, `.svelte`, `.html`, `.css`, `.scss`, `.md` and `.mdx` files. The agent never edits files, commits or pushes code.

## 🛠️ Tech Stack

- **TypeScript** and **Node.js**: the agent itself
- **ESLint** with **eslint-plugin-jsx-a11y**: rule-based checks
- **Groq** or **OpenAI**: AI review
- **Octokit**: reads the pull request
- **Zod**: checks the AI's response format
- **GitHub Actions**: runs the review and posts the comment

## Set it up in your repository

You need a GitHub repository with Actions enabled, and permission to change its settings. You don't need to clone this repository or install a package.

### 1. Get an API key

Create a key at [console.groq.com/keys](https://console.groq.com/keys) and copy it. To use OpenAI instead, see [Use OpenAI](#use-openai).

### 2. Save the key in your repository

1. Open your repository on GitHub.
2. Go to **Settings → Secrets and variables → Actions**.
3. Select **New repository secret**.
4. Enter `GROQ_API_KEY` as the name, paste your key as the secret, and save.

Never put the key in a file you commit. You don't need to add `GITHUB_TOKEN`, because GitHub provides it.

### 3. Copy the workflow

In a terminal, go to the main folder of your project and run:

```bash
git checkout -b add-accessibility-review
mkdir -p .github/workflows
curl -fsSL https://raw.githubusercontent.com/navajyoth-puthalath13/Guideline-Agent/main/.github/workflows/accessibility-review.yml -o .github/workflows/accessibility-review.yml
```

You can also create `.github/workflows/accessibility-review.yml` yourself and paste in [this file](.github/workflows/accessibility-review.yml). It works without any edits.

### 4. Push it and open a pull request

```bash
git add .github/workflows/accessibility-review.yml
git commit -m "Add accessibility review"
git push -u origin add-accessibility-review
```

Open a pull request from that branch on GitHub, then merge it. New pull requests will now be reviewed. Pull requests that were already open need to be updated with your main branch first.

### 5. Check that it works

Open a test pull request that removes the `alt` from an image in a `.jsx` or `.tsx` file. When the run finishes, you should see a comment like the one in the video:

| Comment status | Meaning | Check |
| --- | --- | --- |
| Passed | No issues found | Passes |
| Needs attention | At least one issue found | Fails |
| Skipped | The review did not run, often because of an API key or model error | Passes |

A skipped review still shows a green check, so read the comment. If yours says **Skipped**, see [Troubleshooting](#troubleshooting). Draft pull requests are not reviewed.

### Optional changes

#### Use OpenAI

Save your [OpenAI key](https://platform.openai.com/api-keys) as a secret named `OPENAI_API_KEY`. Then open the workflow file, find the **Run accessibility review agent** step and change its `env`:

```diff
-          GROQ_API_KEY: ${{ secrets.GROQ_API_KEY }}
-          OPENAI_MODEL: openai/gpt-oss-120b
+          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
+          OPENAI_MODEL: gpt-4.1-mini
```

#### Choose whether issues block merging

- **Block merging:** make `a11y-review` a required status check in your branch protection rules.
- **Only comment:** delete the **Fail PR check if accessibility issues were found** step from the workflow file.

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
| No comment on a pull request from a fork | GitHub does not give fork pull requests your secrets or write access, so the review cannot run. |

## Limitations

- AI findings can be wrong or incomplete. Use them alongside keyboard and screen reader testing.
- Changed code is sent to the AI provider you configure. Check that this is acceptable for private repositories.
- Only the first 12,000 characters of each file and of each diff are sent to the AI model.

## Coming soon

Custom guidelines: add your own design system or project rules and have pull requests checked against them. Today the agent reviews accessibility only.

## License

[MIT](LICENSE)
