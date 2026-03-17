# ID 3
<hr>

## Title
*As a user, I want a private profile dashboard so I can manage my settings and view my curated library in a secure environment.*

## Description

The profile acts as the user's home base. This story bridges the gap between the database and the UI, ensuring that users have a secure area to manage their account details and view their personal game library. To maintain security, we must ensure strict resource ownership so users can only modify their own data.

### Details:

1. **Access Control**: 
    * Utilize the [Authorize] attribute on the UserController to ensure only registered users can reach the dashboard.

2. **Resource Ownership**: 
    * The system must verify that the Id being edited belongs to the currently logged-in user to prevent Insecure Direct Object Reference (IDOR) vulnerabilities.
3. **Data Integrity**:
    * Profile updates and password changes must be persisted directly to the SQLite database and reflected immediately upon the next page load.

#### Implementation Details
1. Strongly Typed ViewModels & AutoMapper.
2. Resource-Based Authorization Logic: Within the Edit and Update actions, implement a check that compares the ClaimsPrincipal (the logged-in user) ID against the ID of the profile being modified.
3. Partial Views for Account Security: Utilize a Razor Partial View for the "Change Password" section of the dashboard. This allows the password update logic to be isolated from general profile updates.

## Acceptance Criteria
1. Logged-in users see their username and email on the /Profile page.
2. Changing an email or password in the UI updates the corresponding record in the SQLite database.
3. If a user tries to access /Profile/Edit/5 and they are User #4, the system returns a 403 Forbidden or 404 Not Found.

## Effort Points
4

## Owner


## Git Feature Branch
`feat-profile-management-ID-3`

## Tasks
1. Create UserController and a Index action.
2. Build the Profile/Index.cshtml view using Razor and Bootstrap cards for layout.
3. Implement UpdateProfile logic in the service layer to handle DB updates.
4. Add client-side and server-side validation for the "Change Password" form.