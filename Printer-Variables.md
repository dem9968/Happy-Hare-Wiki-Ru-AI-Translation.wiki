## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Переменные принтера и события, добавленные Happy Hare

Happy Hare предоставляет переменные 'printer', которые можно использовать в ваших макросах.
```yaml
    printer.mmu.enabled : {bool} True, если MMU включён
    printer.mmu.num_gates : {int} количество настроенных гейтов
    printer.mmu.is_homed : {bool} True, если MMU выполнил хоуминг
    printer.mmu.print_state': (string} Состояние печати (printing | pause_locked | paused | complete | cancelled | error | ready | standby | initialized)
    printer.mmu.unit : {int} текущий выбранный юнит 0..n | -1 для неизвестного
    printer.mmu.tool : {int} текущий выбранный инструмент 0..n | -1 для неизвестного | -2 для обхода
    printer.mmu.gate : {int} текущий выбранный гейт 0..n | -1 для неизвестного
    printer.mmu.active_filament : {dict} атрибутов активного филамента (из gate_map, например active_filament.material, active_filament.color)
    printer.mmu.num_toolchanges : {int} количество смен инструментов, выполненных на данный момент в печати
    printer.mmu.last_tool : {int} 0..n | -1 для неизвестного | -2 для обхода (во время смены инструмента после выгрузки)
    printer.mmu.next_tool : {int} 0..n | -1 для неизвестного | -2 для обхода (во время смены инструмента)
    printer.mmu.toolchange_purge_volume : {float} рекомендуемый объём продувки для текущей смены инструмента (мм^3)
    printer.mmu.last_toolchange : {string} описание последней смены, похожее на отображение M117
    printer.mmu.operation : {string} Выполняемая операция (toolchange, load, unload, runout, pause, cancel, complete)
    printer.mmu.filament : {string} (Loaded | Unloaded | Unknown) Состояние филамента в экструдере
    printer.mmu.filament_position : {float} позиция филамента в мм
    printer.mmu.filament_pos : {int} машина состояний — точное расположение филамента
    printer.mmu.filament_direction : {int} 1 (загрузка) | -1 (выгрузка)
    printer.mmu.pending_spool_id: {int} id катушки spoolman, которая будет автоматически назначена следующему вставленному филаменту | -1 не активно
    printer.mmu.ttg_map : {list} определённый гейт для каждого инструмента
    printer.mmu.endless_spool_groups : {list} группа принадлежности (int) для каждого инструмента
    printer.mmu.gate_status : {list} по гейтам: 0 пусто | 1 доступен | 2 доступен из буфера | -1 неизвестно
    printer.mmu.gate_name : {list} имён филаментов, по одному на гейт
    printer.mmu.gate_material : {list} имён материалов, по одному на гейт
    printer.mmu.gate_color : {list} имён цветов, по одному на гейт
    printer.mmu.gate_temperature : {list} температур филамента, по одному на гейт
    printer.mmu.gate_color_rgb : {list} значений цвета RGB от 0.0 до 1.0 в кортежах (красный, зелёный, синий), по одному на гейт
    printer.mmu.gate_spool_id : {list} ID для Spoolman, по одному на гейт
    printer.mmu.slicer_tool_map : {dict} атрибутов инструментов, определённых слайсером (см. детали ниже)
    printer.mmu.slicer_color_rgb : {list} значений цвета RGB от 0.0 до 1.0 в кортежах (красный, зелёный, синий), по одному на гейт
    printer.mmu.tool_extrusion_multipliers : {list} текущие множители экструзии M221 (float), по одному на инструмент
    printer.mmu.tool_speed_multipliers : {list} текущие множители скорости M220 (float), по одному на инструмент
    printer.mmu.action : {string} Idle | Loading | Unloading | Forming Tip | Heating | Loading Ext | Exiting Ext | Checking | Homing | Selecting
    printer.mmu.has_bypass : {bool} True, если доступен, иначе False
    printer.mmu.sync_drive : {bool} True, если шаговый двигатель шестерни в данный момент синхронизирован с экструдером
    printer.mmu.sync_feedback_state : {string} Состояние сенсора обратной связи синхронизации (compressed | expanded | neutral | disabled)
    printer.mmu.print_job_state : {string} текущее состояние задания, видимое MMU (initialized | standby | started | printing | pause_locked | paused | complete | cancelled | error)
    printer.mmu.clog_detection_enabled : {int} 0 (откл.) | 1 (вручную) | 2 (авто)
    printer.mmu.endless_spool_enabled : {int} 0 (отключён) | 1 (включён) | 2 (дополнительно включён для сенсора перед гейтом)
    printer.mmu.reason_for_pause : {string} 
    printer.mmu.extruder_filament_remaining : {float} количество остаточного + обрезанного филамента, оставшегося в экструдере (для макросов смены инструмента)
    printer.mmu.spoolman_support: {string} режим интеграции spoolman (off | readonly | push | pull)
    printer.mmu.bowden_progress : (int} Простое 0-100%. -1, если не выполняется ход боудена
    printer.mmu.espooler_active : {string} (rewind | assist | "") Если espooler перематывает или помогает катушке
    printer.mmu.sensors : {dict} Ключ — имя сенсора, значение — (True | False | None), где None означает, что сенсор существует, но в данный момент отключён

slicer_tool_map словарь:
  .tools.<tool_num>
    .name : {string} имя филамента
    .color : {string} цвет филамента в формате "RRGGBB" или "RRGGBBAA" (без ведущего #)
    .material : {string} имя типа материала
    .temp : {int} температура печати филамента
    .in_use : {bool} используется ли инструмент в данной печати (в referenced_tools)
  .referenced_tools : {list} номеров инструментов, используемых в этой печати
  .initial_tool : {int} номер начального инструмента, используемого в этой печати
  .purge_volumes : {list} объёмов продувки NxN
  .total_toolchanges : {int} количество смен инструментов в этой печати
  .skip_automap : {bool} True, если функцию автомэппинга следует пропустить для этой печати (одноразовое использование)

Добавляется, если текущий активный юнит MMU имеет LinearSelector:
    printer.mmu.servo : {string} Up | Down | Move | Unknown

Добавляется, если текущий активный юнит MMU имеет RotarySelector, ServoSelecter:
    printer.mmu.grip : {string} Gripped | Released

Добавляется, если текущий активный юнит MMU имеет энкодер:
    printer.mmu.encoder : {dict} См. mmu_encoder ниже для деталей

    printer.mmu.is_locked : {bool} УСТАРЕЛО, используйте printer.mmu.print_state
    printer.mmu.is_paused : {bool} УСТАРЕЛО (используйте printer.mmu.print_state) True, если MMU приостановлен после ошибки
    printer.mmu.is_in_print : {bool} УСТАРЕЛО (используйте printer.mmu.print_state) True, если MMU управляет заданием печати
    printer.mmu.runout : {bool} УСТАРЕЛО, используйте printer.mmu.operation == "runout"
    printer.mmu.clog_detection : {int} УСТАРЕЛО, используйте clog_detection_enabled
    printer.mmu.endless_spool : {int} УСТАРЕЛО, используйте endless_spool_enabled
    printer.mmu.print_start_detection : {int} УСТАРЕЛО, для Klippain можно использовать переменную конфигурации
```

