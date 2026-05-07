# Purpose
This page provides an overview of the system architecture for Game Vault, including how components interact and how data flows throughout the application.

## System Overview
The Game Vault App follows a client-server architecture, separating the frontend user interface from backend services and data storage.
At a high level, the system consists of:
- **Frontend (Client):** FlutterFlow app handling UI and user interaction
- **Backend (Server):** Firebase Cloud Functions handling API requests and IGDB communication
- **Database:** Firebase Firestore for storing user-generated data
- **External APIs:** IGDB (via Twitch OAuth) for game data

## Architecture Diagram (Conceptual)

![architecture](https://github.com/biancamilena/csc305/blob/main/Screenshot%202026-04-16%20160531.jpg)

## Architecture Diagram (Technical)

```mermaid
graph TD
    A[Flutter App] --> B[Firebase Authentication]
    A --> C[Firestore Database]
    A --> D[Firebase Analytics]
    A --> E[Firebase Storage]
    A --> F[Firebase Remote Config]
    A --> G[Firebase Cloud Functions]
    A --> H[Gemini API]
    A --> I[Firebase Vertex AI]

    G --> J[IGDB API]
    G --> K[Twitch OAuth]

    C --> L[(users)]
    C --> M[(reviews)]
    C --> N[(favorites)]
    C --> O[(follows)]
    C --> P[(nps_responses)]

    subgraph Firebase Backend
        B
        C
        D
        E
        F
        G
    end

    subgraph External APIs
        J
        K
        H
    end
```

## Frontend
The frontend is built using FlutterFlow and is responsible for all user interactions and presentation logic.

### Responsibilities:
- Display game search results and game details
- Allows users to:
  - Search for games
  - Add favorites
  - Write reviews
  - Follow other users
  - Submit NPS responses
- Send API requests to Firebase Cloud Functions
- Render dynamic content from API responses

### Key Components:
- Game Search Page
- Search Results List
- Game Detail Page
- User Profile Dashboard
- Reviews & Social Features (followers, features)

## Backend (Firebase Cloud Functions)
The backend consists of serverless functions that handle communication with the IGDB API and perform data processing.

### Responsibilities:
- Handle HTTP requests from the frontend
- Manage Twitch OAuth authentication for IGDB
- Fetch and transform game data
- Enhance media (image URLs, screenshots)
- Handle CORS for browser compatibility

### Implemtened API Endpoints:
- `GET /getIGDBToken`
  - Retrieves an OAuth access token from Twitch
- `POST /searchGames`
  - Searches IGDB for games based on a query
  - Returns up to 10 results with key metadata
- `POST /getGameDetails`
  - Retrieves detailed information for a specific game
  - Includes screenshots, platforms, developer, and ESRB rating

## Database
Firestore is used to store all persistent, user-generated data

### Collections
**Users**
- Stores user profiles and account information

**Favorites**
- Tracks games that users have marked as favorites

**Follows**
- Stores relationships between users (who follows whom)

**Reviews**
- Contains user-written reviews for games

**NPS_Responses**
- Stores user feedback (Net Promoter Store responses)

### Responsibilities:
- Persist user data and social interactions
- Enable personalized experiences (favorites, follows)
- Store user-generated content (reviews, feedback)

## AI Services

### Gemini API
Used on the Recommended Games page. The app sends the user's favorites list as a prompt and `gemini-2.0-flash` returns one game recommendation with name, genre, and a short description. The `google_generative_ai` SDK is also used for general text generation (`gemini-1.5-pro`) and image-based generation (`gemini-1.5-flash`).

### Firebase Vertex AI
A `ChatManager` singleton manages multi-turn chat sessions through Firebase Vertex AI. It supports multiple concurrent sessions, configurable model parameters, plain text / markdown / JSON response formats, and multimodal inputs (text, images, audio, video, PDF).

### Firebase Performance Monitoring
Configured to automatically track app startup time, HTTP request latency, and screen rendering.

### Firebase Remote Config
Used to control feature flags without a new release. Currently manages the `skip_goes_to_landing` parameter for the profile-creation A/B test. See the Metrics page for details.

## External APIs
**IGDB API (via Twitch OAuth)**

### Responsibilities:
- Provide game metadata (name, genre, ratings, release date)
- Support search functionality
- Supply cover images and screenshots

### Authentication Flow
1. Backend requests OAuth token from Twitch
2. Token is used to authenticate IGDB API calls
3. Data is retrieved and return to the frontend

## Data Flow
### Game Search Flow
1. User enters a search query in the frontend
2. Frontend sends request to `/searchGames`
3. Backend:
  - Retrieves OAuth token
  - Queries IGDB API
4. Backend returns formatted game list
5. Frontend displays results

### Game Details Flow
1. User selects a game
2. Frontend sends request to `/getGameDetails`
3. Backend fetches detailed data from IGDB
4. Backend processes:
  - Enhances image URLs
  - Extracts developer
  - Maps ESRB rating
5. Frontend renders detailed view

### User Interaction Flow (Firestore)
1. User performs an action (favorite, follow, review, feedback)
2. Frontend writes directly to Firestore
3. Firestore stores and syncs data in real time
4. Frontend updates UI automatically based on changes

## Key Design Decisions
- **Serverless Backend:** Firebase Cloud Functions eliminate the need for a dedicated server
- **Separation of Concerns:**
  - Cloud Functions → external API logic
  - Firestore → persistent user data
- **Secure API Usage:** IGDB credentials are never exposed to the client
- **Real-Time Database:** Firestore enables instant UI updates without manual refresh
- **Hybrid Data Model:**
  - External API → game data
  - Firestore → user/social data