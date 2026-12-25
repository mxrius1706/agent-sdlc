---
name: planning
description: "Write the implementation plan for one build phase in plan mode and get it released before anything is touched. Use before starting a phase or any non-trivial work, when asked how something should be built, or when work spans more than one session."
---

# Planning

The plan is written before the branch exists.

The roadmap's phase entry says the intent; it deliberately does not say the way. If the way is not settled beforehand, it gets settled during the build, one decision at a time, where changing them is most expensive. Plan mode forces reading and asking first.

One plan, one phase, one branch, one review. **A phase needing more than about three sub-plans was cut too large:** split the phase rather than fraying the plan.

## Phase 0: Plan mode, and read

Enter plan mode before anything else. In it, nothing is written except the plan file, not even the branch; the roadmap changes only after the release.

Read, in this order:

- **The roadmap's entry for this phase**: what it starts after, its goal, its content, its gate. Not the other phases.
- **The specs it names** in its spec sources. All of them, fully.
- **The product definition**, the parts the specs cite.
- **The project's own rules**: the root instructions, the area instructions for the directories this touches, the path rules that will match.
- **The current code** in the affected areas. What is there, what already does part of this, what is being replaced.

**Check for an existing plan first.** If one exists for this phase, continue it; two plan files for one phase is the same defect as two roadmaps.

**Close phase 0 with the depth.** Count the areas touched, the spec sources, the gate points and the files, and note the flags that apply (`schema`, `exclusive`, `security`, `dependency`, `nopattern`). Run `python3 -I <skill-dir>/scripts/plan-check.py depth --areas N --spec-sources N --gate-points N --files N [--flag <name> ...]` and put the answer to the user: the depth the script names (`mini`, `standard`, `voll`), with its reasons. The user confirms the depth. The project's own limits come from row `planning` / `plan limits` of the root CLAUDE.md section `Project references`; pass them as `--limits k=v,...`. The rule lives in the script; this text does not repeat it.

## Phase 1: The plan file

`.claude/plans/<phase>-<slug>.md`, named after the branch so the two are obviously one thing.

Sections, all of them mandatory:

**Context.** Why this is being built, which part of the product definition it serves, what came before it. A plan whose context cannot name a spec or a phase is planning something nobody asked for.

**Goal.** What is true afterwards that is not true now. One paragraph, in terms someone can check.

**Decisions.** A table: question, chosen answer, reason. Filled during the grilling in phase 2 and appended to during the build. **A decision goes into the plan the moment it is taken**, with its reason: a decision recorded later is a reconstruction, and the reason is what gets lost first.

**Critical files.** Which files change and how. A wrong assumption from the reading in phase 0 becomes visible here before it costs anything.

**Tasks.** A table, one row per step, each small enough to be finished and checked. Each task gets a short id (`a1`, `a2`, ...) so commits and findings can name it. Columns: `Id`, `Block`, `Task`, `Test target (seam)`, `Requirements`. The test target is the public interface the task is tested at, in backticks, with the case. A task without behaviour (pure text) carries `n/a: text`. Requirements are the spec ids (`REQ-`, `SEC-`, `CON-`, `GUD-`, `PAT-`, `AC-` plus number) the task serves; where ids repeat across specs, name the spec (`<spec> REQ-014`).

**Order.** The sequence of the tasks by id, with the reason wherever it is not obvious.

**Blocks.** A table, one row per block. Columns: `Block`, `Tasks`, `Files`, `Wave`, `Exclusive` (`yes` or `no`). Paths are comma separated; a directory covers everything below it. The unit `execute-plan` builds: a group of **three to six tasks** that share an area of the code or build on each other, run in one worktree by one implementer and checked by one review. Each block gets an id (`b1`, `b2`, ...), its task ids and its file area. Cut blocks along the code, not along the roadmap's bullet points: tasks that touch the same files belong together, because splitting them only creates rebases between siblings. A block of one task is allowed only when the task is exclusive (schema, compose, running stack) or genuinely stands alone. Every hand-off costs minutes, so twenty single tasks are the slow plan and five blocks the fast one.

**Waves.** The `Wave` column of the blocks table says which blocks may run at the same time. `execute-plan` runs up to **three** blocks of a wave in parallel, so the plan says where that is safe. Blocks in one wave have **disjoint** file areas and touch neither the schema, nor the compose files, nor anything that needs the running dev stack (database, dev server, a manual pass through the interface), nor the paths in row `planning` / `exclusive areas` of the root CLAUDE.md section `Project references` (no row: the general rule alone). Anything of that kind is marked **exclusive** and forms a wave of its own; keep exclusive blocks small (the migration alone, not the migration plus the features on top). In this section list the waves in order, each with its block ids and one line on why the file areas do not overlap. Aim for few waves: three or four is normal, ten is a sign the blocks are too small. When in doubt about an overlap, put the block in the next wave rather than shrinking it.

**Tests.** One test case per requirement, with its expectation, including the failure cases. Each test target names the **seam** (public interface) it is tested at, with one line on what a test there catches and what it misses. Releasing the plan releases the seams. What is mandatory follows the root section `Testing requirements`.

**Verification.** The commands that have to come back clean, with what clean means. The project's standard commands (type check, full suite, migration, code generation) come from row `planning` / `verification`; no row: take them from the project's scripts and recommend the row.

**Out of scope.** Mandatory and never empty. It stops adjacent work from drifting in, and it is the section people leave out because it feels like it says nothing.

## Phase 2: Grill the plan

Invoke `grill-me` on every open decision in it. One round at a time, each question with a recommendation. Write each resolved decision into the plan as it is resolved.

The questions worth asking are the ones the specs left open on purpose, plus the ones nobody noticed were open: the failure path, what is done with existing data, what is deliberately not migrated, what gets built provisionally and thrown away.

Where a spec does not answer something it should, that is a finding about the spec. Note it and leave the decision to the spec's owner.

## Phase 3: Point the roadmap at it

The phase entry in the roadmap gets a line naming the plan file and its status. No plan file without an entry, or there are two truths about the same phase.

Plan status: `⬜` planned · `🔄` in progress · `🔍` code done, review open · `✅` code and review green · `❌` blocked, with the reason written down.

## Phase 4: Release

Put the plan to the user. Before doing so, check it yourself:

- Every goal traces to a spec or the phase entry.
- Out of scope covers the neighbouring work that could drift in.
- The phase's gate items appear in verification.
- The failure cases are in the tests, not only the happy path, and every test target names its seam.
- Nothing in it decides something a spec left open without saying so.

Then run the mechanical checks, with the depth the user confirmed:

```
python3 -I <skill-dir>/scripts/plan-check.py lint <plan> --depth <depth> --specs <spec-folder>
python3 -I <skill-dir>/scripts/plan-check.py stage <plan> --depth <depth> [--limits k=v,...]
```

Every `lint` finding goes back into the plan. After at most **two** such returns, the findings that remain go to the user. The `stage` answer (`S`, `M`, `L`) is written into the plan, and the user confirms it at the release together with the plan. `execute-plan` reads it from there.

Then wait. **Building starts after the release, not before.** This is the easiest point of the skill to erode, because the plan usually looks obviously right to the person who just wrote it.

## During the build

The plan stays as released except for decisions, which go in as they are taken. If the way itself turns out wrong, that is a conversation with the user, not a quiet edit.

## When the phase is done

Set the plan status, run the gate and the review per the ritual in `plan-build`, and only then mark it green.

## What this is not

**Not a protocol.** The plan says what will be done and why, not what was done.

**Not a second spec.** Where the plan starts describing behaviour the specs should own, the spec is missing. Write the spec.
