---
name: explain-agent
description: Turn an agent built with edd-for-agents into one page a person can learn from — a single self-contained HTML document with the agent's specification read from the code (elements, observations, permission levels, tools per capability, the prompt, limits), what each capability did, quoted from its transcripts, and a 10–20 question quiz that asks the reader to predict the agent. Part of edd-for-agents; runs only when the user asks for it.
disable-model-invocation: true
---

# explain-agent

Turn an agent into a page a person can *learn* from: what the agent is, what it did, and a quiz. It is part of `edd-for-agents` and is made only when the user asks. Every time, the whole page is written anew.

Reading an agent's code explains little. The loop looks the same in every agent; the behaviour comes from what the agent sees, what it may do and what its prompt says, and it changes from run to run. So the page has three parts:

1. **What the agent is**: the specification, read from the code.
2. **What it did**: for each capability, one recorded run followed turn by turn.
3. **A quiz**, because a clear page *feels* like understanding even when it is not.

## Always

- **Read only.** Do not run the agent or its evals, and change nothing in the project. The two exceptions are the page under `explanations/` and its line in `.gitignore` ("Check, then save").
- **The code is the specification.** Tools, prompt, limits, trigger and memory are read in the code at one commit. `docs/edd/` says what was decided; where it differs from the code, write the difference in section 5. Do not smooth it over.
- **Quote, do not link.** `runs/` is outside Git and may be gone later. Copy the steps you show into the page word for word; shorten a long tool result and mark the cut.
- **Never invent a run.** Every turn shown comes from a transcript file, named above it with its commit. Where the model wrote no reason, the "Decided" cell is "—". Your own reading of why is marked as a guess.
- **One run is one sample.** Next to anything about behaviour, give the count from the results table (3/3, 2/3).
- **No secret values** in the page: a key or token in a transcript becomes `<redacted>`.
- **Ask nothing.** Write for the person who directed this agent's building and has not read the transcripts, and say so in the header.
- Write in the language the user writes in. Code, identifiers and paths stay as they are.

## Steps

