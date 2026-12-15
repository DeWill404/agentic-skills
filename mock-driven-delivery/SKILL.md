---
name: mock-driven-delivery
description: Use when a feature has a visual mock (HTML, image, Figma, sketch) and goes mock, design doc, review, implementation plan, review, implementation; when choosing which existing component draws a part of a mock; when a built screen differs from its mock; when an implementation drifted from an approved design; when running a plan non-stop and a component cannot draw what the mock shows.
---

# Mock-driven delivery

## Core principle

The mock is the visual spec, and the design doc is the behaviour spec. Every way the built screen can differ from the mock is a decision. The user makes it, once, before the plan is written. After that the design is frozen. A visible difference found later is a question for the user, never a ruling.

This skill wraps the superpowers flow and does not replace it:

- superpowers:brainstorming writes the design doc;
- superpowers:writing-plans writes the plan;
- superpowers:executing-plans or subagent-driven-development runs it;
- superpowers:requesting-code-review reviews it.

This skill adds the gates those skills lack: what to compare, when, and who decides. Project instructions (CLAUDE.md) still own the commands, the gates, commits, pushes and the screenshot folder. Where this skill names "the gallery", read the project's isolated component viewer (workbench, Storybook, Ladle).

## Phases and their outputs

| # | Phase | Output | Gate |
|---|-------|--------|------|
| 1 | Mapping | The mapping table | The user decides every row with a verdict other than "use" |
| 2 | Design review | Zero open items, then the design is frozen | The user approves |
| 3 | Plan | Each UI task names its mock frames, mapping rows and done check | The plan review checks that every row lands in a task |
| 4 | Run | One commit per task, a ledger, side-by-side pictures | Visible difference: stop and ask |
| 5 | Final verification | Code review, visual review, regression sweep, fix pass | Every difference fixed or decided by the user |
| 6 | Next plan | The next plan in the same project, checked against what was learned | No next plan: ask |

## 1. Mapping (before the design doc is final)

Cut the mock into every visible element: each header item, button, field, toggle, row part, mark, menu item, heading, tooltip and footer. Add every state: empty, loading, error, pending, disabled, hover, focus, dark theme, long text.

Find the nearest existing component for each region with parallel search agents, one region per agent. Each agent returns the component's path, the props it actually has (read from the code, never from memory), and a screenshot of its gallery case or live use. A name without the code read and the picture is not a finding.

Fill the table. Every column is required:

| Element | Mock crop | Nearest component (path) | Its picture | Differences, listed | Verdict | Decided by |
|---------|-----------|--------------------------|-------------|---------------------|---------|------------|

Exactly one verdict per row:

- **use**: the two pictures match. Nothing to decide.
- **extend**: name the new prop or variant. Other callers are unchanged when they leave it out.
- **new**: a new component, with its folder named.
- **change design**: the mock changes to fit the component.

Every row whose verdict is not **use** goes to the user, in one message, each with its two pictures and your recommendation. **change design** is never yours to pick. That includes a project rule like "app style over mock": it covers how a shared primitive is styled. It is not a reason to swap in a different control, move an element, or drop one. When such a rule applies, write the row as "recommend change design (rule: …)" and let the user confirm it.

Also list for the user, in the same message:

- every place the design doc's text and the mock disagree;
- every state with no mock frame.

## 2. Design review

The reviewer gets the mock, the mapping table and the design doc, and answers:

1. Does every visible element have a row, and every row a verdict decided by the user where one was needed?
2. Does every state have a frame or a decided answer?
3. Is every text and mock disagreement decided?
4. Is every visible string listed, word for word, so the build can be checked against it?

The review ends with zero open items. Then write "Design frozen" at the top of the design doc, with the date.

## 3. Plan

Each UI task carries three required fields beside the usual writing-plans fields:

- **Mock frames:** the frames it reproduces.
- **Mapping rows:** the rows it implements, with their verdicts.
- **Done check:** a side-by-side picture per state against its frame, at the same width, light and dark.

The plan review checks that every mapping row and every listed string lands in some task.

## 4. Run

The default run order, unless the user gives another:

