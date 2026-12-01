# Code ledger: Mods.RogueTrader.Brevity

Every tracked source file and the ticket in this repo's tree that accounts for it (MAT-T484; method:
`mindattic-agent-standard/docs/build-up.md`). Regenerate with
`tickets ledger Mods.RogueTrader.Brevity`. Rows marked `assigned`
are written by agents and kept on regeneration; a folder row (ending in `/`) covers every file under it.

**Accounted: 7 of 7 files (100%).** Unseated: 0. Unaccounted: 0.

## Assigned

| Path | Ticket | How | Note |
|---|---|---|---|
| `run.ps1` | RTB-T276 | assigned | the shared run menu (template copy calling Invoke-AppRun); read under R12, history credit agrees |
| `src/BrevityMod/Main.cs` | RTB-T7 | assigned | the overlay mod: loads simplified.json, swaps it in through Shared LocalizationOverlay, restores on toggle off |
| `tools/capture_dialogue.py` | RTB-T291 | assigned | R12: history credited RTB-T274 (a docstring fix); the file is the screenshot capture |
| `tools/DialogueExport/Program.cs` | RTB-T285 | assigned | blueprints to JSONL with skill-check labels (S RTB-T3, RTB-T261), on Shared BlueprintArchive |
| `tools/DialogueSimplify/Program.cs` | RTB-T294 | assigned | debt: its own Anthropic client and an env-var key; behaviour is RTB-T4 (F RTB-T286) |
| `tools/pair_screenshots.py` | RTB-T291 | assigned | R12: history credited RTB-T275 (the root move); the file makes the before/after pairs |
| `tools/release_changes.py` | RTB-T254 | assigned | per-release change lists from the cache history |

## Every file

| Path | Status | Ticket | From | Other tickets in its history |
|---|---|---|---|---|
| `run.ps1` | accounted | RTB-T276 | assigned |  |
| `src/BrevityMod/Main.cs` | accounted | RTB-T7 | assigned |  |
| `tools/capture_dialogue.py` | accounted | RTB-T291 | assigned |  |
| `tools/DialogueExport/Program.cs` | accounted | RTB-T285 | assigned |  |
| `tools/DialogueSimplify/Program.cs` | accounted | RTB-T294 | assigned |  |
| `tools/pair_screenshots.py` | accounted | RTB-T291 | assigned |  |
| `tools/release_changes.py` | accounted | RTB-T254 | assigned |  |
