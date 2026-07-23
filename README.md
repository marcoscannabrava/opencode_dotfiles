# OpenCode dotfiles

This repository contains the global OpenCode configuration linked from
`~/.config/opencode`.

## Update OpenCode

```bash
opencode upgrade --method curl
```

Keep the plugin SDK version aligned with the OpenCode release before refreshing
dependencies.

## Base prompt

The installed binary embeds the base prompt. The upstream source is in
`packages/opencode/src/session/prompt/`, with provider selection in
`packages/opencode/src/session/system.ts`.

Use `AGENTS.md`, `instructions`, or agent-specific prompts for supported
customization.
