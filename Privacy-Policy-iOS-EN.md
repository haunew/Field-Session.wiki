# Field Session Privacy Policy · iOS

**Effective Date: October 12, 2026**

This policy applies to the iOS version distributed on the App Store. For Android, see [Privacy Policy · Android](https://github.com/haunew/Field-Session/wiki/Privacy-Policy-Android-EN). 中文版：[隐私政策 · iOS 版](https://github.com/haunew/Field-Session/wiki/Privacy-Policy-iOS-ZH).

## Key Points

- **A personal tool, not an enterprise app**: Field Session (the "App") is a field-work logging tool for your own personal use. It is not employee management, attendance or location-monitoring software deployed by a company or organization. The App has no admin console, so your employer, your colleagues and we cannot see your location or records through the App. You decide whether to record, what to record and whom to share it with.
- **Recorded on your device, never uploaded**: your field records (location trail, notes, photos, expenses, profile) are stored only on this iPhone. The App has no accounts and no servers, and never uploads, syncs or backs up these records to any server of ours.
- **Network is used only for addresses and maps**: the App uses Apple's system services to look up addresses and show maps (see Section 5) and does not otherwise connect to the internet. Without a network connection, location recording continues; addresses and maps are simply not shown until you are back online.
- **No tracking, no ads**: the App contains no analytics, advertising or crash-reporting SDKs, does not collect device identifiers and does not track you across apps.

## 1. Information the App Handles (all stored on your device only)

### 1.1 Information you enter

- **Profile**: the name, department and employee ID you enter on the Profile page. All optional, used only in the header of reports you export yourself.
- **Session content**: customer name, text notes and expense records during a field session.
- **Photos**: photos you take or pick during a session. If the watermark option is on, the time and address are drawn onto the photo.

### 1.2 Location

- Collected **only after you tap "Start session"**, to build the trip timeline, and **stopped as soon as you end the session**. Nothing is collected when no session is running.
- While a session is running, the App keeps recording even if you switch apps or lock the screen, and iOS shows its location indicator in the status bar.
- Before your first session, the App shows a location notice and asks for system permission only after you agree.

## 2. Permissions (iOS)

| Permission | Purpose | Notes |
| --- | --- | --- |
| Location (while using the App) | Record your trip during a field session | "Allow While Using App" is enough; "Always" is not needed. Notes and photos still work if denied |
| Background location updates (background mode) | Keep recording in the background or with the screen locked during a session | Only during a session; stops when you end it; status bar shows the location indicator |
| Notifications | Only to remind you to reopen the App if recording stops (for example, if the App was closed) | Can be turned off in Settings; recording continues |
| Camera | Take on-site photos | Used only when you tap to take a photo |
| Photos | Pick invoice or receipt images; save photos to your library via the system share sheet | Picking uses the system photo picker, which only shares the images you select |
| Network | Address lookup and maps (see Section 5) | — |

The App does **not** request "Always" location, contacts, calendars, microphone, Bluetooth, local network or health data, does **not** use the advertising identifier (IDFA) and never asks for permission to track you.

## 3. How Information Is Used

- To record your field timeline, notes, photos and expenses;
- To generate exportable PDF reports on your device;
- To show addresses and maps in the timeline and location details;
- To alert you when recording is interrupted.

## 4. Storage, Retention and Deletion

- All records are kept in **the App's private storage on your iPhone**. Other apps cannot read them and we cannot access them.
- Local data is protected by the iOS app sandbox and Data Protection (encrypted while the device is locked). If you use iCloud or computer backups, iOS may include the App's data in your own device backup, which is controlled by your Apple Account and not accessible to us.
- Data is kept until you delete it: delete a session (including its photos) in History, or delete the App to remove everything.

## 5. Network Access and Third-Party Services

The App connects to the internet only in the cases below. It sends **only the latitude and longitude of location points** (maps also receive the area being viewed), plus information inherent to any network request such as your IP address. It **never** sends your name, employee ID, notes, photos, expenses or your full trail.

| When | Provider | What is sent | Privacy policy |
| --- | --- | --- | --- |
| Turning coordinates into an address | Apple (iOS system geocoding) | Coordinates of one point | https://www.apple.com/legal/privacy/ |
| Location detail map | Apple Maps (in mainland China, map data comes from Apple's local map partner) | Map area | https://www.apple.com/legal/privacy/ |
| Viewing this privacy policy | GitHub | Page request | https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement |

When you tap "Open in maps", the coordinates are handed to Apple Maps, which then handles them under Apple's policy.

## 6. Sharing

- **When you choose to share**: after exporting a PDF or sharing a photo, you choose where to send it (for example email, a messaging app or AirDrop), and the recipients can see what you shared.
- We **do not hold** your data, so we cannot and will not provide it to anyone, including your employer. We do **not** sell or rent your personal information.

## 7. Your Rights

- **View and export**: view all sessions in the App and export them as PDF.
- **Delete**: delete sessions in History, or delete the App to remove all data.
- **Withdraw permission**: turn off location, camera, photos or notification access in Settings → Field Session.

Because we do not hold your data, viewing, correcting and deleting it all happens directly on your iPhone; there is nothing to request from us.

## 8. Children

The App is intended for adult individual users. It is not directed at children under 14, and we do not knowingly process their personal information.

## 9. Changes

When this policy changes we will update the effective date above, and significant changes will be announced in the App.

## 10. Contact

If you have any questions about this policy, contact: **haunew@hotmail.com**
