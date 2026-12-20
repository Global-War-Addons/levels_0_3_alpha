# Locations 0.3-Alpha (location pack `levels_0_3_alpha`)

A location pack for GlobalWar. It replaces the game world with the world of 0.3-Alpha: 42 levels, its own
`all.spawn` with the embedded game graph and its own simulation. The pack is a `type = location` addon, a provider
of the `world` slot: its `gamedata\` is mounted only while the pack is active. The base world stays untouched.

## Levels

aver, factory, fake_start, forgotten, hiding_road, jupiter, jupiter_underground, k00_marsh, k01_darkscape,
k03_atp, l01_escape, l02_garbage, l03_agroprom, l03u_agr_underground, l04_darkvalley, l04u_labx18, l07_military,
l08_yantar, l08u_brainlab, l09_deadcity, l10_limansk, l10_radar, l10_red_forest, l10u_bunker, l11_hospital,
l11_pripyat, l12_stancia, l12_stancia_2, l12u_control_monolith, l12u_sarcofag, l13_generators, l13u_warlab,
l2_9, labx27, labx8, predban, pripyat, puzir, rostok, village, y04_pole, zaton.

## Installation

The pack installs like any addon: the folder with `addon.ltx` into `GlobalWar\addons\`. For development the
folder can be attached in place with the `-addon_dir` key (the engine looks for addons one level deep):

```bat
xrEngine.exe -addon_dir "E:\games\stalker\stalker_utils\GlobalWar_addons\addons_level_packs_gwd" -level_pack levels_0_3_alpha
```

The JSGME layout (`MODS\...`, `Инструкция.txt`, `dep_lists_v2`) is no longer used: it was moved out of the addon
folder into `E:\games\stalker\stalker_utils\GlobalWar_addons\0.3-Alpha-levels_jsgme_old\`.

## Enabling the pack

- Launch key `-level_pack levels_0_3_alpha` (or `-slot world=levels_0_3_alpha`).
- From the main menu, without a game: console `level_pack_switch levels_0_3_alpha`. The choice is saved in
  `g_level_pack` (`appdata\user.ltx`).
- To return the game world: `slot_select world core`.
- Check: the console `level_pack_list` must show `(active) 'levels_0_3_alpha' 0.1.0, save_compat 1`.

## Layout

```
0.3-Alpha-levels\
  addon.ltx                   manifest: [addon] + [location] (save_compat, name, description)
  README.md                   this file in Russian
  README.EN.md                this file
  README_PACK_NOTES.md        notes about building the pack: what was checked, what is left
  catalog\                    the card in the addon catalog (not a part of the game package)
  .github\, bump.sh           release publishing (the catalog workflows) and the push script
  gamedata\                   the whole world of the pack; mounted only while the pack is active
    spawns\all.spawn          the 0.3-Alpha spawn with the embedded graph (42 levels)
    levels\<level>\           the levels (git submodules)
    configs\...               the world configs of the pack
    scripts\gw_location_pack_data.script   the level and smart terrain tables of the pack
    meshes\, textures\        models and textures of the levels (textures is a git submodule)
```

`gamedata\` is a git repository with submodules (`gitlab.com:great-war/level_packs/0.3-alpha_levels`). The engine
does not mount the `.git` service files: they have the "hidden" attribute.

## What the pack contains by the specification

| File (from `gamedata\configs\`) | State |
|---|---|
| `spawns\all.spawn` (from `gamedata\`) | present, the graph is embedded |
| spawn object sections | all 260 spawn sections are found in the configs of the base and the pack |
| `misc\simulation_objects_props.ltx`, `misc\smart_terrain_masks.ltx` | present, they cover all 716 smart terrains of the spawn |
| `misc\simulations\default_custom.ltx`, `misc\simulation_objects_props_custom.ltx`, `creatures\game_relations_custom.ltx` | present; the last two are empty |
| `game_maps_single.ltx` | present, 42 levels |
| `misc\simulations\*.ltx` | present |
| `plugins\new_game_start_locations\*.ltx` | present, all 46 base files |
| `misc\level_pack\level_links.ltx` | present, the links from `sim_tables.level_links` of 0.3-Alpha |
| `scripts\gw_location_pack_data.script` (from `gamedata\`) | present, the level link loader as in the base |
| `misc\smart_names.ltx` | present |
| `misc\surge_manager.ltx`, `sr_teleport_sections.ltx` | present |
| `text\<language>\` — the name of the pack, levels, smart terrains | present, rus and eng |

## Publishing the commits

The pack is several repositories: the levels and `textures` (`gamedata\levels\*`, `gamedata\textures`, GitLab
`great-war/level_packs/0.3-alpha_levels`), `gamedata` (GitLab) and the root of the pack (`addon.ltx`, `catalog\`,
`.github\`, GitHub `Global-War-Addons/levels_0_3_alpha`). Sending the commits of all of them at once (Windows: Git
Bash):

```bash
bash .github/push.sh           # submodules -> gamedata -> root (the root goes without submodules)
bash .github/push.sh --check   # only check what is already pushed and what is left
```

## Saves

A new game is required in the pack. A save remembers its own pack: a save of the built-in world loads on the
built-in world (the game switches the pack itself), a save of this pack loads on this pack. When `all.spawn` or
the levels are rebuilt, `save_compat` is raised and old saves do not load.

Details, risks and what to check in the game — `README_PACK_NOTES.md`.
