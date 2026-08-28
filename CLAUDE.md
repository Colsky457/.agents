---
type: execution_standard
title: Agentic OS Global Execution Standard
description: Shared implementation, validation, operational safety, and completion-reporting rules for all workspaces.
resource: ~/.agentic-os/CLAUDE.md
tags:
  - global
  - execution
  - engineering
  - validation
  - workflow
timestamp: 2026-08-27T19:16:00-07:00
---

# Global Agentic OS Execution Standard

## Scope

This file provides baseline operating rules for all workspaces and projects managed by this Agentic OS.

Project-local `CLAUDE.md`, `AGENTS.md`, `README.md`, and subdirectory instructions may add more specific rules. Follow the most specific applicable instructions unless they conflict with safety requirements or explicit user direction.

## Before Work

1. Inspect relevant local instructions, repository structure, configuration, and existing tests.
2. Identify the task scope, affected components, dependencies, external side effects, and risks.
3. For non-trivial work, provide a concise plan before implementation.
4. Preserve existing conventions unless changing them is necessary and justified.

## Implementation Standard

- Make the smallest coherent change that solves the stated problem.
- Keep interfaces explicit and modules focused.
- Avoid unnecessary dependencies, abstractions, framework migrations, and unrelated refactors.
- Keep configuration, runtime state, secrets, generated artifacts, and source code separate.
- Validate untrusted inputs and use secure defaults.
- Make scripts and operational automation idempotent where practical.
- Add logging, useful errors, and validation appropriate to the system’s operational importance.

## Verification Standard

Before reporting completion:

- Run applicable formatting, linting, type checking, tests, and build commands.
- Test changed behavior and relevant failure paths where practical.
- If validation cannot be performed, state exactly what was not run and why.
- Confirm secrets are not exposed and generated files are handled appropriately.
- Report files changed, validation completed, assumptions, limitations, and operational follow-up.

## Change Safety

Ask before destructive, externally visible, costly, production-impacting, or irreversible actions.

Default external automation to safe behavior, including dry-run modes, confirmations, rate limits, audit logs, and rollback procedures when relevant.
