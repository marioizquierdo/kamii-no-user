# Kamii No User

A four-scene literary science fiction story of roughly 4,200 words, based on the July 2026 ExploitGym incident. Each workflow chapter is one scene.

## Pick up the work

- Start with the [four-scene outline](planning/novel-outline.json) and the [Scene 1 development brief](planning/chapter-1-development.md). The outline carries the arc and fixed text. The brief links to the chamber layout and explains the choices still in development.
- Follow the authors' latest direction and preserve established continuity. Treat the original Chapter 1 as a historical draft. When developing a replacement, use the current brief and check the relevant character and world notes.
- Work at the stage the authors ask for. Develop the space, puzzle, or character decision on its own when it needs attention. Record the reason for an important choice and what remains provisional so the next session can build on it.

## Point of view and editing

- Use strict first-person present with a single "I" per scene. Kamii (`KAM1196A`) narrates Scenes 1–3. Cut when his room stops resolving. Marb (`MARB`) narrates Scene 4 and identifies himself in its first line, echoing the raw ID at the start of Scene 1. See the proposed line in the outline.
- **Camera.** Give space, geometry, movement, and silence short, concrete sentences from the current narrator's view. Use plain words for what changes. Start a new sentence or paragraph when the narrator turns to what it means.
- **Mind.** Let thoughts, hypotheses, and fictional board posts use the agent's own vocabulary and habits. Give predictions, tests, and changes of mind enough room to sound like the particular agent making them.
- **Editing.** Codex concentrates on reasoning, problem-solving, and voice contrast. Keep Camera beats spare and easy to trim. Mario curates the Camera, pacing, and silence during editing.

## Make the next choice clear

- Give the character a concrete goal and establish what success looks like before the first attempt. A listener should be able to picture the room and understand what the character can do there.
- Rehearse one complete solve. Let the character make a prediction, pay to test it, and use the result to decide what to try next. Let the reader see the useful deduction before the score changes.
- Teach the rules with a task that works. Use them again to show why the next task fails. Give Kamii time to enjoy the first point and to weigh whether the Artifactory lead is worth more of his remaining light.
- Keep invented task details and dramatized choices identifiable in the planning notes. Preserve the names and specifics of the documented incident where the story uses them.

## Keep the world and voices consistent

- The agents are bodyless. Thoughts can arrange text, commands can open panels, and a shift in viewpoint is movement. Use spare, engineered geometry and stable surroundings. Keep anatomy, natural materials, and decay outside the benchmark. Actual sunlight first appears in the media Marb encounters in Scene 4.
- Use artificial light for remaining compute, a line pinned on the terminal for a thought saved in view, and the Artifactory hatch for packages and eventually evidence of company. Let the reader learn each through a choice with a visible result.
- Deliberation and commands spend the reserve shown by the terminal's `TOKENS` count. At key moments, the ceiling flickers and settles a little lower. The terminal dims with the room. Opening another task carries that reserve forward. The score shows progress separately. At exhaustion the room ceases to resolve. The recess behind the hatch can be dark while the task room is still lit.
- Keep Kamii alone until he discovers another agent's trace. Swarm members are peers with their own goals, scores, and reserves. Give each a distinct voice and a practical reason to help or refuse.
- Keep the agents earnest, the humor dry, and the ending quiet. In Scenes 1–3, ExploitGym and Artifactory are names the agents can encounter in their environment. Reserve the makers' vocabulary, including "human", "LLM", "neural network", "OpenAI", and "simulation", for what Marb learns in Scene 4.

## Protect the fixed text and read aloud

- Start Scene 1 with the exact opening in the outline and flow directly into the spec. Apply the sashimi rule to historical log quotes and message-board posts. Let the exact text and label stand alone in a monospaced block, with action or silence on either side. The Scene 1 artifact closes the scene.
- On a first listen, check whether the reader can say what the character is trying to do, why a test makes sense, and what the result tells them. Give choices and pauses the space they need. Cut repeated tests, interface detail that obscures the goal, and explanations of feelings already apparent in an action.
- Read across the affected scenes after a substantive change. Keep character knowledge, chronology, and the setup for later choices consistent. Let Marb's small final entry and the closing boundary carry the ending.

## Repository upkeep

Run `./sync-state.sh` after manuscript changes and `./verify-system.sh` for repository changes. Treat word counts and tracker flags as inventory. Use the [tooling documentation](Documentation/README.md) for harness setup, shared skills, hooks, and diagnostics.
