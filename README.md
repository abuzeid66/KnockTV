<p align="center">
  <img src="assets/knocktv-banner.png" alt="KnockTV Banner" width="720"/>
</p>

<h1 align="center">KnockTV</h1>
<p align="center">
  <strong>Lightweight, Ad-Free IP Camera Viewer for Android TV — with Instant Motion Corner Popups, On-Device AI Face Greetings, PTZ Remote Control & Two-Way Talk.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android%20TV%20(8.0%2B)-3B82F6?style=for-the-badge&logo=android" alt="Android TV"/>
  <img src="https://img.shields.io/badge/Ads-Zero%20Ads-10B981?style=for-the-badge" alt="Zero Ads"/>
  <img src="https://img.shields.io/badge/Privacy-100%25%20Local%20LAN-6366F1?style=for-the-badge" alt="100% Local"/>
  <img src="https://img.shields.io/badge/Version-v1.2.0-F59E0B?style=for-the-badge" alt="v1.2.0"/>
</p>

---

## 🎬 Live Preview

<p align="center">
  <img src="assets/knocktv-demo.gif" alt="KnockTV Live Demo — Motion Popup, On-Device AI Face Recognition & Two-Way Talk" width="760"/>
</p>

| ⚡ Instant Motion Corner Popup | 🤖 On-Device AI Face Greeting | 🎤 Full-Screen PTZ & Two-Way Talk |
| :---: | :---: | :---: |
| <img src="assets/preview-motion-popup.png" alt="Motion Popup" width="280"/> | <img src="assets/preview-face-greeting.png" alt="AI Face Greeting" width="280"/> | <img src="assets/preview-fullscreen-talk.png" alt="Full Screen PTZ and Talk" width="280"/> |

---

## 📱 KnockTV Mobile Remote App (Installable PWA)

Control and configure your Android TV camera from **Android or iPhone** — **no App Store or Play Store required**, and works both **on your home Wi-Fi AND remotely over 4G/5G from anywhere**!

<p align="center">
  <img src="assets/preview-mobile-pwa.png" alt="KnockTV Remote Mobile PWA — Camera Setup, AI Faces & Rotating Sounds, Alerts" width="840"/>
</p>

