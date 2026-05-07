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

**Google Sign-In**
- OAuth sign-in through Google via the `google_sign_in` package

**Apple Sign-In**
- OAuth sign-in for iOS users via `sign_in_with_apple`

**GitHub Sign-In**
- OAuth sign-in via GitHub

**Anonymous Sign-In**
- Users can access the app without creating an account

**Phone Sign-In**
- SMS verification flow. Auto-verification is disabled by default (timeout set to 0 seconds)

**JWT Sign-In**
- Custom token sign-in for integrating external auth systems

On first sign-in with any method, the app automatically creates a document in the `users` Firestore collection with the Firebase Auth UID as the document ID.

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

The actual Firestore rules in `firebase/firestore.rules`:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{document} {
      allow create: if request.auth.uid == document;
      allow read: if request.auth.uid == document;
      allow write: if request.auth.uid == document;
      allow delete: if request.auth.uid == document;
    }
    match /nps_responses/{document} {
      allow create: if true;
      allow read: if true;
      allow write: if false;
      allow delete: if false;
    }
    match /reviews/{document} {
      allow create: if true;
      allow read: if true;
      allow write: if false;
      allow delete: if false;
    }
    match /favorites/{document} {
      allow create: if true;
      allow read: if true;
      allow write: if true;
      allow delete: if true;
    }
  }
}
```

What this means in practice:
- **users**: Only the owning authenticated user can read, write, create, or delete their document. The rule checks that `request.auth.uid` matches the document ID.
- **reviews**: Anyone can create or read reviews. Existing reviews cannot be updated or deleted.
- **nps_responses**: Anyone can create or read NPS responses. Responses cannot be modified or deleted once submitted.
- **favorites**: Fully open. Any user can create, read, update, or delete any favorites document.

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
Firebase Remote Config is active and currently controls:

**Parameter: `skip_goes_to_landing` (boolean)**
- Controls whether the skip button during profile creation takes the user to the main app (`true`) or hides the skip option (`false`)
- Applied to the `ABTestingButton` on the Profile Creation page via FlutterFlow widget visibility
- Remote Config values are automatically fetched at app startup
- Configured as a 50/50 A/B test in Firebase with retention (2-3 days) as the primary metric

## AI Services

### Gemini API
Used on the Recommended Games page. The app sends the user's favorites list as a prompt and `gemini-2.0-flash` returns one game recommendation with name, genre, and a short description.

The `google_generative_ai` SDK is also used directly for:
- General text generation via `geminiGenerateText` using `gemini-1.5-pro`
- Image-based text generation via `geminiTextFromImage` using `gemini-1.5-flash`

Both utility functions are in `lib/backend/gemini/gemini.dart`. API keys are passed at the call level and should be managed through environment configuration, not committed to source control.

### Firebase Vertex AI
The `ChatManager` class in `lib/backend/ai_agents/firebase_vertexai_agent.dart` manages multi-turn chat sessions. It is a singleton that keeps a map of active sessions indexed by thread ID.

Key behaviors:
- Sessions are initialized lazily on the first message to a given thread
- Multiple concurrent sessions are supported
- Model parameters (temperature, topP, max tokens) are configurable per session
- Supported response formats: plain text, markdown, JSON
- Multimodal inputs supported: text, images, audio, video, PDFs
- Chat history is preserved per thread until `clearChat` is called

## Design Considerations
- **Serverless Architecture:** Uses Firebase Cloud Functions to eliminate the need for a dedicated backend server
- **Secure API Integration:** IGDB credentials are stored securely and never exposed to the client
- **Separation of Responsibilities**
  - Cloud Functions handle external API logic
  - Firestore manages persistent data
- **Scalability:** Modular function design allows easy extension of backend features
- **Real-Time Data Handling:** Firestore enables automatic UI updates without manual refresh