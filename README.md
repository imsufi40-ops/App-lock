# App Locker (Android)

Locks any installed app behind a PIN, pattern, password or fingerprint / face.

## Build the APK

**Option A: Android Studio (PC)**
1. Install Android Studio (Koala 2024.1 or newer).
2. File > Open > choose this `AppLocker` folder, wait for Gradle sync.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK: `app/build/outputs/apk/debug/app-debug.apk`

**Option B: GitHub Actions (phone only, no PC)**
1. Create a free GitHub account and a new repository.
2. Upload every file in this folder, including the hidden `.github` folder.
3. Open the Actions tab > "Build APK" > Run workflow.
4. When it finishes, download `AppLocker-debug-apk` from the run page and unzip it.

## First run on the phone

1. Install the APK (allow "install unknown apps" if asked).
2. Open App Locker > Create lock > choose PIN, Pattern or Password.
3. Tap "Turn on" and enable the **App Locker** accessibility service.
   - Android 13+: if the switch is greyed out, go to Settings > Apps > App Locker > three dots > **Allow restricted settings**, then try again.
4. Allow **Display over other apps**.
5. Settings > **Ignore battery optimization** (Xiaomi, Oppo, Vivo, Samsung: also allow Autostart / "Unrestricted" battery).
6. Switch on the apps you want locked.

## Good to know

- Forgot the code? There is no recovery. Uninstalling the app removes the locks.
- Lock the **Settings** app too, otherwise someone can switch the accessibility service off.
- The secret is stored only as a salted PBKDF2 hash. Nothing leaves the phone and the app has no internet permission.
- 5 wrong tries = 30 second lockout.
- Change the package name `com.example.applocker` (in `app/build.gradle.kts` and the Kotlin files) before publishing anywhere.

## Files

| File | Job |
|---|---|
| `LockService.kt` | Accessibility service that detects the opened app |
| `LockActivity.kt` | Lock screen shown over the locked app |
| `UnlockView.kt`, `CredentialView.kt`, `PatternView.kt` | PIN keypad, pattern pad, password field, lockout, biometrics |
| `MainActivity.kt`, `AppAdapter.kt` | App list with lock switches (protected by your code) |
| `SetupActivity.kt`, `SettingsActivity.kt` | Create / change lock, relock delay, permissions |
| `Prefs.kt`, `Perms.kt`, `Ui.kt` | Storage, permission helpers, UI helpers |
