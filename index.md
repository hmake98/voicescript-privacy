# VoiceScript Privacy Policy

_Last updated: 23 December 2026_

VoiceScript ("the app") is a voice keyboard for Android that turns spoken Gujarati into Roman-letter text. This policy explains what data the app handles.

**Contact:** hmake98 (GitHub) · harsh.make1998@gmail.com

## What the app does with your data

| Data | Why | Where it goes | How long |
| --- | --- | --- | --- |
| **Voice audio** | To turn your speech into text when you tap the mic | Captured by your phone's system speech recognizer. When the Gujarati voice pack is installed and "Use on-device recognition" is on, recognition runs on the phone and the audio is not sent anywhere. Otherwise the recognizer (normally Google's speech service) may send it to Google's servers. VoiceScript never receives, stores or uploads the audio. See [Google's privacy policy](https://policies.google.com/privacy) | Governed by Google's service, not VoiceScript |
| **Transcript text** | To show you a preview and insert it | Stays in memory on your phone | Discarded when you insert, cancel or close the keyboard |
| **Spelling settings, personal words and app language** | To apply your preferences | Stored on your phone. If you are signed in with Google, they are also backed up to your own private record in Google Firebase Cloud Firestore (a Google Cloud database) so they can be restored on another phone. Nobody else can read your record, and it is used for nothing else. If you never sign in, they stay on your phone only | On the phone until you reset or uninstall. The cloud backup is kept until you delete your account in the app |
| **Screenshot of the chat** (only if you turn on the message reader and tap its button) | To find the message on the screen, translate it and read it aloud in Gujarati | When you tap the floating button, the app takes one screenshot of the screen, reads the text on it on your phone with Google ML Kit, translates it on your phone and has your phone's text-to-speech engine speak it. The screenshot and the text are not saved, not sent to VoiceScript and not sent to any server by the app. Translation downloads language models (about 90 MB in total) from Google, once | Kept in memory for a few seconds, then discarded. The Gujarati text stays on screen until you close it |
| **Google account name, email and account ID** (only if you choose Sign in with Google) | To sign you in and show which account is signed in | Handled by Google Firebase Authentication, and the name and email are also kept on your phone. VoiceScript runs no servers of its own; signed-in data is held in Google Firebase services. See [Firebase privacy](https://firebase.google.com/support/privacy) | Until you sign out (on-device copy) or delete your account in the app (Firebase record) |
| **Notification subscription** (only if you turn on Updates and tips) | To send occasional news about the app | Firebase Cloud Messaging, subscribed to a general "updates" topic with no personal data attached | Until you turn it off or uninstall |

## What the app does not do

- It does not collect analytics, crash reports or advertising IDs, and shows no ads.
- It does not read what you type with other keyboards.
- It does not record in the background. The microphone is used only after you tap the mic, and Android shows its microphone indicator.
- It does not use voice in password, number, phone or date fields.
- It does not read other apps' screens in the background. The screen is read only after you switch on the message reader and tap its button, and Android shows its screen-recording indicator while the reader is on. You can turn it off from the notification or in the app.
- It does not store your voice or dictated text on any server. Only your spelling settings and personal words are backed up, and only if you sign in.
- It does not sell or share personal data.

## Permissions

- **Microphone** (`RECORD_AUDIO`): to listen after you tap the mic.
- **Internet** (`INTERNET`): only for the optional Sign in with Google and its settings backup, update notifications, and the one-time download of the translation models.
- **Display over other apps** (`SYSTEM_ALERT_WINDOW`) and **screen capture** (Android's screen-sharing permission, with a foreground service): only for the message reader's floating button and the screenshot taken when you tap it.
- **Notifications** (`POST_NOTIFICATIONS`): asked only when you turn on Updates and tips.

## Your choices and deleting your data

- **Sign out:** Settings → Profile → Sign out.
- **Reset local data:** Settings → Reset local data erases your spelling settings and personal words from the phone. To remove the cloud backup too, delete your account (see below).
- Uninstalling the app deletes everything VoiceScript stores on your phone.

## Delete your account

If you signed in with Google, you can delete your account at any time:

1. Open VoiceScript → **Settings**.
2. In the profile card, tap **Delete account**, then **Delete**.
3. If asked, confirm your Google account once more.

This removes your name, email and sign-in record from Firebase Authentication, deletes your cloud backup of personal words and settings from Cloud Firestore, turns off update notifications, and erases your personal words and settings on the phone. It cannot be undone. If you can no longer open the app, email harsh.make1998@gmail.com from the address you signed in with and the account and backup will be deleted. VoiceScript keeps your voice and dictated text on no server. To manage data held by Google, visit [myaccount.google.com](https://myaccount.google.com).

## Children

VoiceScript is not directed at children under 13.

## Changes

If this policy changes, the date above changes and the new version is published at the same address.
