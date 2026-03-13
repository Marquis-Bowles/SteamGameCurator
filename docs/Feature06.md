# ID 5
<hr>

## Title

*As a user, I want to mark specific games as hidden so they don't appear in my public or custom lists.*

## Description

Not every game in a Steam library needs to be front and center. This feature allows users to toggle a "Hidden" status on any game they own. When a game is marked as hidden, it should be filtered out of the general "Owned Games" view and any custom lists created in **ID 5**.

To stay efficient, we aren't deleting anything. We are simply adding a metadata flag to the relationship between the user and the game. Since the "hidden" status is specific to the user (one person might want to hide *Counter-Strike* while another displays it proudly), this preference belongs in our existing bridge table.

### Details:

1. **The Toggle**:
    * Each game entry on the user's "Owned Games" or "Manage Library" page should have a "Hide" toggle or icon (like an eye with a slash through it).
2. **Database Update**:
    * We will add a boolean column `IsHidden` to the `UserGames` bridge table. 
    * Using the bridge table ensures that if User A hides a game, it remains visible for User B who also owns it.
3. **Filtering Logic**:
    * All queries fetching games for profile display or list population must now include a filter: `WHERE IsHidden = false`.



#### Implementation Details

1. Use AJAX to update the `IsHidden` status so the user can curate their library quickly without page reloads.
2. Update the repository/data access layer to respect the `IsHidden` flag by default in all "Get" operations unless specifically requested (e.g., a "View Hidden Games" section).

## Acceptance Criteria
1. User can click a "Hide" button/icon on any game within their library.
2. The `IsHidden` preference is successfully saved to the `UserGames` bridge table in the database.
3. Hidden games no longer appear in the "Owned Games" list on the public profile.
4. Hidden games are excluded from the "Add to List" selection menu in the Custom Lists feature.

## Assumptions/Preconditions
* The game must already be mapped to the user in the `UserGames` table (ID 3).

## Effort Points
2

## Owner

## Git Feature Branch
`feat-hide-games-ID-5`

## Modeling and Other Documents

1. [UI Mockup: Library Management with Hide Toggles](HideGameMockup.png)

## Tasks
1. Add `IsHidden` (Boolean, default: false) column to the `UserGames` bridge table.
2. Create an API endpoint to toggle the `IsHidden` status for a specific GameID/UserID pair.
3. Update existing "GetGames" SQL queries or LINQ expressions to filter out games where `IsHidden` is true.
4. Add a "Hidden Games" management view where users can see and unhide their tucked-away titles.