# Two release-only launch crashes after upgrading to Expo SDK 58

Notes from upgrading a production React Native app to Expo SDK 58 and React Native 0.88 on the New Architecture. Both crashes happened **only in release builds**, on every device and simulator. Debug builds ran fine, so the usual "works on my simulator" check said nothing.

- [Android: R8 strips Expo Modules v2](#android-r8-strips-expo-modules-v2)
- [iOS: precompiled Expo modules built against a different ABI](#ios-precompiled-expo-modules-built-against-a-different-abi)
- [What I'd check first next time](#what-id-check-first-next-time)

---

## Android: R8 strips Expo Modules v2

### Symptom

The release APK crashed at launch:

```
Cannot find native module 'ExpoCrypto'
```

It came from the `expo-updates-error-recovery` thread. Debug builds were fine.

### Diagnosis

1. **Debug fine and release broken points at R8.** Debug builds don't minify, and release builds run R8 (shrink, obfuscate, optimise).
2. **The module was missing from the native module list.** In SDK 58, `expo-crypto` and `expo-application` are *Expo Modules v2* (`@ExpoModule`, with `expoModule { v2 true }` in their `build.gradle`). They are not in `ExpoModulesPackageList`. Instead they are loaded by reflection and by name:
   - `ExpoModulesV2Host` loads `expo.modules.ExpoModulesV2ModuleList` with `Class.forName(...).getConstructor()`;
   - each module's JS trampolines are registered by string name;
   - the native library resolves `io.github.expo.modules.v2.*` classes over JNI by name.
3. **Nothing tells R8 to keep them.** None of those AARs ship consumer ProGuard rules, so R8 removed the module list's constructor. The host catches that error and installs zero modules. This line in `adb logcat` gives it away:

   ```
   ExpoModulesCore: ❌ Cannot collect Expo Modules v2 modules: java.lang.NoSuchMethodException: <obfuscated>.<init> []
   ```

   A healthy build logs `✅ Expo Modules v2 installed 2 module(s)` instead.

### Fix

Keep rules through `expo-build-properties`, so they survive `expo prebuild`:

```ts
// app.config.ts
plugins: [
  ['expo-build-properties', {
    android: {
      extraProguardRules: [
        '-keep class expo.modules.ExpoModulesV2ModuleList { *; }',
        '-keep class io.github.expo.modules.v2.** { *; }',
        '-keep class * extends io.github.expo.modules.v2.Module { *; }',
        '-keep class * implements io.github.expo.modules.v2.records.RecordCodec { *; }',
      ].join('\n'),
    },
  }],
],
```

### Check it, and know when to drop it

- `adb logcat | grep "Expo Modules v2"` on a **release** build should report the modules installed.
- List the v2 modules in your app with `grep -l "v2 true" node_modules/*/android/build.gradle`.
- After every Expo upgrade, check whether those AARs now ship a `proguard.txt`. Once they do, the rules can go.

---

## iOS: precompiled Expo modules built against a different ABI

### Symptom

Release builds were killed by dyld at launch, before any JavaScript ran:

```
Symbol missing: ExpoModulesJSI.JavaScriptValue.init(JavaScriptRuntime, String)
Referenced from: ExpoFileSystem.framework
```

The backtrace is useless, because the process dies while it is still loading.

### Diagnosis

1. **Read the crash report from the device, not the backtrace in Xcode:**

   ```sh
   xcrun devicectl device info files --device <UDID> --domain-type systemCrashLogs
   xcrun devicectl device copy from --device <UDID> --source <name>.ips --destination ./crash.ips
   ```

2. **Two kinds of binaries were mixed.** With SDK 58's default (`EXPO_USE_PRECOMPILED_MODULES`), most Expo pods ship as prebuilt xcframeworks. `ExpoModulesJSI`, which they link against, is compiled locally from `node_modules`.
3. **A patch release changed the Swift ABI.** A patch version of `expo-modules-jsi` changed those initialisers to take `borrowing` parameters, which changes their mangled symbol. The prebuilt **release** tarballs of two Expo packages had been built against the earlier patch, so they referenced a symbol that no longer existed. Their debug tarballs didn't reference it, which is why only Release crashed.

### Fix

Build Expo modules from source until the prebuilt artifacts match again:

```ts
// app.config.ts
['expo-build-properties', { ios: { usePrecompiledModules: false } }]
```

Also set `"EXPO_USE_PRECOMPILED_MODULES": "false"` in `ios/Podfile.properties.json`, so you don't have to wipe `ios/` and prebuild again. Then run `pod install`. React Native core stays prebuilt, because that is a separate switch.

### Dead end worth knowing

Building only the two broken pods from source (`expo.autolinking.ios.buildFromSource`) fails to link with `_OBJC_CLASS_$_SDImageWebPCoder` undefined. The prebuilt `ExpoImage` bundles the WebP coder, so autolinking replaces the `SDWebImageWebPCoder` pod with an empty stub target, and the app links against the stub. Turn precompiled modules off as a whole instead.

When precompiled modules are off, linkage can change for pods that depended on that code path. Check pods that need static linking (some React Native Firebase pods did here) before you ship.

---

## What I'd check first next time

1. **Build Release locally before merging an SDK upgrade**, on both platforms. A Debug build exercises neither R8 nor the release prebuilt artifacts.
2. **Android, release-only crash:** suspect R8. Search logcat for `NoSuchMethodException` / `ClassNotFoundException` with obfuscated names, and for modules loaded by reflection or JNI name.
3. **iOS crash at launch, before JavaScript runs:** read the `.ips` with `devicectl`. A `Symbol missing` error means mixed binaries. Check which pieces are prebuilt and which are built locally.
