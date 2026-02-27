# SaveCalls – Galaxy Watch 1 + Android Companion App

## 🏗️ App Architecture Overview

The two apps communicate via **SAP (Samsung Accessory Protocol)** over Bluetooth.

- **Galaxy Watch 1 (Tizen OS):** Start simulation, Show call UI
- **Android Phone:** Receive trigger, Show call simulation, Trigger independently

---

## 🔗 Communication: Samsung Accessory Protocol (SAP)

- Uses **Bluetooth** to communicate between the watch and the phone
- Samsung provides the **SAP SDK** for both sides
- Works even **without internet**

---

## 📦 What You'll Build

### ⌚ Watch App (Tizen – Web/JS)
| Feature | Details |
|---|---|
| **Trigger button** | Button to start call simulation on phone |
| **SAP connection** | Send message to phone via Bluetooth |
| **Call UI** | Show a "call in progress" screen |

### 📱 Phone App (Android – Kotlin)
| Feature | Details |
|---|---|
| **SAP listener** | Receive trigger from watch |
| **Independent trigger** | Button inside app to start simulation |
| **Call simulation UI** | Fake call screen (incoming call style) |

---

## 🔄 Communication Flow

**SCENARIO 1: Watch triggers phone**
1. Watch: User presses "Start Call"
2. Watch: Sends SAP message → `{ "action": "start_call" }`
3. Phone: Receives SAP message
4. Phone: Launches call simulation screen

**SCENARIO 2: Phone triggers independently**
1. Phone: User presses "Simulate Call" button
2. Phone: Launches call simulation screen directly
3. Phone: (Optional) Notifies watch via SAP

---

## 🗂️ Project Structure

```
savecalls/
│
├── 📁 watch-app/                  ← Tizen Web App
│   ├── index.html                 ← Main watch UI
│   ├── js/
│   │   ├── app.js                 ← Main logic
│   │   └── sap.js                 ← SAP communication
│   ├── css/
│   │   └── style.css
│   └── config.xml                 ← Permissions & SAP config
│
└── 📁 phone-app/                  ← Android App
    ├── app/src/main/
    │   ├── java/
    │   │   ├── MainActivity.kt    ← Main screen
    │   │   ├── CallSimActivity.kt ← Call simulation screen
    │   │   └── SAPService.kt      ← SAP listener service
    │   ├── res/
    │   │   └── layout/            ← UI layouts
    │   └── AndroidManifest.xml
    └── build.gradle
```

---

## 🛠️ Tools & Requirements

### Watch App (Tizen)
- **Tizen Studio 6.1** with IDE installer → [Download](https://developer.tizen.org/development/tizen-studio/download)
- **Java JDK 17** → [Download](https://adoptium.net/)
- **Samsung Certificate Manager** (included in Tizen Studio)

### Phone App (Android)
- **Android Studio** → [Download](https://developer.android.com/studio)
- **Kotlin**
- **SAP SDK for Android** → [Samsung Accessory SDK](https://developer.samsung.com/galaxy-watch/develop/tech-doc/samsung-accessory-protocol.html)

---

## ⚙️ Setup Instructions

### 1. Enable Developer Mode on Galaxy Watch 1
1. Go to **Settings** on your watch
2. Tap **About Watch**
3. Tap **Software Version** **5 times rapidly**
4. Developer mode is now **enabled** ✅

### 2. Install Java JDK
Download and install JDK 17 from [Adoptium](https://adoptium.net/).
Verify installation:
```bash
java -version
```

### 3. Install Tizen Studio (Watch App)
1. Download **Tizen Studio 6.1 with IDE installer**
2. Run the installer
3. Open **Package Manager** and install:
   - **Wearable SDK**
   - **Samsung Certificate Manager**
4. Create a new **Wearable Web** project

### 4. Install Android Studio (Phone App)
1. Download and install **Android Studio**
2. Download the **SAP SDK** from Samsung Developer Portal
3. Add SAP SDK as a dependency in your project
4. Create a new **Android project** with Kotlin

---

## 📚 Key Resources

| Resource | Link |
|---|---|
| **SAP SDK for Android** | [Samsung Accessory SDK](https://developer.samsung.com/galaxy-watch/develop/tech-doc/samsung-accessory-protocol.html) |
| **SAP for Tizen (Watch)** | [Tizen SAP Docs](https://docs.tizen.org/application/web/guides/connectivity/sap/) |
| **Tizen Web App Guide** | [Tizen Docs](https://docs.tizen.org/application/web/get-started/wearable/) |
| **Tizen Web API Reference** | [Tizen API](https://docs.tizen.org/application/web/api/6.0/device_api/wearable/) |
| **Android Studio** | [Download](https://developer.android.com/studio) |
| **Samsung Galaxy Watch Dev Portal** | [Samsung Dev](https://developer.samsung.com/galaxy-watch) |

---

## ⏭️ Next Steps (In Order)

1. ✅ Install **Tizen Studio** (IDE installer)
2. 📥 Install **Android Studio**
3. 📥 Download and integrate the **SAP SDK**
4. 🏗️ Set up both projects (watch-app + phone-app)
5. 🔗 Implement SAP communication between the two apps
6. 📞 Build the call simulation UI on the phone
7. ⌚ Build the trigger UI on the watch
8. 🧪 Test on real devices (Galaxy Watch 1 + Android phone)