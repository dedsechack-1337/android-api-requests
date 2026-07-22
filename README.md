# API Requests (Android + Volley)

A minimal Android app demonstrating how to make HTTP API calls using **Google's Volley** networking library. It sends a GET request to a public REST API, parses the JSON response, and logs the result — a clean starting point for anyone learning networking on Android.

## Features

- Simple, single-activity Android app (Java)
- Network calls handled with [Volley](https://google.github.io/volley/)
- Example `GET` request to [JSONPlaceholder](https://jsonplaceholder.typicode.com/) (`/todos/7`)
- JSON response parsing with `org.json`
- Success and error callbacks demonstrated
- Edge-to-edge UI support and window insets handling
- Built with modern AndroidX libraries (AppCompat, Material, ConstraintLayout, Activity)

## How it works

`MainActivity` creates a Volley `RequestQueue` and dispatches a `JsonObjectRequest`:

```java
JsonObjectRequest jsonObjectRequest = new JsonObjectRequest(
    Request.Method.GET,
    "https://jsonplaceholder.typicode.com/todos/7",
    null,
    jsonObject -> {
        // handle success — parse and log the "title" field
    },
    volleyError -> {
        // handle error
    }
);
requestQueue.add(jsonObjectRequest);
```

The response (or error) is printed to Logcat under the tag `dedsec`.

## Screenshots

| App screen | Logcat output |
|---|---|
| ![App screen](assets/app_screen_mockup.png) | ![Logcat output](assets/logcat_mockup.png) |

> **Note:** These are mockups (not real device captures), since the app's UI is a single centered `TextView` and the real result of the API call shows up in Logcat rather than on screen. To add real screenshots:
> 1. Run the app on a device/emulator.
> 2. Take a screenshot of the app screen (e.g. `Ctrl+S` in the emulator, or the device's screenshot shortcut).
> 3. Open **Logcat** in Android Studio, filter by tag `dedsec`, and screenshot the response.
> 4. Drop the images into an `assets/` (or `screenshots/`) folder and update the table above.

## Tech stack

| Component        | Version |
|-------------------|---------|
| Android Gradle Plugin | 8.11.0 |
| `compileSdk` / `targetSdk` | 36 |
| `minSdk` | 24 |
| Java compatibility | 11 |
| Volley | 1.2.1 |
| AppCompat | 1.7.1 |
| Material Components | 1.12.0 |
| ConstraintLayout | 2.2.1 |

## Getting started

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (Ladybug or newer recommended)
- JDK 11+
- An Android device or emulator running API 24 (Android 7.0) or higher

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/android-api-requests.git
   ```
2. Open the project in Android Studio.
3. Let Gradle sync and download dependencies.
4. Run the app on an emulator or physical device.
5. Open **Logcat** and filter by tag `dedsec` to see the API response.

## Permissions

The app requires internet access to perform network requests:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

## Project structure

```
app/src/main/java/com/example/apirequests/
└── MainActivity.java     # Sets up Volley RequestQueue and makes the API call

app/src/main/res/
├── layout/activity_main.xml
├── values/                # strings, colors, themes
└── xml/                   # backup & data extraction rules
```

## Possible improvements

- Display the API response in the UI instead of just logging it
- Add support for POST/PUT/DELETE requests
- Migrate to Retrofit or Ktor for a more modern networking layer
- Add unit/instrumentation tests around the networking logic
- Handle configuration changes and lifecycle-aware requests with ViewModel

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to check the [issues page](../../issues) if you'd like to contribute.
