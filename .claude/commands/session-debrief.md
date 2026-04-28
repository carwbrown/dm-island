# session-debrief

Update living campaign documents after a Deathmatch Island play session.

## Instructions

Read `/Users/cbrown/github/dm-island/writing-todos.md` for current state of the docs.
Read `/Users/cbrown/github/dm-island/index.html` for current node descriptions, production bible, and session log.

**If $ARGUMENTS is empty:**
- Check if there's content in the session log field (state.sessionLog in index.html)
- If yes, use that as the notes
- If no, ask the user to paste their session notes

**From the notes, identify:**
- Nodes that changed state (burned, claimed, cleared, looted, damaged, bodies left behind)
- NPC status changes (killed, allied, betrayed, shifted allegiance, revealed info)
- Competitor status (injuries marked, deaths, follower count changes, trust formed or broken)
- New sensory details that should enrich a node's read-aloud (a fire scar, a new smell, something left behind)
- Open questions from writing-todos.md that got answered in play

**For each change found, present it clearly:**
> "I see [X happened at/to Y]. The current read-aloud for Node 7 says: ___ — want to add a line reflecting this?"

Only make changes the user explicitly confirms. For each confirmed change:
- Update the relevant nodeReadAloud block in index.html
- Update NPC/alliance notes in the Production Bible section if relevant
- Mark any answered open questions [x] in writing-todos.md

## Goal
Keep the island feeling alive. Small details from play should bleed into the read-aloud descriptions so returning to a node feels different. A node the players burned should smell like ash. A node where an NPC died should feel emptier. The world should remember what happened.
