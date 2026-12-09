# Skills

[![skills.sh](https://skills.sh/b/nash403/skills)](https://skills.sh/nash403/skills)

My personal skills that I use every day to do engineering on my personal and professional projects.

These skills are designed to be small, easy to adapt, and composable. Hack around with them. They work with any model. Make them your own. Enjoy.

## 30-second Installation setup

Two ways in, two philosophies:

- **The [Claude Code plugin](https://code.claude.com/docs/en/plugins)** installs the whole set as a managed, read-only bundle that updates when I cut a release. You subscribe rather than fork. Claude Code only.
- **[skills.sh](https://skills.sh/nash403/skills)** copies editable skill files into your project, for Claude Code, Codex, Cursor or any other agent that supports skills. You pick the skills you want, then hack on them and make them your own.

Pick one: installing both leaves you with every skill twice.

### 1. Get the skills

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add nash403/skills
claude plugin install nash403-skills@nash403
```

Or, from inside a session:

```
/plugin marketplace add nash403/skills
/plugin install nash403-skills@nash403
```

To get new versions automatically, turn on auto-update for the `nash403` marketplace in `/plugin`. Otherwise, run `claude plugin update nash403-skills`.

</details>

<details>
<summary><strong>skills.sh (any agent)</strong></summary>

```bash
npx skills@latest add nash403/skills
```

The installer asks which skills to take and which agents to install them on. It writes them into your project as ordinary files you own. Nothing updates behind your back: pull my latest changes when you want them with `npx skills@latest update`, and re-run `add` to pick up new skills.

Some skills point to others by name, so they work best installed together.

</details>

### 2. Bam - you're ready to go.

## Skills

Every skill in the set.

### Thinking

Clarify, challenge and explore before deciding.

- [grilling](skills/grilling/SKILL.md)
- [grill-with-docs](skills/grill-with-docs/SKILL.md)
- [bruce](skills/bruce/SKILL.md)
- [just-tell-me](skills/just-tell-me/SKILL.md)
- [frame-need](skills/frame-need/SKILL.md)
- [wayfinder](skills/wayfinder/SKILL.md)
- [research](skills/research/SKILL.md)
- [prototyping](skills/prototyping/SKILL.md)
- [to-questionnaire](skills/to-questionnaire/SKILL.md)
- [zoom-out](skills/zoom-out/SKILL.md)

### Specifying

Turn a need into specs, tickets and decision records.

- [writing-prd](skills/writing-prd/SKILL.md)
- [writing-spec](skills/writing-spec/SKILL.md)
- [writing-rfc](skills/writing-rfc/SKILL.md)
- [writing-adr](skills/writing-adr/SKILL.md)
- [to-spec](skills/to-spec/SKILL.md)
- [to-tickets](skills/to-tickets/SKILL.md)
- [to-ac-report](skills/to-ac-report/SKILL.md)
- [ticket-conventions](skills/ticket-conventions/SKILL.md)
- [tracking-local-tickets](skills/tracking-local-tickets/SKILL.md)
- [challenging-ticket](skills/challenging-ticket/SKILL.md)

### Building

Write, fix and clean up code.

- [implementation-loop](skills/implementation-loop/SKILL.md)
- [iterate-feature](skills/iterate-feature/SKILL.md)
- [auto-mode-orchestrator](skills/auto-mode-orchestrator/SKILL.md)
- [full-build](skills/full-build/SKILL.md)
- [full-stop](skills/full-stop/SKILL.md)
- [tdd](skills/tdd/SKILL.md)
- [diagnosing-bugs](skills/diagnosing-bugs/SKILL.md)
- [clean-code](skills/clean-code/SKILL.md)
- [designing-codebase](skills/designing-codebase/SKILL.md)
- [improve-codebase-architecture](skills/improve-codebase-architecture/SKILL.md)
- [sequencing-changes](skills/sequencing-changes/SKILL.md)
- [running-checks](skills/running-checks/SKILL.md)
- [bump-dependencies](skills/bump-dependencies/SKILL.md)
- [deslop](skills/deslop/SKILL.md)
- [cleanup-comments](skills/cleanup-comments/SKILL.md)

### Reviewing

Review code and handle the feedback on yours.

- [code-review](skills/code-review/SKILL.md)
- [pr-review](skills/pr-review/SKILL.md)
- [review-handbook](skills/review-handbook/SKILL.md)
- [addressing-feedback](skills/addressing-feedback/SKILL.md)
- [writing-review-comments](skills/writing-review-comments/SKILL.md)

### Shipping

Commit, open, stack and merge.

- [suggest-commit](skills/suggest-commit/SKILL.md)
- [writing-git-changes-description](skills/writing-git-changes-description/SKILL.md)
- [syncing-pr-description](skills/syncing-pr-description/SKILL.md)
- [syncing-ticket-status](skills/syncing-ticket-status/SKILL.md)
- [managing-pr-stacks](skills/managing-pr-stacks/SKILL.md)
- [resolving-merge-conflicts](skills/resolving-merge-conflicts/SKILL.md)
- [working-with-worktrees](skills/working-with-worktrees/SKILL.md)

### Docs and context

Keep docs, glossaries and project context findable.

- [domain-modeling](skills/domain-modeling/SKILL.md)
- [maintaining-docs](skills/maintaining-docs/SKILL.md)
- [mapping-codebase](skills/mapping-codebase/SKILL.md)
- [mapping-doc-ownership](skills/mapping-doc-ownership/SKILL.md)
- [placing-produced-documents](skills/placing-produced-documents/SKILL.md)
- [setup-personal-context](skills/setup-personal-context/SKILL.md)
- [using-personal-context](skills/using-personal-context/SKILL.md)
- [setup-home-repo](skills/setup-home-repo/SKILL.md)

### Style

Change how the agent answers.

- [tldr](skills/tldr/SKILL.md)
- [bro](skills/bro/SKILL.md)
- [noobify](skills/noobify/SKILL.md)
- [unslop](skills/unslop/SKILL.md)

### Session

Manage the session itself.

- [handoff](skills/handoff/SKILL.md)
- [spawn-session](skills/spawn-session/SKILL.md)
- [retro](skills/retro/SKILL.md)
- [post-mortem-this-session](skills/post-mortem-this-session/SKILL.md)
- [wizard](skills/wizard/SKILL.md)

## Recommended skills

Skills I recommend, maintained by their authors, and aren't part of this set. I use them regularly. Install each one on its own.

### herdr

[herdr](https://herdr.dev) is a terminal multiplexer for coding agents, a bit like tmux. Its skill lets your agent drive herdr: spawn panes, prompt other agents and wait on them. [Docs](https://herdr.dev/docs/agent-skill/).

```bash
npx skills@latest add herdrdev/herdr --skill herdr -g
```

### Dinero.js best practices

The official [Dinero.js](https://dinerojs.com) skill for handling money in JS environments: minor-unit amounts, no floats, immutability, allocation and scaled amounts. [Docs](https://dinerojs.com/agent-skills).

```bash
npx skills@latest add dinerojs/skills --skill dinero-best-practices
```

The same repo also has `dinero-formatting` and `dinero-currency-patterns`. Drop `--skill` to pick from all three.

### Migrate to shoehorn

From [Matt Pocock's skills](https://github.com/mattpocock/skills): migrates test files from `as` type assertions to [shoehorn](https://github.com/total-typescript/shoehorn), which lets tests pass partial data while keeping TypeScript happy. [Skill](https://github.com/mattpocock/skills/blob/main/skills/misc/migrate-to-shoehorn/SKILL.md).

```bash
npx skills@latest add mattpocock/skills --skill migrate-to-shoehorn
```

### Frontend design

From [Anthropic's skills](https://github.com/anthropics/skills): steers your agent toward distinctive, intentional visual design when it builds or reshapes UI, instead of templated defaults. The Claude Code plugin already installs it as a dependency.

```bash
npx skills@latest add anthropics/skills --skill frontend-design
```

## Credits

Many of these skills started from ones I found around the web and reshaped to fit how I work. Most of them owe a lot to [Matt Pocock](https://github.com/mattpocock) and [his skills](https://github.com/mattpocock/skills). Thanks, Matt.

`bruce` is inspired by [Rodin](https://gist.github.com/bdebon/e22d0b728abc5f393227440907b334cf), the Socratic sparring partner by [Benjamin](https://github.com/bdebon). Thanks, Benjamin.

`deslop` is mostly a copy of [Cursor's skill](https://github.com/cursor/plugins) of the same name.
