# Пак локаций «Локации 0.3-Alpha» (`levels_0_3_alpha`)

Пак локаций для GlobalWar. Он заменяет мир игры на мир версии 0.3-Alpha: 42 уровня, свой `all.spawn` со встроенным графом и своя симуляция. Пак — аддон `type = location`, провайдер слота `world` (см. `wiki\doc\addons\location_packs.md`). Пока пак не выбран, его файлы не подключаются и на игру не влияют.

Уровни пака: aver, factory, fake_start, forgotten, hiding_road, jupiter, jupiter_underground, k00_marsh, k01_darkscape, k03_atp, l01_escape, l02_garbage, l03_agroprom, l03u_agr_underground, l04_darkvalley, l04u_labx18, l07_military, l08_yantar, l08u_brainlab, l09_deadcity, l10_limansk, l10_radar, l10_red_forest, l10u_bunker, l11_hospital, l11_pripyat, l12_stancia, l12_stancia_2, l12u_control_monolith, l12u_sarcofag, l13_generators, l13u_warlab, l2_9, labx27, labx8, predban, pripyat, puzir, rostok, village, y04_pole, zaton.

## Установка

Пак ставится как обычный аддон: папка с `addon.ltx` в `GlobalWar\addons\`. Для разработки папку можно подключить с места:

```bat
rem Пак лежит на уровень ниже папки из -addon_dir: <addon_dir>\0.3-Alpha-levels\addon.ltx
xrEngine.exe -addon_dir "E:\games\stalker\stalker_utils\GlobalWar_addons" -level_pack levels_0_3_alpha
```

JSGME больше не нужен. Старая JSGME-раскладка (`MODS\...`, `Инструкция.txt`, списки `dep_lists_v2`) вынесена в соседнюю папку `0.3-Alpha-levels_jsgme_old`.

## Как включить пак

- Ключ запуска `-level_pack levels_0_3_alpha` (или `-slot world=levels_0_3_alpha`).
- В главном меню без игры — консоль `level_pack_switch levels_0_3_alpha`. Выбор сохраняется в `g_level_pack` (`appdata\user.ltx`).
- Вернуть мир игры: `slot_select world core`.
- Проверка: консоль `level_pack_list` должна показать `(active) 'levels_0_3_alpha' 0.1.0, save_compat 1`.

В паке нужна новая игра. Сейв помнит свой пак: сейв встроенного мира загрузится на встроенном мире (игра сама переключит пак), сейв этого пака — на этом паке.

## Раскладка

```
0.3-Alpha-levels\
  addon.ltx                   манифест: [addon] + [location] (save_compat, name, description)
  README.md                   этот файл
  README_PACK_NOTES.md        заметки о сборке пака: что проверено, что осталось
  gamedata\                   весь мир пака; накладывается, только пока пак активен
    spawns\all.spawn          спавн 0.3-Alpha со встроенным графом (42 уровня)
    levels\<уровень>\         уровни (git-сабмодули)
    configs\...               конфиги мира пака
    scripts\gw_location_pack_data.script   таблицы уровней и смартов пака
    meshes\, textures\        модели и текстуры уровней (textures - git-сабмодуль)
```

`gamedata\` — git-репозиторий с сабмодулями (`gitlab.com:great-war/level_packs/0.3-alpha_levels`). Служебные `.git` движок не монтирует: у них атрибут «скрытый».

## Файлы пака по спецификации

| Файл (от `gamedata\configs\`) | Состояние |
|---|---|
| `spawns\all.spawn` (от `gamedata\`) | есть, граф встроен |
| секции объектов спавна | все 260 секций спавна находятся в конфигах базы и пака |
| `misc\simulation_objects_props.ltx`, `misc\smart_terrain_masks.ltx` | есть, покрывают все 716 смартов спавна |
| `misc\simulations\default_custom.ltx`, `misc\simulation_objects_props_custom.ltx`, `creatures\game_relations_custom.ltx` | есть; два последних пустые |
| `game_maps_single.ltx` | есть, 42 уровня |
| `misc\simulations\*.ltx` | есть |
| `plugins\new_game_start_locations\*.ltx` | есть, все 46 файлов базы |
| `misc\level_pack\level_links.ltx` | есть, связи из `sim_tables.level_links` 0.3-Alpha |
| `scripts\gw_location_pack_data.script` (от `gamedata\`) | есть, загрузчик связей уровней как в базе |
| `misc\smart_names.ltx` | есть |
| `misc\surge_manager.ltx`, `sr_teleport_sections.ltx` | есть |
| `text\<язык>\` — название пака, уровни, смарты | есть, rus и eng |

Подробности, риски и что проверить в игре — `README_PACK_NOTES.md`.

## Публикация коммитов

Пак — это несколько репозиториев: уровни и `textures` (`gamedata\levels\*`, `gamedata\textures`, GitLab
`great-war/level_packs/0.3-alpha_levels`), `gamedata` (GitLab) и корень пака (`addon.ltx`, `catalog\`, `.github\`,
GitHub `Global-War-Addons/levels_0_3_alpha`). Отправка коммитов по всем сразу (Windows: Git Bash):

```bash
bash .github/push.sh           # сабмодули -> gamedata -> корень (корень уходит без сабмодулей)
bash .github/push.sh --check   # только проверить, что уже отправлено и что осталось
```
