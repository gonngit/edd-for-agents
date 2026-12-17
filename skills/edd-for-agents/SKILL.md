---
name: edd-for-agents
description: Eval-driven development of LLM agents in plain Python, at prototype speed. Ask once with one table, build the skeleton (loop, saved transcripts, an eval script), then add one capability at a time (tasks first, three runs each, read the failed transcripts, change one thing, run again). Use it only when the user names edd-for-agents.
---

# edd-for-agents

An agent behaves differently from run to run, so one good run proves little. Here the evals come first, every task is run three times, and each change is one row in a results table. The skill is for research and prototypes: a skeleton that runs soon, then one capability at a time. This file is the whole skill, apart from `explain-agent/`, which is read only when the user asks for an explanation.

## Always

- **Evals first.** A capability's tasks and graders exist, and have been run once, before the prompt or code that should pass them.
- **Three runs, counts not words.** Run every task 3 times and report the count (2/3). Never say "it works" from one run.
- **Grade the outcome.** A grader checks with code what is true at the end: a file, a value, the pipeline's metric. What the agent says is not evidence. Use a model as grader only where code cannot decide, and mark that task "model-graded".
- **Check the grader once.** Before you trust a grader, run it on one outcome you know is right and one you know is wrong.
- **Read before you fix.** Open the transcript of every failed run and quote the step where it went wrong.
- **One change at a time.** Between two recorded runs change one thing: the prompt, a tool, an observation or the model.
- **Start simple.** Plain Python, no agent framework. One loop; no planner, no reflection step, no memory mechanism. Add one only when the results show the tasks are not solved without it. That is a change with its own row.
- **Do not ask about edge cases.** Start from two or three tasks. A case you find in a failed transcript becomes a new task.
- **Inputs and outputs are agreed.** What a run of the agent is given and hands back, and what each tool the agent calls takes and returns: show them as a table with your recommendation, and build after the answer. None of them goes under "Assumed".
- **Decision authority is agreed.** Who decides (agent, code or person), which actions are available, and under what conditions. Never put this under "Assumed". Get explicit user approval before expanding, restricting or transferring authority, even if the permission level and tool inputs and outputs stay the same. For example, a trigger approved to start the agent is not approval to hide a tool, block its execution or force an action based on that trigger.
- **Decide and go on.** Anything else the documents do not settle, you decide: write one line under "Assumed" in the agent document and continue. Ask only for a fact you cannot find out yourself.
- **Stop and ask** before these only: touching the production pipeline or its data; raising the permission level; changing decision authority; changing an agreed input or output, or adding a tool that was not agreed; sending data outside this machine (prompts or images to a hosted model count); pushing; deleting or overwriting a file you did not create.
- **The user decides.** When the user asks to skip or change something this file requires (tasks first, three runs, the commit before a run, grading with code, a table), do it. Say in one line what is lost, and mark the results it touches: "not graded", "no commit".
- **Not here:** calibrating a model grader against human labels, a held-out split of tasks, synthetic data, a review screen for transcripts, unit tests before code, a reviewer agent, approval rounds, a journal. Add one only when the user asks.

## Ask once

If the request does not say what the agent is for, ask that first and nothing else. If it is unclear whether the agent is attached to an existing pipeline or stands alone, ask that with it. For an attached agent, read the code it will touch before the table; do not map the rest.

Then ask one question: a table, one row per decision, each with your recommendation. The user says which rows to change. Leave out a row the request already answers. The answer is the approval: after it, stop only where "Stop and ask" says.

Rows for every agent:

- **Goal.** The problem, and one sentence that tells when a run succeeded.
- **Input and output.** What one run is given when it starts and what it hands back when it ends: the fields, and who or what reads them.
- **Decision authority.** Which choices the agent makes, which rules code enforces, and when a person must decide.
- **Capabilities.** The ones planned, in the order to build them.
- **Model.** Which one for development and tests (local or hosted), which one in the end, and which one grades where a model must. For a local model, its limits: context, images per call, GPU shared with other models.
- **Limits of one run.** The most turns and the most time. At the limit the agent stops and reports.
- **Records and commits.** Transcripts under `runs/` and explanation pages under `explanations/`, both listed in `.gitignore`. One commit before each recorded run, on the branch that is checked out (name it in the row), so that a results row names the code that ran. No branches: never create, switch or merge one. `git init` if the folder has no repository.

Rows that depend on the kind:

| Row | Attached to a pipeline | Standalone |
|---|---|---|
| Environment | Where it attaches, where its code lives, and the copy of the pipeline it runs against | A workspace of its own |
| Observation | What it can see: each source, what it gives, raw or summarized; which values exist and which must be added | The request and tool results |
| Action | What it may change, the highest level allowed, and where a change lands: a proposal, the copy, or production | Which tools it gets and what they may write |
| Trigger | What starts it: an event, a schedule, a request | The user's request; no row |
| Success | The pipeline's metric recovers and nothing else breaks | The requested result is right |
| Cases | Recorded failures that can be replayed, and cases where nothing is wrong | Tasks with expected results, to be written |
| Baseline | The pipeline without the agent, or a person's fix | The model without tools, or a person |
| Memory between runs | The record of normal state it compares against | None, unless the request needs it |

