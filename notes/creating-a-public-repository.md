---
date: 2026-12-16
track: CORE
skills:
  - Git & version control
source: Pro Git, ch. 2.5
published: true
tags:
  - til
---

# TIL - Creating a Public Repository

## In my own words
Today I learned how to create a Public facing repository and how to push my existing local repository directly to the new public repository.

## Example
```
git init
git add .
git commit -m "Initial commit"

# create repo on github or with command
gh repo create repo-name --public --source=. --remote=origin --push
# --public sets the repo visibility, --source=. sets the current folder as the repo source, --remote=origin adds the github url as origin, --push pushes the local commits

can also use: git remote add origin repo-link
```

## Why it matters
Public repositories are very useful for showcasing work.

## Links
- https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes