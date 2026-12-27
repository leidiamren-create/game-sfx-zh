---
name: game-sfx-library
description: Search and select licensed game sound effects for hits, footsteps, UI, pickups, retro and sci-fi using the local Game SFX ZH catalog and CLI. Use for asset integration; not for music or voice cloning.
---

Use the repo at GAME_SFX_ROOT (or find the nearest ancestor containing catalog.json). Run `python game-sfx-library/scripts/sfx.py search "打击碰撞 金属" --limit 6` from there. Match the sound to its moment in gameplay, not just its category. Tags were inferred from filenames, not verified by listening. Read the resulting path, source and license. Use `copy ID --into DIR` only after selecting a clip; the tool will not overwrite an existing different file. If assets are still archived, unzip the audio ZIP at the repository root first. Provide the selected IDs and any source credits the project keeps.

For Japanese voice or original game sound references, use `references` for source pages only. Never fetch or copy those references as audio, never assume commercial or redistribution rights, and do not send them to AI training. Use the CC0 catalog or a user-supplied authorized file for implementation.
