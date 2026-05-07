# Metrics
## Purpose  
The HEART framework is used to evaluate user experience (UX) and product success in the Game Vault. It measures both user satisfaction and behavioral engagement using data collected from Firebase Authentication, Firestore, and Firebase Analytics. The framework focuses on five key areas:
* Happiness
* Engagement
* Adoption
* Retention
* Task Success

## Happiness
### Definition
Measures user satisfaction and perceived value of the application.  

### Key Metrics
**Net Promoter Score (NPS)**
* Measures how likely users are to recommend the app

### Metrics Collection
**NPS**
* Stored in the `nps_responses` Firestore collection
* Each document includes:
  * `score`
  * `user_id`
  * `timestamp`
* Example results:
  * 6 total responses
  * 5 scores of 10, 1 score of 8
* Indicates strong positive user sentiment

## Engagement
### Definition
Measures how actively users interact with the app’s core features.

### Key Metrics
Daily Active Users (DAU)
* number of unique interacting with the app per day  

Average Searches Per Active User Per Day
* measures how frequently users use the core search function

**Metrics Collection**  
DAU  
* tracked automatically using Firebase 
* example:
  * 5 daily active users
  * 6 users active across 7-day and 30-day windows  

Average Searches Per User 
* Based on `search_performed` event
* Example:
  * 20 searches across 5 active users
  * ~4 searches per user per day

## Adoption
### Definition  
Measures how many new users start using the app.

### Key Metrics  
Registration Count
* Total number of users who have created accounts

### Metrics Collection
**Registration Data**
* Retrieved from Firebase Authentication Users panel
* Includes:
  * Account creation date
  * Last sign-in
  * User ID
* Example:
  * 11 registered users
  * Majority created during March 29–30 (testing period)

### Retention
**Definition**  
Measures how well the app retains users over time.  

**Key Metrics**  
Day 1 Retention Rate  
* Percentage of users who return within one day of first use

### Metrics Collection
**Retention Rate**  
* Tracked using Firebase Analytics retention dashboard
* Example:
  * ~58% Day 1 retention

### Task Success
**Definition** 
Measures how effectively users complete key actions in the app.  

**Key Metrics**  
Click-Through Rate (CTR)
* Measures progression through the core user flow ("Golden Path")

### Metrics Collection
**CTR (Search → Game Click)**  
* Based on Firebase Analytics custom events:
  * `search_performed`
  * `game_clicked`
* Calculation:  
  `CTR = game_clicked / search_performed`
* Example:
  * 20 searches
  * 2 game clicks
  * CTR = 10%
* Represents how often users move from search results to viewing a game

## Additional Experimentation (A/B Testing)
**Purpose**  
Evaluates how UI changes impact user retention and onboarding behavior.  

**Remote Configuration**  
* implemented using Firebase Remote Config
* Paramater: 
  * `skip_goes_to_landing` (boolean)

**Experiment Description**
Skip Button Navigation Test
* Controls visibility of a skip button during profile creation
**Variants:**
* `true`: Skip button visible → user goes directly to main app
* `false`: Skip button hidden → user must complete onboarding

**Implementation**
* Controlled via FlutterFlow widget visibility
* Applied to `ABTestingButton` on Profile Creation page
* Remote Config values are automatically fetched at app startup

**Experiment Setup**
* Configured in Firebase A/B Testing
* 2 variants
* 50% user split
* Primary metric: Retention (2–3 days)
* Status: Configured but not yet executed

## Metric Definitions

The following are the specific metrics defined by the team and how they are collected:

**Metric 1: NPS**
Collected via in-app popups after user engagement asking "Would you recommend this to a friend?" Responses stored in the `nps_responses` Firestore collection.

**Metric 2: Adoption**
Measured using Firebase Authentication signup events.

**Metric 3: DAU**
Collected automatically through Firebase Analytics active users metric.

**Metric 4: Retention**
Measured by tracking the percentage of users who return to the app within 7 days of their initial signup, collected via Firebase Analytics session events.

**Metric 5: CTR for Game Search**
Measured by tracking the ratio of `search_performed` events to `game_clicked` events via Firebase Analytics custom events. This measures how often users who search for a game actually click through to view a game info page, which is a key step in the Golden Path.

**Metric 6: Average Searches Per Active User Per Day**
Measured by dividing the total number of `search_performed` events by the number of daily active users, collected via Firebase Analytics. This measures the extent to which users are actively engaging with the core feature of the app.

## Summary
The HEART framework in this app is implemented using real backend data sources:
* Firestore → NPS responses
* Firebase Authentication → user adoption
* Firebase Analytics → engagement, retention, CTR
* Remote Config / A/B Testing → experimental feature validation  
This integration enables both quantitative tracking (usage, retention) and qualitative insights (user satisfaction), providing a comprehensive view of app performance.