1. Keep the machine awake for the run (caffeinate on macOS), and stop it at the end.
2. Per task:
   1. Read the task's brief.
   2. Build the gallery case first.
   3. Write the code, test first.
   4. Run the unit tests for the changed and affected files only, never the whole suite.
   5. Put the gallery picture beside the mock frame, then check live on real data beside the same frame.
   6. Commit.
3. Keep a progress ledger with a resume point, updated at every task boundary, so the run survives a lost context.
4. Do not stop between tasks to ask permission. Stop only for:
   - a visible difference;
   - design input;
   - a real blocker;
   - anything the project instructions say needs asking.

**A visible difference means stop and ask.** When the built screen differs from its frame in anything a user can see (placement, control type, colour, icon, wording, an element present or missing), stop. Send the two pictures, the difference and your recommendation. "Tests are green" and "not a blocker" do not apply here: the design is frozen, and only the user unfreezes it. Leave the task uncommitted, and write the open question and the resume point in the ledger.

While the question is open, the run continues: the next task whose mapping rows do not include the elements in question starts. The run stops only when every remaining task touches an open question.

If the difference comes from your own code, fix it without asking. Examples: a wrong token, a stray wrapper style, a prop you didn't pass. The frame is already decided. Ask only when what the mapping table chose cannot draw the frame.

Rulings are for what nobody sees: internal structure, names inside the code, test fixtures. Ledger them as superpowers says.

Before claiming that a component cannot do something, open its source and quote the line. "I believe it has no slot" has caused whole designs to drift.

## 5. Final verification

Run these in order:

1. **Code review:** a fresh reviewer, as superpowers:requesting-code-review.
2. **Visual review:** a fresh reviewer gets the mock and new live screenshots of every state and frame. It returns every difference, each graded by what a user would notice. The author does not grade their own pictures.
3. **Regression sweep:**
   - Render every gallery case on the branch and on the base commit, and compare. Each changed picture is either explained by a task or treated as a regression.
   - Rerun each earlier task's side-by-side check, because later tasks change shared components.
4. **One fix pass:** Critical and Important code findings, each test first. Each visual difference is fixed, or goes to the user as a question. A visual difference never goes in the report as a list item the user did not decide.
5. **The project's gates:** only with the user's yes, one at a time, as the project instructions say.

The final report contains:

- the verdict;
- what was verified, with numbers;
- the pictures folder;
- the differences the user decided, and how;
- the deferred minors;
- the internal rulings, each with its cost if wrong.

## 6. Next plan

Pick the next plan in the same project. Check it against everything this run learned: new props, changed components, decisions. Its mapping table is redone for any component this run changed. With no next plan in this project, ask.

## Rationalizations

| Thought | Reality |
|---------|---------|
| "Segmented does one-pressed, so it meets the spec" | It meets the behaviour, not the mock. A different control is a mapping verdict for the user. |
| "A pill component would be a second control for the same job" | Then the verdict is "extend" or "change design". The user picks, with both pictures. |
| "App style over mock settles it" | That rule styles a primitive. It does not swap, move or drop elements, and even then the user confirms it. |
| "Icons on every item are decoration" | The mock is the spec. If a project rule conflicts, that is a row for the user. |
| "I'll list it as a deliberate difference in the plan" | A difference the user did not decide is a secret decision written down. Ask. |
| "Not a blocker, the user said keep going" | Keep going means between tasks. A visible difference is design input, which the user named as a stop. |
| "I'll collect differences for the end" | By the end, a difference is cheaper to list than to build, so it ships. Ask when found. |
| "I believe the component lacks X" | Open it and quote the line. Beliefs from memory caused the drift. |
| "Three reviews passed, so it's final" | Those reviews checked the code, not the pictures. Only a mapping table with pictures makes it final. |
| "Tests are green, so the task is done" | The task is done when its picture matches its frame. |

## Red flags: stop

- Picking a component without its picture beside the mock crop.
- The words "functionally equivalent", "close enough", "app style wins" or "deliberate difference" about something a user can see.
- A ledger "Ruling:" about placement, colour, icon, wording or control type.
- A list of mock differences in a final report that the user never answered.
- Moving an element because its intended container lacks a slot.
