# Principles for AI Use in Game Development

## Core Principle

**Every AI-generated artifact must leave you with arbitrary creative control.** You understand it, you can modify any part of it, and it warrants your genuine engagement.

## Application by Domain

### Code
Sufficient tooling exists, the responsibility is on the user. Don't commit code you don't understand.

**You ask AI to build a combat system and it uses an ECS architecture.** You've never worked with ECS. The code runs, tests pass. But when you want to add a status effect system, you don't know where it should live. Ask AI to explain ECS, walk through how the combat system uses it, and help you add the status effects yourself.

**You ask AI to generate pathfinding for your dungeon crawler and it implements A\*.** It works on your test maps, but enemies behave oddly on large open maps. Instead of asking AI to "fix it," ask it to explain how A* works, what the heuristic does, and why open maps are a problem. Now you can decide whether to tune the heuristic, switch to a navmesh, or accept the tradeoff.

**You ask AI to generate 50 enemy types for your roguelike.** You get 50 blocks of stats, abilities, and descriptions. Each one is technically readable, but by enemy #15 you're skimming. Instead, ask AI to help you design an enemy generation system — a set of axes (archetype, element, behavior pattern, stat scaling) with meaningful variation along each. You review the system once, understand it fully, and it produces enemies you can predict and tune.

### Visual Art
The artifact must be realistically editable by the user, and AI must be able to alter artifacts produced by the user. The format and workflow must support genuine round-tripping between human and AI.

Candidate workflow: pixel art with Aseprite as the editing hub. AI generates via Flux/SDXL LoRAs + palette quantization, human edits in Aseprite. Viability at different scales (32x32, 64x64, 128x128) and the sketch → ControlNet → cleanup loop need hands-on testing. Custom Aseprite ↔ AI tooling may be needed for proper round-tripping.

### Audio / Music
Same round-tripping requirement as visual art. MIDI is a promising working format — fully editable, AI can generate/modify it, and it aligns with existing piano/composition skills. Rendering MIDI to final audio (soundfonts, sample libraries, or AI-assisted) is a separate step. Specific tooling and workflows to be developed.
