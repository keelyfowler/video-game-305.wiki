# Backend Services Documentation
## Purpose
This document outlines the configuration and usage of backend services integrated into the Video Game Tracker App (name WIP). These services include Authentication, API Services (Cloud Functions / Routes), Database Security, Metrics/Analytics, and Configuration.

## Authentication
### Purpose
Manages user authentication, account creation, and secure access to user-specific data.

### Authentication Usage
Authentication is used to:
- Verify user credentials during login
- Enable account creation and management
- Restrict access to user-specific game libraries

### Authentication Methods
- Email/Password Authentication
- Users can create accounts and log in securely using email and password credentials.

### Custom Authentication Rules
- Users can only access and modify their own game data
- Protected routes require authentication tokens (if implemented with JWT/session-based auth)
- Unauthorized requests are rejected with appropriate HTTP status codes

## Backend API / Cloud Functions
### Purpose
Handles business logic, processes requests, and connects the frontend with the database and external APIs.

### Core Service: Game Management API
This service manages all operations related to tracking games in a user’s library.



### Example Endpoints
`GET /games`
- Retrieves all games associated with a user
- Supports filtering (status, genre, platform)


`POST /games`
- Adds a new game to the user’s library


`PUT /games/:id`
- Updates game details (status, playtime, rating)


`DELETE /games/:id`
- Removes a game from the user’s library

### Example Service: getRandomGameRecommendation
This function returns a random game recommendation based on optional filters.
**Trigger**
- Called when the user requests a recommendation (e.g., “Suggest a Game” button)


**Example Implementation**



`app.get('/recommendation', async (req, res) => {`
  `try {`
    `const genre = req.query.genre;`

    `let query = db.collection('games');`

    `if (genre) {`
      `query = query.where('genre', '==', genre);`
    `}`

    `const snapshot = await query.get();`

    `if (snapshot.empty) {`
      `return res.status(404).json({ error: 'No games found' });`
    `}`

    `const games = [];`
    `snapshot.forEach(doc => {`
      `games.push(doc.data());`
    `});`

    `const randomGame = games[Math.floor(Math.random() * games.length)];`

    `res.status(200).json(randomGame);`

  `} catch (error) {`
    `console.error('Error fetching recommendation:', error);`
    `res.status(500).json({ error: 'Internal server error' });`
  `}`
`});`

🚀 Deployment
Backend services are deployed using:
(Node.js server / Firebase Functions / Flask API — update as needed)
Hosting may include:
Firebase / AWS / Render / Heroku
🗄️ Database Security
📍 Configuration

Database security rules are configured through the backend and/or database provider (e.g., Firebase, MongoDB).

🔒 Security Rules
Read Access
Users can only read their own game data
Write Access
Users can only modify their own records
Create/Delete Access
Restricted to authenticated users
Ownership validation required
📊 Metrics / Analytics

The following metrics are tracked to evaluate app performance and user engagement:

📈 Metric 1 – Registration Rate
Tracks how many users create accounts
Measured using analytics tools (e.g., Google Analytics / Firebase)
⭐ Metric 2 – Net Promoter Score (NPS)
Collected through in-app surveys
Stored as custom analytics events
📅 Metric 3 – Daily Active Users (DAU)
Measures daily user engagement
Tracked via backend or analytics platform
🖱️ Metric 4 – Click-Through Rate (CTR)
Measures interaction with key features (e.g., adding games, recommendations)
Implemented via event tracking
🎯 Metric 5 – Feature Completion Rate
Tracks completion of actions such as:
Adding a game
Marking a game as completed
⏱️ Metric 6 – Time Since Last Login
Tracks user retention and inactivity
Measured via authentication logs
⚙️ Configuration
📌 Remote Configuration
No remote configuration is currently implemented
🧠 Design Considerations
Modular API design for scalability
Secure authentication and data access
Efficient querying for large game libraries
Flexible structure for future features (reviews, social features, etc.)