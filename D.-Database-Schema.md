# Database Schema

## Purpose

Documents the Cloud Firestore database structure used in **Rhody-Route** (Firebase project: `rhody-route`), detailing the collections, fields, data types, and relationships.

## Database Diagram

```mermaid
erDiagram
    users {
        string uid PK
        string email
        string display_name
        string major
        string primary_campus
        string year_level
        string user_bio
        timestamp created_time
    }

    class_schedules {
        string class_name
        timestamp end_time
        string location
        array_string meeting_days
        boolean route_optimization
        reference user FK
    }

    hazard_collections {
        timestamp CreatedTime
        string Title
        string Description
        string HazardType
        geopoint Location
        boolean Expired
        timestamp ExpiresAt
        number TimeToExpire
        string photo_url
        reference User FK
    }

    nps_surverycollection {
        timestamp CreatedAt
        number score
        string category
        string comment
        reference user FK
    }

    users ||--o{ class_schedules : "has"
    users ||--o{ hazard_collections : "reports"
    users ||--o{ nps_surverycollection : "submits"
```

## Collections and Documents

### `users` Collection
Stores registered student user profiles.
* **Fields:**
  * `uid`: String (Firebase Auth User ID)
  * `email`: String (`@uri.edu` student email)
  * `display_name`: String
  * `major`: String
  * `primary_campus`: String (e.g., `Kingston`)
  * `year_level`: String (e.g., `Freshman`, `Sophomore`, `Junior`, `Senior`)
  * `user_bio`: String
  * `created_time`: Timestamp (`DateTime`)

### `class_schedules` Collection
Stores student class schedule entries used for campus navigation and route optimization.
* **Fields:**
  * `class_name`: String
  * `end_time`: Timestamp (`DateTime`)
  * `location`: String (building/classroom location)
  * `meeting_days`: Array of Strings (e.g., `["W"]`, `["M", "W"]`)
  * `route_optimization`: Boolean
  * `user`: Document Reference (`users`)

### `hazard_collections` Collection
Stores crowdsourced campus hazard reports submitted by authenticated users, including expiration tracking.
* **Fields:**
  * `CreatedTime`: Timestamp (`DateTime`)
  * `Title`: String (e.g., `"Event Closure"`)
  * `Description`: String
  * `HazardType`: String (hazard category identifier, e.g., `"2"`)
  * `Location`: GeoPoint (latitude/longitude coordinates)
  * `Expired`: Boolean
  * `ExpiresAt`: Timestamp (`DateTime`)
  * `TimeToExpire`: Number (duration until expiration)
  * `photo_url`: String (image URL or `"no picture"`)
  * `User`: Document Reference (`users`)

### `nps_surverycollection` Collection
Stores user satisfaction and Net Promoter Score (NPS) survey submissions.
* **Fields:**
  * `CreatedAt`: Timestamp (`DateTime`)
  * `score`: Number (NPS score)
  * `category`: String (e.g., `"detractor"`, `"passive"`, `"promoter"`)
  * `comment`: String (user feedback)
  * `user`: Document Reference (`users`)

## Relationships

### User to Class Schedules (`users` → `class_schedules`)
* **One-to-Many** relationship via the `user` document reference field.
* Links each student's saved classes and meeting days to campus navigation and route optimization.

### User to Hazard Reports (`users` → `hazard_collections`)
* **One-to-Many** relationship via the `User` document reference field.
* Authenticated users can submit multiple campus hazard reports; guest accounts are restricted.

### User to NPS Survey (`users` → `nps_surverycollection`)
* **One-to-Many** relationship via the `user` document reference field.
* Tracks student satisfaction scores, NPS categories, and qualitative feedback over time.

## JSON Schema

```json
{
  "users": {
    "uid": "string",
    "email": "string",
    "display_name": "string",
    "major": "string",
    "primary_campus": "string",
    "year_level": "string",
    "user_bio": "string",
    "created_time": "datetime"
  },
  "class_schedules": {
    "class_name": "string",
    "end_time": "datetime",
    "location": "string",
    "meeting_days": ["string"],
    "route_optimization": "boolean",
    "user": "reference (users)"
  },
  "hazard_collections": {
    "CreatedTime": "datetime",
    "Title": "string",
    "Description": "string",
    "HazardType": "string",
    "Location": "geopoint",
    "Expired": "boolean",
    "ExpiresAt": "datetime",
    "TimeToExpire": "number",
    "photo_url": "string",
    "User": "reference (users)"
  },
  "nps_surverycollection": {
    "CreatedAt": "datetime",
    "score": "number",
    "category": "string",
    "comment": "string",
    "user": "reference (users)"
  }
}
```
