# Быстрый старт 3MS

**Разделы страницы:**

- [Клонирование репозитория Happy Hare](#---клонирование-репозитория-happy-hare)
- [Запуск установщика](#---запуск-установщика)
- [Конфигурация](#---конфигурация)

Это руководство по быстрому старту объясняет, как установить прошивку Happy Hare для использования с модульной мультиматериальной системой [3MS](https://github.com/3DCoded/3MS). 

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Клонирование репозитория Happy Hare

Сначала загрузите репозиторий Happy Hare на ваш Raspberry Pi с помощью инструмента `git`. Войдите на ваш Raspberry Pi через SSH (PuTTy на Windows):

```text
ssh pi@klippy.local
```

> [!NOTE]
> Замените `klippy.local` на hostname вашего Raspberry Pi. Если вы используете другое имя пользователя вместо `pi`, замените `pi` на ваше пользовательское имя.

Теперь склонируйте репозиторий Happy Hare на ваш Raspberry Pi:

> [!IMPORTANT]
> Пользователи серии K1 (K1, K1C, K1 Max и т.д.) должны вместо этого выполнить следующие шаги (спасибо **@trandanhlam**!):
>
> 1. Обновите Klipper, используя [это руководство]( https://github.com/K1-Klipper/installer_script_k1_and_max
) .
> 2. Обновите прошивку Klipper, используя [это руководство](https://github.com/cryoz/k1_mcu_flasher) и [эту прошивку](https://github.com/pellcorp/klipper/tree/master/fw/K1) .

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

Это тип MMU, который вы настраиваете. В данном случае это 3MS. Найдите его в списке и введите номер, указанный рядом с ним.

<img width="386" alt="Screenshot 2024-11-07 at 5 56 31 PM" src="https://github.com/user-attachments/assets/c37ef647-cf1d-4649-b9b4-b64341cf01f0">

### 2. Количество гейтов

Затем установщик спросит количество гейтов. Это соответствует количеству филаментных блоков, настроенных на вашем 3MS. Введите номер и нажмите Enter.

> [!NOTE]
> На скриншоте ниже присутствуют три филаментных блока, поэтому вводится число `3`.

<img width="389" alt="Screenshot 2024-11-07 at 5 59 20 PM" src="https://github.com/user-attachments/assets/ff437c53-152e-4fb7-8e3e-22876569673b">

### 3. Контрольная плата

Далее установщик спросит, какую контрольную плату вы используете. Если ваша плата есть в списке, введите номер рядом с её названием и нажмите Enter. Если нет, нажмите номер рядом с `Not in list / Unknown`. 

<img width="304" alt="Screenshot 2024-11-07 at 6 02 14 PM" src="https://github.com/user-attachments/assets/8a38becd-926d-4940-a25f-987172d0b435">

### 4. Последовательный порт

Установщик попытается найти последовательный порт вашей выбранной контрольной платы. Если отображаемый порт правильный, введите `y` и нажмите Enter. Если нет, введите `n` и нажмите Enter.

<img width="577" alt="Screenshot 2024-11-07 at 6 07 30 PM" src="https://github.com/user-attachments/assets/1af43a57-4905-44fa-901b-c4502d877717">

> [!TIP]
> Если вы не уверены в последовательном порте, откройте новое окно SSH, отключите контрольную плату и выполните:
>
> ```text
> ls /dev/serial/by-id
> ```
>
> Затем подключите контрольную плату и выполните команду снова. Новая строка — это серийный адрес вашей контрольной платы.

### 5. LED

Выберите, хотите ли вы включить LED для вашего 3MS.

<img width="433" alt="Screenshot 2024-11-07 at 6 10 05 PM" src="https://github.com/user-attachments/assets/dbaf5aa6-fcad-48c1-8d04-81b599f90a98">

### 6. EndlessSpool

Выберите, хотите ли вы включить Endless Spool. Это позволит Happy Hare автоматически загружать другую катушку, если текущая катушка закончится.

<img width="753" alt="Screenshot 2024-11-07 at 6 11 08 PM" src="https://github.com/user-attachments/assets/5be79a54-e869-4871-b6eb-cc0b2a8afaa7">

### 7. printer.cfg

Обычно устанавливается на `y` при новых установках Happy Hare и на `n` при существующих.

<img width="641" alt="Screenshot 2024-11-07 at 6 11 56 PM" src="https://github.com/user-attachments/assets/20cc31a1-5452-4390-b01c-5414408dacb0">

---
🎉 Happy Hare успешно установлен! Если вы выбрали одну из стандартных контрольных плат, вам не нужно следовать остальной части этого руководства. Вы можете продолжить с конфигурацией и калибровками [здесь](https://3ms.3dcoded.xyz/instructions/).
<p>
Если вы выбрали `Not in list / Unknown`, читайте далее.

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Конфигурация

Если вы не используете одну из стандартных контрольных плат, предоставляемых Happy Hare, вам нужно будет создать специфичную для 3MS конфигурацию для вашей контрольной платы.

### Конфигурация контроллера

Инструкции были перемещены в [Генератор конфигурации 3MS](https://link.3dcoded.xyz/configgenerator/)

<br>

> [!NOTE]  
> Вы можете продолжить с конфигурацией и калибровками [здесь](https://3ms.3dcoded.xyz/instructions/)
