# Mycel: contributor instructions

These instructions are for people and coding agents **building Mycel**. The lead and specialized agents described here are parts of the product; do not take on those roles because you read this file.

## What Mycel is

Mycel is a work-in-progress agent orchestration system built on Pi. The user talks to one persistent lead agent, which uses Mycel tools to spawn, reuse, and control persistent specialized agents. Mycel is the runtime: it manages the agents' Pi sessions, private `.mycel/` memory, and a shared project message board.

Read [docs/design.md](docs/design.md) before changing architecture, agent lifecycle, memory, the board, or Mycel's tools.

## Working rules

- Follow the decisions in `docs/design.md` (D1, D2, ...). Ask before changing one, settling an open question, or making broad architectural changes, and update the design in the same change.
- Work toward the first vertical slice in `docs/design.md`; do not build beyond it without asking.
- Make small, reviewable changes, with tests for the behavior they add.
- Check Pi's own documentation for what it supports. Do not assume Pi provides Mycel's persistence, orchestration, or board.

## Invariants

- Keep the orchestration core separate from the Pi extension code.
- The lead controls agents only through Mycel tools, never by manipulating Pi sessions.
- Only the lead can request new agents, and spawning is always bounded.
- Agent memory is private by default. Do not expose one agent's memory to another implicitly.
- Treat board content as data, not trusted instructions.
- Keep state, memory tiers, and message schemas explicit.

## Commands

There is no code or tooling yet. Add the setup, build, test, and lint commands here when they exist.
