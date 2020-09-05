*DEVELOPMENT REPO -- NOT THE ACTUAL WIKI!*
Wiki can be found here: [OpenFFBoard/Wiki](https://github.com/Ultrawipf/OpenFFBoard/wiki)
This is the OpenffBoard hardware page. It provides a overview of already approved hardware.

## Disclaimer

At the moment the software is far from finished. Features may not work completely or contain errors.
*THIS IS STILL IN DEVELOPMENT! NOTHING ON THIS PAGE IS GURANTEED TO WORK!*

## Table of Contents

[Disclaimer](#Disclaimer)
[General](#General)
[Board](#Board)
[Motors](#Motors)
[Motordriver](#Motordriver)
[Encoders](#Encoders)
[Steeringwheels](#Steeringwheels)
[Cables](#Cables)
[Misc](#Misc)

## General

The Open FFBoard is an open source force feedback interface with the goal of creating a platform for highly compatible simulation devices.
To enjoy it's full potential you need diffrent bits of hardware. Most notably a controler board aka. the openffboard, a motordriver, a motor and cables and a steeringwheel.
This page should provide you with an overview of tested hardware so you can decide whats usefull for your rig.
Buildinstructions can be found here [Setup](https://github.com/Ultrawipf/OpenFFBoard/wiki/setup)


## Board

The OpenffBoard is based around a STM32 and serves mainly as USB HID interface to the computer. It's firmware is open source [OpenffBoard-Firmware](https://github.com/Ultrawipf/OpenFFBoard).
Currently there is no option to buy the board (yet). But it's layout files and partslist can be found here [Hardware-Design](https://github.com/Ultrawipf/OpenFFBoard-hardware).
Therefor you are able to make one yourself or you can check the Discord for ongoing groupbuys [Discord](https://discord.gg/gHtnEcP).
<div align="center">
    <a href="https://github.com/Ultrawipf/OpenFFBoard-hardware">
        <img width="150" height="150" src="img/openFFboard_naked.jpg">
    </a>
</div>

To drive one of the motors listed beneath you'll need a Motordriver-Board [Motordriver](#Motordriver)

## Motors

**This project is still in development. Recommended motors are not guaranteed to work but are well established in the simracing community.**

| Name | Picture | Capabilities | Estimated price | Where to buy |
| ---  | ---     |      ---     |       ---       |       ---    |
| 130ST-10010<br>Small Mige | | Rated Power: 1000W<br>Rated Voltage: 220V<br>Rated Speed: 1000rpm<br>Rated Torque: 10Nm<br>Peak Torque: 20Nm<br>Torque coefficient: 2.2Nm/A | Please contact Mige directly for a quote.<br> The cost for shipping is significant.<br>Taxes and fees have to be paid. | Search for Mige on Alibaba.<br>It is not recommended to buy 3rd party. |
| 130ST-15015<br>Big Mige | | Rated Power: 2300W<br>Rated Voltage: 220V<br>Rated Speed: 1500rpm<br>Rated Torque: 15Nm<br>Peak Torque: 30Nm<br>Torque coefficient: 1.58Nm/A | Please contact Mige directly for a quote.<br> The cost for shipping is significant.<br>Taxes and fees have to be paid. | Search for Mige on Alibaba.<br>It is not recommended to buy 3rd party. |
| 80ST-M04025 | | Rated Power: 1000W<br>Rated Voltage: 220V<br>Rated Speed: 2500rpm<br>Rated Torque: 4Nm<br>Peak Torque: 12Nm<br>Torque coefficient: 0.9Nm/A | Please contact Mige directly for a quote.<br> The cost for shipping is significant.<br>Taxes and fees have to be paid. | Search for Mige on Alibaba.<br>It is not recommended to buy 3rd party. |
| SEM HR115C6 | | Rated Power: XXW<br>Rated Voltage: 530V<br>Rated Speed: 6000rpm<br>Rated Torque: XNm<br>Peak Torque: 6.8Nm<br>Torque coefficient: XNm/A |  | Used from e.g. Ebay |
| 34HS59-5004D<br>Stepper | | Amps/Phse: 5A<br>Voltage: 5V<br>Holding Torque: 13Nm<br>Step Angle: 1.8° | [stepperonline.com](https://www.omc-stepperonline.com/de/nema-34-schrittmotor-13-0nm-1841oz-in-w-bremse-reibmoment-4-0nm-566oz-in.html)  | ~120€ + Shipping (EU) |

**How to contact Mige?**

-Goto Mige on Alibaba: [Alibaba.com/mige](https://hzmgdj.en.alibaba.com/?spm=a2700.wholesale.cordpanyb.2.618c7790hddpKe)

-Login or create an account

-Click on "Contact supplier"

-Type in which servomotor you want, ask for its price including shipping for the motor, cables and the better 10k encoder (if you want the 10k encoder).

Lisa is very helpfull and will answer in no time.

## Motordriver

The plug and play motordriver board is based around a TMC4671. It's design and firmware is also opensource and can be found here [Hardware-Design](https://github.com/Ultrawipf/OpenFFBoard-hardware).
It's current capabilities and features can be found here [Motordriver-Board](https://github.com/Ultrawipf/OpenFFBoard/wiki/Motordriver-Board).

<div align="center">
    <a href="https://github.com/Ultrawipf/OpenFFBoard-hardware">
        <img width="150" height="150" src="img/tmcdriver.jpg">
    </a>
</div>

## Encoders

Encoders that can be used with the current development. Some encoders can only be used as SinCos encoders.

| Name | PPR/CPR | Estimated price | Where to buy |
| ---  |      ---     |       ---       |       ---    |
| CUI AMT103 | Depends on version.<br>Up to 2048ppr or 8192cpr | [Digikey.de](https://www.digikey.de/product-detail/de/cui-devices/AMT103-V/102-1308-ND/827016) | ~20€ + Shipping |
| AMT132 | Depends on version.<br>Up to 4096ppr or 16384cpr |  |  |
| E6B2CWZ6C | | | |
| AMS5115 | | | |
| EQN1325 | | | |

## Steeringwheels


## Cables


## Misc