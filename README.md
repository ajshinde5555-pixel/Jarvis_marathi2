# JARVIS Marathi — Android starter project

This is a starter Android Studio project (Kotlin) for a Marathi-first voice assistant.

## Included in this prototype
- Marathi speech recognition request (`mr-IN`) and text-to-speech with Hindi fallback.
- In-app wake phrase prototype for “Hey Jarvis”. It listens only while the app screen is active and the user has started listening.
- Basic actions: open YouTube, WhatsApp, Chrome, Settings; show alarms; tell the current time; Google search.
- Optional OpenAI chat using the user's own API key.

## Important limitations
- This is source code, not a signed/installable APK. Build it with Android Studio.
- Wake phrase detection is a prototype using Android SpeechRecognizer, not an always-on low-power hotword engine. It is not guaranteed to work with the screen off or when the app is in the background. A production always-on implementation needs a visible foreground microphone service, notification, battery-optimization handling, and preferably an on-device hotword engine.
- Android and Vivo/Funtouch OS may stop background microphone use to save battery. Do not expect invisible, uninterrupted listening.
- Phone calls, messages, WhatsApp sending, and sensitive actions should require explicit confirmation and permissions; they are not automated in this starter.
- OpenAI API usage is billed separately. Add your own API key in the app. Do not share the key or put it in public source code. For a production app, proxy API requests through a secure backend rather than storing a long-lived key on-device.

## Build
1. Install Android Studio on a computer.
2. Open this `JarvisAndroid` folder.
3. Let Gradle sync; use JDK 17 and Android SDK 35.
4. Connect the Android phone with USB debugging enabled, or use Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the generated debug APK on your phone and grant microphone permission.

## First use
1. Open JARVIS Marathi.
2. Paste your OpenAI API key in the key field if you want AI answers.
3. Tap “बोला / Hey Jarvis ऐका”, then say “Hey Jarvis” followed by a command.
