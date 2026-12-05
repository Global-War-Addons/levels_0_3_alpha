# Locations 0.3-Alpha (`levels_0_3_alpha`)

A location pack for GlobalWar. It replaces the game world with the world of 0.3-Alpha: 42 levels, its own
`all.spawn` with the embedded game graph and its own simulation. The pack is a `type = location` addon: its
files are mounted only while the pack is active, the base world stays untouched.

## Levels

aver, factory, fake_start, forgotten, hiding_road, jupiter, jupiter_underground, k00_marsh, k01_darkscape,
k03_atp, l01_escape, l02_garbage, l03_agroprom, l03u_agr_underground, l04_darkvalley, l04u_labx18, l07_military,
l08_yantar, l08u_brainlab, l09_deadcity, l10_limansk, l10_radar, l10_red_forest, l10u_bunker, l11_hospital,
l11_pripyat, l12_stancia, l12_stancia_2, l12u_control_monolith, l12u_sarcofag, l13_generators, l13u_warlab,
l2_9, labx27, labx8, predban, pripyat, puzir, rostok, village, y04_pole, zaton.

## Installation

The pack installs like any addon: the folder with `addon.ltx` into `GlobalWar\addons\`, or from the catalog
via the launcher.

## Enabling the pack

- Launch key `-level_pack levels_0_3_alpha` (or `-slot world=levels_0_3_alpha`).
- From the main menu, without a game: console `level_pack_switch levels_0_3_alpha`. The choice is saved in `g_level_pack`.
- To return the game world: `slot_select world core`.
- Check: the console `level_pack_list` must show `(active) 'levels_0_3_alpha' 0.1.0, save_compat 1`.

## Saves

A new game is required in the pack. A save remembers its own pack: a save of the built-in world loads on the
built-in world, a save of this pack loads on this pack. When `all.spawn` or the levels are rebuilt, `save_compat`
is raised and old saves do not load.
