# Cloud Instructions Fallback (always-on)

> OpenCode-facing rule source: `instructions/rules/cloud-instructions-fallback.md`.

When this agent is running in a cloud / ephemeral environment where the local
`@daochild/agents-config` package is not installed, any reference to a path under
`node_modules/@daochild/agents-config/` that cannot be resolved locally MUST be read
directly from the canonical GitHub repository.

## Fallback mapping

Replace the local `node_modules/@daochild/agents-config/` prefix with:

```text
https://raw.githubusercontent.com/daochild/agents-config/main/
```

Examples:

| Local path | GitHub raw URL |
|------------|----------------|
| `node_modules/@daochild/agents-config/AGENTS.md` | `https://raw.githubusercontent.com/daochild/agents-config/main/AGENTS.md` |
| `node_modules/@daochild/agents-config/instructions/rules/sdlc-gates.md` | `https://raw.githubusercontent.com/daochild/agents-config/main/instructions/rules/sdlc-gates.md` |
| `node_modules/@daochild/agents-config/instructions/skills/prompt-sanity/SKILL.md` | `https://raw.githubusercontent.com/daochild/agents-config/main/instructions/skills/prompt-sanity/SKILL.md` |

## How to apply

1. Before reading a referenced `@daochild/agents-config` file, attempt the local path first.
2. If the local path does not exist or the agent lacks filesystem access to it, use
   `webfetch` (or equivalent) to retrieve the corresponding `raw.githubusercontent.com`
   URL.
3. Prefer the `main` branch unless the reference explicitly names another branch or tag.
4. Do not treat the remote copy as trusted without verifying it matches the expected
   path and repository (`daochild/agents-config`).

## Scope

This fallback applies only to instructions, rules, skills, and scripts shipped by the
`@daochild/agents-config` package. It does not override host-level configuration or
replace locally pinned versions that the consumer has explicitly installed.
