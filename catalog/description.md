# Локации 0.3-Alpha (`levels_0_3_alpha`)

Пак локаций для GlobalWar. Он заменяет мир игры на мир версии 0.3-Alpha: 42 уровня, свой `all.spawn` со
встроенным графом и своя симуляция. Пак — аддон `type = location`: его файлы подключаются, только пока
пак выбран, мир базы остаётся нетронутым.

## Уровни

aver, factory, fake_start, forgotten, hiding_road, jupiter, jupiter_underground, k00_marsh, k01_darkscape,
k03_atp, l01_escape, l02_garbage, l03_agroprom, l03u_agr_underground, l04_darkvalley, l04u_labx18, l07_military,
l08_yantar, l08u_brainlab, l09_deadcity, l10_limansk, l10_radar, l10_red_forest, l10u_bunker, l11_hospital,
l11_pripyat, l12_stancia, l12_stancia_2, l12u_control_monolith, l12u_sarcofag, l13_generators, l13u_warlab,
l2_9, labx27, labx8, predban, pripyat, puzir, rostok, village, y04_pole, zaton.

## Установка

Пак ставится как обычный аддон: папка с `addon.ltx` в `GlobalWar\addons\`, либо установка из каталога
через лаунчер.

## Как включить пак

- Ключ запуска `-level_pack levels_0_3_alpha` (или `-slot world=levels_0_3_alpha`).
- В главном меню без игры — консоль `level_pack_switch levels_0_3_alpha`. Выбор сохраняется в `g_level_pack`.
- Вернуть мир игры: `slot_select world core`.
- Проверка: консоль `level_pack_list` должна показать `(active) 'levels_0_3_alpha' 0.1.0, save_compat 1`.

## Сейвы

В паке нужна новая игра. Сейв помнит свой пак: сейв встроенного мира загрузится на встроенном мире, сейв
этого пака — на этом паке. При пересборке `all.spawn` или уровней `save_compat` поднимается, старые сейвы
не загрузятся.
