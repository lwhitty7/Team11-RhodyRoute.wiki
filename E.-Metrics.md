# Metrics

## HEART Framework Implementation

Documents how **Rhody-Route** measures user experience, engagement, and reliability using Google's HEART framework backed by **Firebase Analytics** and **Cloud Firestore**.

### Happiness
* **Net Promoter Score (NPS):** Measured through the in-app **User Satisfaction Survey** (`/userSatisfactionSurvery`) stored in Firestore `nps_surverycollection`
  * Prompt: *"How likely are you to recommend Rhody Route to a fellow student?"*
  * Completion event: `NPS_SurveyCompletion`
* **Qualitative Feedback:** User comments and satisfaction input collected alongside survey submissions

### Engagement
* **Session & Screen Tracking:** Monitored via Firebase Analytics (`session_start`, `screen_view`, `user_engagement`)
* **Interactive Map Usage:**
  * `CAMPUS_INTERACTIVE_MAP_ActionPill_ON_TAP`
  * `CAMPUS_INTERACTIVE_MAP_IconButton_ON_TAP`
* **Hazard Reporting Interactions:**
  * `HAZARD_REPORT_PAGE_Container_ON_TAP`
  * `HAZARD_REPORT_PAGE_IconButton_ON_TAP`
  * `HAZARD_REPORT_ReportOption1_CALLBACK` / `ReportOption2` / `ReportOption3`
  * `HAZARD_REPORT_PAGE_SUBMIT_BTN_ON_TAP`

### Adoption
* **Account Creation & Onboarding:**
  * Registered `@uri.edu` student accounts tracked in Firestore `users` (`created_time`) and Firebase Analytics (`sign_up`)
  * Guest mode usage tracked via anonymous authentication (toggled via Remote Config `show_guest_login`)
* **Feature Adoption:**
  * Profile completion (`primary_campus`, `year_level`, `user_bio`)
  * Class schedule creation (`AddClassSchedule`)
  * Shuttle tracker visits (`ShuttleTracker`)

### Retention
* **Return Usage:** Monitored via Firebase Analytics (`first_open`, `session_start`, `app_background`)
* **Ongoing Utility:** Repeat map searches, class-linked navigation, and returning hazard reports from active `@uri.edu` users

### Task Success
* **Route Calculation Reliability:** Monitoring successful campus route generation vs. fallback states (`"Unable to calculate a new route."`, `"No safe replacement route was found."`)
* **Location & Permission Success:** Tracking GPS availability and permission states (`LOCATION_SERVICES_DISABLED`, `PERMISSION_DENIED`)
* **Crash & Error Tracking:** Monitored via Firebase Analytics (`app_exception`)

## Metrics Collection Methods

### Firebase Analytics & Remote Config
* Automatic lifecycle and screen view tracking (`analytics.dart`)
* Custom UI tap and survey completion events
* Remote feature flag experimentation (`show_guest_login`)

### Cloud Firestore
* `nps_surverycollection` for structured NPS scores and feedback
* `hazard_collections` for community hazard reporting volume
* `users` for registration and profile completion data

[Back to Top](#metrics)
