<p align="center">
  <img src="assets/banner.png" alt="Wiofy: Smart Distribution Board" width="100%">
</p>

<p align="center">
  <a href="#about"><kbd> 💡 About </kbd></a>&nbsp;
  <a href="#app"><kbd> 📱 App </kbd></a>&nbsp;
  <a href="#hardware"><kbd> 🔧 Hardware </kbd></a>&nbsp;
  <a href="#how-it-works"><kbd> ⚙️ How it works </kbd></a>&nbsp;
  <a href="#firmware"><kbd> 💾 Firmware </kbd></a>&nbsp;
  <a href="#roadmap"><kbd> 🗺️ Roadmap </kbd></a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=arduino,cpp,html,css,js" alt="Arduino, C++, HTML, CSS, JavaScript">
</p>

## About

Wiofy puts the smarts in the **distribution board** (the fuse box) instead of in each device.
A Wi-Fi module and switching relays sit next to the circuit breakers, so every circuit in the house
(sockets, lights, the water heater) can be turned on and off from your phone. Your existing appliances
keep working as they are, and you don't have to buy new "smart" ones.

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>⚡ The problem</h4>
      Homes and offices waste electricity because devices stay on with nobody around to switch them off.
    </td>
    <td width="33%" valign="top">
      <h4>🔌 The idea</h4>
      Switch at the circuit level, so every ordinary socket and light becomes controllable without replacing a single device.
    </td>
    <td width="33%" valign="top">
      <h4>👥 Who it's for</h4>
      Homes, especially older people and people with disabilities, and companies moving to smart offices.
    </td>
  </tr>
</table>

🥉 Wiofy won **3rd place in the m:tel Playground IoT Challenge**, organised by m:tel and ICT Hub.

## App

<p align="center">
  <img src="assets/app-preview.png" alt="Wiofy app mock: circuit switches, power usage, LDR automation" width="560">
</p>

The [mock app](docs/index.html) is a single HTML file with no dependencies. Open it in a browser and try it:

| | |
| --- | --- |
| 🔘 **Circuits** | Every circuit is a breaker-style module. Tap it to switch the relay on or off. |
| 📊 **Live usage** | Counters show how many circuits are on and the current power draw. |
| 🌙 **Auto light** | The hallway light switches on when it gets dark, using the same LDR threshold (`125`) as the firmware. |
| 🏠 **Scenes** | **All off** and **Leaving home** switch everything in one tap. |
| 📝 **Activity** | Every change is logged. |

> It's a UI concept. State is simulated in the browser. The competition prototype was controlled through the Blynk app.

## Hardware

<table>
  <tr>
    <td width="62%" align="center">
      <img src="assets/prototype.jpg" alt="Demo board with ESP8266, relays, circuit breakers, sockets and lamp holders"><br>
      <sub><b>Demo board:</b> breakers, relays and real loads on one panel</sub>
    </td>
    <td width="38%" align="center">
      <img src="assets/control-module.jpg" alt="Control module: Hi-Link power supply, NodeMCU and two relays in an enclosure"><br>
      <sub><b>Control module:</b> everything packed into one box</sub>
    </td>
  </tr>
</table>

| Part | Role |
| --- | --- |
| ESP8266 (WeMos D1 / NodeMCU) | Wi-Fi + control logic, connected to Blynk |
| Hi-Link 230 V → 5 V module | Powers the electronics straight from mains |
| 5 V relay modules | Switch the 230 V circuits on and off |
| B25 circuit breakers | Standard protection, same as in a real distribution board |
| LDR (photoresistor) | Ambient light sensor for automatic lighting |

### Concept: 3D-printed enclosure

<p align="center">
  <img src="assets/enclosure-3d.jpg" alt="3D render of the Wiofy control module in a 3D-printed enclosure with status LEDs" width="100%">
</p>

The next step for the control module is a 3D-printed case with a light-pipe ring, status LEDs
(`PWR`, `WiFi`, `CH1`, `CH2`), side vents and cable glands for the mains input and switched outputs.

## How it works

```mermaid
flowchart LR
    phone["📱 Phone app"] -- Wi-Fi / Blynk cloud --> esp["ESP8266"]
    ldr["LDR sensor"] -- A0 --> esp
    esp -- GPIO --> relays["Relay modules"]
    breakers["Circuit breakers"] --> relays
    relays --> c1["💡 Lights"]
    relays --> c2["🔌 Sockets"]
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
3. Select your board, then flash it and open the Serial Monitor at `9600` baud to watch the LDR readings.

> [!WARNING]
> The board switches **mains voltage (230 V)**. Only a qualified electrician should wire it into a real installation.

## Roadmap

The target design replaces the prototype with **control modules** that mount on the DIN rail next to
the breakers, so the smart part looks and installs like any other module in the distribution board.

- [x] Working prototype: Wi-Fi relay control + automatic lighting
- [x] Control module in an enclosure
- [x] App UI concept
- [ ] 3D-printed enclosure
- [ ] DIN-rail control modules, one per circuit
- [ ] Per-circuit power metering
- [ ] Schedules and scenes on the board itself
- [ ] Our own app instead of Blynk
