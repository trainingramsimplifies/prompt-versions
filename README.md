# Prompt Versions

One prompt = one `.md` file. Every save to git = a new version.

## Save a version

```bash
git add .
git commit -m "v2: shorter output"
git push
```

## See old versions

```bash
git log --oneline summarizer.md
```

Or click **History** on the file in GitHub.
