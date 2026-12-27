# Hello Weather (weather_app)

A small Flutter weather app: it finds your city from GPS and shows the current temperature and conditions with a matching Lottie animation.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-EB6E4B)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

<p align="center">
  <img src="docs/media/demo.gif" alt="Hello Weather demo: time-of-day greeting, today view and multi-day forecast" width="720">
</p>
<p align="center"><a href="docs/media/demo.mp4">Watch the full-quality video</a> · <a href="https://portfolio.mwien.com/projects/hello-weather">Project page</a></p>

> **Note:** the demo shows the finished Hello Weather app (greeting by time of day, hourly view, multi-day forecast). This repository holds the first version of the project: location lookup, current weather and condition animations.

## Features (this version)

- **Your city, automatically**: asks for location permission, reads GPS with `geolocator` and turns it into a city name with `geocoding`.
- **Current weather**: temperature in °C and the main condition from the OpenWeatherMap current weather API.
- **Animated conditions**: picks a Lottie animation for clear, cloudy/misty or rainy weather.
- **Dark theme** with Google Fonts typography.

## Tech stack

- Flutter / Dart
- `http` for the OpenWeatherMap REST API
- `geolocator` + `geocoding` for location
- `lottie` for weather animations
- `google_fonts`

## Project structure

The Flutter project lives in [`weather/`](weather/).

```
weather/lib/
├── main.dart                       # App entry, dark theme
├── theme/theme.dart                # Dark colour scheme
├── models/weather_model.dart       # City, temperature, main condition
├── services/weather_service.dart   # OpenWeatherMap call + GPS-to-city lookup
├── pages/weather_page.dart         # Main screen
├── components/image_animation.dart # Condition-to-animation mapping
└── assets/                         # Lottie files: sunny, cloudy, rain, rainsun
```

## Getting started

Requirements: Flutter SDK (Dart 3.4+), an Android device or emulator with location enabled.

```bash
git clone https://github.com/Moinvyrn/weather_app.git
cd weather_app/weather
flutter pub get
flutter run
```

The OpenWeatherMap key is set in `lib/pages/weather_page.dart` (`WeatherService('<key>')`). Replace it with your own free key from [openweathermap.org](https://openweathermap.org/api).

## About

Built by **Mueen Aly**, a mobile developer working in Flutter, Swift and Kotlin.
Portfolio: [portfolio.mwien.com](https://portfolio.mwien.com) · GitHub: [@Moinvyrn](https://github.com/Moinvyrn)

Released under the [MIT License](LICENSE).
