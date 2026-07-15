**Pack created and maintained by vaproh** — https://github.com/vaproh

# MANUAL_DOWNLOADS.md — TACZ Tactical 1.20.1

These projects are part of the requested mod list but are **NOT bundled** in `tacz-tactical-1.20.1.mrpack`.
None of them are available on the Modrinth API/CDN (verified by direct API search — 0 results), so no
fabricated URL, hash, or version was created. Each is distributed through CurseForge (or mirrors). Add them
manually to your Prism Launcher instance after importing the .mrpack.

> General rule: CurseForge mods/maps are normally permitted in modpacks under CurseForge's Terms of Use.
> Where an author stated an explicit permission, it is noted. Always confirm on the project's own page.

---

## 1. TaCZ Sound Overhaul  (AUDIO)
- **Exact project name:** TACZ Sound Overhaul
- **Author / org:** Skeeder461
- **Official reference:** https://www.modpackindex.com/author/104905/skeeder461  (project listed under this author; distributed via CurseForge)
- **Platform:** CurseForge only — **not on Modrinth** (API search returned 0 hits).
- **What it is:** "A Mod that replaces the soft sounds of TACZ gun mod with much more realistic loud sounds." (Addons / Cosmetic)
- **Minecraft version:** 1.20.1 (TaCZ addon)
- **Loader:** Forge
- **Required dependencies:** TaCZ (Timeless and Classics Zero)
- **Installation directory:** Follow the CurseForge project page. It is distributed as a TaCZ sound addon — if it is a `.jar` place it in `mods/`; if it is a sound resource pack place it in `resourcepacks/` and enable it in-game. Confirm the exact type on the CurseForge download page.
- **Redistribution:** Assumed permitted for modpack inclusion under CurseForge terms; verify the project's own license/permissions note.
- **Reason excluded from .mrpack:** Not on Modrinth; no reliable CDN URL or hash obtainable without the CurseForge file. Not fabricated.

---

## 2. TaCZ Leaning  (CORE / TACZ)
- **Exact project name:** [TACZ] - Leaning
- **Author / org:** Nwkey (nwkeyy)
- **Official reference:** https://www.modpackindex.com/mod/86952/tacz-leaning  (CurseForge project)
- **Platform:** CurseForge only — **not on Modrinth** (API search "TaCZ Leaning" returned no Modrinth project; the only leaning-related Modrinth mod, `tactical-movement`, is a different, discontinued project and was NOT substituted).
- **What it is:** "Adds leaning mechanic to Timeless and Classic Guns mod. Also works in 3rd person." Bound to Q/E by default.
- **Minecraft version:** 1.20.1
- **Loader:** Forge
- **Required dependencies:** TaCZ (Timeless and Classics Zero)
- **Installation directory:** `mods/`
- **Redistribution:** Author explicitly states: *"Feel free to use this mod in modpacks, servers, and other projects (only on CurseForge tho)!"* — permitted.
- **Reason excluded from .mrpack:** Not on Modrinth; no reliable CDN URL or hash obtainable. Not fabricated. (Note: the similarly-named Modrinth mod `TACtical Movement` was deliberately NOT used as a substitute, to avoid silently swapping a different mod.)

---

## 3. Weapons and Tactics  (CORE / TACZ — Ready or Not pack)
- **Exact project name:** [TaCZ] Weapons and Tactics (Mod)
- **Author / org:** Scored_Cupid
- **CurseForge project ID:** 1411291
- **Official reference:** https://www.modpackindex.com/mod/93102/tacz-weapons-and-tactics-mod  (also indexed on ModDex)
- **Platform:** CurseForge only — **not on Modrinth** (API slug search returned no Modrinth project; CurseForge ID 1411291 confirms CurseForge distribution).
- **What it is:** A TaCZ gun/content pack adding Ready-or-Not-inspired firearms, attachments, and ammo ("the Mod-version", a `.jar`). The separate "Non Mod version" is a `.zip` resource-pack style pack (place in `resourcepacks/`).
- **Version:** WaT 0.3.2 (requires TaCZ 1.1.8)
- **Minecraft version:** 1.20.1
- **Loader:** Forge
- **Required dependencies:** TaCZ (Timeless and Classics Zero) 1.1.8+
- **Installation directory:** `mods/` (use the **Mod-version** `.jar`)
- **Redistribution:** Inclusion in modpacks is standard under CurseForge terms; author did not restrict.
- **Reason excluded from .mrpack:** Not on Modrinth; no reliable CDN URL or hash obtainable. Not fabricated.

---

## 4. Qiaosun's Shooting Range  (WORLD)
- **Exact project name:** Qiaosun's shooting range
- **Author / org:** Tmhgutsun
- **Official reference:** CurseForge (map); mirrored/verified via https://tlmods.org/ru/maps/qiaosuns-shooting-range/ and https://klauncher.gg/en/minecraft/maps/qiaosuns-shooting-range
- **Platform:** CurseForge only — **not on Modrinth** (it is a world/map, not a mod; API search returned 0 hits).
- **What it is:** A pre-built shooting-range map/world designed to test TaCZ weapons.
- **Version:** v1.0.1 hotfix (latest 1.20.1 build, ~14 MB)
- **Minecraft version:** 1.20.1
- **Loader:** Forge (world/map — loader-agnostic, but built for 1.20.1)
- **Required dependencies:** None beyond a 1.20.1 Forge instance with TaCZ installed.
- **Installation directory:** `saves/` — extract the downloaded archive's world folder into your instance's `saves/` directory, then select it from Singleplayer.
- **Redistribution:** Maps are generally redistributable; verify the CurseForge project's license.
- **Reason excluded from .mrpack:** It is a world/map, not a mod file, and is CurseForge-only with no reliable CDN URL/hash obtainable. Not fabricated.

---

## Items intentionally NOT included (per your instructions)
- **PlayerRevive** and its TaCZ compatibility addon — excluded by request.
- **Rain Footprint Particles** / any footprint equivalent — excluded by request.
- **TaCZ Default Gun Replacer** — excluded by request.
- **TACtical Movement** (`tactical-movement` on Modrinth) — deliberately NOT used as a stand-in for "TaCZ Leaning"; it is a different, discontinued mod.
