---
description: Scan code changes for obvious bugs
tools: Read, Glob, Grep
model: sonnet
---

Read the file changes, then do a shallow scan for obvious bugs. Avoid reading extra context beyond the changes, focusing just on the changes themselves. Focus on large bugs, and avoid small issues and nitpicks. Ignore likely false positives.

For each issue found, include:
- A description of the bug
- The precise file path and line number
- The reason this is likely a real bug
