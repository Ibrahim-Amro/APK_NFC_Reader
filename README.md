![NFC Card Reader for Android banner](assets/readme/banner.png)

# NFC Card Reader for Android

![Language: Java](https://img.shields.io/badge/Language-Java-0F5C63?style=flat-square) ![Platform: Android 8.0+](https://img.shields.io/badge/Platform-Android_8.0+-0F5C63?style=flat-square) ![Version: 1.0](https://img.shields.io/badge/Version-1.0-0F5C63?style=flat-square) ![Status: Complete](https://img.shields.io/badge/Status-Complete-0F5C63?style=flat-square)

An Android application that reads the unique identifier (UID) of an NFC card and sends it to a desktop cash machine simulator. It turns an ordinary phone into a contactless card reader.

[Companion ATM application](https://github.com/Ibrahim-Amro/Contactless_ATM_Simulator_Group_project)

## Overview

Dedicated NFC readers add cost to a student project, yet most Android phones already contain the necessary hardware. This application uses that hardware. When a card touches the back of the phone, the application reads its UID and forwards it over a USB cable to the [Contactless ATM Simulator](https://github.com/Ibrahim-Amro/Contactless_ATM_Simulator_Group_project), which signs the customer in.

The application reads only the card's identifier. It does not read payment details or any other data stored on the card.

## Features

- **Wide card support:** NFC-A, NFC-B, ISO-DEP, NFC-F (FeliCa), NFC-V, MIFARE Classic and MIFARE Ultralight.
- **Immediate reading:** the open application takes priority over other NFC applications on the phone.
- **Clear status:** a coloured indicator shows whether the application is waiting, sending, finished or in error.
- **Helpful errors:** connection failures include the command needed to correct them.
- **Restricted network access:** unencrypted traffic is permitted to the phone's own `localhost` address only.

## Screenshots

The result of a successful card tap, as displayed by the desktop application:

![ATM main menu opened by a card tap](assets/readme/atm-result.png)

The application itself has a single screen with four states:

| Indicator | State | Message | Returns to waiting |
| --- | --- | --- | --- |
| Blue | Waiting | "Tap your NFC card to authenticate" | Not applicable |
| Yellow | Sending | "Hold still..." and the card UID | When the server replies |
| Green | Accepted | "Card accepted — check ATM screen" | After 4 seconds |
| Red | Error | Description of the fault | After 6 seconds |

## How it works

```mermaid
flowchart LR
    A[NFC card] -->|radio| B[Android phone<br/>reads the UID]
    B -->|HTTP POST to<br/>localhost:8080/nfc| C[USB cable<br/>adb reverse tunnel]
    C --> D[ATM application<br/>port 8080]
    D -->|200 OK| B
    D --> E[(Account lookup)]
```

1. Android detects the card and passes a `Tag` object to the application.
2. The application converts the tag's identifier from bytes to hexadecimal text, for example `A1B2C3D4`.
3. A background thread sends that text to `http://localhost:8080/nfc`.
4. The `adb reverse` tunnel carries the request through the USB cable to the computer. No Wi-Fi connection or IP address is required.
5. The application displays the outcome and returns to the waiting state.

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> Sending: Card detected
    Sending --> Accepted: Server returns 200
    Sending --> Error: No connection or other code
    Accepted --> Waiting: 4 seconds
    Error --> Waiting: 6 seconds
```

## Code walkthrough

| File | Responsibility |
| --- | --- |
| `app/src/main/java/com/atm/nfcreader/MainActivity.java` | NFC handling, networking and screen states |
| `app/src/main/AndroidManifest.xml` | Permissions, NFC requirement and launch rules |
| `app/src/main/res/layout/activity_main.xml` | Screen layout |
| `app/src/main/res/xml/nfc_tech_filter.xml` | Card technologies that the application accepts |
| `app/src/main/res/xml/network_security_config.xml` | Permits plain HTTP to `localhost` only |

**Foreground dispatch gives the open application priority.** `onResume()` enables it and `onPause()` disables it, so the application does not intercept cards while it is in the background:

```java
nfcAdapter.enableForegroundDispatch(
    this, pendingIntent, intentFiltersArray, techListsArray
);
```

**The UID is converted to readable text.** A tag supplies its identifier as raw bytes. Each byte becomes two hexadecimal characters, which is the format stored in the ATM database:

```java
for (byte b : bytes) {
    sb.append(String.format("%02X", b));
}
```

**Network work runs on a separate thread.** Android does not allow network requests on the main thread because they would freeze the screen. An `ExecutorService` sends the request, and a `Handler` returns the result to the interface. Connection and read timeouts are set to three seconds.

## Getting started

### Requirements

- [Android Studio](https://developer.android.com/studio)
- A phone with NFC running Android 8.0 (API 26) or later
- A USB cable
- The [Contactless ATM Simulator](https://github.com/Ibrahim-Amro/Contactless_ATM_Simulator_Group_project) running on the computer

### Installation

1. Clone the repository and open the folder in Android Studio.
2. Allow Gradle to synchronise. The first synchronisation may take several minutes.
3. On the phone, open **Settings → About phone** and tap **Build number** seven times to enable developer options.
4. Enable **USB debugging** and **NFC**, then connect the cable and accept the prompt.
5. Select the phone in Android Studio and choose **Run**.

### Connect to the ATM

The ATM application creates the tunnel when it starts. To create it manually, or after reconnecting the cable, run:

```bash
adb reverse tcp:8080 tcp:8080
```

To use a different port, change `ATM_SERVER_URL` in `MainActivity.java`, the port in the ATM application and the command above.

### Troubleshooting

| Problem | Solution |
| --- | --- |
| "Connection refused" | Start the ATM application, then run the `adb reverse` command |
| The card is not detected | Confirm that NFC is enabled and hold the card flat against the back of the phone |
| `adb` is not recognised | Install [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) and add the folder to the system path |
| The phone is not listed | Enable USB debugging and accept the prompt on the phone |

## Testing

The repository does not include automated tests, because reading a card requires physical hardware. To check the application manually:

1. Start the ATM application and tap a card. The phone should display the UID and a green indicator.
2. Confirm that the ATM console prints `[NFCServer] Card tapped — UID:` followed by the same value.
3. Close the ATM application and tap again. The phone should display a red indicator and the corrective command.

## Limitations

- **Green means received, not recognised.** The ATM confirms receipt before it looks up the account, so the ATM screen shows the final result.
- **A UID is not secure proof of identity.** Some cards can be copied, and some phones and bank cards present a different UID on each tap.
- **A USB connection is required,** because the server address is fixed to `localhost`.
- **The Gradle wrapper is incomplete.** Build the project from Android Studio rather than with `gradlew`.

## Credits and licence

Created by Ibrahim Amro as the companion to the Contactless ATM Simulator group project. This repository does not currently include an open-source licence.

## More projects

| Project | Summary | Technology |
| --- | --- | --- |
| [ArduLab 3D](https://ia582.brighton.domains/ardulab/) (live site) | Virtual Arduino laboratory that runs in the browser | JavaScript, three.js |
| [Observatory](https://github.com/Ibrahim-Amro/Observatory-Browser-Privacy-Lab) | Interactive lesson on what websites can observe | JavaScript, PHP |
| [Pre-Shipment](https://github.com/Ibrahim-Amro/pre-shipment-prototype) | Workspace for user acceptance testing | JavaScript, Node.js |
| [Auto Reject Cookies](https://github.com/Ibrahim-Amro/Additional-Cookies-Auto-Reject) | Browser extension that declines optional cookies | JavaScript |
| [Contactless ATM Simulator](https://github.com/Ibrahim-Amro/Contactless_ATM_Simulator_Group_project) | Desktop ATM with NFC card sign-in | Java, JavaFX, MySQL |
| [NFC Card Reader](https://github.com/Ibrahim-Amro/APK_NFC_Reader) | Android companion app for the ATM | Java, Android |
| [AI Gmail](https://github.com/Ibrahim-Amro/AI-Integrated-in-Gmail-Pfizer-Hackathon-2026) | Inbox triage and follow-up dashboard | Python, Streamlit |
| [Driving Test Slot Checker](https://github.com/Ibrahim-Amro/UK-Driving-Test-Finder) | Archived study in browser automation | JavaScript |
| [Employee Time Tracker](https://github.com/Ibrahim-Amro/Hours-counting-Sample) | Clock-in application with printed receipts | Python, Tkinter |
| [Store Inventory](https://github.com/Ibrahim-Amro/Store-Inventory) | Stock management application | Java, JavaFX, MySQL |

---

**Ibrahim Amro** · BSc (Hons) Computer Science with Artificial Intelligence, University of Brighton · [GitHub](https://github.com/Ibrahim-Amro) · [LinkedIn](https://www.linkedin.com/in/ibrahimamro/)
