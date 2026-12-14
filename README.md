# Scoville Handoff

When you need to move unfinished work to another chat, Scoville Handoff
gives you a single prompt to paste there. It tells the next agent what
you asked for, what you decided, where the work stopped and why.

Scoville measures chili heat. If you leave out what made the task tricky,
the next agent gets to find out the hard way.

## How it works

Ask for a handoff when you want one. A request for a summary, a full
context window or the end of a session won't trigger it.

The agent uses the conversation and the sources already named in it.
It doesn't do new research, edit files, run builds or start tests.
You get the state of the work at the point when you asked.

- The prompt preserves decisions, permissions and blockers.
- It marks missing information as `unknown` and replaces secrets with
  `[redacted]`.
- It ends with one to three next steps. The next agent has to check the
  current state before acting. The handoff grants no additional permissions.

## How to use

```text
Use Scoville Handoff to transfer this active task to a new session. Include the current repository state and verified evidence.
```

```text
Create a compact handoff for another agent. Preserve the objective, decisions, changed files, blockers and next action. Do not continue the work.
```

The prompt comes in the language you ask for, otherwise in the language of the
conversation. Paste it into the new session.

## Install

Works in Codex and Claude Code. It needs Python 3.11+ for its bundled helper, no
network and no subagents.

Use `gpt-6.2-sol` or Claude Opus 5.5 at medium reasoning effort or higher. Below
that, steps get skipped more often.

Ask your agent host:

```text
Install this Skill for all my projects from this exact package directory:
https://github.com/benjaminstelzer/scoville-handoff/tree/main/scoville-handoff
Preserve personal settings and unrelated Skills. Report the installed location
and whether the host discovers the Skill.
```

The host needs write access to its Skills directory. The
[Codex](https://learn.chatgpt.com/docs/build-skills) and
[Claude Code](https://code.claude.com/docs/en/skills) Skills guides say where
that is. This Skill works on its own. The other Scoville Skills are in the
[Scoville Suite](https://github.com/benjaminstelzer/scoville-suite).

## Background

A summary can tell you exactly what changed and still leave out the one
thing you need to know before continuing. Who owns the unfinished edits?
Is the next step waiting for a decision?

I tested one handoff task with 16 checkpoints. Without Handoff, no run met
all 16. With it, `gpt-6.1-sol` met all 16 in four out of four runs and
Claude Opus 5.5 in three out of three.

Read the [instructions the agent follows](https://github.com/benjaminstelzer/scoville-handoff/blob/main/scoville-handoff/SKILL.md).
Sources: its predecessor Compact Handoff `v1.0.0`,
[Microsoft SkillOpt](https://github.com/microsoft/SkillOpt),
[SkillReducer](https://arxiv.org/abs/2603.29919v2), the
[Agent Skills specification](https://agentskills.io/specification) and
[OWASP LLM06](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/).

## License

MIT. See [LICENSE](LICENSE).
