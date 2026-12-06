# Privacy Policy — Improve: Budget, Habits & More (iPhone and Mac)

Version: 2.0 Effective date: 28.11.2026 Last updated: 28.11.2026

## 1. The short version

Improve: Budget, Habits & More for iPhone and the Improve app for Mac (together "the Apps") are free apps made by one person. They have no servers, no user accounts, and no analytics or advertising SDKs.

* Everything you enter stays on your devices, in the Apps' private storage.
* If you are signed in to iCloud, your data also syncs through your own private iCloud account, so your iPhone and Mac show the same data. It goes to Apple, not to me. There is no separate sync switch inside the Apps.
* I cannot see your expenses, budgets, plans, workouts, health data, or locations. There is no mechanism by which I could — I do not operate a backend, and Apple's private CloudKit database is not accessible to app developers.
* If you allow it, the iPhone App reads workouts from Apple Health. Health data is kept ONLY on your iPhone. The Apps never sync it, show it on the Mac, or send it anywhere; it leaves your iPhone only if you export your training yourself (Section 4.7).
* Bank statements you import on the Mac are read on your Mac and then discarded. Only the bookings you choose to import are saved.
* Apple Intelligence features run on your device. Your data is not sent to me, to Apple, or to any other AI provider for them.
* The Apps contact the internet on their own only for currency exchange rates and, on the iPhone, for Apple Maps map images — plus town names on the spending map if you switch that on. Details in Section 7.

The rest of this document explains that in detail, because some laws require it.

## 2. Who is responsible

The person responsible for the Apps (the "data controller" under the EU General Data Protection Regulation and the Swiss Federal Act on Data Protection) is:

Cedric Bauer

Switzerland

Email: support@cedric-bauer.ch

Referred to below as "I", "me", or "the developer".

I have not appointed a Data Protection Officer, and am not required to.

## 3. What this policy covers

This policy covers Improve: Budget, Habits & More for iPhone and the Improve app for Mac, distributed through the Apple App Store and TestFlight.

It does not cover:

* Apple's own services — iCloud, Apple Health, Apple Intelligence, Apple Maps, the App Store, TestFlight, your Apple Account, iOS and macOS. Those are governed by Apple's Privacy Policy.
* Files you export from the Apps once they are saved outside them (see Section 4.7).

## 4. What data the apps handle

All of the following is data you create or choose to import. None of it is collected from you, purchased, or inferred from other sources.

### 4.1 Money

* Expenses: amounts, currencies, dates, descriptions, categories, projects, and whether an expense is left out of analysis
* Categories, projects, budget limits, and recurring and yearly costs with their schedules
* Your plan: income sources, income entries, savings buckets and their balances, transfers between buckets, set-asides, buffer, excluded date ranges, and period settlements
* Optional: the approximate location where an expense was recorded, if you grant location access on the iPhone and enable location tagging (see Section 8.1)
* Your base currency and the exchange rate applied when an expense was saved
* Optional: if you set up the Apple Pay automation (Section 8.5), the shop name, amount and currency of each Apple Pay payment, handed to the iPhone App by the Shortcuts app

### 4.2 Bank statement import (Mac)

When you import a statement, the Mac App reads the file you choose (PDF or CSV) to find the bookings in it: dates, descriptions, amounts and balances.

* The file is read on your Mac and kept in memory only while the import window is open. It is not copied, stored, or sent anywhere.
* Only the bookings you choose to import are saved, as expenses or income like any other entry — and synced like them.
* If you correct an existing expense or recurring cost to the bank's amount during an import, that change is saved and synced.
* Categorisation rules ("text contains X → category Y") you create are stored only on that Mac.
* If the reader cannot understand a PDF, you can copy its "reader details" (the text it read, with positions) to the clipboard. Nothing is sent automatically — what you do with that text is up to you, and it contains your statement's content.

### 4.3 Tax estimate (Mac)

If you use the tax estimate, it handles what you enter: tax year, marital status, children's birth years and childcare costs, salary, other income, commuting and lunch details, pension and pillar 3a contributions, deductions, and the tax you owe.

* These answers are stored only on that Mac, in the App's local settings. They are not synced to iCloud and not sent anywhere.
* You can delete a saved estimate in the Taxes screen at any time.

### 4.4 Workouts

Workouts you log in the iPhone App (shown on the Mac too, through iCloud):

* Exercises, sets, repetitions, weights, durations, and rest times
* Session start and end times and durations
* Workout plans, cycles, and slot assignments
* Custom exercises, any notes you add, and video links you attach to exercises

