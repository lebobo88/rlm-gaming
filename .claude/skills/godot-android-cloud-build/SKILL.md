---
name: godot-android-cloud-build
description: "Build, check and deliver a Godot Android APK from a headless Linux container: export templates, SDK, signing, manifest and 16 KB checks, screenshots without a screen. Use when exporting a Godot game to Android in the cloud or when such an export fails or crashes at start."
---

# Godot Android build in the cloud

## Set up
1. Engine binary and export templates must be exactly the same version.
2. Java 17 or newer, Android command-line tools, `platform-tools`, `build-tools`, the platform for your target API.
3. Editor settings need the Java path, SDK path and a debug keystore before the first export.
4. If downloads are refused, the environment's network allowlist needs the SDK host. Ask for that; do not hunt for mirrors.

## Export
- Run `godot --headless --import .` first, and again after adding a class or an asset.
- Data files that are not Godot resources (`.json`, `.bin`) are left out unless the preset's include filter names them. The editor run works and the phone build is empty, so check the APK's file list.
- Pass keystore path, user and password by environment variables. A store upload key never enters a cloud container; use a throwaway key for sideloading.
- Raise the version code every build, or the phone refuses the update. A different signing key means uninstalling first.

## Check the file, not the log
- `apksigner verify --print-certs`, `aapt2 dump badging` (package, version, SDK levels, permissions).
- `zipalign -c -P 16 4` for 16 KB pages.
- Only the permissions you meant. An offline game has no INTERNET permission.
- List the contents: data files in, tests and tools out.

## See it without a phone
- `xvfb-run` with the OpenGL renderer takes real screenshots. Use phone, 16:9 and tablet shapes.
- Fake touches through `InputEventScreenTouch`.
- Software drawing says nothing about phone speed. Report draw calls and script time, and say phone speed is unknown.

## Android features Godot lacks (Bluetooth and the like)
- Write a small v2 plugin: a `GodotPlugin` class, a manifest with the `org.godotengine.plugin.v2.<Name>` entry, packed as an `.aar`, handed over by an `EditorExportPlugin`. `javac` against `android.jar` and the template's own library is enough; no Android Studio project needed.
- It needs the Gradle build: unpack `android_source.zip` from the export templates to `android/build` and set `use_gradle_build`. Set `compress_native_libraries` or the package grows a lot.
- Keep the plugin free of game rules, and hand it to the game as an object so tests can pass a stand-in.
- Bluetooth: Android 12+ needs CONNECT, SCAN (`neverForLocation`) and ADVERTISE. Older versions need location to search, so send players to pair in Settings instead.
- A receiver for Bluetooth broadcasts must be `RECEIVER_EXPORTED`. Bluetooth is not the system user, and a closed receiver silently hears nothing.
- Check the finished package for the plugin's class, its manifest entry and exactly the permissions you meant.

## Traps
- A failed import is silent for ever: the `.import` file says `valid=false`, the game loads nothing, the export does not complain. Before each build, look for `valid=false` and for imported paths that do not exist; delete those `.import` files and import again. Never run two imports at once on one project.
- Look at every new screen at the narrowest shape (16:9 or 4:3) as well as a long phone. Fixed offsets from the middle fall off the edge.
- Read a save file as if a stranger wrote it: check each type, clamp each number, drop the rest. Test with nulls, wrong types and half a file.
- `add_child` inside `_notification` (Back button) fails silently. Defer it.
- One-line `if a: x; if b: y; z` puts `z` in the second `if`.
- Class names load late in `-s` scripts; use `load("res://...")`.
