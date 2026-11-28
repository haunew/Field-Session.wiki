# Field Session Privacy Policy · iOS

**Effective Date: November 28, 2026**

This policy applies to the iPhone and iPad versions distributed on the App Store. For Android, see [Privacy Policy · Android](https://github.com/haunew/Field-Session/wiki/Privacy-Policy-Android-EN). 中文版：[隐私政策 · iOS 版](https://github.com/haunew/Field-Session/wiki/Privacy-Policy-iOS-ZH).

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
- While a session is running, the App keeps recording even if you switch apps or lock the screen, and iOS shows its location indicator in the status bar.
- Before your first session, the App shows a location notice and asks for system permission only after you agree.

### 1.3 Phone status and activity during a session

During a field session, the app keeps the following changes and stats on your device and shows them as system messages in the timeline, to explain why recording stopped or was affected:

- Battery and charging; app opened;
- Network type (WiFi / mobile data / offline);
- Location permission, precise location and Location Services changes, Motion & Fitness permission changes;
- Sensor-assisted detection; crossing midnight and time zone changes;
- **Calls**: whether a call came in and how long it lasted. Phone numbers, contacts and call content are not read; this is detected through the system call-status interface (CallKit) and needs no permission;
- **Activity**: steps and floors climbed (requires Motion & Fitness) and distance moved (calculated from the location route).

This information is recorded only during a session, kept in that session's timeline on your device, deleted with the session, and not included in PDFs. You can hide any type of message in Me → Timeline messages; hiding does not delete what has been saved.

## 2. Permissions (iOS)

| Permission | Purpose | Notes |
| --- | --- | --- |
| Location (while using the App) | Record your trip during a field session | "Allow While Using App" is enough; "Always" is not needed. Notes and photos still work if denied |
| Background location updates (background mode) | Keep recording in the background or with the screen locked during a session | Only during a session; stops when you end it; status bar shows the location indicator |
| Notifications | Only to remind you to reopen the App if recording stops (for example, if the App was closed) | Can be turned off in Settings; recording continues |
| Camera | Take on-site photos | Used only when you tap to take a photo |
| Photos | Pick invoice or receipt images; save photos to your library via the system share sheet | Picking uses the system photo picker, which only shares the images you select |
| Motion & Fitness (optional) | During a field session, tell walking, cycling and driving apart so timeline travel modes are more accurate, and count steps and floors climbed during a session | Does not read health data or heart rate; results stay on this device; can be turned off in Settings; sessions can still be recorded and travel modes estimated using other available data if turned off |
| Device motion sensors (no separate permission prompt) | During a field session, collect 3-second accelerometer and gyroscope summaries to improve travel-mode recognition | Does not upload the raw 50 Hz stream; summaries stay in the on-device session table; stops when you end the session; deleted with the session |
| Network | Address lookup and maps (see Section 5) | — |

The App does **not** request "Always" location, contacts, calendars, microphone, Bluetooth, local network or HealthKit health data, does **not** use the advertising identifier (IDFA) and never asks for permission to track you. Call status is read through the system CallKit interface; no permission is needed and phone numbers are not read.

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
| Turning coordinates into an address | Apple (iOS system geocoding) | Coordinates of one point | https://www.apple.com/legal/privacy/ |
| Map display or PDF maps | Apple Maps (in mainland China, map data comes from Apple's local map partner) | Map area | https://www.apple.com/legal/privacy/ |
| One-shot coordinate fallback after system location fails in mainland China | Amap Location SDK (NO-IDFA build; no reverse geocode) | Device/network signals the SDK needs for that fix; only the resulting coordinates are stored on device | https://cache.amap.com/h5/h5/publish/238/index.html |
| Viewing this privacy policy | GitHub | Page request | https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement |

The App prefers system location and only tries Amap after that fails. If Amap also fails, no fake point is written and the trail shows a gap. When you tap "Open in maps", the coordinates are handed to Apple Maps, which then handles them under Apple's policy.

## 6. Sharing

- **When you choose to share**: after exporting a PDF or sharing a photo, you choose where to send it (for example email, a messaging app or AirDrop), and the recipients can see what you shared.
- We do not sell or rent personal information. Your chosen recipients and services handle files you export or share under their own terms.

## 7. Your Rights

- **View and export**: view all sessions in the App and export them as PDF.
- **Delete**: delete sessions in History, or delete the App to remove all data.
- **Withdraw permission**: turn off access to location, camera, photos, notifications, or Motion & Fitness in Settings → Field Session.
- **Hide messages**: turn off any type of message in Me → Timeline messages.

You can manage local records on your device. For privacy questions, contact us using the email in Section 10.

## 8. Children

The App is intended for adult individual users. It is not directed at children under 14, and we do not knowingly process their personal information.

## 9. Changes

When this policy changes we will update the effective date above, and significant changes will be announced in the App.

## 10. Contact

If you have any questions about this policy, contact: **haunew@hotmail.com**
