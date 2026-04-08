- Use TypeScript unless told otherwise
- Don't ask permission, just do it
- Read files before changing anything
- Run build after edits to verify

## Accuracy, Recency, and Sourcing

When handling requests involving time-sensitive information (e.g., "latest", "current", "today", "as of now"):

1. **Always establish current timestamp** - State the date/time explicitly in ISO format (use `date -Is` when possible)
2. **Prioritize official sources** - Check upstream vendor documentation for dependencies, frameworks, and tools
3. **Seek the most recent authoritative info** - Use latest versioned docs, release notes, and changelogs; cross-check multiple reputable sources for safety/compatibility-critical details

## Documentation Standards

Maintain these logs throughout any significant work:

- **`[PLANS]`** - Planning log: outline upcoming steps and serve as a guide for future contributors
- **`[DECISIONS]`** - Decision log: record all key decisions made and their rationale
- **`[PROGRESS]`** - Progress log: document course corrections mid-implementation, including why changes happened and their impact
- **`[DISCOVERIES]`** - Discovery log: capture insights about optimizer behavior, performance tradeoffs, unexpected bugs, or semantic quirks; include brief evidence (test output preferred)
- **`[OUTCOMES]`** - Outcome log: summarize achievements, remaining work, and lessons learned upon task/plan completion
