# authentication Specification

## Purpose
Controls who can use the Mosaik administration. Therapists sign in with their Google account; the API owns the sign-in and validates the session on every request, and the UI only redirects visitors who have no session.

## Requirements

### Requirement: Google sign-in
The system SHALL let a user sign in with a Google account through the API's auth routes under `/api/auth`, and SHALL keep the resulting session in the database so that it can be revoked.

#### Scenario: Successful sign-in
- **WHEN** a user completes Google sign-in
- **THEN** the API creates a session for that user and sets a session cookie
- **AND** the user is sent back to a trusted UI origin

#### Scenario: Sign-out
- **WHEN** a signed-in user signs out
- **THEN** the session is ended and later requests with its cookie are treated as signed out

### Requirement: Current user
The system SHALL expose the signed-in user's name and email at `GET /me`, and SHALL NOT expose session or OAuth tokens to the client.

#### Scenario: Reading the current user
- **WHEN** a signed-in user requests `GET /me`
- **THEN** the response contains that user's `name` and `email` only

### Requirement: Enforced authentication
The API SHALL reject requests without a valid session with an unauthorized error when authentication is required. Authentication SHALL be required in production by default and MAY be switched on or off with `AUTH_REQUIRED`.

#### Scenario: Request without a session in production
- **WHEN** a request without a valid session reaches an API route while authentication is required
- **THEN** the API responds with an unauthorized error and returns no data

#### Scenario: Request without a session in development
- **WHEN** a request without a session reaches an API route while authentication is not required
- **THEN** the API handles the request normally

### Requirement: Stored Google tokens are encrypted
The system SHALL store a user's Google OAuth tokens encrypted, so that they can be used on the user's behalf (for example to send mail) without being stored in plain text.

#### Scenario: Token storage
- **WHEN** a user signs in with Google
- **THEN** the tokens kept for that account are stored encrypted

### Requirement: Sign-in page
The sign-in page SHALL offer "Mit Google anmelden" and explain that invoices are sent through the Google account used. After sign-in the user SHALL return to the `returnTo` path when it is a path on the same site, and otherwise to the patients list.

#### Scenario: Returning after sign-in
- **WHEN** a user signs in from `/administration/sign-in?returnTo=/administration/invoices`
- **THEN** the user lands on `/administration/invoices`

#### Scenario: Foreign return address
- **WHEN** `returnTo` is `//evil.example` or does not start with `/`
- **THEN** the user lands on `/administration/patients` after sign-in

### Requirement: Navigation bar
The navigation bar SHALL link to Therapeut, Patienten, Rechnungen and Leistungen, highlight the current section, and offer "Abmelden" when signed in or "Anmelden" otherwise. Signing out SHALL lead to the sign-in page; signing in from the bar SHALL return to the current page.

#### Scenario: Signing out
- **WHEN** a signed-in user chooses "Abmelden"
- **THEN** the session ends and the sign-in page is shown

### Requirement: UI sign-in redirect
In production the UI SHALL redirect visitors of any `/administration` page who have no session cookie to the sign-in page, passing the requested path as `returnTo`. The redirect is a convenience only; the API remains the authority on whether a session is valid.

#### Scenario: Visiting an admin page without a session
- **WHEN** a visitor without a session cookie opens `/administration/patients` in production
- **THEN** the UI redirects to `/administration/sign-in?returnTo=/administration/patients`

#### Scenario: Visiting the sign-in page
- **WHEN** a visitor without a session cookie opens `/administration/sign-in`
- **THEN** the page is shown without a redirect
