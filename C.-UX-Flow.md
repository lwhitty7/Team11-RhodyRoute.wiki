# UX Flow

Details the navigation and interaction patterns within **Rhody-Route**, showing how users move between authentication, campus mapping, shuttle tracking, class schedules, hazard reporting, and profile/feedback screens.

## Sign In / Sign Up & Guest Access

### Sign Up & Login (`/signUpAndLoginReal`)
* **Brand Header:** `Rhody-Route` — *"Campus navigation made simple"*
* **Sign In / Log In:** Email + Password authentication (`Forgot Password?` supported)
* **Sign Up / Create Account:** University Email (`@uri.edu` validated via `check_domain`), Password, and Confirm Password (`"Passwords don't match!"` validation)
* **Guest Access:** **Continue as Guest** button (visibility controlled by Firebase Remote Config `show_guest_login`)

### Profile Creation (`/profileCreation`)
* Prompt: *"Help us personalize your campus navigation and shuttle routes."*
* Fields:
  * **Primary Campus** (*"Enter Primary Campus..."* — required)
  * **Year Level** (*"Select year"*)
  * **Bio** (*"Enter Bio..."*)

## Navigation Structure

### Primary Navigation (`AppNavigationWidget`)
* **Campus Map** (`/campusInteractiveMap`) — Interactive URI map, building search, and walking routes
* **Shuttles** (`/shuttleTracker`) — Live URI TransLoc shuttle tracker
* **Classes** (`/classScheduleList`) — Saved class schedule & navigation links
* **Report Hazard** (`/hazardReport`) — Crowdsourced campus hazard reporting
* **Profile** (`/profileScreen`) — User profile, settings, and feedback survey access

## Screen-by-Screen Flow

### Campus Interactive Map (`/campusInteractiveMap`)
* Displays `uri_campus_map` (`Rhody Maps v1.2.4`) with live GPS dot/halo
* Search bar (*"Search buildings, labs, or dining..."*) for campus buildings and aliases
* Displays route polyline, **Estimated Walking Time**, and **Avoid reported hazards during this time** toggle
* Quick action pills (`ActionPillWidget`) for map interactions and hazard awareness

### Shuttle Tracker (`/shuttleTracker`)
* Full-screen WebView displaying `https://uri.transloc.com/routes`

### Class Schedule (`/classScheduleList` → `/addClassSchedule`)
* View existing classes (`ClassItemWidget`)
* Tap **Add New Class** → `/addClassSchedule` to enter **Class Name**, **Class Time**, and **Meeting Days** (*Monday & Wednesday*, *Tuesday & Thursday*, *Single Day*) → **Add to Schedule**

### Hazard Report (`/hazardReport`)
* Prompts *"Help fellow Rhody students navigate safely"*
* Select hazard category (**Path Blocked**, **Construction**, or **Poor lighting or slippery surface**), add **Additional Details**, and submit
* Guest users are shown `"Guests can't report hazards"`

### Profile & Feedback (`/profileScreen` → `/userSatisfactionSurvery`)
* View/update profile details (`Primary Campus`, `Year Level`, `Bio`) or **Log Out**
* Access **Feedback** → `/userSatisfactionSurvery` to submit an NPS score and comments

## Session Flow

```mermaid
flowchart TD
    Start(["App Launch"]) --> Auth["Sign Up / Login (/signUpAndLoginReal)"]
    Auth -->|"@uri.edu Sign Up"| ProfileCreate["Profile Creation (/profileCreation)"]
    Auth -->|"@uri.edu Log In"| Map["Campus Interactive Map (/campusInteractiveMap)"]
    Auth -->|"Continue as Guest (Remote Config)"| Map
    ProfileCreate --> Map

    subgraph Nav["Primary Navigation (AppNavigationWidget)"]
        Map <--> Shuttles["Shuttle Tracker (/shuttleTracker)"]
        Map <--> Classes["Class Schedule List (/classScheduleList)"]
        Map <--> Hazard["Hazard Report (/hazardReport)"]
        Map <--> Profile["Profile Screen (/profileScreen)"]
    end

    Classes -->|"Add New Class"| AddClass["Add Class Schedule (/addClassSchedule)"]
    AddClass -->|"Navigate to Class"| Map
    Profile -->|"Feedback"| Survey["User Satisfaction Survey (/userSatisfactionSurvery)"]
```

* `Start` → `Sign Up / Sign In` (or `Continue as Guest`) → `Profile Creation` (new users) → `Campus Interactive Map`
* `Campus Interactive Map` ↔ `Shuttle Tracker` ↔ `Class Schedule List` ↔ `Hazard Report` ↔ `Profile Screen`
* `Class Schedule List` → `Add Class Schedule` → `Campus Interactive Map`
* `Profile Screen` → `User Satisfaction Survey` → `Submit Feedback`

## Component Integration

### Frontend Components
* **Authentication Flow:** `SignUpAndLoginReal` → `ProfileCreation` → `CampusInteractiveMap`
* **Navigation Flow:** `AppNavigationWidget` + `TopBarWidget` + `GoRouter` (`nav.dart`)
* **Map & Routing:** `uri_campus_map` + `campus_location_tracker` + `get_campus_route`

### Backend Integration
* **Firebase Authentication:** `@uri.edu` email/password & anonymous guest sessions
* **Cloud Firestore:** `users`, `hazard_collections`, `nps_surverycollection`
* **Firebase Remote Config:** `show_guest_login`
* **External WebView:** `https://uri.transloc.com/routes`

[Back to Top](#ux-flow)
