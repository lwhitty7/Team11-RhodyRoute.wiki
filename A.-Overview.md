# Overview

## Project Name

### **Rhody-Route** (`Rhody Maps`)

* **Android Application ID:** `edu.uri.csc305.F26T11`
* **Version:** `1.0.0` (Map component: `Rhody Maps v1.2.4`)

## Purpose

Rhody-Route is a mobile campus navigation application for University of Rhode Island (URI) students. It combines an interactive campus map, real-time hazard-aware walking route calculation, live shuttle tracking, and personal class schedule integration to help students navigate the Kingston campus safely and arrive at class on time.

## Brief description

Navigating a large university campus—especially for new students or during inclement weather and construction—can be challenging. Rhody-Route addresses this by providing URI-specific building search (with common student aliases), walking distance and ETA calculations, and crowdsourced hazard reporting (such as blocked paths, construction, or poor lighting/slippery surfaces). Users can toggle hazard avoidance during routing, view live URI shuttle routes via TransLoc, link their class schedule to campus navigation, and submit feedback through an in-app Net Promoter Score (NPS) survey.

## Main features

### Interactive Campus Map & Routing
* Custom Google Maps-based URI campus map (`uri_campus_map`) with live GPS location tracking (`campus_location_tracker`)
* Building, lab, and dining search with campus-specific aliases (e.g., `Carothers Library`, `Memorial Union`, `The Fascitelli Center For Advanced Engineering`, `Keaney Gymnasium`, `Butterfield Dining`, and 20+ other campus locations)
* Walking route calculation with distance (meters) and Estimated Walking Time (ETA in minutes)
* Toggleable **"Avoid reported hazards during this time"** rerouting

### Crowdsourced Hazard Reporting
* Authenticated `@uri.edu` users can report campus hazards (guests are restricted from submitting reports)
* Categorized hazard types including **Path Blocked** (*Construction, snow, or debris*), **Construction** (*Sidewalk or road blocked by equipment*), and **Poor lighting or slippery surface**
* Optional additional details and location tagging stored in Firestore (`hazard_collections`)

### Shuttle Tracker
* Embedded live URI shuttle route tracking via WebView (`https://uri.transloc.com/routes`)

### Class Schedule Integration
* Personal class schedule management (`ClassScheduleList` and `AddClassSchedule`)
* Supports class name, class time, and meeting day presets (*Monday & Wednesday*, *Tuesday & Thursday*, *Single Day*)
* Links classes directly to campus navigation

### User Profiles & Authentication
* Email/password sign-up and sign-in with `@uri.edu` domain validation (`check_domain`)
* Guest / Anonymous access mode (remotely configurable via Firebase Remote Config `show_guest_login`)
* Profile customization with **Primary Campus**, **Year Level**, and **User Bio**

### Feedback & Analytics
* In-app User Satisfaction / NPS Survey (`nps_surverycollection`)
* Firebase Analytics event tracking for key user interactions and navigation flows

## Technologies used

### Frontend
* **Flutter** & **FlutterFlow** (Dart AOT compiled mobile application)
* **Google Maps Flutter** (`google_maps_flutter`) for interactive campus mapping and custom overlays
* **Geolocator** (`geolocator`) & **Permission Handler** (`permission_handler`) for real-time GPS tracking
* **GoRouter** (`go_router`) for declarative screen routing
* **WebView Flutter** (`webview_flutter` / `webviewx_plus`) for embedded TransLoc shuttle tracking
* **Provider** (`provider`) & **Shared Preferences** (`shared_preferences`) for app/local state management

### Backend (Firebase)
* **Firebase Authentication** (`firebase_auth`) for email/password and anonymous guest sessions
* **Cloud Firestore** (`cloud_firestore`) for user profiles, hazard reports, and NPS survey data
* **Firebase Storage** (`firebase_storage`) for media/profile assets (`rhody-route.firebasestorage.app`)
* **Firebase Remote Config** (`firebase_remote_config`) for feature flags (e.g., `show_guest_login`)
* **Firebase Analytics** (`firebase_analytics`) for usage and engagement tracking

### External Services & Hosting
* **URI TransLoc** (`https://uri.transloc.com/routes`) for live campus shuttle routes
* **Google Maps Platform** for map tiles and geolocation services

### Development Tools
* **GitHub** (`lwhitty7/Team11-RhodyRoute`) for version control
* **Gradle** (`8.14`) & **Kotlin Android Plugin** (`2.2.20`) for Android APK packaging