- **One-Scan Pairing & Install:** Open **QR Setup** inside KnockTV on your TV, scan the QR code with your phone to open **[https://knocktv-app.pages.dev](https://knocktv-app.pages.dev)**, and tap **📲 Install App** (or *Add to Home Screen*) to install KnockTV as a standalone app icon on your phone.
- **Works on Wi-Fi & 4G/5G:** Manage camera settings, auto-discover ONVIF cameras on your home Wi-Fi, enroll family face photos, upload **multiple auto-rotating greeting sounds per person**, test chimes, and trigger **Test Popup** on your TV even while away from home.
- **Zero Cloud Storage (Privacy-First):** Your camera passwords, face photos, and voice clips travel over an encrypted TLS relay directly to your TV's local storage — nothing is stored in the cloud. You can rotate your pairing key anytime with **🔄 Reset Cloud Key** on your TV.

---

## ✨ Key Features

- **⚡ Instant Motion Corner Popup (Overlay):** Automatically pops up a live corner window over YouTube, Netflix, IPTV, or any app the moment your camera detects motion via ONVIF — without pausing what you're watching.
  - Press **`OK`** to expand to Full Screen + PTZ control.
  - Press **`Back`** to dismiss immediately (or auto-closes after your chosen timeout).
- **🌙 Auto-Wake TV Screen Saver:** Automatically dismisses Android TV's Backdrop Screen Saver when motion occurs so you never miss who's at the door.
- **🤖 100% On-Device AI Face Recognition & Auto-Rotating Audio Greetings:**
  - Powered by **ML Kit + MobileFaceNet** with **2-frame confirmation & strict quality filtering** running locally on your TV — **zero cloud servers, zero monthly fees, 0% CPU when idle**.
  - Enroll multiple family members from your phone and upload **multiple custom voice/audio clips (MP3/WAV/M4A) per person** — KnockTV automatically rotates through their clips without repeating the same message twice in a row!
  - Plays a crisp **Ding-Dong notification chime** on *any* motion event (customizable with your own audio clip).
- **📱 Installable Cloud PWA & QR Code Mobile Setup:** No typing URLs with a TV remote! Scan the QR code on your TV screen with your phone to install the **KnockTV Remote PWA** (`https://knocktv-app.pages.dev`) — works **on your local Wi-Fi OR remotely over 4G/5G from anywhere**:
  - Auto-discover ONVIF IP cameras & auto-detect HD/SD RTSP streams.
  - Enroll family face photos & upload multiple auto-rotating greeting sounds directly from your phone.
  - Trigger test popups, test chimes, and update alert settings remotely (encrypted relay — zero data stored in the cloud).
- **🎮 Full D-Pad PTZ Control & Presets:** Pan/Tilt your camera smoothly using your TV remote's arrow keys (`↑ ↓ ← →`) and jump to saved ONVIF presets.
- **🎤 Full-Duplex Two-Way Talk (Universal + Tapo):** Talk to visitors at the door directly from your TV remote's microphone while hearing them live:
  - **Universal ONVIF Profile T / RTSP Backchannel** (`PCMA` & `PCMU`) — works with Reolink, Hikvision, Dahua, Amcrest, Uniview, Axis, Foscam, Thingino, and **go2rtc** bridges using your regular RTSP credentials.
  - **TP-Link Tapo (Port 8800)** native full-duplex audio.
- **🌍 Bilingual UI:** Full **English** and **Arabic (العربية)** support.

---

## 📷 Compatible Cameras

Works with **any IP camera** supporting **RTSP** and/or **ONVIF**:
- **TP-Link Tapo / VIGI** *(Live RTSP + ONVIF PTZ + ONVIF Motion + Two-Way Talk)*
- **Hikvision / Ezviz / HiLook** *(RTSP + ONVIF PTZ, Motion & RTSP Backchannel Talk)*
- **Dahua / Imou / Amcrest** *(RTSP + ONVIF PTZ, Motion & RTSP Backchannel Talk)*
- **Reolink** *(RTSP + ONVIF PTZ, Motion & RTSP Backchannel Talk)*
- **Uniview / Axis / Foscam / Annke / Generic ONVIF Profile T** *(RTSP + ONVIF + Backchannel Talk)*
- **Xiaomi Mi Home / Yi Cameras** *(Stock Xiaomi Mi cameras use Xiaomi's proprietary cloud protocol without native RTSP — they work seamlessly with KnockTV including Two-Way Talk when bridged via **[go2rtc](https://github.com/AlexxIT/go2rtc)** / Home Assistant or RTSP/ONVIF firmware such as **Thingino** / **yi-hack**)*

> **Tip:** Make sure **RTSP / ONVIF** (e.g., *Camera Account* in Tapo, or *ONVIF* in Hikvision/Reolink) and **Motion Detection** are enabled in your camera's settings, and that **AP / Port Isolation** is disabled on your router.

---

## 📥 Download & Installation

Download the APK matching your Android TV device from **[Releases](../../releases)**:

| File | Compatible Devices |
|---|---|
| **`KnockTV-v1.2.0-armeabi-v7a.apk`** | Xiaomi Mi Box S (1st Gen), Fire TV Stick (32-bit), older Android TV boxes |
| **`KnockTV-v1.2.0-arm64-v8a.apk`** | Chromecast with Google TV, NVIDIA Shield TV, Mi Box S 2nd Gen, modern Sony / TCL / Hisense / Xiaomi Android TVs |

### Option 1: Install via ADB (Recommended — also grants Overlay permission in 1 step)
1. Enable **USB Debugging** on your TV (`Settings → Device Preferences → About → click Build 7 times → Developer Options → USB Debugging`).
2. Run from your PC:
   ```bash
   adb connect <TV_IP>:5555
   adb install -r KnockTV-v1.2.0-armeabi-v7a.apk
   adb shell appops set com.knocktv.app SYSTEM_ALERT_WINDOW allow
   adb shell pm grant com.knocktv.app android.permission.RECORD_AUDIO
   adb shell dumpsys deviceidle whitelist +com.knocktv.app
   ```

### Option 2: Install directly on TV (USB / Downloader App)
1. Copy the APK to a USB drive (or download the Release URL using the **Downloader** app on Android TV) and install it.
2. Allow **"Display over other apps"** for KnockTV in TV Settings (`Settings → Apps → Special app access → Display over other apps → KnockTV → Allow`).
   *(Note: Some older Android TV 9 boxes hide this toggle in Settings — use the single `adb shell appops` command above to enable it.)*

---

## 🚀 Quick Setup (30 Seconds)

1. Open **KnockTV** on your TV — a **QR Code** appears on screen.
2. Scan the QR code with your phone (connected to the same Wi-Fi).
3. Tap **🔍 Auto-Discover ONVIF Cameras**, enter your camera's RTSP/ONVIF username & password, tap **⚡ Auto-Detect RTSP Streams**, and hit **💾 Save**.
4. *(Optional)* Switch to the **🙂 Faces & Sounds** tab on your phone to enroll family members' photos and custom audio greetings!

---

## 🎮 TV Remote Controls

| Key | Action |
|---|---|
| **`↑ ↓ ← →` (Hold)** | Pan / Tilt camera (ONVIF PTZ) |
| **`OK / Enter`** | Open / close bottom menu bar (Talk, Audio, HD/SD, Home, Presets, Motion Toggle, Test Popup, Phone QR Setup) |
| **`OK` (on Corner Popup)** | Expand live feed to Full Screen |
| **`Back` (on Corner Popup)** | Dismiss popup immediately |

---

## 🔒 Privacy

- **100% Local Processing:** Video streams, motion detection, face embeddings, and audio alerts stay strictly on your local home Wi-Fi and TV storage.
- **No Analytics, No Trackers, No Ads.**

---

## 💬 Feedback, Support & Author

- **Developed by:** **Mohamed Abuzeid** (`Aaaabuzeid@gmail.com`)
- **Cloud Remote PWA:** https://knocktv-app.pages.dev
- Found a bug or tested a new camera brand? Open an **[Issue](../../issues)** and let us know your TV model and camera brand!
