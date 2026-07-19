# arduino-beken-spi-flasher

I just lost patience trying to make spidev work on Armbian with the latest kernel, so I wrote a SPI flasher for Arduino based on existing scripts for setting BK72XX into SPI flash mode.

I just needed this to reflash a working bootloader on Beken based A9 cameras, is possible other things are broken or will not work. Use at your own risk!

## Connections
```
Arduino     <------>     BK72XX
13 (SCK )   <------>     CLK/TCLK/TCK
12 (MISO)   <------>     SO/MISO/TDO
11 (MOSI)   <------>     SI/MOSI/TDI
10 (CS  )   <------>     CS/TMS
 9 (RST)    <------>     CEN
```
Naming could change depending on PCB silkscreen

## Pro Micro (ATmega32U4) variant

`beken_flasher_promicro.ino` is the same sketch adapted for the Arduino Pro Micro /
Micro (ATmega32U4). Hardware SPI on the 32U4 is on different pins than the Uno:

```
Pro Micro        BK72XX
D15 (SCK )  -->  CLK/TCLK/TCK
D14 (MISO)  -->  SO/MISO/TDO
D16 (MOSI)  -->  SI/MOSI/TDI
D10 (CS  )  -->  CS/TMS
D9  (CEN )  -->  CEN
GND         -->  GND
```

The 32U4 `Serial` is native USB CDC, so the baud rate passed to `Serial.begin()`
(and to `flash_tool.py --baud`) is irrelevant — any value works, USB handles the
throughput. `1000000` is fine and faster than the Uno's UART.

## Usage

1. Flash the Arduino board with the `.ino` project (`beken_flasher.ino` for Uno,
   `beken_flasher_promicro.ino` for Pro Micro), use Arduino IDE or Arduino CLI.
2. Install Python libs:
```
python3 -m venv .venv
source .venv/bin/activate
pip3 install -r requirements.txt
```
3. Reading:
```
python3 flash_tool.py --port /dev/ttyUSB0 --baud 1000000 read 0 dump.bin
```
4. Writing
```
python3 flash_tool.py --port /dev/ttyUSB0 --baud 1000000 write 0 dump.bin
```
5. 
## Limitations

- Configured to work only with XTX flash chips on BK7252 QFN48 chips, change SPI ID for others.
- Not all Arduino boards support 1M baud rate, if you find connection problems try other baud rates. Change it on project and when calling the Python script.
```
  //Serial.begin(115200);
  //Serial.begin(500000);
  Serial.begin(1000000);
```
- Are really 250 `D2` bytes required?

