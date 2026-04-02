#### Специфические справочники конфигурации:

- [mmu.cfg](Configuring-mmu.cfg)
- [mmu_hardware.cfg](Configuring-mmu_hardware.cfg)
- [mmu_parameters.cfg](Configuring-mmu_parameters.cfg)
- [mmu_macro_vars.cfg](Configuring-mmu_macro_vars.cfg)

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Расположение файлов конфигурации

Файлы конфигурации Klipper для Happy Hare модульные и могут быть найдены в следующей структуре в директории конфигурации Klipper (обычно `~printer_data/config/`:

```yaml
mmu/
  mmu_vars.cfg

  base/
    mmu.cfg
    mmu_hardware.cfg
    mmu_parameters.cfg
    mmu_macro_vars.cfg
    mmu_software.cfg        # READ-ONLY
    mmu_sequence.cfg        # READ-ONLY
    mmu_leds.cfg            # READ-ONLY
    mmu_form_tip.cfg        # READ-ONLY
    mmu_cut_tip.cfg         # READ-ONLY
    mmu_state.cfg           # READ-ONLY

  optional/
    mmu_menu.cfg            # READ-ONLY
    mmu_ercf_compat.cfg     # READ-ONLY
    client_macros.cfg       # READ-ONLY

  addons/
    blobifier_hw.cfg
    blobifier.cfg           # READ-ONLY
    mmu_erec_cutter_hw.cfg
    mmu_erec_cutter.cfg     # READ-ONLY
```

Это делает минимальное включение в ваш printer.cfg простым и гарантирует правильный порядок загрузки!
> [include mmu/base/\*.cfg]

Если вы используете опциональные модули, они должны появиться после вышеуказанного, например:
> [include mmu/base/\*.cfg]<br>
> [include mmu/optional/client\_macros.cfg]<br>
> [include mmu/optional/menu.cfg]<br>
> [include mmu/optional/blobifier\*.cfg]<br>

> [!IMPORTANT]  
> Некоторые файлы конфигурации помечены как `READ-ONLY`. Они не предназначены для редактирования пользователем — если вы хотите изменить поведение за пределами встроенной расширяемости, вы должны скопировать логику в макросы с собственным именем и установить опции в `mmu_parameters.cfg`, чтобы указывать на них вместо этого.<br>
> Остальные файлы `cfg` предназначены для редактирования, чтобы обеспечить конфигурацию и кастомизацию.

  | Файл | Описание | Редактирование? |
  | ---- | ----------- | ----- |
  | `mmu_vars.cfg` | Используется для сохранения состояния и определённой динамической конфигурации | :warning: |
  | `mmu.cfg` | Конфигурация расположения устройства контрольной платы (mcu) и псевдонимы для пинов контрольной платы | [Да](Configuring-mmu.cfg) |
  | `mmu_hardware.cfg` | Хранятся настраиваемые пользователем параметры оборудования | [Да](Configuring-mmu_hardware.cfg) |
  | `mmu_parameters.cfg` | Основные параметры конфигурации для модуля Klipper | [Да](Configuring-mmu_parameters.cfg) |
  | `mmu_macro_vars.cfg` | Модульный файл конфигурации, управляющий работой всех поставляемых макросов | [Да](Configuring-mmu_macro_vars.cfg) |
  | `mmu_software.cfg` | Содержит основные макросы, используемые Happy Hare | |
  | `mmu_sequence.cfg` | Основные макросы для кастомизации последовательностей загрузки и выгрузки | |
  | `mmu_leds.cfg` | Основные макросы для управления LED | |
  | `mmu_form_tip.cfg` | Макросы по умолчанию для логики формирования кончика | |
  | `mmu_cut_tip.cfg` | Макросы по умолчанию для логики резки филамента в тулхеде | |
  | `mmu_state.cfg` | Макросы по умолчанию для обработки изменений состояния | |
  | `mmu_menu.cfg` | Опциональная конфигурация для добавления функций MMU на дисплеи типа 12864 | |
  | `mmu_ercf_compat.cfg` | Опциональная конфигурация для сохранения только синтаксиса команд в стиле ERCF **УСТАРЕЛО** | |
  | `client_macros.cfg` | Рекомендуемый, но всё ещё опциональный набор макросов PAUSE/RESUME/CANCEL\_PRINT | |
  | `blobifier_hw.cfg` | Содержит опции настройки оборудования для Blobifier | Да |
  | `blobifier.cfg` | Макросы по умолчанию для управления механизмом продувки Blobifier | |
  | `mmu_erec_cutter_hw.cfg` | Содержит опции настройки оборудования для резака филамента EREC | Да |
  | `mmu_erec_cutter.cfg` | Макросы по умолчанию для управления резаком филамента ERCF | |

Теперь, когда вы понимаете структуру и назначение каждого файла, вы можете перейти по ссылкам в верхней части этой wiki для получения подробных руководств по каждому файлу конфигурации...
