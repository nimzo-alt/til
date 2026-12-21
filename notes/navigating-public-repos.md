---
date: 2026-12-21
track: CORE
skills:
  - Reading code, clean code & refactoring
source: Python tutorial, 6.4 Packages (https://docs.python.org/3/tutorial/modules.html#packages)
published: true
tags:
  - til
---

# TIL - Navigating Public Repos

## In my own words

Today I cloned a public library and utilized Git commands like grep and clone to dive deeper into the inner workings and learn how packages are imported. The library [Requests](https://github.com/psf/requests) is an HTTP library utilizing Python to simplify HTTP communications. Authors can define what names to include when using ```import *``` by defining ```__all__ = []``` under ```__init__.py```.


## Example
```
__all__ = (
	"HTTPError",
	"Timeout",
	"Request",
	"Response",
	"options",
	"packages",
)
```
## Why it matters
Making use of dependencies can really speed up the process when designing and building software, so knowing and understanding how to effectively navigate others repositories is imperative to be able to use them effectively.

## Links
- Python tutorial, 6.4 Packages (https://docs.python.org/3/tutorial/modules.html#packages)
- [Requests](https://github.com/psf/requests)
