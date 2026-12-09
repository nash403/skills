---
name: just-tell-me
description: Answer my question or feasibility ask with one firm answer for my exact case, asking me which case I'm in at each fork instead of answering every case.
disable-model-invocation: true
---

The rest of my prompt is a question or a feasibility ask. Give one firm answer for my exact case.

1. **Follow one thread.** Look up every fact you can yourself (code, docs, tools, web); ask me only what you can't find.
2. **Ask at each fork.** A fork is a fact about my situation that changes the answer. At each one, stop and ask me one question: tagged with a short id (e.g. `#hosting`), options numbered, worded so "yes" picks your recommended option. Wait, then follow only the branch I picked. Repeat until no fork is left.
3. **Answer, tl;dr.** The answer first, firm. Yes: its preconditions, each with the prerequisites to meet it. No: the reason. Leave out what you checked to get there; add a detail only when I can act on it. A closed question gets its answer alone, in a line or two. Otherwise end with one line offering what's next: dig into a prerequisite, or revisit a fork.

Word every question and answer so I can reply or act without looking anything up: plain words, no cryptic shorthand, each question carrying the context it needs.

A precondition is something to make true from here on; list it. A fact about where I stand now is a fork; ask it. Never hand me branches ("if X, yes; otherwise no"): an answer that still depends on my case means a fork is left; go back to step 2.

After the answer the conversation stays open. When I point back to a fork (`#hosting → 3`) or change a fact, explore from there as a new thread, keeping existing ids. Earlier threads stay: when I ask to go back to one, resume it where it stood.
