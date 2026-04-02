# Быстрый старт QuattroBox

**Разделы страницы:**

- [Клонирование репозитория Happy Hare](#---клонирование-репозитория-happy-hare)
- [Запуск установщика](#---запуск-установщика)
- [Конфигурация](#---конфигурация)

Это руководство по быстрому старту объясняет, как установить прошивку Happy Hare для использования с модульной мультиматериальной системой [Quattrobox](https://github.com/Batalhoti/QuattroBox). 

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Клонирование репозитория Happy Hare

Сначала загрузите репозиторий Happy Hare на ваш Raspberry Pi с помощью инструмента `git`. Войдите на ваш Raspberry Pi через SSH (PuTTy на Windows):

```text
ssh pi@klippy.local
```

> [!NOTE]
> Замените `klippy.local` на hostname вашего Raspberry Pi. Если вы используете другое имя пользователя вместо `pi`, замените `pi` на ваше пользовательское имя.

Теперь склонируйте репозиторий Happy Hare на ваш Raspberry Pi:

```text
cd ~
git clone https://github.com/moggieuk/Happy-Hare.git
```

Happy Hare теперь загружен на ваш Raspberry Pi. Следующий шаг — установка.

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Запуск установщика

Для установки прошивки Happy Hare выполните следующие команды на вашем Raspberry Pi через SSH:

```text
cd ~/Happy-Hare
./install.sh -i
```

Это откроет интерактивный установщик. Вам будет представлено несколько опций, каждая из которых объяснена ниже.

### 1. Тип MMU

Это тип MMU, который вы настраиваете. В данном случае это QuattroBox. Найдите его в списке и введите номер, указанный рядом с ним.

<p align="left"><img src="Quick-Start-QuattroBox/quattrobox_questions.png"></p>

### 2. Количество гейтов

Затем установщик спросит количество гейтов. Это соответствует количеству филаментных блоков, настроенных на вашем QuattroBox. Введите номер и нажмите Enter.

> [!NOTE]
> На скриншоте ниже присутствуют четыре линии, поэтому вводится число `4`.

<p align="left"><img src="Quick-Start-QuattroBox/quattrobox_gates.png"></p>

### 3. Контрольная плата

Далее установщик спросит, какую контрольную плату вы используете. Если ваша плата есть в списке, введите номер рядом с её названием и нажмите Enter. Типичная плата, используемая с Quattrobox — плата MMB. Если нет, нажмите номер рядом с `Not in list / Unknown`.

<p align="left"><img src="Quick-Start-QuattroBox/quattrobox_mcu.png"></p>

### 4. LED

Выберите, хотите ли вы включить LED для вашего Quattrobox.

<p align="left"><img src="Quick-Start-QuattroBox/quattrobox_led.png"></p>

### 5. EndlessSpool

Выберите, хотите ли вы включить Endless Spool. Это позволит Happy Hare автоматически загружать другую катушку, если текущая катушка закончится.

<p align="left"><img src="Quick-Start-QuattroBox/quattrobox_endless.png"></p>

### 6. `printer.cfg`

Обычно устанавливается на `y` при новых установках Happy Hare и на `n` при существующих.

<p align="left"><img src="Quick-Start-QuattroBox/quattrobox_include.png"></p>

---

🎉 Happy Hare успешно установлен!

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Конфигурация

### `mmu.cfg`

Проверьте псевдонимы пинов в вашем `mmu/base/mmu.cfg`, вам нужно добавить несколько пинов для работы кнопок. Если вы используете MMB, вы можете скопировать следующую конфигурацию:

```yaml
EJECT_BUTTON_0=PC15,
EJECT_BUTTON_1=PC13,
EJECT_BUTTON_2=PC14,
EJECT_BUTTON_3=PB12,
```

> [!NOTE]
> Если эти пины применяются в `MMU_POST_GEAR`, их необходимо удалить

Если вы используете другую плату, установите правильные пины

### `mmu_hardware.cfg`

Проверьте сгенерированный `mmu/base/mmu_hardware.cfg`, чтобы убедиться в следующем:

- Пины направления шаговых двигателей правильные, инвертируйте при необходимости (добавляя/удаляя `!` по необходимости).
  - Если вы используете шаговый двигатель Nema 14, вам нужно изменить `run_current` и `gear_ratio`

    ```yaml
    [tmc2209 stepper_mmu_gear]
    run_current: 0.7

    [stepper_mmu_gear]
    gear_ratio: 50:10
    ```

- Настройте LED
  - По умолчанию LED настроены с `Quattro` в качестве логотипа и `Box` в качестве статуса.

    ```yaml
    [mmu_leds]
    exit_leds:   neopixel:mmu_leds (1-4)
    #entry_leds:  
    status_leds: neopixel:mmu_leds (5-14)
    logo_leds:   neopixel:mmu_leds (15-32)  
    frame_rate: 24
    ```

  - У нас есть возможность установить весь `QuattroBox` как статус, вот так:

    ```yaml
    [mmu_leds]
    exit_leds:   neopixel:mmu_leds (1-4)
    #entry_leds:  
    status_leds: neopixel:mmu_leds (5-32)
    #logo_leds:     
    frame_rate: 24
    ```

### Кнопки извлечения

Добавьте включение кнопок в ваш `printer.cfg`

 >[include mmu/addons/mmu_eject_buttons.cfg]

---

(Руководство по быстрому старту основано на шаблоне 3MS от 3DCoded)
