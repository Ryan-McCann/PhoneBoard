# PhoneBoard

An alternative Android keyboard (input method editor, or IME) built around larger touch targets and directional gestures instead of a traditional QWERTY layout.

PhoneBoard explores a different approach to typing on small touchscreens: grouping letters by frequency and assigning multiple characters to each key, so that fewer, larger keys can fit on the screen.

## Features

- Frequency-based letter layout with directional swipe input.
- Custom Android IME implemented in Kotlin with Jetpack Compose.
- Word suggestions backed by a compact binary trie generated offline with Python.
- A keyboard design focused on making individual touch targets easier to reach and select.

## Implementation

The Android application handles keyboard interaction and communicates with the active text field through Android's input method framework. Dictionary preparation is separated from the mobile application: Python tooling generates a compact trie representation that can be loaded by the keyboard for word lookup and suggestions.

```text
Dictionary preparation (Python) → Binary trie → Word suggestions
                                                    ↓
Touch / swipe input → Keyboard UI (Compose) → Android IME → Active text field
```

## Getting started

1. Clone the repository and open it in Android Studio.
2. Let Gradle sync and install the Android SDK and JDK versions requested by the project.
3. Run the `app` module on an Android device or emulator.
4. Enable PhoneBoard in Android's keyboard/input method settings and select it as the active keyboard. The exact settings path varies by device.

Alternatively, build a debug APK from the repository root:

```sh
./gradlew assembleDebug
```

On Windows, use `gradlew.bat assembleDebug`.

## Repository layout

| Path | Purpose |
| --- | --- |
| `app/` | Android application and IME implementation |
| `scripts/` | Supporting dictionary/data preparation tooling |
| `gradle/wrapper/` | Gradle wrapper |
| `build.gradle.kts` | Project build configuration |

## Status and licensing

Personal development project. Keyboard layout, gestures and suggestion behavior may change as development continues. See [OFL.txt](OFL.txt) for the font license; it should not be interpreted as a general license for the application source.
