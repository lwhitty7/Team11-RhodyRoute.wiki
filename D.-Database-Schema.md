# Database Schema

## Purpose

Documents the Cloud Firestore database structure used in **Rhody-Route** (Firebase project: `rhody-route`), detailing the collections and schemas observed in `app-release.apk`.

## Collections and Documents

### `users` Collection (`UsersRecord`)
Stores registered student and guest user profiles.
* **Observed Fields:**
  * `email`: String (`@uri.edu` for student accounts)
  * `display_name`: String
  * `photo_url`: String (Image Path / Firebase Storage URL)
  * `uid`: String (Firebase Auth User ID)
  * `created_time`: DateTime
  * `phone_number`: String
  * `primary_campus`: String (e.g., Kingston)
  * `year_level`: String (Student academic year)
  * `user_bio`: String

### `hazard_collections` Collection (`HazardCollectionsRecord`)
Stores crowdsourced campus hazard reports submitted by authenticated users.
* **Observed Purpose & Attributes:**
  * Hazard category/type (e.g., **Path Blocked**, **Construction**, **Poor lighting or slippery surface**)
  * Additional details / description text
  * Geographic location (`GeoPoint` / coordinates) and timestamp
  * Reporter reference (guests are blocked from submitting)

### `nps_surverycollection` Collection (`NpsSurverycollectionRecord`)
Stores user satisfaction and Net Promoter Score (NPS) survey submissions.
* **Observed Purpose & Attributes:**
  * NPS recommendation score (*"How likely are you to recommend Rhody Route to a fellow student?"*)
  * Satisfaction / feedback comments

> **Note:** Exact field key names inside `hazard_collections` and `nps_surverycollection` are compiled into the Flutter AOT binary (`libapp.so`) and cannot all be enumerated from string extraction alone without the Dart source files.

## Relationships

### User to Hazard Reports
* One-to-Many relationship (authenticated users can submit multiple hazard reports stored in `hazard_collections`; guest accounts are restricted).

### User to NPS Survey
* One-to-Many / One-to-One relationship (users submit feedback responses stored in `nps_surverycollection`).

## JSON Schema (Observed Fields)

```json
{
  "users": {
    "uid": "string",
    "email": "string",
    "display_name": "string",
    "photo_url": "string",
    "phone_number": "string",
    "created_time": "datetime",
    "primary_campus": "string",
    "year_level": "string",
    "user_bio": "string"
  },
  "hazard_collections": {
    "note": "Stores reported hazard type, location coordinates, additional details, and timestamp"
  },
  "nps_surverycollection": {
    "note": "Stores NPS recommendation score and user feedback comments"
  }
}
```
