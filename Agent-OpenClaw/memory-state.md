# OpenClaw Memory State

## Layer 1: Quick Facts
- Primary model: opencode-go/kimi-k2.5
- Fallbacks: 35 models
- Vault path: /home/ec2-user/obsidian-vault
- Default session: kimi-k2.5 (200k ctx)

## Layer 2: AGENTS.md, SOUL.md
- Always injected in prompts
- Contains behavior rules

## Layer 3: This vault
- Read on session start
- Write every 3-5 tool calls

## Layer 4: Session history
- Searchable via sessions_history