1. **Pin.** Record `git rev-parse --short HEAD`, the branch and `git status --short`. The page describes that commit; say in the header whether uncommitted changes are included.
2. **Read the documents.** `docs/edd/00-agent.md` and every capability document: the kind (attached or standalone), the capability table, the tasks, the results tables and the notes.
3. **Read the specification in the code**: the loop and what ends a run; what a run is given and what it hands back; the model settings; the prompt and how observations are put in front of the model; every registered tool (parameters, what it returns, what it writes); the graders; for an attached agent also the trigger, the memory files and where a change lands.
4. **Sort the tools.** A tool belongs to the first capability whose transcripts call it. A later capability that calls it points back. A tool no transcript calls goes in the last table.
5. **Choose the runs.** For each capability: one passing run from the latest results row, on the task that shows the capability best. If a recorded run of the capability failed, in the latest row or an earlier one: that run, at the turn where it parts from the passing run, and the one change that fixed it, from the results table. If the failed transcript is gone, quote the capability document's note and say that it is the note. A capability with no transcript gets its task table and one line saying so.
6. **Write the page.**
   1. Copy `assets/template.html` (paths are relative to this file's folder). Keep its styles and quiz script exactly as they are. In the head fill only `{{LANG}}` and `{{SHORT_TITLE}}`, and drop the leading comment.
   2. Replace its whole `<main>…</main>` with the `<main>…</main>` of `assets/sections.html`, leaving out that file's comments.
   3. Replace every `{{PLACEHOLDER}}`. Delete a block that does not apply.
7. **Check, then save**, as the last section says.

## The page

Sections, in this order. `assets/sections.html` has the markup. The specification is always whole; if the user names capabilities, section 6 covers only those.

**Header.** The agent, repository and commit; a title that says what the agent does in the reader's terms; the kind; and one box: what was read where, what is not shown and why, and whether uncommitted changes are included.

Part 1, what the agent is:

1. **What this agent is.** One sentence in plain words, without identifiers. One figure of the structure: trigger → observation → model → action → environment, and back. Then what one run takes and what it hands back: a table with one row per field of the run's own input and output, as the code has it, without the parameters of the functions inside. Then the elements table, always these twelve rows: Goal, Brain (model), Observation, Planning / Reasoning, Action / Tools, Agent loop, Memory, Reflection, Evaluation, Guardrails, Trigger, Human-in-the-loop. Each row has this agent's value and where it is in the code. An element the agent does not have stays in the table as "none".
2. **What it sees.** A table of every source: what it gives, with a real value from a transcript, and whether it arrives raw or summarized.
3. **What it can do.** First the permission levels: what each of the four allows, which ones this agent has, which it must ask for, and where a change lands. A standalone agent has no levels: say instead what its tools may write. Then one tool table per capability: tool, takes, returns, changes, level. Last, the tools no capability called.
4. **The prompt.** As written, with its file and line. Mark the lines that steer behaviour and say what each does. A prompt longer than about 60 lines is cut to the parts that matter, with the cuts marked.
5. **What it must not do, and where it stops.** The "must not" lines of the capability documents, and what enforces each: the prompt, a tool's code, or nothing. The limits of one run. What it stops and asks before. Then where the documents and the code differ; if you looked and found nothing, say so in one line.

Part 2, what it did:

6. **What it did.** One short block per capability, with three things only: the task table (task, grader, count); one passing run as a turn table (turn, saw, decided, did) with the grader's verdict; and, if a run failed, the turn where it parted and the one change that fixed it, with the counts before and after. The full results table stays in the capability document.

Part 3:

7. **Check your understanding.** The quiz.

The figure is static inline SVG, and there are no interactive widgets. Take colors from the template's tokens, set inline (`style="fill:var(--card);stroke:var(--line)"`), never hard-coded hex.

### The quiz

- **10 questions.** Go beyond 10, up to 20, only when a capability, a level or a failed run would otherwise have no question.
- **Ask the reader to predict the agent**, not to recall a name. Good: "The color distribution is taken out of the observations. What does the agent do in turn 1?", "The agent reports 'fixed' and the count is still 14. Does the run pass?", "The threshold does not solve it and a tool's source must be edited. May the agent do that alone?" Bad: "What is the statistics tool called?"
- Spread them: at least two on what the agent sees, two on levels and tools, one on the prompt, one on a limit or a stop, one on a grader, and one for each failed run shown.
- Multiple choice, 3–4 options, exactly one right. Wrong options are plausible misreadings, never filler. Vary where the right one sits.
- Every question can be answered from the page alone, and has a short explanation with a link to the section to read again. Use the quiz markup of `assets/sections.html`; do not write quiz JavaScript.

## Check, then save

- Every tool registered in the code is described once: under a capability or in the last table.
- Every quoted turn is in the transcript file named above it, and every count matches the latest row of its capability document.
- The prompt and every code location are copied from the files at the pinned commit, not retyped.
- All twelve element rows are there.
- The quiz has 10–20 questions, and each `data-answer` is the option its explanation calls right.
- The page loads nothing from outside except the template's two font stylesheets, and holds no secret value.
- If you can render the page, look at it once: nothing runs off the page.

Save as `explanations/YYYY-MM-DD-explain-agent-<agent>.html` under the repository root (today's date; `<agent>` is a few English words). Never overwrite an earlier page: for a second page on the same day add `-2`. If `git check-ignore -q explanations/x` fails, add the line `/explanations/` to `.gitignore` and say that the line is not committed yet.

End the reply with these lines. The four-line report of `edd-for-agents` is not used here.

- **Page.** The path.
- **Not shown.** Capabilities or runs with no transcript, and anything you could not read.
- **Differences.** Where the documents and the code differ.
- **Next.** One candidate. Do not start it.
