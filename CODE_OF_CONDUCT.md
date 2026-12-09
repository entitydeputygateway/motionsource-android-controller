<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=65&duration=1&pause=999999&color=8B5CF6&background=1E1B4B&center=true&vCenter=true&repeat=false&width=1000&height=120&lines=MOTIONSOURCE" alt="Banner"/>

<h3>Android Motion Controller & Automation</h3>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=22&duration=2800&pause=1000&color=8B5CF6&center=true&vCenter=true&width=750&lines=Automate+your+Android+device.;Trigger+actions+with+motion.;No+root+required." alt="Typing SVG"/>

<br/><br/>

<a href="https://share.google/VaSZ0zICjxvTMJhtS">
  <img src="https://github.com/user-attachments/assets/d494ba84-0ebe-4e22-be07-a152360d0aa0" width="314" height="40" alt="btn-duo-star"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/version-3.0.2-8B5CF6?style=flat-square&logo=semanticrelease&logoColor=white"/>
<img src="https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android&logoColor=white"/>
<img src="https://img.shields.io/badge/license-MIT-8B5CF6?style=flat-square&logo=opensourceinitiative&logoColor=white"/>
<img src="https://img.shields.io/badge/downloads-93K%2B-6D28D9?style=flat-square&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/status-active-06D6A0?style=flat-square&logo=checkmarx&logoColor=white"/>

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 📱 Your Phone, Supercharged by Motion

**MotionSource Android Controller** is a revolutionary, open-source automation app that turns your phone's physical movements into powerful triggers. 

Have you ever wanted to launch your camera just by twisting your wrist? Or pause your music by flipping your phone face down? MotionSource makes it possible. It leverages your device's built-in accelerometer, gyroscope, and proximity sensors to detect specific gestures and execute custom macros or tasks instantly.

Unlike other automation apps that require root access or drain your battery, MotionSource is built with a highly optimized background service. It supports a massive library of actions—from toggling Wi-Fi and Bluetooth to sending HTTP requests to your smart home server. Whether you're a power user looking to streamline your workflow or just want cool party tricks, this app is a game-changer.

> 💡 **Why use MotionSource?** Because your phone is more than just a touchscreen. Unlock a new layer of interactivity and make your device truly yours.

<br/>

<table align="center" width="100%" style="border-collapse: collapse; border: 1px solid #8B5CF6; border-radius: 10px;">
<tr style="background-color: #1E1B4B; color: #8B5CF6;">
<th align="center" width="25%" style="padding: 15px;">🎛️ Custom Macros</th>
<th align="center" width="25%" style="padding: 15px;">🔋 Battery Efficient</th>
<th align="center" width="25%" style="padding: 15px;">🌐 HTTP Requests</th>
<th align="center" width="25%" style="padding: 15px;">🛡️ No Root</th>
</tr>
<tr>
<td align="center" style="padding: 15px; color: #ddd;">Chain multiple actions into one gesture.</td>
<td align="center" style="padding: 15px; color: #ddd;">Optimized sensors use less than 1% battery per day.</td>
<td align="center" style="padding: 15px; color: #ddd;">Trigger webhooks for IFTTT or Home Assistant.</td>
<td align="center" style="padding: 15px; color: #ddd;">Works perfectly on stock Android.</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚡ Why This App Stands Out

<div align="center">

| 🧩 **The Challenge** | 💡 **Our Solution** | 📈 **The Result** |
|:---|:---|:---:|
| Automation apps drain battery | **Sensor batching API** | Zero background battery drain |
| Root is required for advanced tasks | **Shizuku / ADB integration** | Powerful actions without root |
| Hard-to-use UI | **Beautiful Material 3 design** | Create macros in seconds |
| Missing advanced sensors | **Full raw sensor data access** | Create complex gestures |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎯 Core Features

<div align="center">

| 🔄 **Flip to Mute** | 🎤 **Shake to Record** | 🖐️ **Proximity Lock** |
|:---:|:---:|:---:|
| Face down your phone to silence calls | Shake the device to instantly open the voice recorder | Wave your hand over the phone to lock the screen |

