# Feature Documentation

Details the implementation of each core feature in **Rhody-Route**, including frontend components, custom logic, and backend integration.

---

## Campus Interactive Map (`CampusInteractiveMapWidget`)

### Frontend Implementation
* **Custom Widget:** `uri_campus_map.dart` (`Rhody Maps v1.2.4`) built on `google_maps_flutter`
* **Live Location:** `campus_location_tracker.dart` using `geolocator` with `user_location_dot` and `user_location_halo` map overlays
* **Building Search:** Search bar (*"Search buildings, labs, or dining..."*) matching campus building names and common student aliases

### Supported Campus Locations & Aliases (Observed in APK)
* **Academic & Administrative:**
  * `Ballentine Hall`
  * `Beaupre Center for Chemical and Forensic Sciences`
  * `Carlotti Administration Building`
  * `Carothers Library` (aliases: `library`, `the library`, `carothers`, `carothers lib`, `uri library`, `campus library`)
  * `Center for Biotechnology and Life Sciences` (aliases: `cbls`, `biotech`, `biotechnology building`, `life sciences`)
  * `Chafee Social Science Center`
  * `Coastal Institute Kingston`
  * `Edwards Auditorium`
  * `Fine Arts Center` (aliases: `farts`, `fine arts building`, `music building`, `fac`, `art center`)
  * `Fogarty`
  * `Green Hall`
  * `Human Resource Building`
  * `Pastore Annex` & `Pastore Engineering Laboratory`
  * `Quinn Hall`
  * `Ranger Hall`
  * `Roosevelt Hall`
  * `The Fascitelli Center For Advanced Engineering` (alias: `engineering`)
* **Student Life, Dining & Athletics:**
  * `Anna Fascitelli Fitness and Wellness Center` (aliases: `rec center`, `rec`, `fitness center`, `gym`, `wellness center`, `afwc`)
  * `Butterfield Dining` & `Butterfield Hall`
  * `Dining Services Distribution Center`
  * `Keaney Gymnasium` & `Keaney Lot 26`
  * `Mackal Field House`
  * `Memorial Union` (aliases: `mu`, `union`, `student union`, `uri union`, `memorial`, `student center`)
  * `Merrow`
  * `Multicultural Student Services Center`
* **Services & Surrounding Landmarks:**
  * `Emergency Medical Services` (alias: `ems`)
  * `Parking Services`
  * `URI Foundation` & `URI University Club`
  * `Delta Zeta`
  * `Kingston Fire Department`, `Kingston Free Library`, `Kingston Pizza`, `Pettaquamscutt Historical Society Building`

### Routing & Hazard Avoidance Logic
* `get_campus_route.dart` calculates walking routes along `campus_walkway` paths.
* `get_campus_route_distance_meters.dart` and `get_campus_route_eta_minutes.dart` compute distance and **Estimated Walking Time**.
* Users can toggle **"Avoid reported hazards during this time"** to reroute around active hazards from `hazard_collections` (displaying `"Route updated."` or `"No safe replacement route was found."` if no alternate path is available).

```mermaid
sequenceDiagram
    actor Student
    participant MapUI as CampusInteractiveMap
    participant GPS as campus_location_tracker
    participant DB as Firestore (hazard_collections)
    participant Router as get_campus_route

    Student->>MapUI: Search building & toggle "Avoid reported hazards"
    MapUI->>GPS: Request current coordinates
    GPS-->>MapUI: User LatLng (dot & halo)
    MapUI->>DB: Query active hazards (Expired == false)
    DB-->>MapUI: Hazard GeoPoints & metadata
    MapUI->>Router: Compute walkway path excluding hazard zones
    alt Safe path found
        Router-->>MapUI: Polyline, distance (m), ETA (min)
        MapUI-->>Student: Render route & "Route updated."
    else All paths blocked
        Router-->>MapUI: No valid path
        MapUI-->>Student: Show "No safe replacement route was found."
    end
```

---

## Hazard Reporting (`HazardReportWidget`)

### Frontend Implementation
* Accessible from navigation / map actions (*"Help fellow Rhody students navigate safely"*)
* **Access Control:** Enforces authenticated `@uri.edu` accounts; guest users see `"Guests can't report hazards"`.
* **Hazard Type Selection** (validates `"Please pick a hazard type"`):
  1. **Path Blocked** — *Construction, snow, or debris* (`HAZARD_REPORT_ReportOption1_CALLBACK`)
  2. **Construction** — *Sidewalk or road blocked by equipment* (`HAZARD_REPORT_ReportOption2_CALLBACK`)
  3. **Option 3** — *Poor lighting or slippery surface* (`HAZARD_REPORT_ReportOption3_CALLBACK`)
* **Additional Details:** Free-text input for extra context.

### Backend Integration
* Submits report to Firestore `hazard_collections` and logs `HAZARD_REPORT_PAGE_SUBMIT_BTN_ON_TAP` to Firebase Analytics.

---

## Shuttle Tracker (`ShuttleTrackerWidget`)

### Frontend Implementation
* Embedded WebView (`flutter_flow_web_view.dart`) loading `https://uri.transloc.com/routes`
* Provides real-time URI shuttle route maps and arrival information without leaving the app.

---

## Class Schedule (`ClassScheduleListWidget` & `AddClassScheduleWidget`)

### Frontend Implementation
* **Class List:** Displays saved classes via `ClassItemWidget` (*"Link your classes to campus navigation"*).
* **Add New Class:**
  * **Class Name** input
  * **Class Time** selector
  * **Meeting Days** selection using `DayChipWidget` and presets (*Monday & Wednesday*, *Tuesday & Thursday*, *Single Day*)
  * **Add to Schedule** action button

---

## User Satisfaction Survey (`UserSatisfactionSurveryWidget`)

### Frontend Implementation
* Prompts users: *"How likely are you to recommend Rhody Route to a fellow student?"* (*"Your feedback helps us make Rhody Route better for everyone on campus."*)
* Validates score selection (*"Please pick a Score."*) before submission.

### Backend Integration
* Saves response to Firestore `nps_surverycollection` and logs `NPS_SurveyCompletion` to Firebase Analytics.
