# ID 4
<hr>

## Title

*As a user, I want my owned games to be automatically retrieved from Steam and displayed on my profile so I can show off my library without manual entry.*

## Description

This feature focuses on the integration between the application and the Steam Web API to sync a user's game library. To keep things efficient and avoid being throttled by Steam (or just being wasteful), we aren't going to fetch this data every single time the profile is loaded. 

Instead, we are implementing a many-to-many relationship in the database. A "User" can own many "Games," and a "Game" is owned by many "Users." By using a bridge table (e.g., `UserGames`), we can store the relationship once and only update it when necessary. If the games already exist in our `Games` table, we simply link the user to the existing record.

### Details:

1. **The Sync Logic**: When a user connects their Steam ID, the system hits the `IPlayerService/GetOwnedGames` endpoint.
2. **The Database Strategy**: 
    * Check if the game (by Steam AppID) exists in our `Games` table. If not, create it.
    * Create a record in the `UserGames` bridge table to link the current User ID to the Game ID.
3. **The Profile Display**:
    * The profile page should pull from our local database, not the API.
    * Display the game title and, ideally, the capsule image (header image) provided by Steam.
    * If no games are found or the profile is private, show a friendly "No games found or profile is private" message.



#### Implementation Details

1. Use a Service Layer to handle the Steam API logic (HttpClient/JSON parsing).
2. Use an API Controller to trigger the sync and serve the game list to the frontend.
3. Database tables: `Users`, `Games`, and `UserGames` (the bridge).

## Acceptance Criteria
1. Successfully authenticate/link a Steam ID to a user account.
2. API retrieves the full list of owned games from Steam.
3. Games are correctly mapped in the database using the bridge table to prevent duplicate game entries.
4. User can view a list of their owned games on their profile page.

## Assumptions/Preconditions
* User has a valid Steam ID.
* The user's Steam profile privacy settings allow for game list retrieval (Public).


## Effort Points
4

## Owner

## Git Feature Branch
`feat-steam-api-sync-ID-3`

## Modeling and Other Documents

1. [Steam Web API Documentation](https://developer.valvesoftware.com/wiki/Steam_Web_API#GetOwnedGames_.28v0001.29)
2. Entity Relationship Diagram (ERD) showing the `UserGames` bridge table.

## Tasks
1. Create `Games` and `UserGames` database tables.
2. Implement Steam API client service to fetch JSON data.
3. Write logic to parse API response and perform "Upsert" on the Games table.
4. Create the mapping logic for the bridge table.
5. Build the Profile UI component to display the game list.
6. Add "Sync Now" button to the user settings/profile.