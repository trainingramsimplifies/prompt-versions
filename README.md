# Prompt Versions + Promptfoo (all on GitHub, nothing to install)

Prompts are files. Git keeps versions. Promptfoo tests them. GitHub runs the tests.

```
prompts/summarizer.md      current prompt
prompts/summarizer-v1.md   old prompt (for comparison)
promptfooconfig.yaml       3 test cases
.github/workflows/         runs the tests on GitHub
```

## Try it in your browser

1. Click **Fork** (top right).
2. Get a free key at https://aistudio.google.com/apikey.
3. In your fork: **Settings > Secrets and variables > Actions > New repository secret**. Name: `GOOGLE_API_KEY`.
4. Open the **Actions** tab and click **Enable workflows**.
5. Open `prompts/summarizer.md`, click the pencil, change the prompt.
6. Choose **Create a new branch and start a pull request**, then **Propose changes**.
7. Open the pull request in your fork and watch the **Prompt tests** check run. Click **Details** to see the pass/fail table.

Merge only if it passes. Click **History** on the file to see every version.

To run the tests without changing anything: **Actions > Prompt tests > Run workflow**.

v1 fails the "too little text" test. v2 passes it.

## Optional: run on your computer

Needs Node 22.22+ (or 24+).

```bash
export GOOGLE_API_KEY=your-key
npx promptfoo@latest eval
npx promptfoo@latest view
```
