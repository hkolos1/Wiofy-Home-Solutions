<p align="center">
  <img src="assets/wiofy-logo.png" alt="Wiofy" width="420">
</p>

<h3 align="center">Smart Distribution Board</h3>

<p align="center">
  Control every socket and light in your home from your phone, including devices that aren't "smart".
  <br>
  🥉 <b>3rd place at the m:tel Playground IoT Challenge</b>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=arduino,cpp,html,css,js" alt="Arduino, C++, HTML, CSS, JavaScript">
</p>

---

## About

Wiofy puts the smarts in the **distribution board** (the fuse box) instead of in each device.
A Wi-Fi module and switching relays sit next to the circuit breakers, so every circuit in the house
(sockets, lights, the water heater) can be turned on and off remotely. Your existing appliances
keep working as they are, and you don't have to buy new "smart" ones.

**The problem:** households and offices waste electricity because devices stay on with nobody to switch them off.

**Who it's for:**

- **Homes**, especially older people and people with disabilities, who can switch things from the couch or from another city
- **Companies** moving to smart-office setups to save energy and manage buildings more easily

**What makes it different:** it controls ordinary, non-smart devices at the circuit level.

## App preview

<p align="center">
  <img src="assets/app.png" alt="Wiofy app mock: circuit switches, power usage, LDR automation" width="360">
</p>

The [mock app](docs/index.html) is a single HTML file with no dependencies. Open it in a browser to try it:

- Every circuit is a breaker-style module. Tap it to switch the relay on or off.
- Live counters show how many circuits are on and the current power draw.
- **Auto light (LDR):** the hallway light switches on when it gets dark, using the same `> 125` threshold as the firmware.
- Scenes: **All off** and **Leaving home**
- An activity log records every change.

> It's a UI concept. State is simulated in the browser. The competition prototype was controlled through the Blynk app.

## Prototype

<p align="center">
  <img src="assets/prototype.jpg" alt="Wiofy prototype board: ESP8266, relays, circuit breakers, sockets and lamp holders" width="760">
</p>

The prototype board built during m:tel Playground has:

| Part | Role |
| --- | --- |
| WeMos D1 (ESP8266) | Wi-Fi + control logic, connected to Blynk |
| 2× 5 V relay modules | Switch the 230 V circuits on and off |
| 6× B25 circuit breakers | Standard protection, same as in a real distribution board |
| LDR (photoresistor) | Ambient light sensor for automatic lighting |
| 2× E27 lamp holders + socket outlet | Test loads for lights and sockets |

## How it works

```mermaid
flowchart LR
    phone["📱 Phone app"] -- Wi-Fi / Blynk cloud --> esp["ESP8266"]
    ldr["LDR sensor"] -- A0 --> esp
    esp -- GPIO --> relays["Relay modules"]
    relays --> c1["💡 Lights"]
    relays --> c2["🔌 Sockets"]
    breakers["Circuit breakers"] --- relays
```

1. The ESP8266 connects to Wi-Fi and to Blynk, which turns the phone app into a remote control.
2. Each relay sits on one circuit, after its breaker. Switching the relay cuts or restores power to everything on that circuit.
3. The firmware reads the LDR on `A0` every loop, maps it to `0–255`, and switches the light relay automatically when it gets dark.

## Firmware

The source is in [`firmware/main.cpp`](firmware/main.cpp) (Arduino / ESP8266).

1. Install the **ESP8266** board package and the **Blynk** library in Arduino IDE.
2. Fill in your Blynk auth token and Wi-Fi credentials:
   ```cpp
   char auth[] = "your-blynk-token";
   char ssid[] = "your-wifi";
   char pass[] = "your-password";
   ```
3. Select your board (e.g. *WeMos D1 R1*), then flash it and open the Serial Monitor at `9600` baud to watch the LDR readings.

> ⚠️ The board switches **mains voltage (230 V)**. Only a qualified electrician should wire it into a real installation.

## Roadmap

The target design replaces the prototype with **control modules (UM)** that mount on the DIN rail next to
the breakers, so the smart part looks and installs like any other module in the distribution board.

- [x] Working prototype: Wi-Fi relay control + automatic lighting
- [x] App UI concept
- [ ] DIN-rail control modules, one per circuit
- [ ] Per-circuit power metering
- [ ] Schedules and scenes on the board itself
- [ ] Our own app instead of Blynk

## Team

| | |
| --- | --- |
| **Harun Kološ** | Software developer |
| **Mirza Avdić** | Hardware developer |
| **Azra Hadžić** | Administrative assistant |

Built during **m:tel Playground**, where it won 🥉 **3rd place in the IoT Challenge** (organised by m:tel and ICT Hub).
