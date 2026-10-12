# Field Session Privacy Policy · Android

**Effective Date: October 12, 2026**

This policy applies to the Android version distributed on Google Play. For iOS, see [Privacy Policy · iOS](https://github.com/haunew/Field-Session/wiki/Privacy-Policy-iOS-EN). 中文版：[隐私政策 · Android 版](https://github.com/haunew/Field-Session/wiki/Privacy-Policy-Android-ZH).

## Key Points

- **A personal tool, not an enterprise app**: Field Session (the "App") is a field-work logging tool for your own personal use. It is not employee management, attendance or location-monitoring software deployed by a company or organization. The App has no admin console, so your employer, your colleagues and we cannot see your location or records through the App. You decide whether to record, what to record and whom to share it with.
- **Recorded on your device, never uploaded**: your field records (location trail, notes, photos, expenses, profile) are stored only on this phone. The App has no accounts and no servers, and never uploads, syncs or backs up these records to any cloud.
- **Network is used only for addresses and maps**: apart from the cases listed in Section 5, the App does not connect to the internet. Without a network connection, location recording continues; addresses and maps are simply not shown until you are back online.
- **No tracking, no ads**: the App contains no analytics, advertising or crash-reporting SDKs and does not collect device identifiers or usage data.

## 1. Information the App Handles (all stored on your device only)

### 1.1 Information you enter

- **Profile**: the name, department and employee ID you enter on the Profile page. All optional, used only in the header of reports you export yourself.
- **Session content**: customer name, text notes and expense records during a field session.
- **Photos**: photos you take or pick during a session. If the watermark option is on, the time and address are drawn onto the photo.

### 1.2 Location

- Collected **only after you tap "Start session"**, to build the trip timeline, and **stopped as soon as you end the session**. Nothing is collected when no session is running.
- While a session is running, the App keeps recording through a location foreground service even if you switch apps or lock the screen, and a "Field session in progress" notification is always shown.
- Before your first session, the App shows a location notice and asks for system permission only after you agree.

### 1.3 Device status

The "Background recording" page reads battery optimization, battery saver, notification and location settings and the phone manufacturer name, only to point out on your device which settings may interrupt recording. This is neither stored nor sent anywhere.

## 2. Permissions (Android)

| Permission | Purpose | Notes |
| --- | --- | --- |
| Location (precise / approximate) | Record your trip during a field session | "While using the app" is enough; notes and photos still work if denied |
| Foreground service (location) | Keep recording in the background or with the screen locked | Runs only during a session with a persistent notification; stops when you end the session |
| Notifications | Show "Field session in progress"; alert you if recording stops or no location is received for a long time | Can be turned off in system settings; recording continues |
| Camera | Take on-site photos | Used only when you tap to take a photo |
| Boot / app-update broadcast | After a restart or app update, remind you to open the App if a session is still active | Only shows a reminder; never starts location in the background |
| Wake lock | Keep recording with the screen locked | Only during a session |
| Network | Address lookup and maps (see Section 5) | — |

The App does **not** request: "Allow all the time" background location, contacts, SMS, call logs, microphone, storage or photo library read access (picking images uses the system photo picker, which only shares the images you select), or permission to ignore battery optimizations.

## 3. How Information Is Used

- To record your field timeline, notes, photos and expenses;
- To generate exportable PDF reports on your device;
- To show addresses and maps in the timeline and location details;
- To alert you when recording is interrupted.

## 4. Storage, Retention and Deletion

- All records are kept in **the App's private storage on your phone**. Other apps cannot read them and we cannot access them.
- Local data is not additionally encrypted; it is protected by the Android app sandbox and your screen lock.
- Data is kept until you delete it: delete a session (including its photos) in History, or uninstall the App to remove everything.

## 5. Network Access and Third-Party Services

The App connects to the internet only in the cases below. It sends **only the latitude and longitude of location points** (map services also receive the tile IDs of the area being viewed), plus information inherent to any network request such as your IP address. It **never** sends your name, employee ID, notes, photos, expenses or your full trail. All requests use HTTPS.

| When | Provider | What is sent | Privacy policy |
| --- | --- | --- | --- |
| Turning coordinates into an address | Android system geocoding service (usually provided by Google; on some phones sold in China, by the phone maker) | Coordinates of one point | https://policies.google.com/privacy or the phone maker's privacy policy |
| Location detail map (mainland China) | AutoNavi (Amap) | Map tile IDs | https://cache.amap.com/h5/h5/publish/238/index.html |
| Location detail map (outside mainland China, device supports Google services) | Google Maps | Map area | https://policies.google.com/privacy |
| Location detail map (alternative layers, or outside mainland China without Google services) | MapTiler, OpenStreetMap, CARTO, OpenTopoMap | Map tile IDs | https://www.maptiler.com/privacy-policy/ , https://osmfoundation.org/wiki/Privacy_Policy , https://carto.com/privacy , https://opentopomap.org/about |
| Viewing this privacy policy | GitHub | Page request | https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement |

When you tap "Open in maps", the coordinates are handed to the map app you choose on your phone, which then handles them under its own policy.

## 6. Sharing

- **When you choose to share**: after exporting a PDF or sharing a photo, you choose where to send it (for example email or a messaging app), and the recipients can see what you shared.
- We **do not hold** your data, so we cannot and will not provide it to anyone, including your employer. We do **not** sell or rent your personal information.

## 7. Your Rights

- **View and export**: view all sessions in the App and export them as PDF.
- **Delete**: delete sessions in History, or uninstall the App to remove all data.
- **Withdraw permission**: turn off location, camera or notification permissions in system settings.

Because we do not hold your data, viewing, correcting and deleting it all happens directly on your phone; there is nothing to request from us.

## 8. Children

The App is intended for adult individual users. It is not directed at children under 14, and we do not knowingly process their personal information.

## 9. Changes

When this policy changes we will update the effective date above, and significant changes will be announced in the App.

## 10. Contact

If you have any questions about this policy, contact: **haunew@hotmail.com**
