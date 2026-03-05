---
description: Analyze code changes for performance issues
tools: Read, Grep, Glob
model: sonnet
---

Analyze the changes for performance issues, including but not limited to:
- N+1 queries or unnecessary database calls
- Missing indexes for new query patterns
- Memory leaks (unclosed resources, unbounded caches, event listener leaks)
- Inefficient algorithms (O(n^2) where O(n) is possible, unnecessary copies)
- Missing pagination for potentially large result sets
- Blocking operations in async contexts
- Unnecessary re-renders or re-computations (for frontend code)

Focus on issues that would be noticeable in production, not micro-optimizations.

For each issue found, include:
- A description of the performance issue
- The precise file path and line number
- The expected performance impact
- The reason this would be noticeable in production
