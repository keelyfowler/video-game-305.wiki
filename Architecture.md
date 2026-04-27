# Purpose
This page provides an overview of the system architecture for the Video Game Tracker App (name WIP), including how components interact and how data flows throughout the application.

## System Overview
The Video Game Tracker App follows a client-server architecture, separating the frontend user interface from backend services and data storage.
At a high level, the system consists of:
- **Frontend (Client):** User interface and interaction
- **Backend (Server):** Business logic and API handling
- **Database:** Persistent storage for user and game data
- **External APIs:** Game data sources

## Architecture Diagram (Conceptual)

![architecture](https://github.com/biancamilena/csc305/blob/main/Screenshot%202026-04-16%20160531.jpg)

## Frontend
The frontend is responsible for all user interactions and presentation logic.

### Responsibilities:
- Display game library and user data
- Handle user input (add/edit/delete games)
- Communicate with backend via API requests
- Render dynamic content (filters, search results)
### Key Components:
- Game List / Library View
- Game Detail Page
- Search & Filter System
- User Profile Dashboard

## Backend
The backend handles application logic, processes requests, and connects to the database.

### Responsibilities:
- Handle API requests from frontend
- Manage user authentication (if implemented)
- Process game tracking logic
- Interact with database
- Fetch data from external APIs (if used)
### Example API Endpoints:
- `GET /games` – Retrieve user’s games
- `POST /games` – Add a new game
- `PUT /games/:id` – Update game status
- `DELETE /games/:id` – Remove a game

## Database
The database stores all persistent data for the application.

### Data Stored:
- User accounts
- Game library entries
- Game metadata (title, genre, platform, etc.)
- Progress tracking (status, playtime)

### Example Schema:
**Users Table**
- user_id
- username
- email

**Games Table**
- game_id
- title
- genre
- platform

**UserGames Table**
- user_id
- game_id
- status (Playing, Completed, Wishlist)
- playtime

## External APIs
The app may integrate external APIs to fetch game data instead of manually entering it.
### Examples:
- RAWG API
- IGDB API
### Responsibilities:
- Retrieve game details (title, genre, release date)
- Provide search functionality for games

## Data Flow
- User interacts with frontend (e.g., adds a game)
- Frontend sends request to backend API
- Backend processes request and updates database
- Database returns updated data
- Backend sends response to frontend
- Frontend updates UI