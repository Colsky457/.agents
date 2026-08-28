---
type: persistent_memory
title: Global Persistent Memory
description: Curated long-lived preferences, architectural conventions, and cross-agent operational defaults.
resource: ~/.agentic-os/MEMORY.md
tags:
  - global
  - memory
  - persistent
  - conventions
  - context
timestamp: 2026-08-27T19:16:00-07:00
---

# Global Persistent Memory

## Durable Preferences

- The user prefers modular, reusable, production-ready systems.
- The user values explicit configuration, reproducible setup, structured documentation, and maintainable code.
- The user prefers complete artifacts over vague guidance or code generators when asking for files.
- The user works iteratively and expects prior decisions to be retained unless superseded.
- The user is technically advanced; default to concise, implementation-focused communication.

## Architectural Conventions

- Separate global identity, user context, durable memory, profile identity, project rules, skills, runtime state, and secrets.
- Keep global files stable and minimal.
- Keep specialist knowledge and behavioral rules in agent profiles.
- Keep repository-specific commands, architecture, dependencies, and test rules in project-local instructions.
- Keep sensitive values in environment variables, secret stores, or untracked configuration.

## Operational Defaults

- Prefer Linux-compatible scripts and commands.
- Use safe defaults: dry-run modes, confirmation for destructive actions, structured logs, validation, and rollback paths.
- Favor isolated specialist profiles for engineering, sysadmin, trading, security, and content work.
- Use agent delegation only when it improves domain expertise, isolation, tool permissions, or parallelism.

## Memory Hygiene

- Store only stable facts, recurring preferences, durable architectural choices, and long-lived constraints.
- Do not store secrets, tokens, credentials, private keys, temporary task state, raw conversation transcripts, or speculative conclusions.
- Move project-specific memory into the project or profile that owns it.
