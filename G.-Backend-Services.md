# Backend Services

Details the configuration and usage of the backend services integrated into **Rhody-Route** (Firebase project: `rhody-route`).

## Authentication

### Configuration
* **Firebase Authentication** (`firebase_auth`)
* **Email/Password Authentication** (`email_auth.dart`) with URI domain validation (`check_domain.dart` enforcing `@uri.edu`)
* **Anonymous Authentication** (`anonymous_auth.dart`) supporting **Continue as Guest**
* **Pending Email Change** (`pending_email_change.dart`) and password reset (`Forgot Password?`) support

### Usage
* **Full Account Access:** Students register and sign in with a `@uri.edu` email address, enabling profile persistence, class schedule linking, and hazard reporting.
* **Guest Access:** Allows immediate map and shuttle viewing without registration. Guests are restricted from certain write actions (e.g., `"Guests can't report hazards"`).
* **Remote Toggle:** Guest login visibility is controlled via Firebase Remote Config (`show_guest_login`).

## Cloud Firestore

### Configuration
* **Firestore SDK** (`cloud_firestore`) initialized via `firebase_config.dart`
* **Collections:**
  * `users` (`UsersRecord`)
  * `hazard_collections` (`HazardCollectionsRecord`)
  * `nps_surverycollection` (`NpsSurverycollectionRecord`)

### Usage
* **User Profiles:** Reads and updates user profile fields (`display_name`, `primary_campus`, `year_level`, `user_bio`, `photo_url`, etc.) during onboarding and from the Profile screen.
* **Hazard Reporting:** Writes new hazard reports from `HazardReportWidget` and queries active hazards for display and avoidance routing on `CampusInteractiveMapWidget`.
* **Feedback Collection:** Persists NPS survey scores and feedback submissions from `UserSatisfactionSurveryWidget`.

## Firebase Storage

### Configuration
* **Storage Bucket:** `rhody-route.firebasestorage.app`
* **Packages:** `firebase_storage`, `image_picker`, `file_picker`

### Usage
* Handles media/image uploads (such as profile photos) via `storage.dart` and `upload_data.dart`.

## Firebase Remote Config

### Configuration
* **Package:** `firebase_remote_config` (`firebase_remote_config_util.dart`)

### Usage
* **`show_guest_login`:** Boolean parameter controlling whether the **Continue as Guest** option is displayed on the login screen.

## External Web & Map Services

### URI TransLoc Shuttle Feed
* **URL:** `https://uri.transloc.com/routes`
* **Integration:** Loaded inside `ShuttleTrackerWidget` via `flutter_flow_web_view.dart` (`webview_flutter` / `webviewx_plus`) to display live URI campus shuttle routes and stops.

### Google Maps & Location Services
* **Packages:** `google_maps_flutter`, `geolocator`
* **Android Permissions (`AndroidManifest.xml`):**
  * `android.permission.ACCESS_FINE_LOCATION`
  * `android.permission.ACCESS_COARSE_LOCATION`
  * `android.permission.INTERNET`
  * `android.permission.ACCESS_NETWORK_STATE`
  * `android.permission.CAMERA`
  * `android.permission.READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE`

## Metrics / Analytics

### Firebase Analytics Integration
* **Package:** `firebase_analytics` (`analytics.dart`)
* **Automatic & Custom Events Observed:**
  * `screen_view`, `session_start`, `user_engagement`, `first_open`
  * `CAMPUS_INTERACTIVE_MAP_ActionPill_ON_TAP`
  * `CAMPUS_INTERACTIVE_MAP_IconButton_ON_TAP`
  * `HAZARD_REPORT_PAGE_Container_ON_TAP`
  * `HAZARD_REPORT_PAGE_IconButton_ON_TAP`
  * `HAZARD_REPORT_PAGE_SUBMIT_BTN_ON_TAP`
  * `HAZARD_REPORT_ReportOption1_CALLBACK` / `ReportOption2` / `ReportOption3`
  * `NPS_SurveyCompletion`

[Back to Top](#backend-services)
