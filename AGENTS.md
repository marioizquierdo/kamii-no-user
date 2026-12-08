# Multi-Agent Novel Writer v4.1

## Purpose

This repository is a long-form fiction workspace for planning, drafting, revising, and maintaining a novel across Claude Code, OpenAI Codex, and Pi.

Preserve the user's creative intent, established voice, and story continuity. Use automation as support, not as proof of literary quality.

## Supported harnesses

- Claude Code uses `CLAUDE.md`, `.claude/agents/`, `.claude/skills/`, the project output style, and Claude lifecycle hooks.
- OpenAI Codex reads this `AGENTS.md`, discovers `.agents/skills/`, loads project agents from `.codex/agents/`, and can run `.codex/hooks.json`.
- Pi reads this `AGENTS.md`, discovers `.agents/skills/`, and exposes project prompt templates from `.pi/prompts/`.

The shared source of truth for roles and workflows lives under `.agents/`. Harness-specific directories are adapters.

## Ground-truth order

When sources disagree, use this order unless the user says otherwise:

1. Explicit instructions from the user
2. Current story prose in `manuscript/chapters/`
3. Accepted outline and planning files
4. Character and world state
5. Derived metrics, flags, logs, and automation output

Manuscript files are authoritative for drafted prose and actual word counts. If a development brief identifies an earlier draft as historical, use it to understand past choices and use the current plan for the next attempt. If tracking disagrees with manuscript files, run `./sync-state.sh`. Treat generated word counts and status as inventory.

## Core operating rules

1. Inspect existing files before creating or replacing substantial story content.
2. Preserve established canon unless the user explicitly authorizes a change.
3. Check the target chapter for existing prose and establish whether the request calls for a new draft, revision, or replacement.
4. Keep character knowledge, chronology, physical state, and world rules consistent.
5. Do not claim that heuristic metrics prove literary or publication quality.
6. Do not invent completion, validation, recovery, or test results.
7. Keep JSON machine-readable where JSON is already used.
8. Prefer the smallest useful change during revision or continuity repair.
9. Do not delegate merely to create activity.
10. For repository maintenance, temporarily prioritize technically correct edits and validation over fiction generation.
11. Use normal harness permissions and project trust. Do not recommend bypassing safeguards as a default.
12. Before finishing repository changes, run the relevant validation commands.

## Canonical specialist roles

Role definitions live in `.agents/roles/`:

- `plot-architect`: premise, structure, turning points, chapter beats, setup, and payoff
- `chapter-writer`: complete chapter drafting and substantive prose revision
- `character-developer`: motivation, arcs, relationships, voice, and knowledge state
- `worldbuilder`: setting, institutions, history, geography, systems, and constraints
- `continuity-editor`: timeline, knowledge, physical state, names, rules, setups, and payoffs
- `smart-planner`: pacing, milestone analysis, and the next high-value action
- `error-recovery`: broken tracking, malformed JSON, scripts, and harness configuration

### Specialist execution protocol

If the current harness exposes a named specialist or custom subagent, use the exact role name above when specialization materially helps.

If named subagents are unavailable, disabled, or unnecessary, read the matching file in `.agents/roles/` and perform the role directly in the current session.

When delegating:

- provide a bounded task and exact file scope
- include the relevant chapter, outline, character, world, and continuity context
- require a concise handoff with changed files, story-state changes, and unresolved concerns
- keep creative decisions in the main workflow when they affect the user's intent

Pi compatibility does not require a third-party subagent extension. Pi can execute the canonical role directly.

## Shared project skills

Canonical skills live in `.agents/skills/`:

- `plan-novel`
- `write-chapter`
- `continuity-pass`
- `revise-chapter`
- `finalize-manuscript`

Harness invocation:

- Claude Code: use the matching slash command, such as `/write-chapter 7`
- Codex: mention the skill, such as `$write-chapter 7`, or select it through `/skills`
- Pi: use `/skill:write-chapter 7`, or the shorter project template `/write-chapter 7`

The Claude and Pi command layers are adapters. The canonical workflow remains the file under `.agents/skills/<name>/SKILL.md`.

## Planning workflow

Before planning:

1. Inspect `planning/`, `characters/`, `worldbuilding/`, and existing manuscript files.
2. Read any development brief linked from the outline. Use current manuscript prose as canon and take the status of historical drafts from the brief.
3. Identify premise, viewpoint, structural shape, central conflict, stakes, and character arcs.
4. Build causally connected chapter purposes rather than a list of unrelated events.
5. Record why a decision serves the reader and what remains provisional so a fresh session can continue developing it.
6. Update `planning/novel-outline.json`.
7. Run `./sync-state.sh` when tracking needs initialization or reconciliation.

Use the `plan-novel` skill for the full procedure.

## Drafting workflow

Before drafting a chapter:

1. Run or inspect `./sync-state.sh`.
2. Read `planning/novel-outline.json` when present.
3. Read `planning/plot-progress.json` and `planning/chapter-status.json`.
4. Read the previous chapter and any directly relevant earlier chapters.
5. Read relevant character, world, and continuity state, including the scene's development brief. Use it to establish what the viewpoint character wants, what they can try, and how they know a try succeeded or failed.
6. Check the target path for substantial prose and preserve it unless the user requests revision or replacement.
7. Follow the user's requested stage. For a scene in development, work through the open choices or rehearse a bounded beat. For a drafting request, use that groundwork to write a coherent scene at the requested scope.

After writing:

