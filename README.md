# Mario Kart 8 Deluxe Item Randomizer

An Android app that generates unpredictable Mario Kart 8 Deluxe item selections. The app produces the number of times you need to click each item, avoiding a repeated pattern, using boolean math.

## About

> The Mario Kart 8 game on switch has a random feature, but it a random assortment out of some pre-picked nintendo assortments. This generator generates the number of times you have to click each time, without a pattern. All using clever boolean math.

## How It Works

Instead of selecting from a fixed sequence, the app uses boolean math to generate a randomized set of click counts for the available Mario Kart 8 Deluxe items.

## Requirements

- Android Studio
- Android SDK 33 or newer
- JDK 11

## Build and Run

1. Clone the repository:
   ```bash
   git clone https://github.com/CooperProvins/mk8dx-item-randomizer-app.git
   cd mk8dx-item-randomizer-app
   ```
2. Open the project in Android Studio.
3. Sync the Gradle project.
4. Run the `app` configuration on an Android device or emulator running Android 13 (API 33) or newer.

You can also build the app from the repository root with:

```bash
./gradlew assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/`.

## Technology

- Android
- Java
- Gradle Kotlin DSL
