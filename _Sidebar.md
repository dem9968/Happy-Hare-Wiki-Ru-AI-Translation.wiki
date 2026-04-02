<details open><summary><b>&nbsp;1. Введение</b></summary>

- [Документация](Home)
  - [Как получить помощь](Home#---как-получить-помощь)
  - [Организация](Home#---организация)
  - [Общие термины и сокращения](Home#---общие-термины-и-сокращения)
  - [Общие вопросы Happy Hare](Home#---общие-вопросы-happy-hare)
  - [Страницы настройки и установки](Home#---страницы-настройки-и-установки)
- [Концепция MMU](Conceptual-MMU)
  - [Поддерживаемые сенсоры](Conceptual-MMU#---поддерживаемые-сенсоры)

</details>

<details open><summary><b>&nbsp;2. Установка</b></summary>

- [Руководства по быстрому старту](#)
  - [3MS](Quick-Start-3MS)
  - [Box Turtle](Quick-Start-BoxTurtle)
  - [QuattroBox](Quick-Start-QuattroBox)
- [Установка Happy Hare](Installation)
  - [Клонирование репозитория Happy Hare](Installation#---клонирование-репозитория-happy-hare)
  - [Запуск установщика](Installation#---запуск-установщика)
  - [Создание базовой конфигурации Klipper](Installation#---создание-базовой-конфигурации-klipper)
  - [Макросы Pause/Resume/Cancel_Print](Installation#---макросы-pauseresumecancel_print)
  - [Обновление](Installation#---обновление)

</details>

<details open><summary><b>&nbsp;3. Основная настройка</b></summary>

- [Настройка оборудования](Hardware-Configuration)
  - [Концевики, перемещение и хоуминг](Movement-and-Homing)
- [Несколько MMU](Multi-MMU) :new:
- [Параметры Happy Hare](Happy-Hare-Parameters)
- [Настройка макросов](Macro-Configuration)

</details>

<details open><summary><b>&nbsp;4. Калибровка</b></summary>

- [Справочник по типам MMU](MMU-Calibration)
- [Type-A](MMU-Calibration-TypeA)
- [Type-B](MMU-Calibration-TypeB)
- [Калибровка тулхеда](Blobbing-and-Stringing#---калибровка-тулхеда)
- [Справочник команд калибровки](Command-Reference#---калибровка)

</details>

<details open><summary><b>&nbsp;5. Эксплуатация</b></summary>

- [Базовая эксплуатация](Basic-Operation)
  - [Консоль и логирование](Basic-Operation#---консоль-и-логирование)
  - [Полезные операции перед печатью](Basic-Operation#---полезные-операции-перед-печатью)
  - [Загрузка и выгрузка филамента](Basic-Operation#---последовательности-загрузки-и-выгрузки-филамента)
  - [Отладка проблем](Basic-Operation#---отладка-проблем)
- [Понимание работы](Understanding-Operation)
- [Обработка ошибок](Handling-Errors)
  - [Восстановление состояния MMU](Handling-Errors#---восстановление-состояния)
- [KlipperScreen](KlipperScreen)
- [Интеграция Mainsail/Fluidd](Mainsail-Fluidd-Integration) :new:

</details>

<sub><i><b>-- ВАШ MMU ГОТОВ К РАБОТЕ --</b></i></sub>

<details open><summary><b>&nbsp;6. Настройка Slicer-MMU</b></summary>

- [Настройка слайсера](Slicer-Setup)
- [Формирование кончика и продувка](Tip-Forming-and-Purging)
  - [Резка кончика](Tip-Forming-and-Purging#---резка-кончика)
- [Перемещение тулхеда при смене инструмента](Toolchange-Movement)

</details>

<sub><i><b>-- ТЕПЕРЬ ВЫ ГОТОВЫ К ПЕЧАТИ! --</b></i></sub>

<details open><summary><b>&nbsp;7. Тюнинг</b></summary>

- [Натекание и паутина](Blobbing-and-Stringing)

</details>

<details open><summary><b>&nbsp;8. Настройка дополнительных функций</b></summary>

- [Предобработка Gcode](Gcode-Preprocessing)
- [Поддержка LED](Led-Support)
- [Поддержка Spoolman](Spoolman-Support)
- [Espooler перемотка/помощь](Espooler-Support)
- [Управление окружением (сушилка)](Environment-Manager) :new:
- [Функции сторонних дополнений](Addon-Feature-Setup)

</details>

<details open><summary><b>&nbsp;9. Расширенная настройка</b></summary>

- [Кастомизация макросов](Macro-Customization)
  - [Машина состояний задания печати](Print-Job-State-Machine)
  - [Пользовательские последовательности загрузки/выгрузки](Custom-Load-Unload-Sequences)

</details>

<details open><summary><b>&nbsp;10. Расширенные концепции</b></summary>

- [Сохранение состояния](State-Persistence)
- [Статистика и счётчики](Statistics-and-Consumption-Counters)
  - [Мониторинг расходников](Statistics-and-Consumption-Counters#---счётчики-потребления)
- [Карты инструментов и гейтов](Tool-and-Gate-Maps)
  - [Карта гейтов](Tool-and-Gate-Maps#---карта-гейтов)
  - [Карта инструментов слайсера](Tool-and-Gate-Maps#---карта-инструментов-слайсера)
  - [Карта Tool to Gate (TTG)](Tool-and-Gate-Maps#---карта-tool-to-gate-ttg)
    - [Автоматическое маппирование TTG](Tool-and-Gate-Maps#---автоматическое-маппирование-tool-to-gate-ttg)
- [Обход филамента](Filament-Bypass)
- [Обнаружение окончания/засора](Clog-Runout-EndlessSpool)
  - [Опциональный энкодер](Clog-Runout-EndlessSpool#---опциональный-энкодер)
  - [Endless Spool](Clog-Runout-EndlessSpool#---endlessspool)
  - [Мониторинг расхода](Clog-Runout-EndlessSpool#---мониторинг-расхода)
- [Счётчики потребления](Statistics-and-Consumption-Counters#---счётчики-потребления)
- [Синхронизированная шестерня/экструдер](Synchronized-Gear-Extruder)
  - [Сенсоры обратной связи синхронизации](Synchronized-Gear-Extruder#---опции-сенсоров-обратной-связи-синхронизации) :new:

<details open><summary><b>11. Быстрые справочники</b></summary>

- [Справочник конфигурации](Configuration-Reference)
  - [mmu.cfg](Configuring-mmu.cfg)
  - [mmu_hardware.cfg](Configuring-mmu_hardware.cfg)
  - [mmu_parameters.cfg](Configuring-mmu_parameters.cfg)
  - [mmu_macro_vars.cfg](Configuring-mmu_macro_vars.cfg)
- [Справочник команд](Command-Reference)
- [Переменные принтера Klipper](Printer-Variables)

</details>

[**12. Диагностика**](Troubleshooting-and-Common-Issues)<br>
[**13. FAQ**](FAQ)<br>
[**14. Справочник плат MCU**](Mcu-Reference) :new:<br>
[**15. Журнал изменений**](Change-Log)<br>
[**Happy Hare Discord**](https://discord.gg/98TYYUf6f2)
