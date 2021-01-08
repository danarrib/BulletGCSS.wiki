In order to use Bullet GCSS, you'll need:
* An aircraft with an INAV-compatible flight controller board
* A TTGO T-Call Board and a SIM-Card with a data plan
* A SmartPhone or a computer with Internet connection

## Aircraft

![image](https://user-images.githubusercontent.com/17026744/104070490-c1759000-51e5-11eb-901e-03b07a787455.png)

Bullet GCSS was designed to work with [INAV](https://github.com/iNavFlight/inav). INAV is a Free and Open Source Flight Controller system what works remarkably well on multirotors and fixed wing aircrafts. 

Bullet GCSS do not provide any flying capabilities to the aircraft, this is the role of the Flight Controller. Bullet GCSS, however, keeps an active communication channel to the Flight Controller, so they can exchange telemetry data and commands.

## TTGO T-Call Board

![image](https://user-images.githubusercontent.com/17026744/104070497-c63a4400-51e5-11eb-8bb7-102ff29219f4.png)

It's an inexpensive prototyping device that contains an ESP32 MCU (Microcontroller Unit), a SIM800L GPRS Modem, and all the necessary electronics and connections to make this two main components work together.

The ESP32 is a 32-bit dual-core microcontroller that works at 240Mhz and has 4MB of Flash memory and 8MB of RAM. It also has onboard WiFi and Bluetooth LE.

SIM800L is a Quad-band GPRS Modem, capable of connecting to a cellular network at 850, 900, 1800 or 1900 Mhz frequencies. It's a 2G modem, so be aware of that. Most countries in the world still supports 2G cellular communications, but it's fading away, so check if there's 2G coverage where you're planning to use it.

[You can buy a TTGO T-Call board using this link](https://www.banggood.com/custlink/DDvySdDajK).

## SmartPhone or Computer

The best way to use the Bullet GCSS is on the SmartPhone. It's convenient to have a small screen near the control radio, so the pilot can easily see the telemetry data from the aircraft. SmartPhone also provides it's own location to the Bullet GCSS. A computer is bucky and a lot more difficult to deal piece of hardware, specially at a remote location without grid power and internet connection.

If you need to use the computer anyway, there's no problem. Bullet GCSS will work just as fine.

Any Android SmartPhone or iPhone should work just fine with Bullet GCSS. The user interface is built in pure HTML5, and it opens inside the Web Browser just as any other regular website. It may be a bit CPU-heavy since it renders a map and a EFIS on the Browser, but it should not be a problem to any modern device (from the last ~4 years).

![iphone_horizontal](https://user-images.githubusercontent.com/17026744/104070702-43fe4f80-51e6-11eb-94ed-70e88d01d129.png)
