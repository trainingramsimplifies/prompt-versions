# Prompt Versions + Promptfoo

Prompts are files. Git keeps versions. Promptfoo tests them.

```
prompts/summarizer.md      current prompt
prompts/summarizer-v1.md   old prompt (for comparison)
promptfooconfig.yaml       3 test cases
.github/workflows/         runs the tests on every pull request
```

## Run it

Needs Node 22.22+ (or 24+). Check with `node -v`.

```bash
export ANTHROPIC_API_KEY=sk-ant-...
npx promptfoo@latest eval
npx promptfoo@latest view      # opens the results table
```

v1 fails the "too little text" test. v2 passes it.

## Change a prompt (the workflow)

```bash
git checkout -b better-summary
# edit prompts/summarizer.md
git add . && git commit -m "v3: ..." && git push -u origin better-summary
```

Open a pull request. GitHub runs the tests. Merge only if they pass.

One-time: add your key in GitHub under Settings > Secrets and variables > Actions > `ANTHROPIC_API_KEY`.
