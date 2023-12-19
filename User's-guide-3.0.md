## General Description

![image](https://github.com/SequentMicrosystems/8mosind-rpi/assets/63238534/b4ef2190-7e49-4366-8fd4-22871210d0f9)

The 8-MOSFETS card is a stackable expansion card for Raspberry Pi. The card is compatible with all
Raspberry Pi versions from Zero to 5. It offers a compact and inexpensive solution for adding up to 64
MOSFETs to your Raspberry Pi project.

Pluggable connectors make the 8-MOSFETS card easy to use when multiple cards are stacked up. Four
MOSFETS are optimized for current and can switch up to 10A and 48VDC. The other four MOSFETS are
optimized for voltage and can switch up to 300VDC and 4A. Status LEDs show when MOSFETs are on or
off.

Each MOSFET has a corresponding LED installed on the long side of the card which turns on when the
MOSFET is energized. A LED also shows when power is applied to the board. A pushbutton permits the
user to issue a command to Raspberry Pi or to shut it down (a script is required for the desired
application).

The 8-MOSFET card has also an RS485 driver which can communicate with other industrial equipment
using the MODBUS protocol.

Mechanically, the 8-MOSFET card adheres to the Sequent Microsystems Modular Industrial format. It
can be installed in the free 3D printable stackable enclosure. All the cards in this format have the same
mechanical specifications.


## Features

- Eight MOSFETs with Status LEDs
- Pluggable Connectors 26 - 16 AWG wires
- 4 High Current (HC) Loads @ 10 A/ 24 VDC
- 4 High Voltage (HV) Loads @ 2 A/ 240 VDC
- RS485 Port with TVS protection
- Reverse polarity power supply protection
- General purpose pushbutton
- All mounting hardware included: brass stand-offs, screws and nuts
- Software self-test
- Command Line, Node-RED and Python Drivers

Up to eight 8-MOSFETS cards can be stacked on top of one Raspberry Pi. The 8-MOSFETS cards share a
serial I2C bus using only two of the Raspberry Pi’s GPIO pins to manage all eight cards. This feature
leaves the remaining 24 GPIOs available for the user.


## What's In Your Kit

1. 8 - MOSFETS add-on card for Raspberry Pi

![image](https://github.com/SequentMicrosystems/8mosind-rpi/assets/63238534/1cf35dd8-60ba-41ab-b739-f19377188be0)

2. Mounting hardware
   - Four M2.5x18mm male-female brass standoffs
   - Four M2.5x5mm brass screws
   - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/8mosind-rpi/assets/63238534/50c50105-7643-40d6-825c-19cd1d51cc57)

3. Two jumpers.

![image](https://github.com/SequentMicrosystems/8mosind-rpi/assets/63238534/91231c49-af56-403a-b1de-e570dc17b355)

> You do not need the jumpers when using only one card. See [Stack Level Jumpers](#stack-level-jumpers) section if you plan to use multiple cards.

4. All the required female mating connectors.

![image](https://github.com/SequentMicrosystems/8mosind-rpi/assets/63238534/7971eb41-cc27-4801-9de3-5143704d0fcf)


## Quick Start-up Guide

1. Plug your 8-MOSFETS card on top of your Raspberry Pi and power up the system using only one
    5V/3A power supply.
2. Enable I2C communication on Raspberry Pi using raspi-config.
3. Install the 8-MOSFETS software from github.com:
```bash
cd
git clone https://github.com/SequentMicrosystems/8mosfet-rpi.git
cd 8mosfet-rpi
sudo make install
```
4. Run the software:
```bash
8mosfet
```
> The program will respond with a list of available commands.
5. Connect your load between pin 2 of any of the load connectors and the positive side of your
    external power supply.
6. Connect the negative side of your external power supply to pin 1 of the output connectors.
7. Turn on and off the load using the corresponding command.

![image](https://github.com/SequentMicrosystems/8mosind-rpi/assets/63238534/118fb712-0c23-455d-8352-e7aa24d2a9cd)


## Board Layout

![image](https://github.com/SequentMicrosystems/8mosind-rpi/assets/63238534/2a3e1f99-10ca-42c4-99a0-33cf3d2d2523)

Your 8-MOSFETS card comes with appropriate mounting hardware. Up to eight 8-MOSFETS cards can be
stacked on top of one Raspberry Pi. Eight LEDs indicate the status of their respective MOSFET. An LED is
lit when the corresponding MOSFET is energized. The General Purpose Pushbutton GPB is connected to
pin 37 of the Raspberry Pi GPIO connector (GPIO26). In order to use the pushbutton you need to write a
shell script to accomplish the desired function.

All MOSFETS have the open drain output and two ground signals brought out to pluggable connectors.

The three right-most positions of the jumper block are used for selecting the stack level (see next
section). The left position is used for the RS485 port. The port is driven by the serial pin of Raspberry Pi.
Install the jumper if you want to use the RS485 port. Remove the jumper if the serial port of Raspberry
Pi is used for another purpose.


## Stack Level Jumpers

Up to eight 8-MOSFETS cards may be stacked on your Raspberry Pi module. The card occupies the
address space 0x 38 - 0x3F. Each card is identified by jumpers you install to indicate the level in the stack.
Cards can be installed on Raspberry Pi in any order. The 3 position jumper is selecting the stack level of
the card, as follows:

![image](https://github.com/SequentMicrosystems/8mosind-rpi/assets/63238534/4ced89a0-9af2-40e7-bb61-67a35470b776)

## RS-485 Communication

The 8-MOSFETS cards card contains a standard RS485 transceiver which can be accessed by the serial
port of the Raspberry Pi. In order to enable communication, the jumper labeled RS485 on J2 connector
needs to be installed.


## Power Requirements

The 8-MOSFETS card requires +5V power, supplied either from the Raspberry Pi expansion bus, or from
its own pluggable connector. The MOSFETS are triggered using an on-board 12V power supply
galvanically isolated from the 5V power supply.

**Raspberry Pi** current consumption: 250 mA @ +5V (could be as high as 2A)

**8 - MOSFETS Card** current consumption: 25 mA @ +5V

The power connector which powers the 8-MOSFETS card can handle up to 4 A and is protected by a 3 A
resettable fuse. We recommend using a 5V regulated power supply rated at 3A or higher. The 8-MOSFET
card can be stacked up to eight levels. A multi-stack configuration can be powered from any of the
cards.


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/8mosind-rpi/assets/63238534/c1d4de85-5d58-4106-8333-1bee58b96d68)

The card is compatible with any card manufactured by Sequent Microsystems and can be mounted in
any order. You may also intermix cards from other vendors, assuming they do not use the same I2C
address. It can be installed in the 3d-printable modular enclosure available for download from our
website.

## Software Setup

1. Have your Raspberry Pi ready with the latest OS.

2. Enable I2C communication:

```bash
sudo raspi-config
```

![2023-12-04_19-56](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/9d883c0b-9eb9-4902-ad96-d86923c84aef)

![2023-12-04_19-57](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/b8744097-1821-44a4-ba3f-3cfb5255c7c2)

![2023-12-04_19-58](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/49451b08-fef6-4bb4-95df-2ae1f0ce5b5c)

2. Install CLI from github:

```bash
cd
git clone https://github.com/SequentMicrosystems/8mosfet-rpi.git
cd 8mosfet-rpi
sudo make install
```

3. Run the software:
```bash
8mosfet
```

> The program will respond with a list of available commands.

- After installing the software, you can update it to the latest version with the commands:

```bash
cd ~/8mosfet-rpi
git pull
sudo make install
```