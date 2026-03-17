# ID 2
<hr>

## Title
*As a user, I want to register and log in so that my game library and preferences are securely saved to my account.*

## Description
This feature implements the core authentication system. We need to allow users to create an account, securely store their credentials in our SQLite database, and manage sessions so they can access their private dashboard. It also includes a "forgot password" flow to ensure users don't lose access to their curated lists.

### Details:
1. **Identity Management**: Use a Users table to store usernames, hashed passwords, and email addresses.

## Implementation Details
1. **Password Security via BCrypt or PBKDF2**:

    * Do not implement custom hashing logic. Use a proven library (like BCrypt.Net-Next or the built-in IPasswordHasher<T> from Microsoft.AspNetCore.Identity) to handle salting and hashing.

    * Goal: Ensure that even if the SteamCurator.db file is compromised, user passwords remain computationally infeasible to decrypt.

2. **Cookie-Based Middleware Configuration**:

    * Configure the application pipeline in Program.cs to use AddAuthentication with CookieAuthenticationDefaults.

    * Set the LoginPath to /Account/Login and the AccessDeniedPath to /Account/AccessDenied.

    * Goal: Provide a seamless "challenge" flow where unauthenticated users are automatically redirected to the login page when attempting to view their library.

3. **Data Transfer Objects (DTOs) & Validation**:

    * Create specific ViewModels for registration (e.g., RegisterViewModel) and login.

    * Utilize DataAnnotations for server-side validation (e.g., [Required], [EmailAddress], [MinLength(8)]).

    * Goal: Prevent malformed data from reaching the database and provide immediate, "friendly" error feedback to the user on the frontend.

## Acceptance Criteria
1. User can register with a unique username, valid email, and password.
2. User information is successfully saved to the SQLite DB (with hashed passwords).
3. User can log in and log out; logged-out users cannot access protected routes.
4. User can successfully trigger a password reset flow.

## Effort Points
4

## Owner


## Git Feature Branch
`feat-auth-system-ID-2`

## Tasks
1. Design the User model and update the database schema via migrations.
2. Implement Register, Login, and Logout actions in the Account Controller.
3. Configure Authentication/Authorization middleware in the application pipeline.
4. Build the frontend views for Login, Registration, and Password Recovery.