Runs, swims and hikes you log by hand on the iPhone are the exception: they are kept on your iPhone together with the workouts imported from Apple Health, are not synced, do not appear on the Mac, and are not part of the App's backup file.

Workouts read from Apple Health on the iPhone, if you allow it (see Sections 5.4 and 8.3):

* Workout type (for example run, swim, hike), start and end time, and duration
* Details the recording device stored with the workout: indoor or outdoor, pool or open water, pool length, and the temperature and humidity at the time
* Distance, pace, energy burned, elevation gained and lost, and heart rate (average, highest, and its course during the workout)
* GPS route data recorded with the workout, used to draw a map and splits in the workout detail view
* For the time of each workout only: step count (to show running cadence), the running-form figures an Apple Watch records (running power, stride length, ground contact time and vertical oscillation), and swimming lengths, stroke counts and stroke styles

From these the App works out splits, heart-rate zones and comparisons with your earlier workouts, on your iPhone. The zones are shares of a maximum heart rate: one you enter yourself (directly or worked out from an age you type in, which is not stored), or else an estimate from the highest heart rate seen in your workouts. Both values are kept only on your iPhone. Route points and per-workout figures are cached in a local file on your iPhone so the detail view opens quickly; that cache is left out of device backups and rebuilt from Apple Health when needed.

When you first enable this, the App imports a recent window of workouts and keeps up with new ones from then on. You can import further back from the App's settings.

### 4.5 Insights and Apple Intelligence

* The iPhone App can write weekly and monthly recaps, spending heads-ups and nudges into an in-app inbox. They are computed on your iPhone and stored in a local file there; they are not synced.
* On devices that support Apple Intelligence and have it turned on, the Apps use Apple's on-device language model. On the iPhone it writes a short summary of each recap and answers questions you ask about a recap. On the Mac it answers questions you ask about your spending, turns searches you type into filters, and reviews repeated purchases to point out ones worth a look. The data needed for that is processed by the model on your device. Your questions and answers are not sent to me, and the Apps do not send them to Apple or any other AI service.
* What you can switch off: on the Mac, the review of repeated purchases has its own switch in Settings; questions and searches run only when you use them. On the iPhone, recap summaries are written automatically while Apple Intelligence is on — switch off weekly and monthly recaps in the App's settings, or Apple Intelligence in iOS Settings, to stop them.
* Purchase patterns you dismiss are remembered (as a short key and a name) so they are not flagged again; this list is synced like your other data.

### 4.6 App settings and state

* Theme and accent color (synced between your devices), background, appearance (light / dark / automatic), base currency
* Which version of the Terms you accepted and when, recorded separately on each device
* A single yes/no flag in your iCloud key-value storage recording that the iPhone App has already created its starter categories, so a reinstall does not create them twice
* Notification, recap, widget, menu bar and feature preferences
* Whether the iPhone app lock is enabled, and after how long it re-locks. No biometric information is stored with it.
* Workout figures and period totals shown by widgets and Live Activities, written to a shared container on your iPhone that only the App and its widgets can read

### 4.7 Files you create

* Backups (iPhone): a backup file of your data that you create in Settings and save or share where you choose. Backup files are not encrypted by the App.
* Exports (iPhone): CSV files of expenses, and your training as a CSV file or a PDF report.
* Exports (Mac): PDF reports and CSV transaction lists.
* Training exports include the workouts you choose, and that can include workouts imported from Apple Health with their distance, pace, energy burned and average heart rate. That is health data: once you share or save the file, it is outside the App and outside Apple Health's protections.
* Restoring and importing (iPhone): when you restore a backup or import a CSV file, the App reads only the file you pick and adds its contents to your data, which is then synced like any other entry.

These files contain your data. They are created only when you ask, saved or shared only where you choose, and never sent anywhere by the Apps on their own.

### 4.8 Inactive features

The iPhone App contains dormant code for a nutrition-tracking feature (including food barcode lookup) and an optional AI budget assistant that are not reachable in this version. They have no interface, create no records, request no permissions, and make no network requests. They are mentioned here only for completeness. If either is activated in a future version, this policy will be updated first.

### 4.9 What the apps do not handle

The Apps do not ask for, and have no ability to obtain:

