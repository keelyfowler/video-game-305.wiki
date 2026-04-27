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

### Collections
**Users**
- Stores user profiles and account information

**Favorites**
- Stores games marked as favorites by users

**Follows**
- Stores relationships between users

**Reviews**
- Stores user-generated reviews for games

**NPS_Responses**
- Stores Net Promoter Score survey responses

## Database Security
### Configuration
Security is enforced using Firebase Firestore security rules.

### Security Rules
**Read Access**
- Users can read their own data
- Public or shared data access depends on collection design (e.g., reviews may be readable by others)

**Write Access**
- Users can only modify their own records
- All writes require authentication

**Create/Delete Access**
- Restricted to authenticated users
- Ownership validation is enforced

## Metrics / Analytics
The following metrics are tracked to evaluate performance and user engagement:

**Registration Rate**
- Measures how many users create accounts
- Tracked via Firebase Authentication or analytics tools

**Net Promoter Score (NPS)**
- Collected through in-app surveys
- Stored in the nps_responses collection

**Daily Active Users (DAU)**
- Measures daily engagement
- Tracked via analytics tools or authentication activity

**Feature Interaction Rate**
- Measures usage of core features such as:
  - Searching games
  - Adding favorites
  - Writing reviews

**Feature Completion Rate**
- Tracks completion of actions such as:
  - Submitting a review
  - Adding a favorite

**User Retention**
- Measured by tracking login frequency and time since last activity

## Configuration
### Deployment
Backend services are deployed using:
- Firebase Cloud Functions (Node.js environment)  
Deployment process:
- Firebase CLI is used to deploy functions
- Functions are hosted on Google Cloud

### Remote Configuration
- No remote configuration is currently implemented

## Design Considerations
- **Serverless Architecture:** Uses Firebase Cloud Functions to eliminate the need for a dedicated backend server
- **Secure API Integration:** IGDB credentials are stored securely and never exposed to the client
- **Separation of Responsibilities**
  - Cloud Functions handle external API logic
  - Firestore manages persistent data
- **Scalability:** Modular function design allows easy extension of backend features
- **Real-Time Data Handling:** Firestore enables automatic UI updates without manual refresh