#### Разделы страницы:

- [Последовательности на основе макросов](Custom-Load-Unload-Sequences#---_mmu_load_sequence--_mmu_unload_sequence)
- [Доступные функции макросов «шаг»](Custom-Load-Unload-Sequences#---справочник-внутренних-макросов-шагов)

Happy Hare предоставляет встроенную функциональность для загрузки и выгрузки филамента, настраиваемую через `mmu_parameters.cfg`. В продвинутых обстоятельствах и для поддержки экзотических конструкций MMU можно переопределить поведение по умолчанию с помощью пользовательских макросов. По умолчанию эти макросы не вызываются, однако, если включены `gcode_load_sequence: 1` или `gcode_unload_sequence: 1`, они будут вызываться. Два макроса по умолчанию в `mmu_sequence.cfg` (скопированы здесь) будут/должны обеспечивать точно такую же логику, как внутренняя логика, используя набор предоставленных «модульных» функций загрузки/выгрузки. Они являются хорошей отправной точкой для копирования в ваших собственных экспериментах.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) _MMU_LOAD_SEQUENCE и _MMU_UNLOAD_SEQUENCE
**Определены в `mmu_sequence.cfg`**

> [!WARNING]  
> Это ЭКСПЕРИМЕНТАЛЬНАЯ функциональность и, как таковая, может быть изменена (с лишь лёгким извинением :-)

`mmu_sequence.cfg` содержит дополнительные примеры для альтернативных настроек MMU, но перед экспериментами необходимо понять машину состояний для позиции филамента. Эти состояния следующие, и последовательность загрузки/выгрузки должна быть способна завершить последовательность загрузки/выгрузки для любого начального состояния.

```mermaid
graph TD;
    UNLOADED --> HOMED_GATE
    UNLOADED --> START_BOWDEN
    HOMED_GATE --> START_BOWDEN
    START_BOWDEN --> IN_BOWDEN
    IN_BOWDEN --> END_BOWDEN
    END_BOWDEN --> HOMED_ENTRY
    HOMED_ENTRY --> HOMED_EXTRUDER
    END_BOWDEN --> HOMED_EXTRUDER
    HOMED_EXTRUDER --> EXTRUDER_ENTRY
    EXTRUDER_ENTRY --> HOMED_TS
    EXTRUDER_ENTRY --> IN_EXTRUDER
    HOMED_TS --> IN_EXTRUDER
    IN_EXTRUDER --> LOADED
```

В дополнение к этим состояниям макросам передаётся некоторая дополнительная информация и подсказки о контексте. Важная из них — `FILAMENT_POS`, которая представляет позицию филамента в мм либо от «точки 0» в гейте (направление загрузки), либо от сопла (направление выгрузки). Вот макросы по умолчанию с дополнительной информацией:

```jinja
###########################################################################
# ADVANCED: User modifable loading and unloading sequences
#
# By default Happy Hare will call internal logic to handle loading and unloading
# sequences. To enable the calling of user defined sequences you must add the
# following to your mmu_parameters.cfg
#
# gcode_load_sequence: 1	# Gcode loading sequence 1=enabled, 0=internal logic (default)
# gcode_unload_sequence: 1	# Gcode unloading sequence, 1=enabled, 0=internal logic (default)
#
# This reference example load sequence mimicks the internal ones exactly. It uses the
# high level "modular" movements that are all controlled by parameters defined in
# mmu_parameters.cfg and automatically keep the internal filament position state up-to-date.
# Switching to these macros should not change behavior and can serve as a starting point for
# your customizations
#
# State Machine:
# If you experiment beyond the basic example shown here you will need to understand
# the possible states for filament position.  This is the same state that is exposed
# as the `printer.mmu.filament_pos` printer variable. This internal state must be
# kept up-to-date and will need to be set directly as you progress through your
# custom move sequence.  At this time the state machine is non-extensible.
#
#        FILAMENT_POS_UNKNOWN = -1
#  L  ^  FILAMENT_POS_UNLOADED = 0
#  O  |  FILAMENT_POS_HOMED_GATE = 1     # If gate sensor fitted
#  A  |  FILAMENT_POS_START_BOWDEN = 2
#  D  |  FILAMENT_POS_IN_BOWDEN = 3
#        FILAMENT_POS_END_BOWDEN = 4
#  |  U  FILAMENT_POS_HOMED_ENTRY = 5    # If extruder (entry) sensor fitted
#  |  N  FILAMENT_POS_HOMED_EXTRUDER = 6
#  |  L  FILAMENT_POS_PAST_EXTRUDER = 7
#  |  O  FILAMENT_POS_HOMED_TS = 8       # If toolhead sensor fitted
#  |  A  FILAMENT_POS_IN_EXTRUDER = 9    # AKA Filament is past the Toolhead Sensor
#  v  D  FILAMENT_POS_LOADED = 10        # AKA Filament is homed to the nozzle
#
# Final notes:
# 1) You need to respect the context being passed into the macro such as the
#    desired 'length' to move because this can be called for test loading
# 2) The unload macro can be called with the filament in any position (states)
#    You are required to handle any starting point. The default reference
#    serves as a good guide
#
[gcode_macro _MMU_LOAD_SEQUENCE]
description: Called when MMU is asked to load filament
gcode:
    {% set filament_pos = params.FILAMENT_POS|float %}
    {% set length = params.LENGTH|float %}
    {% set full = params.FULL|int %}
    {% set home_extruder = params.HOME_EXTRUDER|int %}
    {% set skip_extruder = params.SKIP_EXTRUDER|int %}
    {% set extruder_only = params.EXTRUDER_ONLY|int %}

    {% if extruder_only %}
        _MMU_STEP_LOAD_TOOLHEAD EXTRUDER_ONLY=1

    {% elif filament_pos >= 7 %}                        # FILAMENT_POS_PAST_EXTRUDER
        {action_raise_error("Can't load - already in extruder!")}

    {% else %}
        {% if filament_pos <= 0 %}                      # FILAMENT_POS_UNLOADED
            _MMU_STEP_LOAD_GATE
        {% endif %}

        {% if filament_pos < 4 %}                       # FILAMENT_POS_END_BOWDEN
            _MMU_STEP_LOAD_BOWDEN LENGTH={length}
        {% endif %}

        {% if filament_pos < 6 and home_extruder %}     # FILAMENT_POS_HOMED_EXTRUDER
            _MMU_STEP_HOME_EXTRUDER
        {% endif %}

        {% if not skip_extruder %}                      # FILAMENT_POS_PAST_EXTRUDER
            _MMU_STEP_LOAD_TOOLHEAD
        {% endif %}

    {% endif %}

[gcode_macro _MMU_UNLOAD_SEQUENCE]
description: Called when MMU is asked to unload filament
gcode:
    {% set filament_pos = params.FILAMENT_POS|float %}
    {% set length = params.LENGTH|float %}
    {% set extruder_only = params.EXTRUDER_ONLY|int %}
    {% set park_pos = params.PARK_POS|float %}

    {% if extruder_only %}
        {% if filament_pos >= 7 %}                      # FILAMENT_POS_PAST_EXTRUDER
            _MMU_STEP_UNLOAD_TOOLHEAD EXTRUDER_ONLY=1 PARK_POS={park_pos}
        {% else %}
            {action_raise_error("Can't unload extruder - already unloaded!")}
        {% endif %}

    {% elif filament_pos == 0 %}
        {action_raise_error("Can't unload - already unloaded!")}

    {% else %}
        {% if filament_pos >= 7 %}                      # FILAMENT_POS_PAST_EXTRUDER
            # Exit extruder, fast unload of bowden, then slow unload encoder
            _MMU_STEP_UNLOAD_TOOLHEAD PARK_POS={park_pos}
        {% endif %}

        {% if filament_pos >= 4 %}                      # FILAMENT_POS_END_BOWDEN
            # Fast unload of bowden, then slow unload encoder
            _MMU_STEP_UNLOAD_BOWDEN FULL=1
            _MMU_STEP_UNLOAD_GATE

        {% elif filament_pos >= 2 %}                    # FILAMENT_POS_START_BOWDEN
            # Have to do slow unload because we don't know exactly where in the bowden we are
            _MMU_STEP_UNLOAD_GATE FULL=1
        {% endif %}

    {% endif %}
```

> [!NOTE]  
> Дополнительные примеры можно найти в конце `mmu_sequence.cfg`

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Справочник внутренних макросов «шагов»

Ниже приведены внутренние предопределённые макросы, которые можно вызывать из ваших собственных обратных вызовов `_MMU_LOAD_SEQUENCE` и `MMU_UNLOAD_SEQUENCE`. Вы можете использовать их в той мере, в какой они предоставляют необходимую вам функциональность, чтобы снизить сложность ваших собственных макросов.

  | Макрос | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Описание&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Параметры |
  | ----- | ----------- | ---------- |
  | `_MMU_STEP_LOAD_GATE` | Пользовательский компонуемый шаг загрузки: Перемещение филамента из гейта к началу боудена с использованием сенсора гейта или энкодера | |
  | `_MMU_STEP_LOAD_BOWDEN` | Пользовательский компонуемый шаг загрузки: Умная загрузка боудена | `LENGTH=..` |
  | `_MMU_STEP_HOME_EXTRUDER` | Пользовательский компонуемый шаг загрузки: Обнаружение столкновения с экструдером | |
  | `_MMU_STEP_LOAD_TOOLHEAD` | Пользовательский компонуемый шаг загрузки: Загрузка тулхеда | `EXTRUDER_ONLY=[0\|1]` |
  | `_MMU_STEP_UNLOAD_TOOLHEAD` | Пользовательский компонуемый шаг выгрузки: Выгрузка тулхеда | `EXTRUDER_ONLY=[0\|1]` <br> `PARK_POS=..` |
  | `_MMU_STEP_UNLOAD_BOWDEN` | Пользовательский компонуемый шаг выгрузки: Умная выгрузка боудена | `FULL=[0\|1]` <br> `LENGTH=..` |
  | `_MMU_STEP_UNLOAD_GATE` | Пользовательский компонуемый шаг выгрузки: Перемещение филамента от начала боудена и парковка в гейте с использованием сенсора гейта или энкодера | `FULL=[0\|1]` |
  | `_MMU_STEP_SET_FILAMENT` | Пользовательский компонуемый шаг загрузки: Установка состояния позиции филамента | `STATE=[0..8]` Позиция филамента (см. состояния ниже) <br> `SILENT=[0\|1] <br> Состояния: <br> UNKNOWN = -1 <br> UNLOADED = 0 <br> HOMED_GATE = 1 <br> START_BOWDEN = 2 <br> IN_BOWDEN = 3 <br> END_BOWDEN = 4 <br> HOMED_ENTRY = 5 <br> HOMED_EXTRUDER = 6 <br> EXTRUDER_ENTRY = 7 <br> HOMED_TS = 8 <br> IN_EXTRUDER (past TS) = 9 <br> LOADED = 10 |
  | `_MMU_STEP_MOVE` | Пользовательский компонуемый шаг загрузки: Общее перемещение | `MOVE=..[100]` Длина перемещения шестерни в мм <br>`SPEED=..` (по умолчанию — скорость, определённая для типа комбинации мотор/хоуминг) Скорость перемещения шагового двигателя <br>`ACCEL=..` (по умолчанию — минимальное ускорение, определённое на шаговых двигателях, используемых в перемещении) Ускорение двигателя <br>`MOTOR=[gear\|extruder\|gear+extruder\|extruder+gear]` (по умолчанию: gear) Используемый мотор или комбинация моторов. gear+extruder командует шаговым двигателем шестерни и связывает экструдер с перемещением, extruder+gear командует шаговым двигателем экструдера и связывает шестерню с перемещением |
  | `_MMU_STEP_HOMING_MOVE` | Пользовательский компонуемый шаг загрузки: Общее перемещение хоуминга | `MOVE=..[100]` Длина перемещения шестерни в мм <br>`SPEED=..` (по умолчанию — скорость, определённая для типа комбинации мотор/хоуминг) Скорость перемещения шагового двигателя <br>`ACCEL=..` Ускорение двигателя (по умолчанию — минимальное ускорение, определённое на шаговых двигателях, используемых в перемещении хоуминга) <br>`MOTOR=[gear\|extruder\|gear+extruder\|extruder+gear]` (по умолчанию: gear) Используемый мотор или комбинация моторов. gear+extruder командует шаговым двигателем шестерни и связывает экструдер с перемещением, extruder+gear командует шаговым двигателем экструдера и связывает шестерню с перемещением. Это важно для хоуминга, потому что концевик должен быть на управляемом шаговом двигателе <br>`ENDSTOP=..` Символическое имя концевика для хоуминга, как определено в mmu_hardware.cfg. Должен быть определён на основном шаговом двигателе <br>`STOP_ON_ENDSTOP=[1\|-1]` (по умолчанию 1) Направление перемещения хоуминга. 1 — в нормальном направлении при срабатывании концевика, -1 — в обратном направлении, ожидая отпускания концевика. Обратите внимание, что виртуальные (touch) концевики могут выполнять хоуминг только в прямом направлении |