Опционально предоставляется для mmu_encoder (если установлен). Будет доступно как `printer.mmu.encoder`, что является предпочтительным способом доступа, так как позволяет некоторым юнитам MMU иметь энкодер, а другим — нет.

```yaml
    printer['mmu_encoder mmu_encoder'].encoder_pos : {float} Позиция энкодера в мм
    printer['mmu_encoder mmu_encoder'].detection_length : {float} Длина обнаружения для определения засора
    printer['mmu_encoder mmu_encoder'].min_headroom : {float} Насколько близко обнаружение засора было к срабатыванию при текущей смене инструмента
    printer['mmu_encoder mmu_encoder'].headroom : {float} Текущий запас обнаружения засора (т.е. расстояние до точки срабатывания)
    printer['mmu_encoder mmu_encoder'].desired_headroom : {float} Желаемый запас (мм) для автоматического обнаружения засора
    printer['mmu_encoder mmu_encoder'].detection_mode : {int} То же, что и printer.mmu.clog_detection
    printer['mmu_encoder mmu_encoder'].enabled : {bool} Включён ли энкодер в данный момент для обнаружения засора
    printer['mmu_encoder mmu_encoder'].flow_rate : {int} % расхода (перемещение экструдера по сравнению с перемещением энкодера)
```

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) События Klipper

Если вы разработчик, вас могут заинтересовать следующие события Klipper, генерируемые Happy Hare:

```yaml
Event Name         Parameters            Description
----------         ----------            -----------
mmu:mmu_paused     -                     Вызывается при возникновении mmu_error
mmu:mmu_resumed    -                     Вызывается при возобновлении печати после mmu_error
mmu:enabled        -                     При включении MMU, например, с MMU ENABLE=1
mmu:disabled       -                     При отключении MMU, например, с MMU ENABLE=0
mmu:toolchange     last_tool, next_tool  При инициировании смены инструмента (начало)
mmu:synced         -                     Когда драйвер филамента (шаговый двигатель шестерни) синхронизирован с экструдером
mmu:unsynced       -                     Когда драйвер филамента (шаговый двигатель шестерни) рассинхронизирован с экструдером
```

Happy Hare также прослушивает события sync_feedback. Они могут генерироваться внутренне с встроенной поддержкой обратной связи синхронизации, но также могут использоваться для поддержания синхронизации двигателей шестерни/экструдера с помощью стороннего устройства обратной связи:

```yaml
mmu:sync_feedback  state                 Состояние — число от -1.0 до +1.0 и представляет
                                         состояние натяжения (отрицательное значение) или сжатия (положительное
                                         значение) филамента внутри боудена. Значение 0 — нейтральное
```
