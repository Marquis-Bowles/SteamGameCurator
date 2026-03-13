# ID 5
<hr>

## Title

*As a user, I want to create custom lists of my Steam games so I can organize my library by genre, mood, or my ever-growing "Pile of Shame."*

## Description

This feature allows users to take the games retrieved in **ID 4** and organize them into personalized collections. Since we already have a bridge table for Users and Games, this adds a new layer: **Custom Lists**. 

A user can create a list (e.g., "RPG Favorites" or "Backlog"), give it a name, and then pick specific games from their already-synced Steam library to populate that list. This requires a new table for the lists themselves and another bridge table to map the many-to-many relationship between a "List" and "Games."

### Details:

1. **List Creation**:
    * Simple UI element (button/input) on the user's dashboard to "Create New List."
    * The list requires a **Name** (Title). This cannot be empty.
2. **Adding Games**:
    * Users should be able to browse their owned games (from the local DB) and "add" them to a specific list.
    * A game can exist in multiple lists (e.g., *The Witcher 3* could be in "RPG" and "Open World").
3. **Database Architecture**:
    * `UserLists` table: Stores the ID, UserID, and the Name of the list.
    * `ListGames` bridge table: Maps `ListID` to `GameID`.



#### Implementation Details

1. Use AJAX for list creation to avoid page refreshes—keep the momentum going.
2. Provide a searchable dropdown or a "Select" interface to pick games from the user's existing inventory.
3. API Controller should handle `POST` requests for creating the list and `PUT/POST` for adding games to the list.

## Acceptance Criteria
1. User can successfully create a new list by typing a name and saving it.
2. User can select individual games from their "Owned Games" library and assign them to a list.
3. The list persists in the database and is visible on the user's profile/dashboard.
4. UI prevents duplicate names for lists created by the same user.

## Assumptions/Preconditions
* User has already synced their Steam library (ID 3).
* The games being added must already exist in the `Games` table.

## Effort Points
3

## Owner

## Git Feature Branch
`feat-custom-game-lists-ID-4`

## Modeling and Other Documents

1. [UI Mockup: List Creation Modal](ListCreationMockup.png)
2. [Many-to-Many Bridge Table Strategy](https://en.wikipedia.org/wiki/Associative_entity)

## Tasks
1. Create `UserLists` and `ListGames` (bridge) tables in the database.
2. Build the "Create List" UI component and associated API endpoint.
3. Implement the "Add Game to List" functionality (backend logic to populate the bridge table).
4. Update the User Profile view to display these custom lists and their contained games.
5. Add validation to ensure users can't add the same game to the same list twice.