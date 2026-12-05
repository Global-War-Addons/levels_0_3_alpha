# Пак 0.3-Alpha: перевод в аддон-пак локаций

Дата: 2026-11-09. Пак `levels_0_3_alpha` 0.1.0, `save_compat = 1`.

Сверено со спецификацией: `wiki\doc\addons\location_packs.md`, `howto\location_pack.md`, `layout.md`, `plugins\manifest.md`, а также с кодом `xray-16\src\xrGame\level_pack.cpp` (`PackFromAddon`, `kPackWrittenFiles`) и `xrCore\LocatorAPI.cpp` (`layer_walk_skips`). Движок не собирался, в игре ничего не проверялось.

## 1. Что было

- Пак был сделан под JSGME: `0.3-Alpha-levels\MODS\0.3-Alpha-levels[GW]\gamedata\` плюс `Инструкция.txt` про установку через JSGME. Файла `addon.ltx` не было.
- `gamedata\` — git-репозиторий `gitlab.com:great-war/level_packs/0.3-alpha_levels/gamedata.git` с 43 сабмодулями: 42 уровня и `textures`. LFS используется для `*.spawn` и `*.ogf`.
  - Все ссылки git относительные: `gitdir: ../../.git/modules/<уровень>`, `worktree = ../../../levels/<уровень>`.
  - У 7 сабмодулей вместо этого собственная папка `.git`, и `git submodule status` показывает их как неинициализированные (`-`): factory, l01_escape, l02_garbage, l04_darkvalley, l12_stancia_2, pripyat, rostok.
  - Сабмодуль `textures` в непонятном состоянии (`? textures`).
  - В рабочей копии уже были незакоммиченные правки: `game_maps_single.ltx` (`[global_map_underground] bound_rect`) и около 50 файлов в `configs\scripts\labx16`, `configs\scripts\yantar`. Их не трогали.
- Содержимое:
  - `spawns\all.spawn` — побайтно тот же, что в 0.3-Alpha: версия 10, 22692 объекта, 42 уровня, граф встроен. GUID спавна `a06e1eda-bac9-45c9-9052-9a61ffe00eb6`.
  - 42 уровня, 378 OGF, около 4.7 тыс. файлов текстур.
  - Конфиги симуляции и уровней, строки rus/eng, `scripts\gw_location_pack_data.script`.
- Не хватало по спецификации:
  - `misc\level_pack\level_links.ltx`;
  - `misc\simulation_objects_props_custom.ltx`, `creatures\game_relations_custom.ltx`;
  - `plugins\new_game_start_locations\*`;
  - `misc\smart_names.ltx`;
  - строк названия пака.

## 2. Раскладка: что перенесено

- `MODS\0.3-Alpha-levels[GW]\gamedata` перенесена в `0.3-Alpha-levels\gamedata`. Это переименование на том же диске.
  - Ссылки git внутри относительные, поэтому сабмодули не сломались: `git submodule status` после переноса тот же.
  - Операций git не было.
- JSGME-остатки вынесены из папки аддона в `E:\games\stalker\stalker_utils\GlobalWar_addons\0.3-Alpha-levels_jsgme_old\`: `MODS\!BACKUP`, `MODS\!INSTLOGS`, `MODS\0.3-Alpha-levels[GW]\dep_lists_v2\`, `Инструкция.txt`.
  - Причина: валидатор каталога отклоняет лишние папки и файлы в корне аддона (`package_unknown_folder`, `package_unknown_file`).
  - Папку без `addon.ltx` движок не считает аддоном.
- Служебные файлы git движок не монтирует: у `.git` (папок и файлов-ссылок) стоит атрибут «скрытый», `layer_walk_skips` их пропускает.
  - `gamedata\.gitattributes`, `.gitmodules`, `.vscode\settings.json`, `levels\l09_deadcity\.gitattributes` не скрыты. Движок смонтирует их как файлы с бессмысленными путями; это безвредно.

### Публикация в каталоге: нужна перестройка репозитория (не сделана)

Исключения валидатора и лаунчера (`.git`, `.gitattributes`, `.gitmodules`) действуют только в корне аддона. Сейчас `.git` лежит внутри `gamedata\`, поэтому `gw_addon_tool pack` положил бы в архив `gamedata\.git\...`: 12 012 файлов, около 4.8 ГБ, при 14.4 ГБ всего пакета.

Варианты, оба для разработчика:

1. Корень репозитория становится корнем аддона.
   - Перенести содержимое репозитория в подпапку `gamedata/` (`git mv`), пути в `.gitmodules` поменять на `gamedata/levels/<уровень>`, `gamedata/textures`.
   - Положить `addon.ltx`, `README.md`, `PACK_NOTES.md` в корень репозитория и закоммитить.
   - Это меняет сабмодули и требует push, поэтому здесь не сделано.
2. Упаковывать из чистой выгрузки без `.git`, например `git archive` с сабмодулями во временную папку `<id>\gamedata\`, а `pack` запускать на ней.

`addon.ltx`, `README.md` и `PACK_NOTES.md` сейчас лежат вне репозитория: git их не видит.

## 3. Что добавлено и изменено

Пути ниже — от `E:\games\stalker\stalker_utils\GlobalWar_addons\0.3-Alpha-levels\`. Кодировка существующих файлов и переносы строк сохранены; новые файлы — UTF-8 без BOM. XML проверены через `ElementTree`, Lua — парсером `LuaJIT.dll`.

### Манифест, описание, строки пака

- `addon.ltx`: `[addon]` с `id = levels_0_3_alpha`, `version = 0.1.0`, `type = location`. `api_min = 0.1.0` стоит, потому что в паке есть `.script`; Lua-части `[lua]` и плагина нет. `[location]`: `save_compat = 1`, `name`, `description`. `preview` нет — превью-картинки в паке нет.
- `README.md` — установка, включение, раскладка.
- `gamedata\configs\text\rus\st_level_pack_levels_0_3_alpha.xml` и `...\eng\...` — название и описание пака.

### Данные уровней

- `gamedata\configs\misc\level_pack\level_links.ltx` (новый): 42 строки. Связи взяты из `sim_tables.level_links` 0.3-Alpha (id уровней графа → имена; id сверены с графом `all.spawn`). Связь уровня с самим собой выброшена.
- `gamedata\scripts\gw_location_pack_data.script` (UTF-8, LF, как был):
  - статическая таблица `level_links` заменена загрузчиком из `level_links.ltx` — тем же кодом, что в базе (`load_level_links`, метатаблица);
  - в `level_names` и `level_names_s` добавлены 10 новых уровней: rostok, k03_atp, l2_9, factory, village, puzir, hiding_road, aver, forgotten, labx27.
  - `active_levels` (1..43 без 8), `labs` и `level_offsets` сверены с графом спавна: id совпадают.
- `gamedata\configs\creatures\spawn_sections\spawn_sections_agroprom.ltx`: возвращена секция базы `agr_smart_terrain_1_6_near_2_military_colonel_kovalski`. Файл пака заменяет базовый целиком, и без этой секции отряд базы `..._colonel_kovalski_squad` не создал бы NPC.

### Симуляция и группировки (субагент)

- `gamedata\configs\misc\simulations\default.ltx`, `default_custom.ltx`: убраны 5 смартов, которых нет в спавне пака: `aes_smart_terran_soldier_2`, `bar_bar2`, `bar_tunnel`, `zat_bar`, `zat_first_vhod`. Иначе актёр мог стартовать «в точке спавна».
- `gamedata\configs\misc\simulation_objects_props_custom.ltx`, `gamedata\configs\creatures\game_relations_custom.ltx` (новые): пустые, только комментарий. В базе эти файлы — данные игрока, они в `.gitignore`.
- `gamedata\configs\plugins\new_game_start_locations\` (новые, 46 файлов с именами базы):
  - `default.ltx` и `empty.ltx` — списки 0.3-Alpha, смарты сверены со спавном;
  - 43 файла `vs_*.ltx` — смарты Предбанника пака;
  - `gw_survival.ltx` — секции пустые, см. риски.
- `gamedata\configs\misc\smart_names.ltx` (новый): `[levels]` — 42 уровня, 716 смартов → id строк `sim_smart_names_0_3_alpha.xml`.

### Мир, карта, строки (субагент)

- `gamedata\configs\game_levels_music.ltx`: 15 ссылок на несуществующие в базе `music\*` перенаправлены на `ambient\all_levels\*`. По md5 это те же файлы, что в 0.3-Alpha.
- `gamedata\configs\text\rus\st_levels.xml`, `text\eng\st_levels.xml`:
  - возвращены строки базы, которые терялись при замене файла;
  - добавлены `st_level_name_*`, `st_level_name_s_*`, `st_dyn_news_*` для 10 новых уровней;
  - в rus объявление кодировки исправлено на `utf-8`.
- `gamedata\configs\text\rus\st_land_names.xml`, `text\eng\st_land_names.xml`: возвращены 110 подсказок аномалий базы, на английский переведены 22 подсказки пака.
- `gamedata\configs\text\eng\sim_smart_names_0_3_alpha.xml`: добавлены 71 английское название смартов.

## 4. Проверено по коду и данным

- `all.spawn` разобран целиком, и проверки по нему прошли:
  - все 260 секций спавна есть в итоговом наборе конфигов (база с наложенным паком);
  - у всех 716 смартов есть секция в `simulation_objects_props.ltx` и маска в `smart_terrain_masks.ltx`;
  - все 2385 ссылок `cfg =` указывают на существующие файлы;
  - все визуалы находятся (пак или `levels\<уровень>\meshes`);
  - 490 `story_id` без дублей.
- 42 папки `levels\` совпадают с графом. Ядро уровня есть у всех: `level`, `level.ltx`, `level.geom`, `level.cform`, `level.ai`, `level.game`, `level.spawn`.
- `game_maps_single.ltx`: 42 ключа `[level_maps_single]`, все с секциями. Погода — только `atmosfear` и `indoor`, обе есть в базе. Текстуры `[level_map]` находятся у всех уровней.
- Отряды в `default`, `default_custom` и `vs_*` рабочих группировок все существуют. `game_relations.ltx`, `squad_descr*`, `character_desc*` пак не кладёт: группировки и номера team берутся из базы, правило `plans\addons_api_support\17-user-factions-limit-analysis.md` не затронуто.
- `misc\level_pack\level_pack.ltx` пак не кладёт, как требует спецификация.
- Валидатор каталога: `python catalog\validator\gw_addon_tool.py check <папка пака>` → `RESULT: READY`, ошибок и предупреждений нет. Это результат без этого файла. С `PACK_NOTES.md` в корне валидатор даёт одну ошибку `package_unknown_file`: в корне разрешены только `addon.ltx`, `README*`, `LICENSE*`, `CHANGELOG*`. Перед упаковкой файл надо убрать или переименовать в `README_PACK_NOTES.md`. Не проверены:
  - замены файлов базы, ссылки моделей на базу и дельта текстов — нет снимка базы (`--snapshots`);
  - репозиторий карточки каталога;
  - `.git` внутри `gamedata\` — см. раздел 2.

## 5. Что осталось и в чём неуверенность

1. **Утечка файлов уровней базы.** Пак заменяет файлы по одному. Если в папке уровня пака нет файла, а у одноимённого уровня базы он есть, движок возьмёт файл базы, а геометрия у этих уровней другая:

   | Уровень | Файлы, которые подтянутся из базы |
   |---|---|
   | k00_marsh | `level.hom`, `level.wallmarks` |
   | l07_military, l10_limansk, zaton | `level.wallmarks` |
   | l11_hospital | `level.details` |
   | predban | `level.som`, `level.ps_static` |

   В 0.3-Alpha этих файлов тоже не было. Последствия по типу файла:
   - `level.hom` — неверное отсечение, возможны пропадающие объекты на Болотах;
   - `level.wallmarks` — висящие декали;
   - `level.details` — трава не на месте;
   - `level.som` — неверная звуковая окклюзия;
   - `level.ps_static` — частицы не на месте.

   Средствами пака файл базы не скрыть. Решения: перекомпилировать эти файлы для уровней пака, или дать движку маску скрытия файлов базы для пака. Пустые заглушки не делал: по коду (`HOM.cpp`, `DetailManager.cpp`, `Level_load.cpp`) нулевые файлы не проверены и могут ронять загрузку.
2. **Режим «Выживание» в паке не работает.** `plugins\gw_game_modes.ltx [survival]`, `gw_survival_routes.ltx` и скрипты `gw_survival_*` сняты с Предбанника базы. В паке `level.ai` у predban другой, и `pre_military_main` нет. Пустой `gw_survival.ltx` превращает вылет `Missing survival smart pre_military_main` в отказ `gw_ng_no_spawn`. Нужно решение: снять маршруты под Предбанник пака или скрыть режим для пака.
3. **Лидеры в режимах `vs_` не создаются.** В `sim_brain.script` базы зашит `SMART_NAME_SPAWN_OWN_LEADER = "pre_military_main"`, а в спавне пака такого смарта нет. Лидеров не будет ни у игрока, ни у врага; вылета нет. Нужна правка базы: вынести смарт в данные пака.
4. Секция `pre_military_main` есть в `simulation_objects_props.ltx` пака (файл склеен из 0.3-Alpha и базы: 1420 секций, 704 без смарта в спавне). `ui_mm_faction_select` может предложить её как запасной старт, но только при пустом списке. Сейчас списки полные.
5. Мёртвые файлы пака: `misc\simulations\survival_mode.ltx` (его никто не читает) и `vs_adinkvizicia`, `vs_ryskuspecnaz`, `vs_sby`, `vs_terrorust`, `vs_voenstal` в `misc\simulations\`. В этих пяти — 22 секции отрядов, которых нет в базе. Файлы оставлены, можно удалить.
6. `game_levels.ltx` пака не совпадает с графом у 12 уровней (rostok 44 вместо 7, labx27 42 вместо 32 и т.д.) и содержит l05_bar, l06_rostok, k02_trucks_cemetery. В игре его читает только редактор свойств (не `MASTER_GOLD`); файл из 0.3-Alpha совпадает с графом, его можно взять вместо этого. Не менял.
7. Подземная глобальная карта: `ui_global_map_underground.dds` в паке 4098×4098, а `bound_rect` и `global_rect` подземных уровней взяты из базы, где текстура 1024×2048. Похоже на незаконченную правку автора, не проверено.
8. `smart_terrain_masks.ltx`: `[stalker_terrain] = 255,255,255,000` (как в 0.3-Alpha), в базе `255`. Не менял.
9. Для новых уровней пака, а также fake_start, y04_pole и jupiter_underground нет текстур `ui_new_game_map_<уровень>` (`ui\textures_descr\ui_new_game.xml` базы).
10. Подсказки `esc_smart_terrain_lager_baza_anomaly_spot_name` нет ни в паке, ни в базе, ни в 0.3-Alpha.
11. Английские названия новых уровней (Motor Depot, Railway Station, Forgotten Forest для puzir и др.) и падежные формы составлены без носителя языка.
12. Часть скриптов базы ещё содержит имена уровней базы (это ограничение спецификации). Например, `level_weathers.boundaries` и точки `dynamic_news_helper`: на уровнях пака ошибок не будет, но и данных тоже.
13. Материалы геометрии против `gamemtl.xr` базы не проверены: неизвестный материал — ошибка загрузки уровня.

## 6. Как проверять в игре

```bat
xrEngine.exe -addon_dir "E:\games\stalker\stalker_utils\GlobalWar_addons" -level_pack levels_0_3_alpha
```

1. В логе (`GlobalWar\appdata\logs\openxray_ruut.log`, последняя сессия):
   - `* [slots] applying the content of the start: world 'gw_base' -> 'levels_0_3_alpha'`, затем `* [slots] the content is applied`;
   - не должно быть `~ [level_pack] 'levels_0_3_alpha' does not ship ...`, `~ ... no [location] save_compat`, `has no gamedata\spawns\all.spawn`;
   - о соседних папках без `addon.ltx` (`0.4-Alpha-levels`, `MLR_pack_levels` и др.) движок молчит или пишет только с `-addon_debug`.
2. Консоль `level_pack_list` → `(active) 'levels_0_3_alpha' 0.1.0, save_compat 1`.
3. Смена в меню без ключа:
   - `slot_select world core`, затем `level_pack_switch levels_0_3_alpha` → `* [slots] the content is applied` и `ui_main_menu.on_level_pack_applied`;
   - строка названия пака переведена.
4. Новая игра, режим «Стандартный», несколько группировок:
   - список стартовых смартов в окне группировки;
   - нет `! [ALife] the start smart terrain ... is not in [all.spawn]` и `FATAL! добавь смарт террейн`;
   - загрузка уровня.
5. Режимы `vs_`: старт, отсутствие лидеров (риск 3), нет вылетов. «Выживание» — ожидается отказ `gw_ng_no_spawn` (риск 2).
6. В логе после старта:
   - `[gw_eoc] find_targets: 42 level(s) with N link(s) from misc\level_pack\level_links.ltx`;
   - нет `levels not in the game graph ignored` и `gw_location_pack_data: unknown level`.
7. ПДА: глобальная карта, подземный слой, названия уровней и смартов, аномальные зоны на новых уровнях.
8. Переходы между уровнями (`sr_teleport_sections.ltx`) на новые уровни: rostok, l2_9, k03_atp, puzir, aver, forgotten, hiding_road, factory, village, labx27.
9. Уровни из риска 1: Болота (пропадающие объекты), Госпиталь (трава), Предбанник (частицы), стены на Военных складах, Лиманске и Затоне.
10. Сейвы:
    - сохранение в паке → `level_pack_switch` на базу → загрузка этого сейва: игра должна переключить пак сама (`- [level_pack] saved game ... was made on the location pack 'levels_0_3_alpha': switching to it`);
    - сейв базы при активном паке должен переключить на `gw_base`.
11. Редактор фракций при активном паке: запись `*_custom.ltx` должна уходить в `appdata\level_packs\levels_0_3_alpha\gamedata\`.

## 7. Риски

- Пересборка `all.spawn` или уровней без повышения `save_compat` ломает сейвы пака. При каждой такой пересборке поднимайте `save_compat`.
- Пак заменяет файлы базы целиком: `spawn_sections_*.ltx` (22 файла), `game_maps_single.ltx`, `st_levels.xml`, `st_land_names.xml`, `surge_manager.ltx`, `sr_teleport_sections.ltx`, `simulation_objects_props.ltx` и др. Новые строки и секции, которые база добавит в эти файлы позже, в паке не появятся, пока их не перенесут вручную.
- Пак рассчитан на базу с `gw_location_pack_data.level_links` из `level_links.ltx` (как сейчас). Если база снова поменяет API `gw_location_pack_data`, скрипт пака придётся сверить.
- Размер пака — около 14 ГБ без `.git`.
