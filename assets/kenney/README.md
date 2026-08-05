# Kenney assets (CC0)

Flat board-game art from [kenney.nl](https://kenney.nl), public domain (CC0).
Only the files actually used by the client live here; full source packs are
pulled on demand from the URLs below.

## In use
- `icons/` — 8 glyphs from **board-game-icons** (white masks, tinted at the use
  site by `icons.rs`): `dice_5`, `card`, `crown_b`, `award` (trophy), `chess_knight`
  (knight), `character` (meeple/player), `arrow_horizontal` (trade), `chess_rook`
  (city). The bespoke Catan resource/commodity/road/settlement glyphs stay
  procedural in `icons.rs`.
- `cursor.png` — **cursor-pack** `Outline/Double/pointer_a`, set as the OS cursor
  in `main.rs::set_cursor` (hotspot 18,12).

## Source packs (CC0) — pull when integrating
- board-game-icons: https://kenney.nl/assets/board-game-icons
- cursor-pack:       https://kenney.nl/assets/cursor-pack
- board-game-info:   https://kenney.nl/assets/board-game-info   (results/ladder badges — not yet wired)
- pirate-pack:       https://kenney.nl/assets/pirate-pack       (Seafarers ships/pirate — not yet wired)
- emotes-pack:       https://kenney.nl/assets/emotes-pack       (future in-game chat — not yet wired)
