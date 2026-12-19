# Release builds from a game engine (Unity and similar)

Notes from shipping a Unity (IL2CPP) game to Play. They also apply to any engine build that isn't Gradle/EAS.

## Upload key and signing
- Generate the upload keystore **outside the project folder** (e.g. `~/.android-keys/<app>-upload.keystore`, PKCS12), so it can't be committed or zipped into a source backup by accident.
- Keep the password in the OS secret store, not in project settings. On macOS:
  ```bash
  security add-generic-password -a <app>-upload -s android-keystore-<app> -w '<password>'
  security find-generic-password -a <app>-upload -s android-keystore-<app> -w   # read it back
  ```
- Have the build script read the password from an environment variable (`KEYSTORE_PASS=$(security find-generic-password … -w) Unity -batchmode … -executeMethod …`).
  - Set `PlayerSettings.Android.useCustomKeystore`, `keystoreName/keystorePass/keyaliasName/keyaliasPass` only for the build.
  - Reset them in a `finally` block. Unity writes `keystorePass` into `ProjectSettings.asset` otherwise. Grep for it afterwards to confirm nothing leaked.
- Accept **Play App Signing** with a Google-generated app key. Your key is then only the upload key: back it up, and if it's lost Play support can reset it.
- Never install a store-signed build over a debug-signed install on a phone with real save data. The signatures differ, so Android refuses the update, and uninstalling wipes the saves.

## Unity AAB settings
- `EditorUserBuildSettings.buildAppBundle = true` for the store build only; put it back to `false` afterwards so test builds stay APKs.
- `UserBuildSettings.androidCreateSymbols = AndroidCreateSymbols.Public` writes `<name>-IL2CPP.symbols.zip`. Upload it in Play Console → App bundle explorer → Native debug symbols, so native crashes are readable.
- Set the version name and code from constants in the build script (`PlayerSettings.bundleVersion`, `Android.bundleVersionCode`), and raise the code for every upload.
- Check the result with bundletool:
  - `java -jar bundletool.jar dump manifest --bundle app.aab`: confirm versionCode, targetSdkVersion and the permission list.
  - `build-apks --mode=universal`: install that APK on an emulator and play the first run.
  - Unity ships bundletool and a JDK under `PlaybackEngines/AndroidPlayer/`.
- 16 KB pages: every `.so` must have LOAD segment alignment `0x4000`. Check with `llvm-readelf -l` or `zipalign -c -P 16 -v 4`. Recent Unity 6 builds pass.

## Strip test hooks from the store build
Engine games often add launch-intent extras for testing (`adb shell am start … -e screen shop`). Unity's player activity is **exported**, so any installed app can send those extras to the store build.
- Add a scripting define for store builds (`BuildPlayerOptions.extraScriptingDefines = new[] { "STORE" }`) and compile the extras reader to `return null` under it.
- Confirm on the universal APK that a jump intent now does nothing.

## Kids' apps with no network
If the merged manifest has **no `INTERNET` permission**, the strongest Data safety answer is available: "No data collected or shared". Note it in the console sheet as evidence.
- Users sending a picture through the Android share sheet is a user-initiated transfer, not developer "sharing".
- Still provide a privacy policy URL **and** the same text in-app, since Families apps need both.
- Use `<queries>` with specific package names instead of `QUERY_ALL_PACKAGES` when the app only checks whether sharing apps are installed.
