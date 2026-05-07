# Database Schema
## Purpose
This document describes the Firestore database structure for our Game Vault App. It outlines all collections, document fields, and relationships between users, games, social features, and feedback systems.

## Database Diagram

```mermaid
erDiagram
    users {
        string uid PK
        string email
        string display_name
        string photo_url
        string phone_number
        string username
        string bio
        string favorite_genre
        string favorite_game
        string discord_name
        string twitch_name
        boolean has_answered_nps
        timestamp created_time
    }
    reviews {
        string game_name
        string user_id FK
        integer rating
        string review_text
        timestamp timestamp
        reference user_ref FK
    }
    favorites {
        string game_id
        string game_name
        string game_desc
        string game_pic
        string user_id FK
        reference user_ref FK
    }
    follows {
        reference follower_ref FK
        reference following_ref FK
    }
    nps_responses {
        string user_id FK
        string score
        timestamp timestamp
    }
    users ||--o{ reviews : "writes"
    users ||--o{ favorites : "saves"
    users ||--o{ follows : "follows"
    users ||--o{ nps_responses : "submits"
```

## Overview 
The database is implemented using **Firebase Firestore** and is organized into five main collections:  
* `users`
* `favorites`
* `follows`
* `reviews`
* `nps_responses`

Each collection supports a specific feature of the application, including user profiles, social interactions, game tracking, and feedback analytics.

## Collections

### Users Collection
**Path**  
`/users/{userId}`  

**Purpose**  
Stores user profile and account information  

**Example Document**
```
{
  "uid": "0KrK0bclg2OZDFJDoMQk1zRbRie2",
  "email": "",
  "created_time": "2026-04-06T14:15:55Z"
}
```
```
{
  "uid": "0moXuWnINZRBC337rW8UmvPtqgg1",
  "email": "",
  "username": "",
  "display_name": "",
  "bio": "",
  "photo_url": "",
  "discord_name": "",
  "twitch_name": "",
  "favorite_game": "",
  "created_time": "2026-04-06T14:48:22Z"
}
```

**Fields**
* uid
  * string -> unique user identifier
* email
  * string -> user email
* username
  * string -> display username
* display_name
  * string -> public display name
* bio
  * string -> user biography
* photo_url
  * string -> profile image URL
* discord_name
  * string -> discord handle
* twitch_name
  * string -> twitch handle
* favorite_game
  * string -> user's favorite game
* favorite_genre
  * string -> user's favorite game genre
* phone_number
  * string -> user's phone number (optional)
* has_answered_nps
  * boolean -> whether the user has completed the NPS survey (prevents repeat prompts)
* created_time
  * timestamp -> account creation time

### Favorites Collection
**Path**  
`/favorites/{documentId}`  

**Purpose**  
Stores games saved by users as favorites.  

**Example Documents**  
```
{
  "game_id": "231707",
  "game_name": "Super Mario 3D World and Nintendo Land Bundle",
  "game_desc": "null",
  "game_pic": "https://images.igdb.com/igdb/image/upload/t_cover_big/co6v0o.jpg",
  "user_id": "2VMno0LHOxPniUvzwCwZKflfSU43",
  "user_ref": "/users/2VMno0LHOxPniUvzwCwZKflfSU43"
}
```
```
{
  "game_id": "307314",
  "game_name": "Super Mario 64 Nintendo 3DS Port",
  "game_desc": "A fork of Super Mario 64 Port which has enhancements...",
  "game_pic": "null",
  "user_id": "2VMno0LHOxPniUvzwCwZKflfSU43",
  "user_ref": "/users/2VMno0LHOxPniUvzwCwZKflfSU43"
}
```

**Fields**
* game_id
  * string -> IGDB game identifier
* game_name
  * string -> game title
* game_desc
  * string -> game description
* game_pic
  * string -> cover image URL
* user_id
  * string -> ID of user who favorited the game
* user_ref
  * reference -> firestore reference to user document

