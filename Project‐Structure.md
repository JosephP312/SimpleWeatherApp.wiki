# Project Structure

## VI. Project Structure

SimpleWeatherApp/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/simpleweatherapp/
│       │   ├── model/
│       │   │   ├── WeatherModels.kt
│       │   │   └── SavedCity.kt
│       │   ├── network/
│       │   │   ├── WeatherApiService.kt
│       │   │   └── RetrofitInstance.kt
│       │   ├── repository/
│       │   │   ├── WeatherDatabase.kt
│       │   │   └── WeatherRepository.kt
│       │   ├── viewmodel/
│       │   │   └── WeatherViewModel.kt
│       │   ├── ui/
│       │   │   ├── SplashActivity.kt
│       │   │   ├── MainActivity.kt
│       │   │   ├── HomeFragment.kt
│       │   │   ├── SearchFragment.kt
│       │   │   └── SettingsFragment.kt
│       │   ├── adapter/
│       │   │   ├── ForecastAdapter.kt
│       │   │   └── CityAdapter.kt
│       │   └── util/
│       │       ├── LocationHelper.kt
│       │       └── WeatherFirebaseMessagingService.kt
│       └── res/
│           ├── layout/
│           ├── drawable/
│           ├── navigation/
│           ├── menu/
│           ├── color/
│           ├── values/
│           └── values-night/
├── build.gradle
├── settings.gradle
└── gradle.properties
