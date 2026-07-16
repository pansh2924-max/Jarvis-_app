# Jarvis — Android Project

A complete Android Studio project. Follow these steps and you'll have a real,
installed app on your phone — not a file, an actual app icon you tap.

## 1. Install Android Studio (one-time)
Download from https://developer.android.com/studio — free, official.

## 2. Open the project
Android Studio → **Open** → select this `JarvisApp` folder (the one
containing `settings.gradle.kts`). Let it sync/download Gradle — first time
takes a few minutes.

## 3. Add your Anthropic API key
This app talks to a backend (`jarvis-brain.js`, provided earlier in this
conversation) rather than calling Claude directly, to keep your API key off
the phone. Deploy that file somewhere (a $5 VPS, Render, Railway, or even
your own laptop on the same WiFi network for testing), then open
`VoiceCommandManager.kt` and change:
```kotlin
private val brainUrl = "https://your-server.example.com/command"
```
to point at wherever you deployed it.

## 4. Connect your phone
- On your phone: **Settings → About phone → tap "Build number" 7 times**
  (enables Developer Options) → **Settings → Developer Options → USB
  debugging → on**.
- Plug your phone into your computer via USB, allow the debugging prompt
  that pops up on the phone.

## 5. Run it
In Android Studio, press the green ▶ **Run** button with your phone
selected as the target device. It builds, installs, and launches — the
Jarvis icon is now on your phone for real.

## 6. Grant permissions (the app's first screen guides you through these)
- Microphone, call, SMS, contacts — standard Android permission prompts.
- **Accessibility Service** — tap "Enable Accessibility Service" in the app,
  then find "Jarvis" in the list and turn it on. Android requires this to be
  done manually in Settings; no app can enable it silently.
- **Floating mic button** — tap "Enable Floating Mic Button," grant the
  "draw over other apps" permission when prompted.

## What's in this project
- `MainActivity.kt` — setup screen with permission buttons
- `JarvisAccessibilityService.kt` — executes real actions (calls, texts,
  opening apps, tapping on-screen elements)
- `VoiceCommandManager.kt` — captures speech, talks to the brain backend
- `PhoneLookupHelpers.kt` — resolves spoken names to contacts/apps
- `FloatingMicService.kt` — the draggable on-screen mic bubble

## Known limits of this build
- Speech recognition uses Android's built-in engine — good, but not as
  strong at auto-detecting language as swapping in Whisper would be.
- Runs only on Android. iOS needs a separate Siri Shortcuts/App Intents
  build — different platform, different approach entirely.
