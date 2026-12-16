---
date: 2026-12-15
track: AI
skills:
  - Context engineering (CLAUDE.md, memory, skills)
source:
published: false
tags:
  - til
---

# TIL - CLAUDE.md, AGENTS.md, and Memory management

## In my own words
Claude utilizes two structures to reinforce rules and preferences from the user: CLAUDE.md files as well as Memory. The user can direct all of Claude's agents and tools to regularly reference instructions given on various scopes via Markdown files titled CLAUDE.md (or AGENTS.md as a fallback). These files can be placed in Claude's system folder directing Claude system/organization wide, placed in the repository itself directing rules over the shared repository, or they can live in your home folder as your personal Claude scope to handle any of your preferences across repos. Memory, on the other hand, is not written by you the user, but instead Claude itself maintains a MEMORY.md that loads a portion at startup and is kept per repository.

## Example
```
Windows:

- Program Files/
	- ClaudeCode/
	    - CLAUDE.md	

- Home/
	- Claude/
		- .claude/
		  - CLAUDE.md

- Repo/
	- Claude/
		- AGENTS.md
		- .claude/
			- CLAUDE.md
	- CLAUDE.local.md
		  
```

## Why it matters
Constantly reinforced instructions are imperative to achieving success while using generalized LLMs as they are only as good as the context they possess.

## Links
- https://code.claude.com/docs/en/memory
