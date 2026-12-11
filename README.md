
# PRIVACY POLICY

Last updated: [2026/12/11]

Audio Edit ("the App", "we") is an offline audio editing tool for Android. This policy
explains what information is handled on your device, what is sent to third-party services,
and the choices you have. It is written to match the actual behaviour of App version [1.0.0];
if that ever changes, this page is updated and the date above changes with it.

Owner and contact: [YMWM]
Email: [noww6446@gmail.com]

1. THE SHORT VERSION

- Your audio is processed on your phone. The App never uploads, copies or transmits an audio
  file to us or to any server. Decoding, mixing, effects and encoding all run locally.
- We do not have accounts, sign-in, profiles, advertising, or in-app purchases.
- We do not see your file names, your recordings, or your project history. They stay in your
  phone's private app storage.
- One third-party service is used: Umeng (友盟+) Analytics, which collects limited device and
  diagnostic information so we can understand crashes and general usage. Section 4 describes it.


2. INFORMATION WE DO NOT COLLECT

We do not collect or request: your name, email address, phone number, contacts, calendar,
location, photos, microphone recordings, clipboard contents, or the content of any audio file
you open. There is no user account, so there is nothing tied to your identity on our side.


3. INFORMATION STORED ON YOUR DEVICE ONLY

The App saves working data locally so that your history survives closing the app:

a) Project records (in a local SQLite database)
   - a record identifier, the project title, and the tool used (trim, merge, convert, tune)
   - the location reference and display name of the source audio you picked
   - source duration and file size, result size, result save location
   - creation and last-updated timestamps
   - your saved edit state for that project (for example the trim range you marked), so a
     project can be resumed
b) Preferences (in local app storage)
   - your chosen default output format, bitrate and sample rate
c) Your finished files
   - exports are published to the public Music/ folder on your device through the Android media
     library; conversion results and, on Android 9 or below, exports are kept in the App's own
     external folder. These files are ordinary media files: other apps you authorize can read
     them, and you can delete them at any time in the App or in a file manager.

None of the above is transmitted to us. Deleting a project record in the App removes that record
but deliberately leaves your audio file untouched.


4. ANALYTICS AND CRASH DIAGNOSTICS (THIRD PARTY)

The App integrates the Umeng Analytics SDK (Umeng Tongxun (Beijing) Technology Co., Ltd.,
"Umeng"), which is initialized when the App starts. Its only purpose here is aggregate usage
statistics and crash reporting. It may process:

- a device/application identifier used to count installations and sessions
- device model, manufacturer, OS version, screen characteristics, language and region (country
  level, not GPS), network type and carrier
- the App version, channel, session duration, and which screens were opened
- crash stack traces and diagnostic information when the App stops unexpectedly

This information is sent to servers operated by Umeng, which may be located outside your country.
Umeng's own privacy practices, including its handling of identifiers and its retention periods,
are described in its privacy policy: https://www.umeng.com/page/policy

We do not use this data to identify you personally, and we do not attach your audio content, file
paths or project records to analytics events. You can stop all analytics collection by not using
the App, by revoking its network access (the App remains fully functional offline), or by
uninstalling it. If you want to request information or deletion directly from Umeng, their policy
page describes how to contact them.


5. ANDROID PERMISSIONS AND WHY EACH ONE IS NEEDED

- INTERNET, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE — used only by the analytics SDK in
  section 4. No audio, file or project data travels over these permissions.
- WRITE_SETTINGS (a special permission you grant in system settings, and only if you choose) —
  used for the single action "Set as ringtone", which copies your exported file into the system
  Ringtones folder and registers it as the default ringtone. You are never asked for it unless
  you tap that button.
- WRITE_EXTERNAL_STORAGE (Android 9 and below only) — needed to save exports into the public
  Music folder on those older versions. On Android 10 and above no storage permission is
  requested; the system media library is used instead.

The App also uses the Android system share sheet. Sharing is always initiated by you: only the
one file you pick is handed to the app you choose.


6. DATA LEAVING THE DEVICE

Only in these three cases, and all of them are your action:
- you tap "Share" and select a receiving app;
- you tap "Set as ringtone", which copies the file into your device's Ringtones folder (still on
  your device);
- the analytics SDK reports the limited technical data in section 4.


7. BACKUP AND DEVICE TRANSFER

The App currently allows Android's standard backup behaviour, which means project records and
preferences may be included in your Google Account backup or in a phone-to-phone transfer. This
is controlled by Android, not by us. You can turn it off in your device settings, and if you would
prefer the App to exclude this data, contact us and we will change it. Your audio files in the
Music folder follow the backup rules of your device and file manager.


8. SECURITY

Audio editing runs in the App's private storage area, which Android isolates from other apps.
There is no server component and therefore no database of user content for us to leak. Data in
transit for analytics uses the SDK's standard transport. No method of storage or transmission is
ever completely secure, so we keep the data we handle to the minimum the App needs.


9. CHILDREN

The App is a general-purpose utility, is not directed to children under 13 (or the equivalent age
in your country), and contains no advertising or in-app purchases. We do not knowingly collect
personal information from children. If you believe a child's information has reached us through
the analytics service, contact us and we will help you request its removal.


10. YOUR RIGHTS

Depending on where you live (for example the EEA/UK under the GDPR, Brazil under the LGPD, or
California under the CCPA/CPRA), you may have the right to access, correct, delete, restrict or
object to the processing of your personal data, and to withdraw consent at any time. Because the
App stores almost everything on your device, the fastest route is usually on your own phone:
delete a project in the App, clear the App's storage in system settings, or uninstall the App.
For anything involving the analytics data in section 4, email us and we will respond within 30
days; you can also contact your local data protection authority if you are not satisfied.


11. DATA RETENTION

Project records and preferences stay on your device until you delete them or uninstall the App.
Analytics and crash data are retained by Umeng under its own policy, not by us.


12. CHANGES TO THIS POLICY

If we change how the App handles data, we update this page, revise the date at the top, and ship
the change with an App update. Material changes will also be described in the release notes.


13. CONTACT

Questions, deletion requests, or a feature you would like to see: [noww6446@gmail.com]
Developer: [YMWM]
Package name: com.ymwm.audio.splitter.merger.joiner.audioedit
