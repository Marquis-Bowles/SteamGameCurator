# IS470 Steam Game Curator Project Overview

## Table of Contents
* Project Team Members
* Individual Skills/Specialties
* Initial User Stories
* User Classes
* Sprint 0 Setup
* Initial Architecture

---

## Project Team Members

### Product Owner
* Phillip Alter

### Scrum Master
* Marquis Bowles

### Developers
* Phillip Alter
* Marquis Bowles

---

## Individual Skills/Specialties

### Phillip Alter
* Data Management
* Backend Development
* Testing
* Build/Release
* Project Management

### Marquis Bowles
* Web Dev
* Backend Development
* User Experience
* Documentation
* Project Management

---

## Initial User Stories

### Core Application & Authentication
* **SetupApplication()**: To establish the ASP.NET Core MVC framework and link the SQLite database and test projects.
* **RegisterAccount()**: To allow users to create a profile and save their preferences to the database.
* **LoginUser()**: To protect routes and ensure users can only access their personal dashboards and game lists.
* **RecoverPassword()**: To provide a secure method for users to regain access to their accounts via email integration.

### Profile & Library Management
* **ManageProfile()**: To allow users to edit personal information and security settings on their dashboard.
* **SyncSteamLibrary()**: To bridge the Steam API and cache owned games in the local database to reduce redundant API calls.
* **ImportWishlist()**: To allow users to toggle between owned games and wanted games for future purchase recommendations.
* **HideGame()**: To give users control over their library by preventing specific games from appearing in AI-curated lists.
* **TrackPlayHistory()**: To mark games as completed and hide them from future recommendation rotations.

### AI Curation & Intelligence
* **Generate MoodList()**: To utilize the AI API (Gemini/OpenAI) to translate abstract text prompts like "Melancholy" into a curated list of games.
* **RefineAIResults()**: To allow iterative prompting so users can tweak their current list without starting over.
* **ViewMatchInsights()**: To provide AI-generated snippets explaining why a specific game matches the user's prompt.
* **FilterByTime()**: To integrate "Time to Beat" data so recommendations fit the user's specific availability.
* **ApplyAntiTags()**: To ensure the AI logic engine excludes specific genres or themes the user dislikes.
* **Rate Recommendation()**: To provide feedback that helps train the local logic engine for better future accuracy.

### Social & Community Features
* **CreateCustomList()**: To manually organize games into themed lists with custom names.
* **SetListPrivacy()**: To control which lists are private and which are accessible by other users.
* **SearchPublicLists()**: To allow users to find and browse curated collections from the wider community.
* **SyncCoopPartner()**: To bridge libraries between two users and find games they can play together.
* **ViewCommunityMoods()**: To visualize trending abstract concepts and "vibes" across the entire user base.
* **Moderate Content()**: To prevent the use of vulgar terms or profanity when creating public lists.

### UI & Integration
* **ExportToSteam()**: To use Steam API write-access to turn an AI-generated list into an actual Steam Collection.
* **Dynamic ThemeUI()**: To change the Bootstrap interface colors based on the AI's interpretation of the current mood prompt.
* **InspectMatchBreakdown()**: To show users how the match percentage is weighted between tags, genres, and moods.
* **TriggerRandomizer()**: To provide a "Chaos Mode" option that picks a high-rated, unplayed game matching the vibe.

---

## User Classes

* **Alex - Power User**: A software dev with 1,000+ games who spends more time scrolling than playing. Needs the AI to make a definitive choice to avoid "choice fatigue."
* **Mia - Low Usage**: Uses gaming as emotional catharsis. Frequently inputs abstract moods like "Rainy Day Nostalgia" or "Bittersweet" to find narrative-heavy indie titles.
* **Liam - Normal Usage**: A busy professional and dad who only has 45-minute windows. Relies heavily on the "Time Availability" filter to find quick sessions.
* **Cassie - Rare Usage**: Frequently schedules video gaming nights. Uses the bridge table logic to find common games between her and her friends' libraries for group play.
* **Val - Normal Usage**: A streamer who looks for games based on chat's current energy. Uses the search page to see what lists are public and trending in the community.
* **Ben - Low Usage**: Focused on completion. Uses the "Past games played/completed" history to track progress and ensure the AI doesn't suggest games he's already finished.

---

## Sprint 0 Setup

### Project Setup
* Scaffold a new ASP.NET Core MVC Project
* Install NuGET packages for Entity Framework Core, SQLite, and nUnit
* Set up Entity Framework Core
* Set up and link Test project to main project

### Research Required
* Research user-friendly interfaces
* Reach out to potential users and discuss gripes and usage amounts, along with potential features
* Research Steam API
* Research and decide between which AI to utilize

### Development/Production Toolsets
* ASP.NET Core MVC
* Entity Framework Core
* SQLite
* Steam API
* AI API (To be determined)
* Email API
* Bootstrap CSS

### Other Toolsets
* **Git/GitHub**: Version management along with backup storage of code
* **Jira**: Issue management and story tracking mechanism
* **Azure Application Services**: Allows asynchronous solution test/application by users

---

## Initial Architecture

* **Front End/Presentation Layer**: Desktop Browser, Mobile Browser (Bootstrap CSS)
* **App Layer / Web Service Layer**: ASP.NET MVC with Razor Pages, Azure Application Services
* **Database Layer**: SQLite
* **APIs**: Email for registration, Steam, OpenAI / Gemini