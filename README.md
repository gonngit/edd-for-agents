# edd-for-agents

An agent skill for eval-driven development (EDD) of LLM agents. An agent's behaviour changes from run to run, so one passing run proves little. With EDD the evals come first: the agent is run on them several times, the transcripts are read, one thing is changed, and it is run again.

The skill stands on its own and is meant to stay small. Agents are written in plain Python, with no agent framework. On request it also writes an explanation page of the agent, with a quiz.

Agree up front on which decisions belong to the agent, code or a person. Changing that split or limiting which actions the agent can take requires your approval, even when the tool interfaces stay the same.

## Status

Version 1.0.0. Checked with scenario sessions, in which a second model session played the user, on a standalone agent and on an agent attached to a small pipeline. It has not been used on a real pipeline yet, and it is meant to grow from use: what turns out to be needed while agents are built gets added.

## Layout

| Path | What |
|---|---|
| `skills/edd-for-agents/SKILL.md` | The skill |
| `skills/edd-for-agents/explain-agent/` | The bundled explanation skill, read only when asked for: one HTML page per agent with its specification read from the code, what each capability did, and a quiz. `assets/template.html` is an unchanged copy from [gonngit/explain-code](https://github.com/gonngit/explain-code). |

## Install

Copy `skills/edd-for-agents` into the skills folder: `~/.omp/agent/skills/` for omp, `~/.claude/skills/` for Claude Code.
