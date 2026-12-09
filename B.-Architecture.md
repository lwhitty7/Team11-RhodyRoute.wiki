# Architecture

Details the structure and components of the **Rhody-Route** application (`edu.uri.csc305.F26T11`), covering both the Flutter/FlutterFlow frontend and the Firebase-backed services.

## Architecture Diagram

```mermaid
flowchart TD
    User["URI Student / Guest"] --> App["Rhody-Route Flutter App"]

    subgraph Frontend["Frontend (Flutter / FlutterFlow)"]
        AuthUI["SignUp & Login / Profile Creation"]
        MapUI["Campus Interactive Map (Rhody Maps v1.2.4)"]
        HazardUI["Hazard Report Page"]
        ShuttleUI["Shuttle Tracker (WebView)"]
        ScheduleUI["Class Schedule List / Add Class"]
        SurveyUI["User Satisfaction Survey (NPS)"]
        CustomCode["Custom Functions & Widgets (Routing, ETA, Distance, Domain Check)"]
    end

    App --> Frontend

    subgraph Backend["Backend & External Services"]
        FBAuth["Firebase Authentication (@uri.edu & Anonymous)"]
        Firestore["Cloud Firestore (users, hazard_collections, nps_surverycollection)"]
        FBStorage["Firebase Storage (rhody-route.firebasestorage.app)"]
        FBConfig["Firebase Remote Config (show_guest_login)"]
        FBAnalytics["Firebase Analytics"]
        GMaps["Google Maps Platform & Geolocator"]
        TransLoc["URI TransLoc (uri.transloc.com/routes)"]
    end

    AuthUI --> FBAuth
    AuthUI --> FBConfig
    AuthUI --> Firestore
    MapUI --> GMaps
    MapUI --> CustomCode
    MapUI --> Firestore
    HazardUI --> Firestore
    ShuttleUI --> TransLoc
    SurveyUI --> Firestore
    App --> FBAnalytics
    App --> FBStorage
```

## Frontend Architecture

### Core Components

#### Flutter / FlutterFlow Implementation
* **10+ application screens** compiled into a Dart AOT release binary (`libapp.so`)
* **GoRouter** (`nav.dart`) managing route transitions across authentication, map, schedule, hazard, shuttle, profile, and survey screens
* **App State** (`FFAppState` in `app_state.dart`) and **Page State** models (`*Model` paired with `*Widget`) for reactive UI updates
* **Reusable UI Components** under `lib/components/`, including:
  * `app_navigation_widget.dart` (navigation bar)
  * `top_bar_widget.dart` & `auth_header_widget.dart`
  * `action_pill_widget.dart`, `day_chip_widget.dart`, `class_item_widget.dart`
  * `report_option_widget.dart`, `switch_component_widget.dart`
  * Standardized `button*` and `text_field*` components

#### Custom Widgets & Functions (`lib/custom_code/`)
* **Custom Widgets:**
  * `uri_campus_map.dart`: Custom Google Maps widget with campus walkway overlays (`campus_walkway`), user location dot/halo (`user_location_dot`, `user_location_halo`), building search, and route rendering
  * `campus_location_tracker.dart`: Live device GPS tracking widget using `geolocator`
* **Custom Functions:**
  * `check_domain.dart`: Validates university email addresses (`@uri.edu`)
  * `get_campus_route.dart`: Computes walking paths across URI campus buildings and walkways (with hazard-avoidance support)
  * `get_campus_route_distance_meters.dart`: Calculates route distance in meters
  * `get_campus_route_eta_minutes.dart`: Estimates walking time in minutes
  * `layer_style_func.dart`: Applies styling to map layers and overlays

### Screen Architecture

#### Authentication & Onboarding
* `SignUpAndLoginRealWidget` (`/signUpAndLoginReal`): Email/password sign-in, account creation, password reset, and guest login
* `ProfileCreationWidget` (`/profileCreation`): Initial user profile setup (Primary Campus, Year Level, Bio)

#### Navigation & Transit
* `CampusInteractiveMapWidget` (`/campusInteractiveMap`): Central interactive map, building search, hazard-aware routing, and walking ETA display
* `ShuttleTrackerWidget` (`/shuttleTracker`): Embedded WebView displaying live URI TransLoc shuttle routes

#### Schedule & Safety
* `ClassScheduleListWidget` (`/classScheduleList`): View and manage saved classes
* `AddClassScheduleWidget` (`/addClassSchedule`): Add new classes with time and meeting day selections
* `HazardReportWidget` (`/hazardReport`): Submit campus hazard reports with category selection and details

#### Profile & Feedback
* `ProfileScreenWidget` (`/profileScreen`): View/edit user profile and account settings
* `UserSatisfactionSurveryWidget` (`/userSatisfactionSurvery`): In-app NPS and satisfaction feedback form

## Backend Architecture

### Firebase Services (Project: `rhody-route`)

#### Authentication Service
* Email/password authentication restricted to `@uri.edu` addresses for full accounts
* Anonymous authentication for Guest Access (controlled via Remote Config)
* Session persistence and pending email change handling

#### Cloud Firestore Database
* `users`: Stores user account and profile metadata (`primary_campus`, `year_level`, `user_bio`, etc.)
* `hazard_collections`: Stores crowdsourced campus hazard reports
* `nps_surverycollection`: Stores user satisfaction and Net Promoter Score responses

#### Firebase Storage & Remote Config
* **Storage Bucket:** `rhody-route.firebasestorage.app` for user/app media uploads
* **Remote Config:** Dynamically toggles features such as `show_guest_login`
* **Analytics:** Logs screen views and custom tap/completion events

### Data Flow

#### Campus Routing & Hazard Avoidance
1. User searches for a destination building or selects a class from their schedule.
2. `campus_location_tracker` / `geolocator` provides current GPS coordinates.
3. `get_campus_route` computes the campus walkway path, optionally filtering out active hazards from `hazard_collections` when **"Avoid reported hazards during this time"** is enabled.
4. `get_campus_route_distance_meters` and `get_campus_route_eta_minutes` compute and display distance and estimated walking time on `uri_campus_map`.

[Back to Top](#architecture)
