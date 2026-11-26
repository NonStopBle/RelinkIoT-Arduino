# RelinkIoT for Arduino

Connect ESP32 and ESP8266 boards to **[Relink IoT](https://relink-iot.com)** and monitor or
control them from anywhere: send sensor readings, drive relays and LEDs, stream a camera,
update firmware over the air.

```
  ESP32 sensor ──┐                       ┌── Web dashboard (phone / PC)
                 ├──  relink-iot.com  ───┤
  Python script ─┤   (or direct P2P)     └── Android app
```

Every program that uses the same device token shares **virtual pins** (`V0`, `V1`, …).
A write from any of them reaches the others and the dashboard.

- **Encrypted** with your device key (ChaCha20-Poly1305).
- **Direct P2P** to the web dashboard and to other boards when the network allows it,
  with automatic relay fallback.
- **OTA firmware updates** from the dashboard.
- **Live camera and sound** on supported ESP32 boards (always peer-to-peer).
- **Non-blocking:** your sketch keeps running if WiFi or the server goes down.

## Supported boards

| Board | Status |
|---|---|
| ESP32, ESP32-S2, ESP32-S3, ESP32-C3, ESP32-C5, ESP32-C6, ESP32-P4 | Tested on hardware (ESP32) |
| ESP8266 | Builds and runs the examples, not yet tested on a real board |

Needs **Arduino-ESP32 core 3.x**. The library is precompiled and has no other
dependencies: the crypto code is already linked in.

## Install

**Arduino IDE:** *Tools → Manage Libraries…*, search **RelinkIoT**, click *Install*.

**PlatformIO** (`platformio.ini`):

```ini
lib_deps = https://github.com/NonStopBle/RelinkIoT-Arduino
```

## Quick start

1. **Create a device** on [relink-iot.com](https://relink-iot.com). Open it, go to
   *Datastreams* and add **V0** (Float) and **V1** (Integer).
   Add a **Label** widget on V0 and a **Slider** (0–255) on V1.
2. **Copy the token and key** from the device page.
3. **Open the example:** *File → Examples → RelinkIoT → BasicSensor*.
4. **Fill in** your WiFi name and password, token and key, then upload.
5. **Check it works:** the Label shows the A0 reading. Move the Slider and the LED dims.

Keep the server as **`relink-iot.com`**. Only change it if you run your own Relink server.

## API at a glance

```cpp
#include <WiFi.h>
#include <RelinkIoT.h>

#define WIFI_SSID       "YourWiFiName"
#define WIFI_PASS       "YourWiFiPassword"
#define DEVICE_TOKEN    "your-device-token"
#define DEVICE_ENC_KEY  "your-64-hex-character-key"
#define RELINK_SERVER   "relink-iot.com"
#define LED_PIN         2

RELINK_WRITE(V1) {                       // called when V1 changes
  analogWrite(LED_PIN, constrain(param.asInt(), 0, 255));
}

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  Relink.config(WIFI_SSID, WIFI_PASS);   // let Relink connect / reconnect WiFi
  Relink.begin(DEVICE_TOKEN, DEVICE_ENC_KEY, RELINK_SERVER);
}

void loop() {
  Relink.run();                          // keep this running: no long delay()
  static unsigned long last = 0;
  if (millis() - last >= 1000) {
    last = millis();
    Relink.virtualWrite(V0, analogRead(A0));
  }
}
```

- **Write a value:** `Relink.virtualWrite(V0, 21.5);` takes int, float or text.
- **Raw bytes:** `uint8_t rec[] = {10, 20, 30, 1}; Relink.virtualWrite(V2, rec, sizeof(rec));`
  (up to 58 bytes).
- **React to a change:** `RELINK_WRITE(Vn) { … }` with `param.asInt()`, `param.asFloat()`,
  `param.asString()`.
- **Your own WiFi** (static IP, WiFiManager…): skip `Relink.config()`. Relink registers
  whenever WiFi has an IP and pauses on a drop. See `WiFiEvents`.

Value types match the datastream types on the dashboard: Integer, Float, String, ByteArray.

## Examples

| Example | What it does | Datastreams to add |
|---|---|---|
| `BasicSensor` | Sends a reading to V0, dims an LED from V1 | V0 Float, V1 Integer, V2 Float |
| `Listen` | Prints everything the dashboard or other programs write | V0 Float, V1 Integer, V2 String, V3 ByteArray |
| `ByteArray` | Packs several readings into one write | V2, V3 ByteArray |
| `Bits` | 8-channel relay board on one pin, one Switch per bit | V5 UInt8 |
| `RelinkConfig` | Relink handles WiFi for you | V0 Float, V1 Integer |
| `WiFiEvents` | Your sketch handles WiFi, Relink follows | V0 Float, V1 Integer |
| `CameraStream` | Live camera, peer-to-peer | V10 Camera, V11 ByteArray |
| `AudioStream` | Live sound from the board's mic, talk back to a speaker | V0 Audio |
| `CameraStreamWithMic` | Camera and sound from one board | V10 Camera, V11 ByteArray, V0 Audio |

Every example starts with a header: which datastreams to add, which board, what you'll
see. The code then runs **1. settings → 2. connect → 3. handlers → 4. loop**.

The same examples exist for Python and C++, so an ESP32 running `ByteArray` can talk to a
script on a PC. Get them at [Relink-IoT](https://github.com/NonStopBle/Relink-IoT).

## ESP32 flash size

With OTA and the direct web link, the sketch is about 1.1 MB. On a 4 MB ESP32 the default
partition table leaves little room, so use the bigger one shipped with the library
(`partitions/relink_4mb_ota.csv`, two 1.94 MB app slots):

- **Arduino IDE:** copy `partitions/relink_4mb_ota.csv` into your sketch folder as
  `partitions.csv`, and pick *Tools → Partition Scheme → Minimal SPIFFS*.
- **PlatformIO:** `board_build.partitions = <path to relink_4mb_ota.csv>`

Changing the partition table needs one upload over USB. OTA works after that.

## Camera and sound

- **Boards:** XIAO ESP32S3 Sense or AI-Thinker ESP32-CAM for the camera; any ESP32 with an
  I2S/PDM mic for sound.
- **PSRAM is required** for the camera: *Tools → PSRAM → OPI PSRAM* (XIAO ESP32S3) or
  *Enabled* (ESP32-CAM).
- **Nothing to turn on:** camera support is built in on ESP32, ESP32-S2 and ESP32-S3. A
  sketch that never uses the camera links none of it.
- Camera and sound always go peer-to-peer and never pass through the server.

## Troubleshooting

| Problem | Check |
|---|---|
| Device never shows online | Token and key copied exactly (the key is 64 hex characters); server is `relink-iot.com`; the network allows outgoing UDP |
| Dashboard writes don't arrive | `Relink.run()` is called all the time, with no long `delay()` in `loop()`; the datastream exists for that pin |
| Values show the wrong type | The datastream type (Integer / Float / String / ByteArray) matches what you write |
| "Sketch too big" on ESP32 | Use the bigger partition table, see [ESP32 flash size](#esp32-flash-size) |
| Camera fails with "frame buffer malloc failed" | PSRAM is enabled in *Tools → PSRAM* |
| Camera shows nothing | Supported camera board (ESP32 / S2 / S3), V10 Camera and V11 ByteArray added |

## License

Third-party licenses are in `THIRD_PARTY_NOTICES.txt`.

---

Made by **Rezier Labs** · [relink-iot.com](https://relink-iot.com)
