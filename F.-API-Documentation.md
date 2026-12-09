# API & Custom Functions Documentation

Documents the client-side custom functions, external endpoints, and Firebase service interfaces used by **Rhody-Route** (as observed in `app-release.apk`).

> **Note:** Unlike apps that expose custom HTTP Cloud Functions, Rhody-Route communicates directly with Firebase SDKs (Auth, Firestore, Storage, Remote Config, Analytics) and embeds external transit data via WebView. Core campus routing and domain validation are implemented as client-side Dart custom functions in `lib/custom_code/functions/`.

---

## Custom Functions (`package:rhody_route/custom_code/functions/`)

### `check_domain`
* **Source File:** `custom_code/functions/check_domain.dart`
* **Purpose:** Validates that a user's registration email belongs to the University of Rhode Island domain (`@uri.edu`).
* **Input:** Email string (e.g., `student@uri.edu`)
* **Behavior:** Returns whether the email matches the required `@uri.edu` domain before allowing account creation.

### `get_campus_route`
* **Source File:** `custom_code/functions/get_campus_route.dart`
* **Purpose:** Computes a pedestrian walking route across URI campus walkways between the user's current location (or origin) and a selected campus building.
* **Features:**
  * Uses campus walkway graph/coordinates (`campus_walkway`)
  * Supports hazard avoidance when **"Avoid reported hazards during this time"** is enabled
  * Handles fallback/error states (e.g., `"Route updated."`, `"No safe replacement route was found."`, `"Unable to calculate a new route."`)

### `get_campus_route_distance_meters`
* **Source File:** `custom_code/functions/get_campus_route_distance_meters.dart`
* **Purpose:** Calculates the total walking distance of the computed campus route in meters.
* **Output:** Numeric distance in meters, used for route summary display and ETA calculation.

### `get_campus_route_eta_minutes`
* **Source File:** `custom_code/functions/get_campus_route_eta_minutes.dart`
* **Purpose:** Calculates the **Estimated Walking Time** in minutes for the computed campus route.
* **Output:** Numeric ETA in minutes displayed on the interactive map overlay.

### `layer_style_func`
* **Source File:** `custom_code/functions/layer_style_func.dart`
* **Purpose:** Provides styling configuration for custom map layers and overlays (such as `campus_walkway`, `user_location_dot`, and `user_location_halo`).

---

## External Web Endpoints

### URI TransLoc Shuttle Routes
* **Endpoint:** `https://uri.transloc.com/routes`
* **Method:** `GET` (loaded inside `ShuttleTrackerWidget` WebView)
* **Purpose:** Displays live URI campus shuttle routes, vehicle positions, and stop information inside the **Shuttles** tab.

---

## Firebase SDK Interfaces

### Firebase Authentication
* **Email/Password Sign-Up & Sign-In:** `email_auth.dart`, `firebase_auth_manager.dart`
* **Anonymous Guest Login:** `anonymous_auth.dart`
* **Password Reset & Email Update:** `pending_email_change.dart`

### Cloud Firestore Operations
* **Read/Stream:** Queries `hazard_collections` for active campus hazards and `users` for current user profile data.
* **Write:**
  * Creates/updates user documents in `users` during sign-up and profile creation/editing.
  * Creates hazard documents in `hazard_collections` on **Report Hazard** submission.
  * Creates survey documents in `nps_surverycollection` on **Submit Feedback** (`NPS_SurveyCompletion`).

### Firebase Remote Config
* **Key:** `show_guest_login` (Boolean)
* **Purpose:** Remotely enables or disables the **Continue as Guest** button on `SignUpAndLoginRealWidget`.
