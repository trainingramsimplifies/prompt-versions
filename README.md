# Prompt Versions

One prompt = one `.md` file. Git keeps the versions.

## Setup (once)

```bash
git init
git add .
git commit -m "First prompt"
```

Put it on GitHub as a public repo:

```bash
git branch -M main
gh repo create prompt-versions --public --source=. --push
```

No `gh`? Create an empty public repo on github.com, then:

```bash
git remote add origin https://github.com/<you>/prompt-versions.git
git push -u origin main
```

## Every change

```bash
git add summarizer.md
git commit -m "v2: shorter output"
git push
```

## Versions

```bash
git log --oneline summarizer.md      # see history
git diff HEAD~1 summarizer.md        # what changed
git tag summarizer-v2                # name a version
git checkout summarizer-v1 -- summarizer.md   # roll back
```

Never put API keys or private data in a public repo.
