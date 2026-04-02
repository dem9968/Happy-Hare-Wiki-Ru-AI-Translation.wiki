# Быстрый старт BoxTurtle

<p align="center"><img src="resources/tortoise-hare.png" alt='tortoise-hare' width='20%'></p>

**Разделы страницы:**

- [Клонирование репозитория Happy Hare](#---клонирование-репозитория-happy-hare)
- [Запуск установщика](#---запуск-установщика)

Это руководство по быстрому старту объясняет, как установить прошивку Happy Hare для использования с модульной мультиматериальной системой [BoxTurtle](https://github.com/ArmoredTurtle/BoxTurtle). 

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Терминология

Терминология для BoxTurtle и HappyHare немного отличается. Термины сопоставляются следующим образом:

| Термин BoxTurtle    | Термин Happy Hare |
| ----------------- | --------------- |
| Lane/Leg          | Gate (гейт)     |
| Trigger           | Pre-gate sensor (сенсор перед гейтом) |
| AFC Stepper       | Gear stepper (шаговый двигатель шестерни) |
| Load sensor       | Gear sensor (сенсор шестерни) |
| Hub sensor        | Gate sensor (сенсор гейта) |
| Tool start sensor | Extruder sensor (сенсор экструдера) |
| Tool end sensor   | Toolhead sensor (сенсор тулхеда) |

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

Это тип MMU, который вы настраиваете. В данном случае это BoxTurtle v1.0. Найдите его в списке и введите номер, указанный рядом с ним.

<img width="472" alt="Screenshot 2024-11-07 at 8 47 31 PM" src="https://github.com/user-attachments/assets/0fd54a7a-32ae-48c3-8508-7e4cbdea4e9a">

### 2. Количество гейтов

Затем установщик спросит количество гейтов. Это соответствует количеству филаментных блоков, настроенных на вашем BoxTurtle. Введите номер и нажмите Enter.

> [!NOTE]
> На скриншоте ниже присутствуют четыре линии, поэтому вводится число `4`.

<img width="410" alt="Screenshot 2024-11-07 at 8 51 24 PM" src="https://github.com/user-attachments/assets/203b94f1-9e71-4303-aa4b-4bddc1c12257">

### 3. Контрольная плата

Далее установщик спросит, какую контрольную плату вы используете. Если ваша плата есть в списке, введите номер рядом с её названием и нажмите Enter. Типичные платы, используемые с BoxTurtle — платы MMB или AFC Lite. Если нет, нажмите номер рядом с `Not in list / Unknown`. 

<img width="410" alt="Screenshot 2024-11-07 at 8 48 11 PM" src="https://github.com/user-attachments/assets/ca9faf84-5ba3-4f87-b256-5bd7f7d3c390">

### 4. Последовательный порт

Установщик попытается найти последовательный порт вашей выбранной контрольной платы. Если отображаемый порт правильный, введите `y` и нажмите Enter. Если нет, введите `n` и нажмите Enter.

> [!TIP]
> Если вы не уверены в последовательном порте, откройте новое окно SSH, отключите контрольную плату и выполните:
>
> ```text
> ls /dev/serial/by-id
> ```
>
> Затем подключите контрольную плату и выполните команду снова. Новая строка — это серийный адрес вашей контрольной платы.

<img width="577" alt="Screenshot 2024-11-07 at 6 07 30 PM" src="https://github.com/user-attachments/assets/1af43a57-4905-44fa-901b-c4502d877717">

### 5. LED

Выберите, хотите ли вы включить LED для вашего BoxTurtle.

<img width="433" alt="Screenshot 2024-11-07 at 6 10 05 PM" src="https://github.com/user-attachments/assets/dbaf5aa6-fcad-48c1-8d04-81b599f90a98">

### 6. EndlessSpool

Выберите, хотите ли вы включить Endless Spool. Это позволит Happy Hare автоматически загружать другую катушку, если текущая катушка закончится.

<img width="753" alt="Screenshot 2024-11-07 at 6 11 08 PM" src="https://github.com/user-attachments/assets/5be79a54-e869-4871-b6eb-cc0b2a8afaa7">

### 7. `printer.cfg`

Обычно устанавливается на `y` при новых установках Happy Hare и на `n` при существующих.

<img width="641" alt="Screenshot 2024-11-07 at 6 11 56 PM" src="https://github.com/user-attachments/assets/20cc31a1-5452-4390-b01c-5414408dacb0">

### 8. `mmu.cfg`

Проверьте псевдонимы пинов в вашем `mmu/base/mmu.cfg`, чтобы убедиться, что они правильные. Псевдонимы пинов для платы AFC Lite должны совпадать с теми, что используются официальным ПО AFC. При использовании MMB они могут немного отличаться.

### 9. `mmu_hardware.cfg`

Проверьте сгенерированный `mmu/base/mmu_hardware.cfg`, чтобы убедиться в следующем:

- Пины направления шаговых двигателей правильные, инвертируйте при необходимости (добавляя/удаляя `!` по необходимости).
- Настройте LED
  - Стандартный BoxTurtle должен установить `chain_count: 4`
  - Установите `exit_range: 1-4`
  - Удалите `entry_range` и `status_index`

### 9. `mmu_parameters.cfg`

Здесь много что рассмотреть, но значения по умолчанию *должны* быть достаточными для начала. Если нет, следуйте комментариям в файле или просмотрите wiki для подробностей о различных функциях.

### 10. ESpooler

Проверьте `mmu/base/mmu_hardware.cfg`, раздел `[mmu_espooler mmu_espooler]`

<br>

Проверьте `mmu/base/mmu_parameters.cfg`, раздел `# ESpooler control ----`

- Каждая линия должна быть настроена с пином `rwd` для каждого гейта/линии.
- Если ваш MCU позволяет, вы можете настроить пин `fwd` для каждого гейта/линии.
- Вы также можете настроить пин `en`, если необходимо (платы AFC Lite используют пин enable).
В зависимости от вашего оборудования вам может потребоваться отключить `pwm` и `scale`.

Полное подробное руководство по настройке и использованию можно найти в разделе wiki [Поддержка Espooler](Espooler-Support)

### 11. Mainsail / Fluidd / KlipperScreen

Облегчите себе жизнь и настройте любимый UI:
- [Mainsail / Fluidd](Mainsail-Fluidd-Integration)
- [KlipperScreen](KlipperScreen)

### 12. Наслаждайтесь

Помните, что в wiki много деталей (но, возможно, придётся покопаться). Также не забудьте присоединиться к специализированному форуму Happy Hare: https://discord.gg/98TYYUf6f2

---

🎉 Happy Hare успешно установлен!

(Руководство по быстрому старту основано на шаблоне 3MS от 3DCoded)
