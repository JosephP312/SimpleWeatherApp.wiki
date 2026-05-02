# Functionality

## V. Functionality

**A. Navigation Structure**
Single-activity architecture with a Bottom Navigation Bar (three persistent tabs).

**B. Tab 1 – Home (Default Screen)**
- Displays current weather for the user's automatically detected or manually selected city
- Shows temperature, feels-like temperature, high/low, humidity, and wind speed
- Includes a personalized outfit recommendation card
- Displays a 5-day horizontal forecast strip
- Supports pull-to-refresh to fetch updated weather data

**C. Tab 2 – My Cities**
- Add, edit, or delete individual saved cities
- Required fields: city name and country
- Displayed data: current temperature, weather condition, humidity, and icon
- Set a city as default (long press)
- Swipe left to delete a city

**D. Tab 3 – Settings**
- User account management (update email, password, sign out)
- Temperature unit toggle (Fahrenheit / Celsius)
- Notification toggles for severe weather alerts
- Dark mode toggle

**E. Core Engine (Background)**
- Weather fetch engine runs on app open and on pull-to-refresh
- Severe weather scanner compares saved cities against NWS alert feed
- Outfit recommendation engine maps temperature ranges to clothing suggestions