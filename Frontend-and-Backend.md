# Frontend and Backend

## III. Platform

**A. Development Environment**
Android Studio (latest stable version) as the primary IDE.
Language: Kotlin with ViewBinding and XML layouts for the UI layer.

**B. Deployment & Ecosystem**
Google Play Store distribution. Backend and services remain inside 
the Google ecosystem for seamless integration and security.

**C. Target Devices**
Android 8.0 (API 26) and above. Optimized for both phones and tablets.

## IV. Front/Back End Support

**A. Frontend Architecture**
- Native Android app built in Android Studio
- XML layouts with ViewBinding for all screens
- Room database for offline-first weather caching
- Retrofit handles all API communication
- Glide handles weather icon loading

**B. Backend Architecture**
The unified backend platform is Google Firebase:
- Firebase Authentication – user accounts, email/password, Google Sign-In
- Cloud Firestore – secure storage of saved city profiles and user preferences
- Firebase Cloud Messaging (FCM) – real-time push notifications
- Firebase Functions – optional serverless triggers

**C. Integration & Security**
- All data encrypted in transit and at rest (Firebase default)
- API keys stored securely in local.properties
- Never committed to version control