* Your name, email address, phone number, or date of birth (the tax estimate uses children's birth years only if you enter them)
* Any bank, card, or payment credentials. The Apps never connect to your bank.
* Contacts, calendars, your photo library, microphone, or camera. The iPhone app lock uses Face ID or Touch ID, but this does not give the App access to the camera — see Section 8.2.
* Any health or fitness data beyond the workout records and in-workout figures described in Section 4.4. The Apps do not read steps or other activity outside the time of an imported workout, and never read sleep, weight, blood glucose, menstrual or reproductive health, mental-health entries, medical records, or any other Health category, and do not write anything into Apple Health.
* Advertising identifiers (IDFA), device fingerprints, or any cross-app or cross-site tracking

## 5. Where your data is stored

### 5.1 On your devices

Data is stored in a local database inside each App's sandboxed container, protected by the operating system's file encryption (iOS data protection with your passcode; on the Mac, FileVault if you have it turned on). Mac-only data (import rules, tax estimates, some settings) is stored in the Mac App's own sandboxed settings.

### 5.2 In your iCloud account

If you are signed in to iCloud and iCloud is enabled for the Apps, they sync your data to the private database of your personal iCloud account using Apple's CloudKit. This is how your iPhone and Mac share the same expenses, plans and workouts.

If you are not signed in to iCloud, or you have turned iCloud off for an App, everything stays on that device and nothing is sent anywhere.

Key points, stated precisely:

* The data is stored in your iCloud account, under your Apple Account, and counts against your iCloud storage.
* I have no access to it. Apple's private CloudKit database is scoped to the individual user; the developer of an app cannot read, export, or delete the contents of any user's private database.
* Apple encrypts this data in transit and at rest. If you have Advanced Data Protection enabled, CloudKit app data is end-to-end encrypted and Apple does not hold the keys. Otherwise Apple holds the encryption keys and can in principle access the data, including in response to a lawful request. This is a property of iCloud, not of the Apps.
* Apple may store iCloud data on servers in multiple countries, including outside Switzerland and the EU/EEA.
* To learn that something changed on another device, the Apps receive silent signals from Apple's push notification service. These contain no content; the changes themselves are then fetched from your iCloud account.

### 5.3 Turning iCloud sync off

Sync follows your system iCloud settings:

* iPhone: Settings → your name → iCloud → Saved to iCloud / See All → Improve → turn off.
* Mac: System Settings → your name → iCloud → Saved to iCloud / See All → Improve → turn off.

If you turn sync off, the App keeps working with the data already on that device. Changes made afterwards do not sync, and already-synced data remains in iCloud until you delete it (Section 10).

There is intentionally no in-app switch for sync: an in-app toggle that silently detached the local database from the sync container would be a reliable way to lose data.

### 5.4 Health and workout data

Workout data comes in two kinds, stored differently.

Workouts you log in the App (for example strength sessions) are stored like everything else: on your devices, and synced through your private iCloud account — which is how they appear on the Mac.

Workouts imported from Apple Health are stored ONLY on your iPhone and are not synced, because Apple does not permit health data to be stored in iCloud by apps. They never appear on the Mac. They are removed if you delete the iPhone App or delete them individually. Changing iPhone does not lose them: Apple Health has its own iCloud sync, and the App imports from it again on the new device. The only way they leave the App is a training export you create yourself (Section 4.7).

## 6. What data I actually receive

To be absolutely clear about what I hold:

I do not receive any of your data. Not your expenses, budgets, plans, tax answers, bank statements, workouts, health data, or locations. Not encrypted, not hashed, not anonymised. Nothing goes to any server I control. I have no backend, no database of user data, and no ability to access your iCloud account.

The only information I receive is:

* Support emails that you send me: support@cedric-bauer.ch
* Optional: aggregate, non-identifying crash reports and usage metrics from Apple (see Section 6.2)
* Optional: feedback and diagnostics you submit via TestFlight (see Section 6.3)

### 6.1 Support correspondence

If you email support@cedric-bauer.ch, I receive and read your message and any attachments — including anything you choose to paste, such as PDF reader details. I keep support emails to respond to you, fix bugs, and understand how the Apps are used, and typically delete them within 12 months.

### 6.2 App Store metrics

The Apps send no analytics of their own. Apple provides developers with aggregate, non-identifying metrics — crash reports if you have chosen to share them with developers, installs, updates, deletions, active devices, device types and system versions. I use them to fix bugs and decide what to build. I do not use any analytics SDK, IDFA, or device fingerprinting.

### 6.3 TestFlight feedback

If you use a TestFlight beta, you may choose to send feedback, screenshots and diagnostics through TestFlight, which Apple shares with me. I use them to fix bugs and delete my copies once issues are resolved.

## 7. Outbound network requests

### 7.1 Currency exchange rates

When you record or import an amount in a currency other than your base currency, or change your base currency, the Apps request the daily reference rate published by the European Central Bank from a public exchange-rate service.

* Sent: only the two currency codes (e.g. "EUR", "CHF"). No amounts, no personal data.
* Server: the Frankfurter API (api.frankfurter.app), a free, open-source service run independently of me. It runs behind Cloudflare, a US company, for caching and protection against attacks. The Frankfurter project states that it does not log personal data, IP addresses or request URLs.
* Frequency: at most about once per currency pair per day; rates are cached on the device for 24 hours.
* Stored: the rate is stored with your expense, so you keep a record of the rate applied.

Your IP address is transmitted, as with any internet request, but the service has no relationship with the Apps and no other knowledge of you. Without a connection, the Apps use the last cached rate.

### 7.2 Maps and place names (iPhone)

* Map tiles: the spending map and workout route maps use Apple Maps. To draw them, your iPhone requests map images for the area being shown from Apple.
* Place names (optional, off by default): if you turn on Settings → Budget → "Show town names on the map", the App asks Apple's geocoding service for the town at the centre of each area of your tagged expenses, to label it. The request contains those coordinates — not your expense amounts or descriptions. Results are kept only while the App is open. With the setting off, areas are numbered and no coordinates are sent for this.

These requests go to Apple and are governed by Apple's Privacy Policy.

### 7.3 Notifications

Rest-timer alerts, workout import notices, Apple Pay logging prompts, recaps and spending heads-ups are local notifications scheduled on your iPhone. They do not use a push service and involve no network request. Each kind can be switched off in the App's settings or in iOS Settings.

### 7.4 Links you open

Links you choose to open — for example the iCloud link to the optional Apple Pay Shortcut, or a video link you attached to an exercise — open in your browser, the Shortcuts app or the app the link belongs to, and are governed by those services. The App does not load anything from those links by itself.

## 8. Permissions and how they are used

### 8.1 Location (iPhone)

If you enable location tagging, the App reads your location while it is open and you are creating or editing an expense, and stores the coordinates with the expense.

* While open only: the App does not track you in the background.
* Synced like your other data (Section 5), and shown on the spending map.
* Town names for map areas are looked up with Apple only if you turn that on (Section 7.2).
* You can turn it off: Settings → Privacy & Security → Location Services → Improve → Never, or disable location tagging in the App.

### 8.2 Face ID / Touch ID (iPhone)

If you enable app lock, the App asks iOS to authenticate you with Face ID, Touch ID, or your passcode.

* The App receives only a success or failure result, never biometric data.
* Biometric processing happens entirely in your device's secure hardware.
* App lock is a convenience feature, not a security guarantee. It does not encrypt your data, does not protect it from someone with access to your unlocked device, and does not hide widgets, Live Activities, or notification previews.

### 8.3 Apple Health (iPhone)

The App can import workout data from Apple Health. This is optional and requires your explicit permission.

* Read-only: the App never writes to Apple Health.
* Stored on your iPhone only, and never synced or sent anywhere by the App (Section 5.4). They leave the App only in a training export you create yourself (Section 4.7).
* Nothing is read live: the App reads workouts that have already been saved, and the samples listed in Section 4.4 only for the time of each of those workouts. It does not follow a workout in progress or monitor your heart rate, steps, movement, or location.
* Background import: iOS may wake the App briefly when a new workout is saved, so it can read that workout. Nothing is transmitted.
* Routes come from Apple Health with the workout, not from the location permission in Section 8.1.
* To revoke: Health app → your profile → Privacy & Security → Apps → Improve, or Settings → Privacy & Security → Health → Improve. Workouts already imported stay in the App until you delete them there.

For privacy reasons iOS does not tell apps whether read access was refused; if you deny access, the App simply sees no workouts.

### 8.4 Files (Mac)

The Mac App is sandboxed. It can read a file only when you choose it (or drop it) for import, and write a file only where you choose to save an export. It has no general access to your files.

### 8.5 Shortcuts, Siri and the Apple Pay automation (iPhone)

* The iPhone App offers actions to the Shortcuts app and Siri, such as adding an expense. They run only when you or an automation you set up starts them.
* If you install the optional Apple Pay Shortcut and create the automation for it, iOS runs it after each Apple Pay payment and hands the App the shop name, amount and currency. The App then shows a notification so you can log the expense. The App never reads your Wallet, cards, or transaction history itself.
* You can stop it at any time by deleting the automation or the Shortcut in the Shortcuts app.

## 9. Legal bases for processing (GDPR Article 6)

Because the Apps process your data on your devices and in your own iCloud account rather than on my infrastructure, my role as controller is limited. Where the GDPR applies, the bases are:

* Article 6(1)(b) — performance of a contract: processing your entries and imports on your devices is what the Apps are for and what you asked them to do.
* Article 6(1)(a) — consent: optional permissions (location, Apple Health, notifications), optional features (Apple Intelligence features, location tagging, town names on the map), and opt-in sharing of crash diagnostics. Withdrawable at any time in the App or system settings, with no effect on prior processing.
* Article 6(1)(f) — legitimate interests: aggregate, non-identifying Apple metrics used to fix bugs and decide what to build, and handling support requests. You can object using the contact address above.

Under the Swiss Federal Act on Data Protection (FADP), processing is carried out in line with the principles of lawfulness, good faith, proportionality, purpose limitation, accuracy and security, which the Apps are designed around.

### 9.1 Health data (GDPR Article 9)

Workout data read from Apple Health is special category data under Article 9 of the GDPR. The basis is ARTICLE 9(2)(A), YOUR EXPLICIT CONSENT, given through Apple's HealthKit permission screen. You can withdraw it at any time (Section 8.3). I do not receive this data, do not host it, and cannot access it; it stays on your iPhone unless you export it yourself.

Biometric authentication does not involve processing of biometric data by the App: it receives only a success or failure result from the operating system.

## 10. How long data is kept

* On your devices: until you delete it in the App, or delete the App. Deleting the iPhone App also removes every workout imported from Apple Health, the insights inbox and widget data. Deleting the Mac App removes its local data; Mac-only settings such as import rules and tax estimates may remain in your user Library until you delete them there or remove them in the App first.
* Workouts in Apple Health: unaffected by anything you do in the Apps.
* In iCloud: until you delete it. Deleting the Apps does not delete your iCloud data. To remove it: Settings → your name → iCloud → Manage Account Storage (on the Mac: System Settings → your name → iCloud → Manage) → Improve → Delete Data.
* Imported statement files: not kept at all (Section 4.2).
* Support emails: as long as needed to handle the request, typically up to 12 months.
* TestFlight feedback: retained by Apple under its policies; I delete my copies once the issue is resolved.

I do not hold backups of your content, because I never have your content.

## 11. Your rights

Under the GDPR and the Swiss FADP you have the right to access, rectify, erase, restrict, port, and object to the processing of your personal data.

In practice, you exercise these directly, yourself:

* Access and portability: your data is visible in the Apps at all times; export it as CSV, PDF or a backup file, and Apple Health data from the Health app.
* Rectification: edit any entry in the Apps.
* Erasure: delete entries, delete the Apps, and delete the iCloud data as described in Section 10.
* Objection / withdrawal of consent: revoke permissions or switch features off in the App or system settings.

For the limited data I do hold (Section 6), write to support@cedric-bauer.ch and I will respond within one month.

You also have the right to lodge a complaint with a supervisory authority:

* Switzerland: Federal Data Protection and Information Commissioner (FDPIC), Feldeggweg 1, 3003 Bern — edoeb.admin.ch
* EU/EEA: the data protection authority in your country of residence.

## 12. Children

The Apps are not directed at children and do not knowingly process data from anyone under 13. They contain no advertising, no social features, no user-to-user communication, and no links to user-generated content. Apple Health is itself age-restricted, and a child's Health access is controlled through Screen Time and Family Sharing.

If you believe a child has used the Apps in a way that concerns you, all data is on that child's devices and in that Apple Account; you can remove it using the steps in Section 10.

## 13. International transfers

I do not transfer your data anywhere, because I do not receive it. Transfers that do occur are between you and third parties:

* Apple (iCloud, Apple Maps and geocoding, Apple Intelligence model downloads and updates): Apple operates a global infrastructure and may process data outside Switzerland and the EEA, under its own safeguards.
* Frankfurter API and Cloudflare: the request in Section 7.1 may be handled by servers outside Switzerland and the EEA, including in the United States. It carries no personal data other than the IP address inherent to any internet request.

## 14. Security

* No central database exists, so there is no server for an attacker to breach.
* Local data is protected by the operating system's sandbox and device encryption.
* Sync data is protected by Apple's iCloud security, including end-to-end encryption if you enable Advanced Data Protection.
* Network requests use HTTPS.
* The Apps never send health data over the network: it is read from Apple Health on your iPhone and stays there unless you export it yourself.
* Statement files are read in memory and never stored by the App.

Your part: use a device passcode or login password, turn on FileVault on your Mac, keep your systems updated, store exported files carefully, and do not install the Apps on a jailbroken device. No system is perfectly secure, and I cannot guarantee the security of data outside my control.

## 15. Changes to this policy

If this policy changes materially, the version number and effective date at the top will change, and each App will show you the update the next time you open it. Older versions are available on request.

## 16. Contact

Cedric Bauer — support@cedric-bauer.ch

I read every message, but the Apps are free and maintained by one person in their own time. Please be patient with response times.
