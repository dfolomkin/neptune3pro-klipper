## How to connect Pi and install Klipper

1 - download last Klipper https://github.com/bigtreetech/CB1/releases (the biggest file)\
2 - download imager https://www.raspberrypi.com/software/ \
3 - write image to sd-card\
4 - on sd-card open `./system.cfg` and set wifi creds

```
WIFI_SSID="your_wifi_name"
WIFI_PASSWD="your_wifi_password"
```

5 - insert sd-card into Pi and leave it there\

<<< Now Pi with Klipper is working and you can use UI http://192.168.0.169 (paste your Pi ip) and edit `printer.cfg`. But now it's disconnected from printer mainboard

6 - phisicaly connect Pi to printer mainboard via UART (check image ./img_uart_connection.png)\
7 - go to `printer.cfg` and change connection type\
from:

```
[mcu]
serial: /dev/ttyUSB0
```

to:

```
[mcu]
serial: /dev/ttyS0
```

8 - go to `printer.cfg` and change gcode files storage \
from:

```
[virtual_sdcard]
path: ~/gcode_files
```

to:

```
[virtual_sdcard]
path: /home/biqu/printer_data/gcodes/
```

9 - write already compiled `./ZNP_ROBIN_NANO.bin` (or built by youself) to another sd-card\
10 - insert this another sd-card directly into printer slot and wait up to 10 min

## How to build Robin firmware

You can build latest `./ZNP_ROBIN_NANO.bin` by youself

1 - connect to Pi via SSH

```
ssh biqu@192.168.0.169 (paste your Pi ip)
```

pass is also "biqu"

2 - run firmware configurator

```
cd klipper
make clean // clean previous build
make menuconfig // run configurator
```

choose these options in configurator:

```
[*] Enable extra low-level configuration options
Micro-controller Architecture: STMicroelectronics STM32
Processor model: STM32F401
Bootloader offset: 32Kib bootloader
Clock Reference: 8 MHz crystal
Communication interface: Serial (on USART2 PA3/PA2)
Baud rate for serial port: 250000
[ ] GPIO pins to set at micro-controller startup
```

and build firmware

```
make
```

3 - copy (WinSCP) `~/klipper/out/klipper.bin` to another sd-card and rename it to `ZNP_ROBIN_NANO.bin`

## Issue with dead mosfet

check images: ./img_n3pro_mcu_pins.png, ./img_n3pro_mosfet_connectors.png

default:

FAN1(PB0) - hotend fan + mcu fan\
FAN2(PA7) - model fan\
FAN3(PB9) - LED

custom:

x FAN1(PB0) - dead and unused (always 24v)\
FAN2(PA7) - model fan\
FAN3(PB9) - hotend fan\
24v - mcu fan (with buck converter 24->12v) + LED (with phisical switch)
