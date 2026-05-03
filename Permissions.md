# Permissions

## Overview
Simple Weather App requests the following Android permissions. 
All optional permissions are gracefully handled if the user denies them.

---

## I. Required Permissions

### INTERNET
```xml
<uses-permission android:name="android.permission.INTERNET" />
```
**Why it's needed:** Required for all API calls to OpenWeatherMap 
and all Firebase services. Without this permission the app cannot 
fetch any weather data.

**When it's used:** Every time the app fetches current weather, 
forecasts, or syncs city data with Firestore.

**Required:** Yes — the app cannot function without this.

---

## II. Optional Permissions

### ACCESS_FINE_LOCATION
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```
**Why it's needed:** Allows the app to get the device's precise GPS 
coordinates to automatically load weather for the user's exact location.

**When it's requested:** On first launch of the Home screen.

**If denied:** The app falls back to Tampa, FL as the default city.

---

### ACCESS_COARSE_LOCATION
```xml
<uses-permission android: name="android.permission.ACCESS_COARSE_LOCATION" />
```
**Why it's needed: ** Provides an approximate location when precise 
GPS is unavailable or when the user only grants coarse location access.

**When it's requested: ** Alongside ACCESS_FINE_LOCATION on first launch.

**If denied: ** The app falls back to Tampa, FL as the default city.

---

### POST_NOTIFICATIONS
```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```
**Why it's needed: ** Required on Android 13 (API 33) and above to 
send push notifications for severe weather alerts via Firebase 
Cloud Messaging.

**When it's requested: ** When the user enables weather alerts in Settings.

**If denied: ** Severe weather push notifications will not be delivered. 
All other app functionality remains unaffected.

---

## III. How Permissions Are Handled in Code

Permissions are requested at runtime using the Activity Result API:

```kotlin
private val locationPermissionRequest = registerForActivityResult(
    ActivityResultContracts.RequestMultiplePermissions()
) { permissions ->
    val granted = permissions[Manifest.permission.ACCESS_FINE_LOCATION] == true ||
            permissions[Manifest.permission.ACCESS_COARSE_LOCATION] == true
    if (granted) fetchWeatherByLocation() 
    else loadDefaultCity()
}

## VI. Privacy Commitment

- Location data is never stored on any server
- Location is only used to fetch weather for the current session
- No personal data is sold or shared with third parties
- All Firebase data is encrypted in transit and at rest
