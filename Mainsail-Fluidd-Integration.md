#### Разделы страницы:

- [Главная панель Mainsail/Fluidd](#---главная-панель)
- [Маппинг Tool to Gate](#---маппинг-tool-to-gate)
- [Редактор карты гейтов](#---редактор-карты-гейтов)
- [Обслуживание и восстановление состояния](#---обслуживание-и-восстановление-состояния)
- [Цвет экструдера/филамента](#---цвет-экструдерафиламента)

<br>

<p align="center"><img src="Mainsail-Fluidd-Integration/mainsail_mmu_panel.png" alt='main panel' width='65%'></p>

Интеграция Mainsail/Fluidd прибыла! PR для Mainsail в очереди, PR для Fluidd уже интегрирован. Вы всегда можете получить самые последние улучшения через мой форк Mainsail здесь: <a href="https://github.com/moggieuk/mainsail-happy-hare-edition">mainsail-happy-hare-edition</a> и форк Fluidd здесь: <a href="https://github.com/moggieuk/fluidd-happy-hare-edition">fluidd-happy-hare-edition</a>

<br>

<p align="center"><img src="Mainsail-Fluidd-Integration/candy.png" alt='candy' width='50%'><img src="Mainsail-Fluidd-Integration/thumbs_up.png" alt='thumbs_up' width='10%'></p>

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Главная панель

Интеграция Mainsail включает новую панель «MMU». Интеграция в существующую панель «Extruder», документированную позже, всё ещё работает для выбора инструмента, но эта панель посвящена мониторингу и управлению MMU помимо простого выбора инструмента на уровне физического гейта

<p align="center"><a href="https://github.com/moggieuk/Happy-Hare/wiki/Mainsail-Fluidd-Integration/mainsail_annotated_panel.png"><img src="Mainsail-Fluidd-Integration/mainsail_annotated_panel.png" alt='annotated main panel' width='100%'></a>
Нажмите для увеличения...
</p>

<br>

Обычно подход в UI заключается в том, что вы выбираете гейт/линию, на которой хотите выполнить операцию, затем выполняете действие. С MMU типа B, имеющими отдельный шаговый двигатель шестерни для каждого гейта/линии, некоторые операции возможны, даже если другой гейт загружен. В этих ситуациях при выборе другого гейта появится выпадающее меню с возможными операциями. Это позволяет, например, извлечь филамент из неактивного гейта.

<p align="center"><a href="https://github.com/moggieuk/Happy-Hare/wiki/Mainsail-Fluidd-Integration/non-selected-gate.png"><img src="Mainsail-Fluidd-Integration/non-selected-gate.png" alt='alternate gate operations' width='20%'></a>

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Маппинг Tool to Gate

Когда вы начинаете печать с несколькими цветами на одном экструдере, у вас есть возможность сопоставить инструменты, которые ожидает слайсер, с физическими гейтами/линиями на MMU. Вы также можете сопоставить все инструменты в любое время для корректировки маппинга tool-to-gate.

<p align="center"><a href="https://github.com/moggieuk/Happy-Hare/wiki/Mainsail-Fluidd-Integration/mainsail_annotated_ttg_editor.png"><img src="Mainsail-Fluidd-Integration/mainsail_annotated_ttg_editor.png" alt='annotated ttg editor' width='100%'></a>
Нажмите для увеличения...
</p>

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Редактор карты гейтов

Этот экран используется для редактирования атрибутов филамента, загруженного в ваш MMU. Вы можете либо указать отдельные атрибуты, либо связать филамент со spoolman и позволить Happy Hare извлекать атрибуты из базы данных.

<p align="center"><a href="https://github.com/moggieuk/Happy-Hare/wiki/Mainsail-Fluidd-Integration/mainsail_annotated_gate_editor.png"><img src="Mainsail-Fluidd-Integration/mainsail_annotated_gate_editor.png" alt='annotated gate editor' width='100%'></a>
Нажмите для увеличения...
</p>

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Обслуживание и восстановление состояния

Если возникает ошибка с MMU и состояние не может быть автоматически восстановлено, вам поможет экран «Recover», или вы можете выполнить некоторую настройку и операции, специфичные для вашего конкретного MMU, с помощью экрана «Maintenance».

<p align="center"><a href="https://github.com/moggieuk/Happy-Hare/wiki/Mainsail-Fluidd-Integration/mainsail_annotated_maintenance.png"><img src="Mainsail-Fluidd-Integration/mainsail_annotated_maintenance.png" alt='annotated mmu maintenance' width='100%'></a>
Нажмите для увеличения...
</p>

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Цвет экструдера/филамента

Mainsail и (я считаю, Fluidd) добавили поддержку отображения дополнительных атрибутов для каждого экструдера. Они используются Happy Hare для предоставления ещё более визуальной обратной связи

Когда вы начинаете печать, макрос `MMU_START_SETUP` считывает информацию из нарезанного файла gcode и загружает её в карту инструментов слайсера (обсуждается в [Карты инструментов и гейтов](Tool-and-Gate-Maps#---карта-инструментов-слайсера). После загрузки этой карты Happy Hare сообщает Mainsail, чтобы он мог динамически отображать цвета филаментов. То, что отображается рядом с инструментами, контролируется этим параметром в `mmu_parameters.cfg`:

```yaml
t_macro_color: slicer
```

Значение по умолчанию — slicer, но возможные значения:
- `slicer`   — Цвет из карты инструментов слайсера (что ожидает слайсер)
- `allgates` — Цвет из всех инструментов в карте гейтов после прохождения через карту TTG
- `gatemap`  — Как gatemap, но скрывает пустые инструменты
- `off`      — Отключает поддержку

<br>

Вот пример из трёхцветной печати (T0, T1, T2) с настройкой по умолчанию `slicer`, где инструменты, которые не используются, не имеют цвета:

<img src="Mainsail-Fluidd-Integration/mainsail_extruder_colors_slicer.png" alt='slicer' width='40%'></p>

<br>

Если вы предпочитаете видеть цвета всех филаментов, загруженных в гейты вашего MMU, просто используйте настройку `allgates`:

<img src="Mainsail-Fluidd-Integration/mainsail_extruder_colors_allgates.png" alt='allgates' width='40%'></p>

<br>

Иногда визуально понятнее скрыть гейты, которые пусты, несмотря на то, что они есть в карте гейтов Happy Hare. Вы можете сделать это с помощью настройки `gatemap`:

<img src="Mainsail-Fluidd-Integration/mainsail_extruder_colors_gatemap.png" alt='gatemap' width='40%'></p>

<br>

Наконец, обратите внимание, что при отображении `allgates` или `gatemap` маппинг TTG (tool-to-gate) интерпретируется, так что вот пример того, что происходит, когда инструмент `T0` переназначен на гейт 7:
> MMU_TTG_MAP TOOL=0 GATE=7

<img src="Mainsail-Fluidd-Integration/mainsail_extruder_colors_ttg_0_7.png" alt='with_ttg' width='40%'></p>

Обратите внимание, что `T0` теперь красный, потому что гейт 7 содержит красный филамент.

> [!TIP]  
> Весёлый совет: вам не нужно перезапускать klipper для внесения этого изменения! Просто измените параметр динамически с помощью:
> > MMU_TEST_CONFIG t_macro_color=allgates QUIET=1<br>
>
> Бум! Обновление мгновенное!<br>
> Теперь попробуйте:<br>
> > MMU_TEST_CONFIG t_macro_color=gatemap QUIET=1<br>
>
> и:<br>
> > MMU_TEST_CONFIG t_macro_color=slicer QUIET=1<br>
>
> Теперь вы можете думать о UI экструдера Mainsail как о ещё одном наборе LED! Помните, однако, что это «Инструменты» и они подчиняются карте tool-to-gate (TTG), в отличие от LED гейтов.
