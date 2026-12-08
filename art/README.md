# Art

Pictures the game looks for here. Until a file exists, the game draws a plain stand-in.

| File | What | Size |
|---|---|---|
| `saloon.webp` | The lobby: the whole saloon, no characters, no lettering | 16:9, 1920×1080 |
| `host.png` | The Nibble who explains each place: whole body, transparent background | about 800 px tall |
| `card-back.png` | The back of a card | 5:7, 500×700 |

The prompts are in the NIbbles project doc `claude/nibble_poker_art_prompts.md`.
After `saloon.webp` changes, the tap boxes in `client/src/scenes.ts` need adjusting to it.
