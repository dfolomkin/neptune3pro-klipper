## How to connect Pi and install Klipper

1 - download last Klipper https://github.com/bigtreetech/CB1/releases (the biggest file)\
2 - download imager https://www.raspberrypi.com/software/ \
3 - write image to sd-card\
4 - on sd-card open `./system.cfg` and set wifi creds

```
WIFI_SSID="your_wifi_name"
WIFI_PASSWD="your_wifi_password"
```

5 - insert sd-card into Pi and leave it there

<<< Now Pi with Klipper is working and you can use Mainsail UI http://192.168.0.169 (paste your Pi ip) and edit `printer.cfg`. But now it's disconnected from printer mainboard

6 - physicaly connect Pi to printer mainboard via UART (check image ./img_uart_connection.png)\
7 - in Mainsail UI go to `printer.cfg` and change connection type\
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

8 - in `printer.cfg` and change gcode files storage\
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

1 - connect to Pi via SSH (paste your Pi ip)

```
ssh biqu@192.168.0.169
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

## How to auto configure Input Shaping (Measuring Resonances)

Methodology ref - https://www.klipper3d.org/Measuring_Resonances.html

1 - connect ADXL345 to BTT PI using image ./img_btt_pi_gpio.png

|        | BTT PI                      | ADXL345 |        |
| :----- | :-------------------------- | :------ | :----- |
| black  | (20) GND                    | GND     | black  |
| red    | (17) 3.3V                   | VCC     | red    |
| orange | (24) PG12 GPIO204           | CS      | orange |
| yellow | (21) PH8 GPIO232, SPI1_MISO | SDO     | yellow |
| blue   | (19) PH7 GPIO231, SPI1_MOSI | SDA     | blue   |
| green  | (23) PH6 GPIO230, SPI1      | SCL     | green  |

2 - install soft on BTT PI (connect `ssh biqu@192.168.0.169`)

```
sudo apt update
sudo apt install python3-numpy python3-matplotlib libopenblas-dev
~/klippy-env/bin/pip install -v numpy
```

check for no error

```
~/klippy-env/bin/python -c 'import numpy;'
```

3 - go to `/boot/armbianEnv.txt` and enable line

```
overlays=hdmi spidev1_2
```

4 - in Mainsail UI go to `printer.cfg` and add (and save config after)

```
[mcu host]
serial: /tmp/klipper_host_mcu

[adxl345]
cs_pin: host:gpio204
spi_bus: spidev1.2

[resonance_tester]
accel_chip: adxl345
probe_points: 117,117,10
```

5 - on BTT PI check for the service

```
sudo systemctl status klipper-mcu.service
```

If u got an error like: `MCU 'host' error during config: Unable to open spi device` then updating all components (in Mainsail UI) can help

6 - in Mainsail UI use command `TEST_RESONANCES AXIS=X` and `TEST_RESONANCES AXIS=Y` separately

!Be ready to use `M112` to abort the test in case of emergency!

7 - on BTT PI run separately

```
~/klipper/scripts/calibrate_shaper.py /tmp/resonances_x_*.csv -o /tmp/shaper_calibrate_x.png
~/klipper/scripts/calibrate_shaper.py /tmp/resonances_y_*.csv -o /tmp/shaper_calibrate_y.png
```

U'll get shapers calculation and recommendation summary right in CLI

8 - or u can copy (e.g. via WinSCP) images `/tmp/shaper_calibrate_x.png` and `/tmp/shaper_calibrate_y.png` to PC and analyze graphs by youself

9 - add result shapers into `printer.cfg`

```
[input_shaper]
shaper_type_y = mzv
shaper_freq_y = 37.6
shaper_type_x = 2hump_ei
shaper_freq_x = 82.6
```

10 - disable lines in `printer.cfg`

```
# [mcu host]
# serial: /tmp/klipper_host_mcu

# Use those 2 sections just to auto-configure Input Shaper
# [adxl345]
# cs_pin: host:gpio204
# spi_bus: spidev1.2

# [resonance_tester]
# accel_chip: adxl345
# probe_points: 117,117,10
```

and disconnect ADXL345
