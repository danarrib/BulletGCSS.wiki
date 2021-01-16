The User Interface (UI) is the part of Bullet GCSS that shows information to the UAV pilot.

The Bullet GCSS UI is a Progressive Web App (PWA), with means that it can both run directly on the SmartPhone Web Browser (Apple Safari, Google Chrome), or can be installed as an App on the SmartPhone home screen, and be used as any other regular App. It also works fine on computers.

![Deploy BulletGCSS UI on FPV Sampa](https://github.com/danarrib/BulletGCSS/workflows/Deploy%20BulletGCSS%20UI%20on%20FPV%20Sampa/badge.svg)

You can use [Bullet GCSS directly from FPV Sampa Website](https://bulletgcss.fpvsampa.com), or you can download it and [host on your own Web server](https://github.com/danarrib/BulletGCSS/wiki/Host-the-user-interface).

## User Interface components

Screen is always divided into 4 main parts: The Status lights, the Information Panel, the Map and the EFIS (Electronic Flight Information System). It's important that you learn how every of this parts works to enjoy all the Bullet GCSS capabilities.

### Status lights
![Status lights](https://user-images.githubusercontent.com/17026744/104824192-8cdd8600-582e-11eb-8221-e864b34b33db.png)

Status lights tells the overall health of the system and aircraft. Each icon has meaning:

#### Connection icon
There are 4 possible states:

Broken connection | Aircraft connection problem | Latency is too high | Connection ok
-- | -- | -- | --
<img src="https://user-images.githubusercontent.com/17026744/104824245-d75f0280-582e-11eb-9e88-fd8ebb16bb2d.png" width="50"> | <img src="https://user-images.githubusercontent.com/17026744/104824349-ae8b3d00-582f-11eb-8195-a8e9a2083754.png" width="50"> | <img src="https://user-images.githubusercontent.com/17026744/104824391-07f36c00-5830-11eb-85d5-371c31c84905.png" width="50"> | <img src="https://user-images.githubusercontent.com/17026744/104824418-4d179e00-5830-11eb-8c15-1b9b219979d1.png" width="50">
Means that the UI is not connected to the MQTT Broker. Without this connection, UI cannot receive any messages from aicraft. You should fix it by making sure your SmartPhone is connected to the Internet and by reviewing the MQTT Broker settings. | Means that the UI is connected to the MQTT Broker, but it's not receiving any messages for more than 30 seconds. It usually means that the aircraft is not sending any messages (due lack of connectivity or some other problem). | Means that both UI and Aircraft are connected to the MQTT Broker, but messages are taking too long to arrive. The yellow icon will show up if the last message sent from aircraft is more than 10 seconds old. | Means that both UI and Aircraft are connected to the MQTT Broker and messages are arriving on time.

#### Signal bars
Show the signal strength of the aircraft onboard modem.

Bad | Good | Excellent
-- | -- | --
<img src="https://user-images.githubusercontent.com/17026744/104824492-d929c580-5830-11eb-9f49-25b1686bcc4b.png" width="100"> | <img src="https://user-images.githubusercontent.com/17026744/104824495-db8c1f80-5830-11eb-8181-5e1bff06f641.png" width="100"> | <img src="https://user-images.githubusercontent.com/17026744/104824496-dd55e300-5830-11eb-898a-cb1293ea6ef5.png" width="100">
2 red bars | 3 yellow bars | 4 green bars

#### Radio controller signal strength

#### Aircraft battery

#### Aircraft GPS Health

#### Aircraft Hardware Health

### Information Panel

#### Callsign

#### Mode

#### UAV Location

#### Home distance

#### WP Mission

#### GPS Status

#### Battery Voltages

#### RSSI

#### Amp Draw

#### mAh Used

#### Throttle

#### Efficiency

#### Azimuth / Elevation

#### Uptime / Flight time

### Map

#### Home point

#### Mission Waypoints

#### User location

#### Aircraft

### EFIS

#### Artificial Horizon

#### Ground Speed

#### Altitude

#### Vertical Speed

#### Course

### Settings Menu

#### Broker Settings

#### Keep screen Awake

#### Mission Planner

#### Send command to UAV

#### Refresh App

#### Install on home screen



