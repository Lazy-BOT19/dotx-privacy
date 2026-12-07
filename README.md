# Privacy Policy for DotX : AZ Earbuds Control

**Effective Date:** December 8, 2026  
**Application ID:** `com.dotx.azcontrol`  
**Data Controller & Developer Contact:** Independent Developer — lazyapp.support@gmail.com  

DotX : AZ Earbuds Control ("DotX", "the application", "we", "us") is an independent third-party companion utility designed to control paired Bluetooth wireless earbuds and headphones locally on your Android device.

---

## 1. 100% Offline & Local Architecture
- **Zero Internet Access:** DotX does not request, declare, or use the Android `INTERNET` permission (`android.permission.INTERNET`).
- **No Remote Servers or Telemetry:** The application is architecturally incapable of opening HTTP/HTTPS connections, communicating with remote servers, or transmitting data over any network.
- **No Cloud Auto Backup:** Android Cloud Auto Backup is disabled (`android:allowBackup="false"`), ensuring your local app preferences are not uploaded to Google Drive by the OS.
- **Zero Tracking SDKs:** DotX contains no advertising, analytics, crash-reporting, or tracking SDKs (such as Firebase, Google Analytics, Adjust, AppsFlyer, or Sentry).

---

## 2. Zero Automated Data Collection & Sharing
- **No Personal Data Collected by the App:** DotX does not collect, log remotely, sell, or share your name, phone number, contacts, physical location, IP address, browsing activity, or hardware identifiers.
- **Optional User-Initiated Support & Diagnostic Logs:** If you voluntarily tap *Support & Contact* or *Send Diagnostic Log*, Android opens your own email app with an anonymized local diagnostic file attached (Bluetooth MAC addresses are automatically masked as `XX:XX:XX:**:**:**`). Sending that email is strictly optional and initiated solely by you.

---

## 3. Permissions & System Integrations Disclosure
DotX requests only the permissions required for local hardware control and system integration:
- `BLUETOOTH_CONNECT` (Android 12+ / API 31+): Required to communicate with your paired earbuds over local RFCOMM/SPP channels.
- `BLUETOOTH_SCAN` (Android 12+ / API 31+): Declared strictly with `android:usesPermissionFlags="neverForLocation"`. Never used to infer or track physical location.
- Legacy Bluetooth & Location (`BLUETOOTH`, `BLUETOOTH_ADMIN`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` with `maxSdkVersion="30"`): Required solely by Android 10–11 OS rules for local Bluetooth communication; geographic location is never read, stored, or transmitted.
- `POST_NOTIFICATIONS` (Android 13+ / API 33+): Optional permission used solely to display a local connection notification when associated earbuds connect via Companion Device presence.
- `REQUEST_OBSERVE_COMPANION_DEVICE_PRESENCE` & `REQUEST_COMPANION_RUN_IN_BACKGROUND`: Used to sync home screen widgets and Quick Settings tiles when your earbuds connect or disconnect.
- `VIBRATE`: Used solely for local tactile haptic feedback on sliders and toggles.
- `com.nothing.ketchum.permission.ENABLE` (optional, Nothing devices only): Used solely to trigger local visual feedback on supported Nothing Glyph hardware.

---

## 4. Local Preferences Storage
All user settings (custom 8-band EQ curves, ANC/Transparency levels, Adaptive ANC, Voice Focus, Spatial Audio, and visual widget themes) are stored exclusively inside private Android app storage (`SharedPreferences`). Clearing app data or uninstalling DotX deletes all local preferences immediately.

---

## 5. GDPR Rights (Support Emails Only — EU/EEA Users)
When you voluntarily email `lazyapp.support@gmail.com` for technical support:
- **Data Processed:** Your email address, message content, and any diagnostic log you choose to attach.
- **Legal Basis:** Art. 6(1)(b) & 6(1)(f) GDPR (responding to your technical support request).
- **Retention:** Support emails are retained only as long as needed to resolve your inquiry and deleted within a maximum of 12 months.
- **Your Rights:** Under GDPR, you have the right to request access, rectification, erasure, or restriction of your support correspondence by emailing `lazyapp.support@gmail.com`. You also have the right to lodge a complaint with your local data protection authority (in France: CNIL — https://www.cnil.fr).

---

## 6. Google Play Data Safety Compliance
In accordance with Google Play Data Safety standards, DotX certifies:
- **Data Collected by the App:** None.
- **Data Shared with Third Parties:** None.
- **Data Encryption in Transit:** Not applicable (no network traffic occurs).
- **Data Deletion:** Uninstalling the app or clearing app storage deletes all local data immediately.

---

## 7. Trademarks & Non-Affiliation Disclaimer
DotX : AZ Earbuds Control is an independent third-party companion utility. It is **not affiliated with, endorsed by, or sponsored by** Panasonic Holdings Corporation (Technics, Panasonic), Nothing Technology Limited (Nothing, Glyph), Dolby Laboratories (Dolby Atmos), or Sony Group Corporation (LDAC). All product names, logos, and trademarks are the property of their respective owners and are used strictly for hardware compatibility identification.

---

## 8. Contact
For privacy or technical inquiries: **lazyapp.support@gmail.com**
