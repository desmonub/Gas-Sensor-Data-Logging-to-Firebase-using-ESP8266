<p align="center"><picture>
  <source media="(max-width: 600px)" srcset="docs/header-phone.svg">
  <img src="docs/header.svg" width="960" alt="Gas Logger. A gas reading climbs and drops along a line, and the word Gas lights up whenever it is above 300.">
</picture></p>

I'm not working on this anymore. The code is here as I left it.

# Gas sensor logging to Firebase with an ESP8266

Reads an analog gas sensor on A0 and pushes the reading and a timestamp as JSON to the `/Gas` node of a Firebase Realtime Database. A reading above 300 prints "Gas" on the serial monitor.

## Setup

1. Add the ESP8266 boards URL from [Preferences & Libraries](Preferences%20%26%20Libraries.md) and install board package 3.x. It compiles with 3.1.2 and does not compile with 2.7.4.
2. Install the libraries: Firebase ESP8266 Client by mobizt (compiles with 4.4.17) and Time. That library brings its own JSON handling.
3. In [Gas Logger/Gas Logger.ino](Gas%20Logger/Gas%20Logger.ino), set `WIFI_SSID` and `WIFI_PASSWORD` at the top, and `database_url` and the legacy token in `setup()`. Don't commit the real values.
4. Upload and open the serial monitor at 115200.

The first push looks like this, under a key Firebase makes up:

```json
{ "gas_sensor_analog": 212, "timestamp": "37" }
```

## Known problems

- The timestamp is seconds since the board started, because the clock is never set.
- The JSON object is reused and `add()` appends to it, so each push is bigger than the last.
- There is no delay between readings.
- The Firebase library is marked deprecated by its author, and Firebase treats legacy database tokens as deprecated too. I have only checked that the sketch compiles.

A related build with temperature and humidity and an Android app is in [CAM](https://github.com/desmonub/CAM) and [CAMINFO](https://github.com/desmonub/CAMINFO).

## Licence

GPL-3.0, see [LICENSE](LICENSE).