## Attached agents

- **Levels.** 1 change existing parameters; 2 choose or swap existing tools; 3 edit a tool's source; 4 create tools or retrain a model. A capability starts at the lowest level that could solve its tasks. Raise it only when the results show the tasks are not solved below it, and ask first.
- **The copy.** Runs go against the copy of the pipeline. Recommend "the copy" for where a change lands; production is changed by the user, or after asking.
- **The trigger is code.** The check that starts the agent is plain code, not the agent. Evaluate it on its own, by misses and false alarms on the recorded cases. The agent's tasks begin after it fired.
- **No recorded failure.** If nothing that went wrong was recorded, ask whether to make a case from a normal record, for example the same record with one value moved out of range. Make it only after a yes. Mark its task and its results column "synthetic", and replace it when a real failure is recorded. This is the one synthetic case you offer.
- **Memory is files.** Past state the agent can read, and a run record the code appends after each run: what started it, what it changed, the result. The agent gets no tool for saving notes until the results call for one.

## Documents

Two kinds, under `docs/edd/`, in the language the user writes in.

| Document | Place | Holds |
|---|---|---|
| Agent | `docs/edd/00-agent.md` | Purpose and kind. The answers to the table, one line each. The agent's input and output, field by field. The tool table: tool, takes, returns, changes. What the agent may do alone and what it must ask. Assumed: one line per decision you made without asking. The capability table: number, capability, status, and for an attached agent the level. |
| Capability | `docs/edd/NN-<name>.md` | The capability in one sentence. Tasks: for each, the case, what must be true afterwards, and the grader (code or model-graded). What the agent must not do. The pass bar. The results table. Notes: for each failure you read, the step that went wrong and what you changed. |

- Status is `not started`, `in progress`, `passed` or `accepted (2/3)`.
- A results row: date, commit, model, what changed, then one column per task with its count. The first row of a capability is the run before any work on it, marked "start". A baseline, when there is one, gets its own row above it.
- A transcript is one JSON Lines file per run: the task, the model and the commit, then every message, tool call and tool result in order, then the grader's verdict. A run never overwrites an earlier file: the file name carries the commit and the start time.

## Steps

1. **The skeleton, capability `01`.** The loop, which takes and hands back what was agreed; one trial tool; a transcript saved for every run; and one script that runs a capability's tasks 3 times, grades them and prints the results row. Prove it end to end with one trivial task that calls the trial tool. A real tool is built with its capability, after its row was agreed. Report and stop.
2. **One capability per request**, with the next number.
   1. Ask once, as a short table with your recommendations: a real situation it must handle (for an attached agent, which recorded cases); what is true afterwards when it worked; what it must not do; any decision authority not already agreed for this capability. Under it, the tool table: one row for each tool the capability adds or changes, with what the tool takes, what it returns and what it changes.
   2. Write the capability document with two or three tasks, and put the agreed decision authority and tool rows into the agent document. For an attached agent, one task has "change nothing" as the right answer. For each task ask yourself: could a person solve it from the listed observations alone? If not, the observations are what to fix.
   3. Write the tasks and graders and run them: the "start" row.
   4. Read the failed transcripts, make one change, commit, run, add the row. Repeat until every task is 3/3. After three changes in a row with no gain, stop and report what the transcripts show.
      - Before any change covered by "Stop and ask", show the current and proposed rule or row side by side, quote the transcript step that motivates it, and wait for explicit user approval before editing or testing the change. Record approved changes in the agent document.
      - Otherwise continue without asking. You may refine prompts, tool descriptions and internals within the agreed authority. A failed eval does not authorize changing who decides or what they can do.
   5. Below 3/3 at the end, show the counts; the user decides whether to accept them.
   6. When it passed or was accepted, run every earlier capability's tasks a single time each. This is a check, not a count, and the one place where one run is enough. A task that fails there is run 3 times, and its count reopens that capability: say so in the report.

If the loop stops with no gain, one run on a stronger model tells a task or observation problem from a limit of the model. If that model is hosted, the run sends data outside: ask.

## Explanation

Only when the user asks to have the agent explained: read `explain-agent/SKILL.md` in this skill's folder and follow it. Do not look for it in the skill list. It writes one page under `explanations/`: the specification read from the code, what each capability did, quoted from the transcripts, and a quiz. It runs nothing and changes nothing else. Never make one unasked.

## Report

End a reply that did work with these four lines. A line the harness requires goes before them. A reply that only asks ends with its question, without them.

- **Results.** The new rows, and for each failed run the quoted step where it went wrong. What you could not run, with the exact command.
- **Changed.** The one change behind each row, and the files.
- **Assumed.** The lines this step added under "Assumed".
- **Next.** One candidate. Do not start it.
