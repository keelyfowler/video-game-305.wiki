# Backend Services Documentation
## Purpose
This document outlines the configuration and usage of backend services integrated into the Game Vault. These services include Authentication, API Services (Cloud Functions / Routes), Database Security, Metrics/Analytics, and Configuration.

## Authentication
### Purpose
Manages user authentication, account creation, and secure access to user-specific data.

### Authentication Usage
Authentication is used to:
- Verify user credentials during login
- Enable account creation and account management
- Restrict access to user-specific data (favorites, reviews, follows, etc.)

### Authentication Methods
**Email/Password Authentication**
- Users create accounts and log in using email and password credentials via Firebase Authentication

**Access Control Rules**
- Users can only access and modify their own data in Firestore
- Authenticated sessions are required for writing user data
- Unauthorized requests are rejected according to Firebase security rules

### Custom Authentication Rules
- Users can only access and modify their own game data
- Protected routes require authentication tokens (if implemented with JWT/session-based auth)
- Unauthorized requests are rejected with appropriate HTTP status codes

## Backend API / Cloud Functions
### Purpose
Firebase Cloud Functions handle external API communication and backend processing logic. They act as a secure intermediary between the frontend and the IGDB API.

### Core Service: 
**Game Management API**
- Endpoint: `POST /searchGames`
- Accepts a search query
- Retrieves matching games from IGDB
- Returns up to 10 results including:
  - Name
  - Cover image
  - Genres
  - Rating
  - Summary
  - Release date

**Game Details Service**
- Endpoint: `POST /getGameDetails`
- Accepts a game ID
- Retrieves detailed game information from IGDB
- Returns:
  - Screenshots
  - Platforms
  - Developer
  - ESRB rating (mapped from numeric values)
  - Enhanced image URLs

**Token Service**
- Endpoint: `GET /getIGDBToken`
- Retrieves a Twitch OAuth token
- Used internally to authenticate IGDB API requests

### Responsibilities
- Handle HTTP requests from the frontend
- Manage OAuth authentication with Twitch
- Fetch and transform IGDB data
- Enhance media (image URLs and screenshots)
- Enable CORS for browser-based requests

## Database (Firestore)
### Purpose
Firestore stores all persistent, user-generated data and supports real-time updates.  

## Collections

Users

Stores user account and profile information

Favorites

Stores games marked as favorites by users

Follows

Stores relationships between users

Reviews

Stores user-generated reviews for games

NPS_Responses

Stores Net Promoter Score survey responses