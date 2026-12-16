---
date: 2026-12-14
track: CORE
skills: [Git & version control]
source: Pro Git, ch. 3.2 "Basic Branching and Merging"
published: false
tags: [til]
---

# TIL - Resolving a git merge conflict

## In my own words
Resolved a quick demo where two branches merge with changes made to the same data resulting in a conflict where Git is not sure which change is the right change. 

## Example
```
			|
			| - Conflict resolved (one change selected over the other)
			|\ - Merge conflict at same line on both files
			| \ - Attempt to merge
Change made	|  |
in main	 -  |  | - Change made in Staging (same line)
			| /
			|/  - New branch created Staging
			|
			| - New branch created Main
```

## Why it matters
Branching and merging helps teams isolate changes made to the codebase to limit what is affected. This provides room for creation and the ability for teams to work in parallel with one another without stepping on each others toes. Merges control integration and protect the codebase from unnecessary conflicts.

## Links
- [Pro Git](https://git-scm.com/book), ch. 3.2 "Basic Branching and Merging"