### Follows Collection
**Path**  
`/follows/{documentId}`  

**Purpose**  
Stores follow relationships between users.  

**Examples Document**  
```
{
  "follower_ref": "/users/UOAzWUrp9LTlU34OHyFMspZUSTc2",
  "following_ref": "YYOQjrs6C6d5zgDICUckxuWxyr22"
}
```
```
{
  "follower_ref": "/users/TcrDz7vTbZOdxbV66K0y4WtVx662",
  "following_ref": "h46tQGkfbVNkh4GaliTmwyZP0B12"
}
```
**Fields**
* follower_ref
  * reference -> user who is following
* following_ref
  * string/reference-> user being followed

### Reviews Collection
**Path**  
`/reviews/{documentId}`  

**Purpose**  
Stores user-written reviews and ratings for games.  

**Example Documents**  
```
{
  "game_name": "Minecraft",
  "rating": 4,
  "review_text": "not bad",
  "user_id": "Z56Mi2ZGqINj9Jpi9O5pZOk0gbk1",
  "timestamp": "2026-04-26T20:48:47Z"
}
```
```
{
  "game_name": "Pokémon Pokopia",
  "rating": 5,
  "review_text": "Fire",
  "user_id": "2VMno0LHOxPniUvzwCwZKflfSU43",
  "timestamp": "2026-04-28T16:13:40Z"
}
```

**Fields**
* game_name
  * string -> name of reviewed game
* rating
  * number -> user rating (1-5)
* review_text
  * string -> review content
* user_id
  * string -> author of review
* timestamp
  * timestamp -> creation time

### NPS Responses Collection  
**Path**  
`/nps_responses/{documentId}`  

**Purpose**  
Stores Net Promoter Score (NPS) feedback from users.  

**Example Documents**  
```
{
  "score": "10",
  "user_id": "MJ06eUGmm3dYoX0ctz4L0QQO6XV2",
  "timestamp": "2026-03-31T14:42:30Z"
}
```
```
{
  "score": "10",
  "user_id": "UOAzWUrp9LTlU34OHyFMspZUSTc2",
  "timestamp": "2026-04-20T23:06:17Z"
}
```

**Fields**  
* score
  * string -> NPS score (0-10)
* user_id
  * string -> user who submitted response
* timestamp
  * timestamp-> submission time

## Relationships Between Collections
* **users -> favorites**
  * One user can have many favorite games
* **users -> reviews**
  * One user can write many reviews
* **users -> follows**
  * Users can follow and be followed by other users (self-referencing relationship)
* **users -> nps_responses**
  * One user can submit one or more feedback entries

## Data Design Notes
* Firestore is used as a NoSQL document database, so relationships are handled via:
  * user_id
  * Firestore document references (`user_ref`)
* Game data is stored redundantly in `favorites` for faster UI rendering (denormalization)
* Reviews and favorites are user-centric and optimized for query-by-user patterns
* Follow system supports social graph behavior using reference-based relationships

## Summary 
* The database is structured around four core features:
  * User identity and profiles (`users`)
  * Game tracking (`favorites`)
  * Social interactions (`follows`, `reviews`)
  * Feedback analytics (`nps_responses`)  

This structure supports a scalable, social game-tracking platform with real-time Firestore integration.

## JSON Schemas

305Soft standard JSON schemas for each collection are stored in `docs/schemas/` in the main repository.

- [users_schema.json](https://github.com/keelyfowler/video-game-305/blob/main/docs/schemas/users_schema.json)
- [reviews_schema.json](https://github.com/keelyfowler/video-game-305/blob/main/docs/schemas/reviews_schema.json)
- [favorites_schema.json](https://github.com/keelyfowler/video-game-305/blob/main/docs/schemas/favorites_schema.json)
- [nps_responses_schema.json](https://github.com/keelyfowler/video-game-305/blob/main/docs/schemas/nps_responses_schema.json)