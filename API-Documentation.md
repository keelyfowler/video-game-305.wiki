# Purpose

This page provides detailed information about the cloud functions used by the app. It includes descriptions of the endpoints, request methods, request and response formats, and authentication mechanisms.

# API Endpoints
## 1. Cloud Function - getIGDBToken
**Base URL:**  
`https://<region>-<project-id>.cloudfunctions.net`

**Endpoint:**  
`/getIGDBToken`

**Full Path:**  
`https://<region>-<project-id>.cloudfunctions.net/getIGDBToken`

**Request Method:**  
`GET`

**Purpose:**  
This endpoint retrieves an OAuth access token from Twitch, which is required to authenticate requests to the IGDB API.

**Request Format**
* **Headers:**

  * No headers are required.

* **Parameters:**

  * No parameters are required.

**Response Format**
* **Body:**

`{`  
  `"access_token": "string"`  
`}`  

**Authentication**  
No authentication is required for this endpoint. The function internally uses the app’s client credentials to obtain a token.

***

## 2. Cloud Function - searchGames
**Base URL:**  
`https://<region>-<project-id>.cloudfunctions.net`

**Endpoint:**  
`/searchGames`

**Full Path:**  
`https://<region>-<project-id>.cloudfunctions.net/searchGames`

**Request Method:**  
POST

**Purpose:**  
This endpoint searches for video games using the IGDB API and returns a list of matching results with relevant details.

**Request Format**  
* **Headers:**
  * `Content-Type: application/json`
* **Parameters (Request Body):**  
`{`  
  `"query": "string"`  
`}`  
* `query`: The search term used to find games.

**Response Format**
**Body:**  
`{`  
  `"games": [`  
    `{`  
      `"name": "string",`  
      `"cover": {`  
        `"url": "string"`  
      `},`  
      `"genres": [`  
        `{ "name": "string" }`  
      `],`  
      `"rating": number,`  
      `"summary": "string",`  
      `"first_release_date": number`  
    `}`  
  `]`  
`}`  


**Notes:**  
* Returns up to 10 matching games.
* Cover image URLs are automatically upgraded to higher resolution (t_cover_big).

**Authentication**  
No authentication is required for this endpoint. The function internally retrieves an IGDB access token before making the request.

***

## 3. Cloud Function - getGameDetails  
**Base URL:**  
`https://<region>-<project-id>.cloudfunctions.net`  

**Endpoint:**  
`/getGameDetails`  

**Full Path:**  
`https://<region>-<project-id>.cloudfunctions.net/getGameDetails`  

**Request Method:**  
POST  

**Purpose:**  
This endpoint retrieves detailed information about a specific game using its ID.  


**Request Format**  
**Headers:**  
Content-Type: `application/json`  

**Parameters (Request Body):**  
`{`  
  `"gameId": number`  
`}`  
* gameId: The unique identifier of the game in IGDB.  

**Response Format**  
**Body:**  
`{`  
  `"game": {`  
    `"name": "string",`  
    `"cover": {`  
      `"url": "string"`  
    `},`  
    `"summary": "string",`  
    `"rating": number,`  
    `"first_release_date": number,`  
    `"genres": [`  
      `{ "name": "string" }`  
    `],`  
    `"platforms": [`  
      `{ "name": "string" }`  
    `],`  
    `"developer": "string",`  
    `"esrb": "string",`  
    `"screenshots": [`  
      `{`  
        `"url": "string"`  
      `}`  
    `]`  
  `}`  
`}`  

**Notes:**  
* Returns a single game object.
* Screenshot and cover URLs are upgraded to higher resolution.
* ESRB ratings are converted from numeric values to labels (e.g., E, T, M).
* Developer name is extracted from involved companies data.  

**Authentication**
No authentication is required for this endpoint. The function internally handles token retrieval and API access.

***

### Request and Response Formats  
**Request Headers:**  
* `Content-Type: application/json is required for POST requests.`  

**Request Parameters:**  
* query is required for searching games.  
* gameId is required for retrieving game details.  

**Response Body:**  
* All endpoints return JSON-formatted responses.  
* Errors are returned in the format:  
`{`  
  `"error": "Error message"`  
`}`

***

### Authentication  
**IGDB / Twitch API:**  
* Authentication is handled internally using client credentials.
* The getIGDBToken function retrieves a valid OAuth token.
* Other endpoints automatically fetch and use this token when making requests.  

**Cloud Functions:**  
* No external authentication is required.
* All endpoints are publicly accessible and configured with CORS headers to allow browser requests.

***

## 4. Cloud Function - searchGames v2

**Full Path:**
`https://searchgamev2-pfuvu2mvja-ue.a.run.app`

**Request Method:**
POST

**Region:** us-east1

**Purpose:**
Updated version of the searchGames endpoint. Same request and response shape as v1. This is the currently active search used in the app.

**Request Format**
* **Headers:**
  * `Content-Type: application/json`
* **Parameters (Request Body):**
`{ "query": "string" }`

**Authentication**
No authentication is required on the client side.

***

## 5. Cloud Function - SearchGame (Callable)

**Type:** Firebase Callable Function
**Region:** us-east1

**Purpose:**
An earlier callable version of game search, invoked through the Firebase Functions SDK rather than a direct HTTP call.

**Input:**
```json
{
  "callName": "SearchGameCall",
  "variables": {
    "query": "search \"halo\"; fields name,cover.url,summary; limit 20;"
  }
}
```

**Authentication**
Handled by the Firebase Functions SDK automatically.

***

## 6. Gemini Game Recommendation

**Full Path:**
`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent`

**Request Method:**
POST

**Purpose:**
Sends the user's favorites list to Gemini and returns one game recommendation with name, genre, and a short description. Used on the Recommended Games page.

**Request Format**
* **Headers:**
  * `Content-Type: application/json`
  * `x-goog-api-key: {API_KEY}`
* **Body:**
```json
{
  "contents": [
    {
      "parts": [
        {
          "text": "The user has the following favorite games: {favorites}. Recommend 1 game with name, genre, and short description."
        }
      ]
    }
  ]
}
```

**Response Format**
```json
{
  "candidates": [
    {
      "content": {
        "parts": [
          { "text": "string (the recommendation text)" }
        ]
      }
    }
  ]
}
```

**Authentication**
API key passed via the `x-goog-api-key` header. The key is managed in the app configuration and should not be committed to source control in plaintext.