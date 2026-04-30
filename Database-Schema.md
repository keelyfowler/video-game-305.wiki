# Database Schema
## Purpose
This document describes the Firestore database structure for our Game Vault App. It outlines all collections, document fields, and relationships between users, games, social features, and feedback systems.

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