Bullet GCSS is a Internet-based ground control station system, which means that both the aircraft and the pilot needs to be connected to the internet.

![Network-Diagram](https://user-images.githubusercontent.com/17026744/104266799-21329c00-546f-11eb-8683-f210ffe56ae3.png)

The quick answer to that question is: **Around 250 KB per hour**, using the default settings.

But to understand this number, you have to know how Bullet GCSS works.

Bullet GCSS sends "messages" to the MQTT broker on a regular interval. The default interval for standard telemetry messages is 2 seconds, which means that every 2 seconds, the **modem device** will send this message type.

Additionally, at every 30 standard messages, it'll send one message for each waypoint loaded on a mission, which means that, if there's a mission loaded on INAV, every 60 seconds (standard telemetry message interval * 30) the **modem device** will send one message for each waypoint. If you have 10 waypoints, it'll send 10 messages, one after the other. Also, it'll send one additional message for the home point, and another addicional message if the mission ends with a RTH command.

Ok, so for now we have:
- One message every 2 seconds (30 messages per minute)
- N messages every minute (N is the waypoint count, +1 or +2, depending on the mission)

But what's the size of each message? It depends too.

### Standard telemetry messages

This type of message has every telemetry information, except for waypoint mission parameters. Some of the data that can be sent on this message type:
- Aircraft attitude information (roll angle, pitch angle)
- Aircraft GPS coordinates and Home point coordinates
- Aircraft Ground Speed, Vertical Speed, Altitude
- Battery voltage, power consumption, used battery capacity
- Flight mode, aircraft name (Callsign), Failsafe State, Navigation state
- and LOTs of other telemetry data.

But the modem device will not send all the data on every single message. It'll send only what changed since the last message.
If aircraft speed didn't change, it will not send this information again immediately. If battery voltage also didn't change, it'll not send it neither.

But there's a catch: With every message sent, modem will send SOME fields that was already sent, even if this particular field didn't change. It allows a user to open the UI at any time, even if the aircraft is already flying, and the UI will gradually filling all the needed information to present on the screen.

This way, at any given time, user can open the UI and, in less than 15 seconds, get it completely filled with current aircraft status.

Ok, so now you probably is thinking that is impossible to predict the messages sizes. Yes, that's true. But by my experience, each message has **an average of 110 bytes**. Some can get really small (less than 50 bytes), but some has more than 200 bytes.

This message is sent, by default, every 2 seconds. Which means 1800 messages per hour, with an average of 110 bytes per message, 198KB.
You can change this to 1 second, or even less... But don't go too fast on this, because the 2G network is not as much reliable as 4G and can easily become too busy to send your messages.

### Waypoint messages

Every 30 standard messages, the modem device will send the entire loaded mission (if any). Each waypoint will take an average of 50 bytes. So if you have 10 waypoints, you can expect another 500 bytes per minute on the default setting. Which gives another 30KB per hour.

