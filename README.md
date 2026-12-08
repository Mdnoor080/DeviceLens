<div align="center">

# 📱 DeviceLens

**Know your phone, inside out.**
A free, open-source Android app that shows live hardware and system details, built with Kotlin and Jetpack Compose.

![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)
![Build](https://img.shields.io/github/actions/workflow/status/YOUR_USERNAME/devicelens/build.yml?label=build)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## ✨ Features

| Category | What you see |
|---|---|
| 📟 **Device** | Model, brand, board, hardware, build fingerprint |
| 🤖 **System** | Android version, API level, security patch, kernel, uptime |
| ⚙️ **CPU** | SoC, core count, ABIs, governor, **live per-core clocks** with graph |
| 🎮 **GPU** | Renderer, vendor, OpenGL ES version, Vulkan support |
| 💾 **RAM & Storage** | Live usage rings, used/free/total, RAM history graph |
| 🔋 **Battery** | Level, health, temperature, voltage, **live current (mA) and power (W)** |
| 🌡️ **Thermal** | Thermal status, headroom, battery temperature graph, thermal zones |
| 📡 **Sensors** | Every sensor with vendor, power draw, range and **live readings** |
| 🖥️ **Display** | Resolution, screen size, density, refresh-rate modes, HDR |
| 📷 **Camera** | Per-lens resolution, aperture, focal length, ISO range, RAW support |
| 🌐 **Network** | IP, DNS, Wi-Fi signal, channel, link speed, Wi-Fi standard |
| 📦 **Apps** | User and system apps with version and target SDK |

Plus:
- 🎨 Premium dark and light theme with animated gauges
- 📋 Long-press any value to copy it
- 📤 One-tap **shareable device report**
- 🚫 No account, no tracking, no ads

## 🛠️ Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose + Material 3
- **Architecture:** single-activity, state-driven Compose screens
- **Data sources:** Android framework APIs (`Build`, `BatteryManager`, `SensorManager`, `Camera2`, `ConnectivityManager`, `PackageManager`) and `/proc`, `/sys` where the OS allows it
- **CI:** GitHub Actions (builds the APK in the cloud)

## 🚀 Build without Android Studio

You can build and install this app entirely from a phone:

1. Fork or upload this repo to your own GitHub account.
2. Open the **Actions** tab and run **Build APK** (it also runs on every push).
3. When the run turns green, download the **DeviceLens-apk** artifact.
4. Unzip it and tap `app-debug.apk` to install. Allow "install unknown apps" if asked.

### Build locally

```bash
unzip DeviceLens.zip
cd DeviceLens
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

Requires JDK 17 and the Android SDK (or just open the folder in Android Studio).

## 📸 Screenshots

> Add your screenshots to a `screenshots/` folder and link them here.

| Home | CPU | Battery |
|---|---|---|
| ![Home](screenshots/home.png) | ![CPU](screenshots/cpu.png) | ![Battery](screenshots/battery.png) |

## ⚠️ Notes and limitations

- Some phones block access to CPU clocks and thermal zones for normal apps. DeviceLens shows a note instead of crashing.
- Battery current units differ between manufacturers, so the mA value is a best-effort estimate.
- Listing installed apps uses the `QUERY_ALL_PACKAGES` permission, which Google Play restricts. This is fine for sideloading.

## 🗺️ Roadmap

- [ ] Hardware tests (touch, flashlight, vibration, speaker, microphone)
- [ ] Home-screen widgets
- [ ] PDF report export
- [ ] App icons in the Apps list
- [ ] Chipset database and "find my phone" search
- [ ] Release signing and Play Store build

## 🤝 Contributing

Issues and pull requests are welcome. For big changes, open an issue first to discuss what you'd like to change.

## 📄 License

Released under the [MIT License](LICENSE).

## 🙏 Credits

Inspired by the idea of a clean, private device-info tool. DeviceLens is an independent project with its own name, code and design, and is not affiliated with any other app.

---

<div align="center">
Built with ☕ by <b>Noor Mohammad</b> · ECE student, Bengaluru
</div>
