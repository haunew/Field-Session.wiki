# Field Session Privacy Policy · Android

**Effective Date: November 28, 2026**

This policy applies to the Android phone and tablet versions distributed on Google Play. For iOS, see [Privacy Policy · iOS](https://github.com/haunew/Field-Session/wiki/Privacy-Policy-iOS-EN). 中文版：[隐私政策 · Android 版](https://github.com/haunew/Field-Session/wiki/Privacy-Policy-Android-ZH).

## Key Points

- You start and end each session and decide whether to share a report. The app does not require an account.
- The app stores complete field records, notes, photos, expenses and local profile details on your device. It does not sync them to servers we operate.
- System location, address lookup, maps and fallback location may use the network. See Section 5. The app does not use personal field records for advertising or cross-app tracking.
- During a session, the app also keeps phone status, call status and length, and activity such as steps on your device to explain in the timeline why recording stopped or was affected. Like your field records, this stays on your device.

## 1. Information the App Handles

### 1.1 Information you enter

- **Profile**: the name, department and employee ID you enter on the Profile page. All optional, used only in the header of reports you export yourself.
- **Session content**: customer name, text notes and expense records during a field session.
- **Photos**: photos you take or pick during a session. If the watermark option is on, the time and address are drawn onto the photo.

### 1.2 Location

- Collected **only after you tap "Start session"**, to build the trip timeline, and **stopped as soon as you end the session**. Nothing is collected when no session is running.
- While a session is running, the App keeps recording through a location foreground service even if you switch apps or lock the screen, and a "Field session in progress" notification is always shown.
- Before your first session, the App shows a location notice and asks for system permission only after you agree.

### 1.3 Phone status and activity during a session

During a field session, the app keeps the following changes and stats on your device and shows them as system messages in the timeline, to explain why recording stopped or was affected:

- Battery and charging; screen on/off; app opened;
- Network type (WiFi / mobile data / offline) and airplane mode;
- Location permission and precise-location changes, physical activity permission changes, system location and GPS switches;
- Battery saver, battery optimization and notification settings; sensor-assisted detection; crossing midnight and time zone changes;
- **Calls**: whether a call came in and how long it lasted. Phone numbers, contacts and call content are not read; this is detected from the system audio state and no phone permission is requested;
- **Activity**: steps (requires physical activity permission) and distance moved (calculated from the location route).

This information is recorded only during a session, kept in that session's timeline on your device, deleted with the session, and not included in PDFs. You can hide any type of message in Me → Timeline messages; hiding does not delete what has been saved. The "Background recording" page also reads the device manufacturer name, only to show tips; it is not stored.

## 2. Permissions (Android)

| Permission | Purpose | Notes |
| --- | --- | --- |
| Location (precise / approximate) | Record your trip during a field session | "While using the app" is enough; notes and photos still work if denied |
| Foreground service (location) | Keep recording in the background or with the screen locked | Runs only during a session with a persistent notification; stops when you end the session |
| Notifications | Show "Field session in progress"; alert you if recording stops or no location is received for a long time | Can be turned off in system settings; recording continues |
| Camera | Take on-site photos | Used only when you tap to take a photo |
| Physical activity (optional) | During a field session, tell walking, cycling and driving apart so timeline travel modes are more accurate, and count steps during a session | Requires Google Play services; does not read health data or heart rate; results stay on this device; can be turned off in Settings; sessions can still be recorded and travel modes estimated using other available data if turned off or unavailable |
| Device motion sensors (no runtime permission) | During a field session, collect 3-second accelerometer and gyroscope summaries to improve travel-mode recognition | Does not declare HIGH_SAMPLING_RATE_SENSORS; does not upload the raw 50 Hz stream; summaries stay in the on-device session table; stops when you end the session; deleted with the session |
| Boot / app-update broadcast | After a restart or app update, remind you to open the App if a session is still active | Only shows a reminder; never starts location in the background |
| Wake lock | Keep recording with the screen locked | Only during a session |
| Network | Address lookup and maps (see Section 5) | — |

The App does **not** request: "Allow all the time" background location, contacts, SMS, call logs, phone state (`READ_PHONE_STATE`), microphone, storage or photo library read access (picking images uses the system photo picker, which only shares the images you select), or permission to ignore battery optimizations.

## 3. How Information Is Used

- To record your field timeline, notes, photos and expenses;
- To estimate travel modes on your device. The app uses system activity types only during a field session with your permission and deletes the associated activity data when you delete the session.
- To generate exportable PDF reports on your device;
- To show addresses and maps in the timeline and location details;
- To show system messages in the timeline that explain why recording stopped or was affected, along with activity such as steps;
- To alert you when recording is interrupted.

## 4. Storage, Retention and Deletion

- Local records are protected by app isolation and your device security settings. System or computer backups and device transfers depend on your settings and provider.
- Records remain until you delete them. Delete a session and its in-app photo copies in History, or delete the app to remove its data from this device. Manage exported reports, library originals, shared copies and system backups separately.
- Timeline system messages and activity stats are deleted together with their session.

## 5. Network Access and Third-Party Services

System location, address lookup, map display and PDF map generation may involve requests containing coordinates, map areas or tile IDs and network information such as your IP address. The app does not upload complete field records to these services.

| When | Provider | What is sent | Privacy policy |
| --- | --- | --- | --- |
| Turning coordinates into an address | Android system geocoding service (usually provided by Google; on some phones sold in China, by the phone maker) | Coordinates of one point | https://policies.google.com/privacy or the phone maker's privacy policy |
| Map display or PDF maps in mainland China | AutoNavi (Amap) | Map tile IDs | https://cache.amap.com/h5/h5/publish/238/index.html |
| One-shot coordinate fallback after system location fails (mainland China only) | Amap Location SDK (no reverse geocode) | Device/network signals the SDK needs for that fix; only the resulting coordinates are stored on device | https://cache.amap.com/h5/h5/publish/238/index.html |
| Map display (outside mainland China, device supports Google services) | Google Maps | Map area | https://policies.google.com/privacy |
| Fallback maps, selected layers or PDF maps outside mainland China | MapTiler, OpenStreetMap, CARTO, OpenTopoMap | Map tile IDs | https://www.maptiler.com/privacy-policy/ , https://osmfoundation.org/wiki/Privacy_Policy , https://carto.com/privacy , https://opentopomap.org/about |
| Viewing this privacy policy | GitHub | Page request | https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement |

The App prefers system location and only tries Amap after that fails in mainland China. If Amap also fails, no fake point is written and the trail shows a gap. When you tap "Open in maps", the coordinates are handed to the map app you choose on your device, which then handles them under its own policy.

## 6. Sharing

- **When you choose to share**: after exporting a PDF or sharing a photo, you choose where to send it (for example email or a messaging app), and the recipients can see what you shared.
- We do not sell or rent personal information. Your chosen recipients and services handle files you export or share under their own terms.

## 7. Your Rights

- **View and export**: view all sessions in the App and export them as PDF.
- **Delete**: delete sessions in History, or uninstall the App to remove all data.
- **Withdraw permission**: turn off location, camera, notification, or physical activity permissions in system settings.
- **Hide messages**: turn off any type of message in Me → Timeline messages.

You can manage local records on your device. For privacy questions, contact us using the email in Section 10.

## 8. Children

The App is intended for adult individual users. It is not directed at children under 14, and we do not knowingly process their personal information.

## 9. Changes

When this policy changes we will update the effective date above, and significant changes will be announced in the App.

## 10. Contact

If you have any questions about this policy, contact: **haunew@hotmail.com**