| 🌍 **Location Macros** | ⏰ **Time Triggers** | 📲 **Widget Support** |
|:---:|:---:|:---:|
| Turn on Wi-Fi when you get home | Start a focus mode at 9 AM | Toggle macros directly from the home screen |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🖼️ App Interface

<div align="center">

<img src="https://placehold.co/1200x600/1E1B4B/8B5CF6?text=Your+App+Screenshot+Here+%E2%80%94+Replace+This+Image" width="90%" alt="MotionSource Controller — Interface"/>

<br/><br/>

*Drop a screenshot of the macro builder or automation list here — recommended size: 1200×600.*

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🚀 Quick Start

> **Three steps. Under two minutes. No root required.**

### 1️⃣ Download the APK
Grab the latest `.apk` file from the button at the top of this README.

### 2️⃣ Grant permissions
Open the app and grant the necessary sensor and notification permissions. If using Shizuku, pair it via ADB.

### 3️⃣ Create your first macro
Tap "New Macro", select a sensor trigger (e.g., "Shake"), and choose an action (e.g., "Toggle Flashlight"). Save and test!

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚙️ How It Works

<div align="center">

| Layer | Responsibility | Tech |
|:---|:---|:---|
| 🎨 **Frontend UI** | Macro builder and dashboard | `Kotlin` / `Jetpack Compose` |
| 🧠 **Sensor Engine** | Detects movement and triggers events | `Android Sensor API` |
| 🛠️ **Action Executor** | Runs macros and system commands | `Shizuku API` / `Tasker Intent` |
| 🗄️ **Storage** | Saves your custom macros locally | `Room Database` |

</div>

The app runs a foreground service to listen to sensor data. It uses complex filtering algorithms to distinguish between intentional gestures and accidental movements (like taking the phone out of your pocket).

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🧠 Pro Tips

<table align="center" width="100%">
<tr>
<td width="50%">

**For the best experience**
- 🎛️ Calibrate your sensors in the app settings first.
- 🔋 Exclude the app from battery optimization.
- 📱 Use the "Pocket Detection" to avoid accidental triggers.
- 🌐 Connect to Home Assistant for smart home automation.

</td>
<td width="50%">

**Cool macro ideas**
- 🚗 "Driving Mode": Open Spotify and Google Maps when connected to car Bluetooth.
- 🌙 "Night Mode": Dim screen and mute notifications when placed face down.
- 📸 "Quick Snap": Double-twist wrist to open camera.
- 🚪 "Smart Entry": Send a webhook to unlock your smart lock.

</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ❓ Frequently Asked Questions

<details>
<summary><b>Does it require root access?</b></summary>

No! The core app works perfectly without root. For advanced system-level actions (like toggling Mobile Data), you can use the Shizuku app to grant permissions via ADB, which doesn't void your warranty.
</details>

<details>
<summary><b>Will this drain my battery?</b></summary>

Not noticeably. The app uses the Android `Sensor Batching` API, which collects data in low-power hardware chips before waking the CPU. Battery impact is usually under 1% per day.
</details>

<details>
<summary><b>Does it work when the screen is off?</b></summary>

Yes, as long as the app has the required permissions and is not killed by your phone's aggressive battery manager.
</details>

<details>
<summary><b>Can I create custom gestures?</b></summary>

Absolutely. You can combine multiple sensor inputs (e.g., a tilt + a shake) to create complex, unique gestures.
</details>

<details>
<summary><b>How do I report a bug?</b></summary>

Open an issue on the GitHub repository. Include your device model, Android version, and a logcat of the error.
</details>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 📜 License & Disclaimer

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

<br/>

<div align="center">

<a href="https://share.google/VaSZ0zICjxvTMJhtS">
  <img src="https://github.com/user-attachments/assets/d494ba84-0ebe-4e22-be07-a152360d0aa0" width="314" height="40" alt="btn-duo-star"/>
</a>

<br/><br/>

**⭐ If this app made your phone smarter — star the repo!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=22,10,3&height=140&section=footer&text=Motion.+Automate.+Control.&fontSize=22&fontColor=8B5CF6" width="100%"/>

</div>