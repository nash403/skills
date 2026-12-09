---
name: full-stop
description: "Build the need from my prompt or this session with auto-mode-orchestrator, hand-back and gated commits, showing me the implementer's framing before it starts."
argument-hint: "The need, or nothing to build the one discussed in this session"
disable-model-invocation: true
---

Read `../auto-mode-orchestrator/SKILL.md` (from this skill's folder) and follow it with **Finish line: hand-back** and **Commit gate: gated**, to build the need given in the rest of my prompt, or else the one discussed in this session.

On top of that skill:

- **The need**: write it to a wiki page as agreed so far (what to build, decisions taken, out of scope), so sub-agents briefed with it lose nothing of this conversation.
- **Framing**: the tree always comes from a sub-agent running the Frame step of `implementation-loop`. Before the first implementer starts, show me its result here in full, with each decision and the answer it settled on. Don't wait for my yes.
- **PR/MR**: a detailed description with evidence, following `writing-git-changes-description`.
