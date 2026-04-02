#### Разделы страницы:

- [Популярные MCU](#популярные-mcu)
  - [BigTreeTech BTT MMB CAN v1](#bigtreetech-btt-mmb-can-v1)
  - [BigTreeTech BTT MMB CAN v2.0](#bigtreetech-btt-mmb-can-v20)
  - [Fysetc ERB v2](#fysetc-erb-v2)
  - [Mellow CAN v1](#mellow-can-v1)
  - [Mellow CAN v2](#mellow-can-v2)
  - [ERCF Easy Brd v1.1](#ercf-easy-brd-v11)
- [Прошивка](#прошивка)

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Популярные MCU

Ниже представлена коллекция справочных материалов, показывающая распиновку, нумерацию пинов и заметки по программированию прошивки для самых популярных MCU, используемых в конструкциях MMU

### BigTreeTech BTT MMB CAN v1

<p align="center"><img src="Mcu-Reference/MMB_CAN_v1.0_Pinout.jpg" alt="MMB_CAN_v1.0_Pinout"></p>

<details>
  <summary>Нажмите для подробностей о прошивке</summary>
  
Пожалуй, лучшее руководство доступно на сайте Esoterical:
**[Руководство по прошивке](https://canbus.esoterical.online/toolhead_flashing/common_hardware/BigTreeTech%20MMB%20CAN%20V1.0/README.html)**

</details>

<hr>
<br>

### BigTreeTech BTT MMB CAN v2.0

<p align="center"><img src="Mcu-Reference/MMB_CAN_v2.0_Pinout.png" alt="MMB_CAN_v2.0_Pinout"></p>

<details>
  <summary>Нажмите для подробностей о прошивке</summary>
  
Пожалуй, лучшее руководство доступно на сайте Esoterical:
**[Руководство по прошивке](https://canbus.esoterical.online/toolhead_flashing/common_hardware/BigTreeTech%20MMB%20CAN%20V2.0/README.html)**

</details>

<br>

### Fysetc ERB v2

<p align="center"><img src="Mcu-Reference/ERB_V2_Pinout_White.png" alt="ERB_v2_Pinout_White"></p>

Диаграмма подключений ERCF v2:
<p align="center"><img src="Mcu-Reference/ERB_v2_Connections.png" alt="ERB_v2_Connections"></p>

<details>
  <summary>Нажмите для подробностей о прошивке</summary>
  
Прочитайте [Заметки о прошивке](#---прошивка)

![flashing](Mcu-Reference/menuconfig_fysetc_erb_v2.png)

</details>

<hr>
<br>

### Mellow CAN v1

<p align="center"><img src="Mcu-Reference/Mellow_CAN_v1.png" alt="Mellow_CAN_v1"></p>

<details>
  <summary>Нажмите для подробностей о прошивке</summary>
  
Пожалуй, лучшее руководство доступно на сайте Esoterical:
**[Настройки прошивки](https://canbus.esoterical.online/toolhead_flashing/common_hardware/Mellow%20Fly%20ERCF/README.html)**

</details>

<hr>
<br>

### Mellow CAN v2

<p align="center"><img src="Mcu-Reference/Mellow_CAN_v2.png" alt="Mellow_CAN_v2"></p>

<details>
  <summary>Нажмите для подробностей о прошивке</summary>
  
Пожалуй, лучшее руководство доступно на сайте Esoterical:
**[Настройки прошивки](https://canbus.esoterical.online/toolhead_flashing/common_hardware/Mellow%20Fly%20SB2040/README.html)**

</details>

<hr>
<br>

### ERCF Easy Brd v1.1

<p align="center"><img src="Mcu-Reference/Easy_Brd_Pcb.jpg" alt="Easy_Brd_Pcb"></p>

<details>
  <summary>Нажмите для подробностей о прошивке</summary>
  
Прочитайте [Заметки о прошивке](#---прошивка)

![flashing](Mcu-Reference/menuconfig_easy_brd_v11.jpg))

</details>

<hr>
<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Прошивка

При использовании любого MCU с Klipper важно сначала прошить прошивку Klipper. Следуйте этим шагам для прошивки вашего MCU прошивкой Klipper:

> [!IMPORTANT] 
> Для MCU, использующих CANbus, следуйте [этому руководству](https://canbus.esoterical.online/toolhead_flashing.html).

1. SSH (PuTTy) на ваш Raspberry Pi
2. Выполните следующие команды:

    ```text
    cd ~/klipper
    make menuconfig
    ```

3. Введите настройки прошивки вашей платы MCU, как объяснено далее на этой странице.
4. Сохраните (Q)
5. Выполните следующую команду:

    ```text
    make flash FLASH_DEVICE=/dev/serial/by-id/<your-mcu-id>
    ```

> [!TIP]
> Чтобы найти серийный порт, откройте новое окно SSH, отключите контрольную плату и выполните:
>
> ```text
>  ls /dev/serial/by-id
> ```
>
> Затем подключите контрольную плату и выполните команду снова. Новая строка — это серийный адрес вашей контрольной платы.
