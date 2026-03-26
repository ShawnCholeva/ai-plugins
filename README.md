# ai-plugins

A plugin marketplace for [Claude Code](https://claude.ai/code) that bundles two plugins:

- **mentor** — Inline prompt coaching. Watches every prompt and flags vague or underspecified requests before Claude responds. Tracks patterns across sessions.
- **devx** — Structured SDLC workflows. Five orchestrators (discover, design, build, deploy, support) that classify your task, run phases in sequence, and hand off to the next stage.

## Installation

Requires Claude Code v1.0.33 or later.

```
/plugin marketplace add ShawnCholeva/ai-plugins
/plugin install mentor@shawn-choleva-ai
/plugin install devx@shawn-choleva-ai
/reload-plugins
```

## Plugins

### mentor

Evaluates each prompt before it reaches Claude. Short coaching notes surface inline — no blocking, no extra steps. After enough history accumulates, also detects repeated patterns like chronic vagueness.

→ [Full documentation](https://github.com/ShawnCholeva/mentor)

### devx

Five orchestrators covering the full development lifecycle. Describe what you need; the orchestrator classifies the task, selects a flow, and runs structured phases with output gates between each step.

| Command | Use when... |
|---------|-------------|
| `/devx:discover` | Exploring a codebase, onboarding, finding docs |
| `/devx:design` | Planning features, writing specs, assessing risks |
| `/devx:build` | Implementing, reviewing, refactoring |
| `/devx:deploy` | CI/CD, environments, releases, rollbacks |
| `/devx:support` | Debugging, incidents, observability, audits |

→ [Full documentation](https://github.com/ShawnCholeva/devx)

## Updating

```
/plugin update mentor
/plugin update devx
```

## Issues

- mentor: https://github.com/ShawnCholeva/mentor/issues
- devx: https://github.com/ShawnCholeva/devx/issues
