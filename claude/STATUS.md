# αphon RPG: status

Updated: 2026-12-22 (dates are UTC)

## Current state

Design stage. There is no game code yet. The repo holds the three original
αPhon prompts and their six-field syntax ([BYOA.md](../BYOA.md)).

**The idea (Rick):** one αPhon line generates a game. It is a randomly
generated action RPG with real graphics and movement, not a text adventure.

**Chosen:** a small app where code holds the game state and a model narrates,
rather than a single prompt pasted into a chat. Rick chose this "with a few
caveats and clarifications"; the graphics and movement goal came out of those.

**Discussed, not yet confirmed** (Claude's proposals, answering Rick's questions):

- The model works at the start of a run and at checkpoints. The game engine runs
  the real-time action without it.
- A catalog holds the map pieces, obstacles, items, enemies and NPCs. The model
  picks from it by tag, and the game checks each pick. Rick raised the catalog.
- For cohesion between maps, the run starts with a stored story outline, and a
  log of what the player did goes to the model at each checkpoint.
- Later: catalog entries define behavior, and themes are skins on top. Rick's
  long-term aim is a game customized by editing the prompt.

**Project review:** not done yet.

## Next step

Suggested, for Rick to confirm: define the first small version. That means one
αPhon line, one theme and one short run, with a list of the catalog entries it
needs.

## Open questions

1. Are the proposals above accepted as the design?
2. Which theme comes first: fantasy, cyberpunk or noir?
3. Cloud model or local model? Cloud tells stories better but costs per call and
   needs internet. Local is free per call and works offline.
4. What does it run on (browser, desktop, phone), and with which game engine?
5. Where does the art come from?

## Sessions

- [Procedural CYOA RPG core](https://claude.ai/code/session_01GMtVUmJ9bmKq6e6sr7seLb): the design conversation
- [Set up αphon RPG status file](https://claude.ai/code/session_01GMtVUnyG7P9zUjuWVXtfhJ): this file

## Timeline

- **2026-12-22:** Project created for this build. Design session moved into it. This file added.
- **2026-12-20:** Design conversation: app over prompt-only, action RPG, catalog, story cohesion, themes.
- **2026-05-12:** Narrative paths updated in BYOA.md.
- **2026-05-10:** Repo created with the README and the three prompts.
