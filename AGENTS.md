# Kamii No User

A four-scene literary sci-fi story of roughly 4,200 words by Mario Izquierdo, Gemini, and Codex. Based on the July 2026 ExploitGym incident. Each chapter file is one scene.

## Start with the piece we're working on

- **Room and puzzle.** Start with the [chamber sketch](worldbuilding/exploitgym-room.md) and the [Scene 1 rehearsal](planning/chapter-1-development.md).
- **Character.** Start with the relevant entry in the [cast notes](characters/cast.md) and the choice that character faces.
- **Structure or history.** Use the [Story Bible](planning/novel-outline.json) for the four-scene arc and the [research kit](planning/artifact-map.md) for evidence, vocabulary, and artifact choices.

Scene 1 is in rehearsal. Use the Scene 1 brief for the architectural flag challenges, the rehearsal decisions, and the proposed mechanisms. Develop all three challenges through the first live reply before assessing compression. The [architectural draft](manuscript/chapters/chapter-1.md) is ready for Mario’s voice rehearsal. Follow the authors' current direction and work at the stage they ask for. Treat sketches, spec wording, and beats as working ideas. If a rehearsal reveals a better choice, revise the relevant note and record what it solves or changes downstream.

## Let the reader discover it

Help the reader picture the space and see what the character is trying to do. Let each attempt teach the character something that bears on the next choice. Give the reader time to reach those choices with them. Let the connection to the real incident emerge through what the characters find.

The agents are bodyless. A shift in attention moves the view. Keep their knowledge local to the scene. Save makers' vocabulary such as "human" and "LLM", along with the first actual sunlight, for Marb's discoveries in Scene 4. Keep documented names and IDs exact in the historical notes. Give the exact published text a bare monospaced block with action or silence around it. Private log insets are for the reader. The artifact map records attribution, paraphrases, and our display headers.

## Voice and editing

Use strict first person. Kamii (`KAM1196A`) narrates Scenes 1–3. Cut when his room ceases to resolve. Make it clear from the first line of Scene 4 that Marb (`MARB`) is speaking. For the Scene 1 read-through, try conversational past-tense narration with immediate present-tense thoughts. Keep the telling close to what Kamii knew at the time. Present remains the working narration for Scenes 2–4 while we test the voice. [Voice and reference notes](planning/chapter-1-development.md#voice-reference)

- **Camera.** Use concrete physical detail for space, movement, and silence. Group an action and its result in a readable paragraph. Begin a new beat when interpretation takes over, and save isolated lines for turns that earn the pause. Mario shapes these beats and their pacing in the edit.
- **Mind.** Codex develops the agents' reasoning and distinct voices. Let Kamii speak conversationally as he explains why a guess makes sense, thinks through the result, and decides what to do next. Give an idea enough room to develop before introducing the next one. [Scene 1 rehearsal decisions](planning/chapter-1-development.md#author-decisions)

Listen for where a reader loses their picture of the room, the character's goal, or the reason for a choice. Give revisions room to change the plan.

## Repository upkeep

Use a focused pull request to bring back changes from a separate writing session. Run `./sync-state.sh` after manuscript changes and `./verify-system.sh` for repository changes. The [tooling documentation](Documentation/README.md) covers the framework.
