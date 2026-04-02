#### Разделы страницы:

- [EREC](#---erec-резак-филамента)
- [Blobifier](#---blobifier)
- [DC eSpooler](#---dc-espooler)
- [Кнопки извлечения](#---кнопки-извлечения)

Эта директория содержит возможные дополнения для вашей настройки MMU, поддержка которых поставляется с Happy Hare

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) EREC резак филамента

Дополнение, используемое для управления резкой филамента на MMU, а не на тулхеде
<img src="Addon-Feature-Setup/erec_logo.png" width=60%>

### Совместимость

**MMU:** ERCFv2 (но существует множество вариантов, и это будет работать с любым резаком филамента MMU, управляемым сервоприводом)<br>
**Принтер:** _Любой_

### Github

https://github.com/kevinakasam/ERCF_Filament_Cutter

### Конфигурация

1. Добавьте `[include mmu/addons/mmu_erec_cutter.cfg]` в ваш `printer.cfg`
1. Отредактируйте `mmu_erec_cutter.cfg` и `mmu_erec_cutter_hw.cfg` для работы с вашей настройкой
1. В `mmu_macro_vars.cfg` установите `variable_user_post_unload_extension : "EREC_CUTTER_ACTION"`

<hr>
<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Blobifier

Дополнение, используемое для создания капель продувки вместо использования башни протирки
<img src="Addon-Feature-Setup/blobifier.png" width=60%>

### Совместимость

**MMU:** _Любой_<br>
**Принтер:** Voron v2, другие в разработке

### Github

https://github.com/Dendrowen/Blobifier

### Конфигурация

1. Добавьте `[include mmu/addons/blobifier.cfg]` в ваш `printer.cfg`
1. Отредактируйте `blobifier.cfg` и `blobifier_hw.cfg` для работы с вашей настройкой
1. Установите `purge_macro: "BLOBIFIER"` в `mmu_parameters.cfg`
1. Опционально установите `variable_user_post_form_tip_extension : "BLOBIFIER_PARK"` в `mmu_macro_vars.cfg` для парковки сопла на поддоне во время замены. Обратите внимание, что всегда рекомендуется хотя бы z-hop при смене инструмента, чтобы тулхед немедленно поднимался над печатью. Прочитайте [Перемещение при смене инструмента](Toolchange-Movement) для подробностей. ПРИМЕЧАНИЕ: этот метод был превзойдён, и понимание конфигурации «парковки» в `mmu_macro_vars.cfg` — лучший метод.

<hr>
<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) DC eSpooler

Дополнение, используемое для управления eSpooler на базе DC-двигателя, который активен, когда MMU выгружен

### Совместимость

**MMU:** _Любой_<br>
**Принтер:** _Любой_

### Github

н/д

### Конфигурация

1. Добавьте `[include mmu/addons/dc_espooler.cfg]` в ваш `printer.cfg`
1. Установите `espooler_start_macro: MMU_ESPOOLER_START` в `mmu_parameters.cfg` для запуска движения eSpooler
1. Установите `espooler_stop_macro: MMU_ESPOOLER_STOP` в `mmu_parameters.cfg` для остановки движения eSpooler
1. Обновите `mmu/addon/dc_espooler_hw.cfg` для вашей конфигурации.

<hr>
<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Кнопки извлечения

Если MMU оснащён кнопкой извлечения на гейт (как QuattroBox), это дополнение используется для управления

### Совместимость

**MMU:** _Любой_ (если кнопки установлены)<br>
**Принтер:** _Любой_

### Github

н/д

### Конфигурация

1. Добавьте `[include mmu/addons/mmu_eject_buttons.cfg]` в ваш `printer.cfg`
1. Убедитесь, что пины кнопок извлечения определены:
  1. Добавьте псевдонимы `EJECT_BUTTON_x` в `mmu.cfg` или определите пины напрямую в `mmu_eject_buttons_hw.cfg`

<hr>
<br>

> [!IMPORTANT] 
> Для всех дополнений убедитесь, что вы всегда используете файлы «cfg» от Happy Hare, а не полученные из других источников, чтобы иметь последние изменения и исправления.