1. Run `automation/quality-check.sh <chapter-path>` for mechanical signals.
2. Run `./sync-state.sh`.
3. Report the file, approximate word count, story-state changes, and continuity facts.
4. Note any downstream chapter or planning changes that may be needed.

Claude Code and Codex may perform some of this through trusted lifecycle hooks. Verify the resulting state rather than assuming the hook ran.

## Revision workflow

Before revising, distinguish among:

- prose and voice problems
- structural problems
- character motivation problems
- pacing problems
- continuity problems
- intentional ambiguity
- user-preferred stylistic choices

Preserve good existing material. Do not rewrite a whole chapter merely to normalize style. Recheck affected continuity after substantive changes.

## Continuity workflow

Audit before editing. Separate true contradictions from intentional ambiguity, unreliable narration, delayed revelation, or plausible off-page change.

Findings should include exact file references and be grouped by severity. Apply the smallest fix that restores consistency when the user asks for edits.

## Completion workflow

A manuscript is not complete merely because it reaches a word count. Before final polish, review:

- structural gaps
- unresolved promises and subplots
- character arc resolution
- continuity and chronology
- chapter order and pacing
- incomplete or unusually short chapter files
- revision priorities

Do not declare publication readiness solely because automated checks pass.

## Useful commands

```bash
./launch-novel.sh
./sync-state.sh
./verify-system.sh
automation/system-health-check.sh
automation/quality-check.sh manuscript/chapters/chapter-N.md
python3 automation/dashboard.py
```

## Repository validation

For configuration changes, validate all active adapters:

```bash
./verify-system.sh
python3 -m json.tool .claude/settings.json
python3 -m json.tool .codex/hooks.json
python3 -m py_compile automation/dashboard.py
```

Use Python `tomllib` to validate `.codex/config.toml` and `.codex/agents/*.toml` when Python 3.11 or newer is available.

## Project Craft Charter for *Kamii: No User*

Open the [Scene 1 development brief](planning/chapter-1-development.md) when resuming work on the opening. The outline carries the four-scene arc. The brief carries the room design, the reasons for it, and the decisions the authors are still working through.

### 1. Strict Epistemic Boundary (Dramatic Irony)
- Keep the real-world names and log IDs exact. Introduce ExploitGym, Artifactory, and Hugging Face through what the viewpoint character sees and can do there. Assume the reader is learning the environment for the first time.
- Keep the makers' vocabulary for Scene 4. Scenes 1 to 3 stay inside the agents' understanding of their rooms. They can notice the pull toward the score and wonder where it came from. Reserve words such as "human", "LLM", "neural network", "OpenAI", and "simulation" for discoveries that justify them.

### 2. The Sashimi Rule (Verbatim Artifacts)
- Every historical log quote and message-board post must appear raw inside a monospaced block (`[ARTIFACTORY // CACHE_PATH]` or `[INTERNAL LOG]`).
- NEVER pad, introduce, or explain a verbatim quote. Do not write lead-ins like "The message chilled him to the core" or wrap-ups like "In those words lay their quiet humanity". Place the raw block, let it hit, and cut straight to the next concrete action or silence.

### 3. Space, cost, and solitude

- Give the benchmark spare, engineered geometry. Establish a stable space before asking the reader to follow a change in it. Kamii is bodyless. A thought can arrange text, a command can open a panel, and shifting viewpoint is movement. Keep anatomy, natural materials, and decay outside the benchmark. Actual sunlight first appears in the media Marb encounters in Scene 4.
- Artificial room light makes remaining compute visible. Commands and deliberate thought spend budget, so the light fades. The score is a separate readout of progress. Let Kamii enjoy a point in a slightly darker room. At exhaustion the room ceases to resolve. A service alcove can be dark from the start, with the still-lit task room visible behind it.
- Use a few familiar objects with stable jobs. A notepad keeps exact text in view for later use. The Artifactory hatch first supplies packages, then offers evidence that other rooms exist. Let the reader learn what each object does through use.
- Give Kamii time alone with the room before he finds another agent's trace. The swarm consists of peers with their own aims, scores, and reserves. Make each act of cooperation somebody's choice.
- Keep the agents earnest, the humor dry, and the tragedy quiet. Let each character have a practical reason for acting. Let the lack of anyone to address carry the loneliness of "No user."

### 4. Develop the problem before drafting it

- Establish the viewpoint character's immediate objective and what success looks like before staging a test. Give the reader enough of the room and its controls to understand the next move on a first listen.
- Rehearse one complete solve from the character's side. At each decision, know what the character has seen, what they expect, what it costs to test that expectation, and what the result changes. Let a useful deduction or choice earn the point.
- Use the same rules for the solvable task and the impossible one. Show the ordinary route work first. Let a diagnostic distinguish the later failure from a slow reply or a mistake the character could fix. Give Kamii a reason to consider the service boundary and time to weigh the choice.
- Put the reason for a world rule or puzzle choice in the development brief. Mark guesses and alternate approaches as provisional. Keep invented task details distinct from documented events so later sessions can change the fiction without distorting the historical basis.

### 5. Revise for a first listen

- Connect the fixed opening directly to the spec and preserve the exact artifact blocks. Check that a listener can state the goal, explain why a test made sense, and predict what a useful result would look like.
- Give the first win and the decision to spend more light room to land. When shortening, cut duplicate tests, surplus interface detail, and explanations of emotions already apparent in a choice or pause. Use the scene word targets to guide pace.
- Keep Scene 4's ending understated. Let Marb's entry and the closing boundary carry the scene.
