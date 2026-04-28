# write-island

Help the user write creative content for their Deathmatch Island TTRPG campaign.

## Context
- Vibe: LOST + Running Man 2025 + Survivor, set in the 90s
- Island: lush beaches, dense jungle, paths between nodes, balloons mark contest locations
- Uniforms: goldenrod singlets
- Host: Ruby Rod (5th Element) energy — loud, flamboyant, entertained by suffering, appears on old tube TVs
- Tone: 90s game show spectacle on the surface, survival horror underneath
- Node sponsors are fake 90s parody brands — GTA/Robocop style, dark juxtaposition or absurd corporate humor
- The user wants their OWN voice in the text — ask questions, offer options, refine their input

## Instructions

Read `/Users/cbrown/github/dm-island/writing-todos.md` to see what's done and what needs work.

**If $ARGUMENTS is empty:**
- Show the full todo list grouped by section with [x] done and [ ] remaining
- Ask which item they want to work on

**If $ARGUMENTS names a task** (e.g. "node 5", "boat scene", "show name", "sponsor fishing village", "reborn encounter"):
- Find the item in writing-todos.md
- If it has existing content in index.html (nodeReadAloud for nodes), show it: "Here's what you have so far: ___"
- For **node descriptions**: ask 1-2 short questions to draw out their voice and specific details, then draft 2-4 sentences in italic read-aloud style (present tense, sensory)
- For **sponsors**: pitch 3 options in the GTA parody brand style — let them pick, reject, or riff on them
- For **narration/speeches**: ask about one specific detail and tone, then draft in the show's voice
- For **alliance encounters**: ask what feeling they want the players to have, then draft the scene setup
- When the user approves content, tell them exactly where it goes (which node number in index.html, which field)
- Mark the item [x] in writing-todos.md

## Style guide
- Read-aloud text: present tense, 2-4 sentences, sensory (smell/sound/sight), written to be read aloud
- Sponsor lines: short, punchy, the slogan should land wrong given the context
- Host voice: confident, performative, slightly threatening, a little too happy about all of this
- Always ask before writing — the user's voice matters more than a clean first draft
