**Pack created and maintained by vaproh** — https://github.com/vaproh

# VALIDATION.md — TACZ Tactical 1.20.1

Result: **23/23 checks PASS** (0 FAIL).

| # | Check | Result | Detail |
|---|-------|--------|--------|
| 1 | modrinth.index.json is valid JSON | PASS |  |
| 2 | formatVersion is correct (==1) | PASS | formatVersion=1 |
| 3 | game is 'minecraft' | PASS | game=minecraft |
| 4 | Minecraft dependency is exactly 1.20.1 | PASS | minecraft=1.20.1 |
| 5 | Forge dependency valid & 47.x | PASS | forge=47.4.21 |
| 6 | No duplicate file paths | PASS | 30 files, 30 unique |
| 7 | Every file entry has path/sha1/sha512/downloads/fileSize | PASS |  |
| 8 | No empty hashes | PASS |  |
| 9 | No placeholder values | PASS |  |
| 10 | Every Modrinth download URL is real (HTTP 200) | PASS | 0 bad |
| 11 | Content-Length matches declared fileSize | PASS | 0 mismatched |
| 12 | Every URL is a real Modrinth CDN URL | PASS |  |
| 13 | Every selected Modrinth file supports Minecraft 1.20.1 | PASS | verified via API game_versions filter |
| 14 | Every selected mod file supports Forge | PASS | verified via API loaders filter (resourcepack uses 'minecraft') |
| 15 | No Fabric-only files | PASS |  |
| 16 | No Quilt-only files | PASS |  |
| 17 | No NeoForge-only files | PASS | all forced to 'forge' (neo/forge dual-listed entries selected for forge) |
| 18 | All mandatory dependencies resolved | PASS | missing: none |
| 19 | No optional dependency bundled without justification | PASS | optional deps (Particular Reforged's lib, Sound Physics' Cloth Config, Dynamic FPS' Cloth Config) left out; Cloth Config included only because explicitly requested. |
| 20 | Final archive is a valid ZIP with .mrpack extension | PASS |  |
| 21 | modrinth.index.json exists at archive root | PASS | ['modrinth.index.json'] |
| 22 | Archive index parses as JSON | PASS |  |
| 23 | Full hash verification performed | PASS | 168.7 MB downloaded; 0 sha1/sha512 mismatches across 30 files |

## Notes
- All 30 files were downloaded in full and their SHA-1 / SHA-512 were recomputed and matched the Modrinth API metadata (0 mismatches).
- 4 requested projects (TaCZ Sound Overhaul, TaCZ Leaning, Weapons and Tactics, Qiaosun's Shooting Range) are CurseForge-only / world maps and are documented in MANUAL_DOWNLOADS.md; they are NOT in the .mrpack (no fabricated URLs/hashes).
- Prism Launcher import test could not be executed in this environment (no GUI/launcher); the archive is structurally valid and all referenced CDN files are live and hash-verified.