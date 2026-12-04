## Registration

### Authentication
- User must create an account with a unique username and a password to proceed with verification.
- Username: minimum 5 characters, maximum 30 characters. Accepted characters: A-Z, a-z, 0-9, _, ,, -, @ !
  - Usernames are case-insensitive: "Student_A" and "student_a" are the same account
  - Forbidden phrases (both cases, checked after removing accents and look-alike characters, and after substituting leetspeak, e.g. "4dm1n"): "admin", "system", "notification", "alert", "moderator", "support", "helpdesk", "webmaster"
  - Using two or more of "smart", "campus" and "assistant" together is forbidden (in usernames and names), to prevent impersonating the product
  - Profanity is rejected (including leetspeak variants)
- Password: minimum 8 characters, maximum 128 characters (to support randomly generated passwords from managers). Requirements (at least 1 of each): uppercase character, lowercase character, digit, special character from this list (between double quotes): " !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~"
  - Common passwords are rejected, including leetspeak variants (e.g. "password", "qwerty", "letmein", "welcome", "admin", "student", "campus")
  - Passwords are stored as Argon2 hashes
  - Administrator accounts need at least 10 characters and are created by a developer, not through registration
- JWT: access token lifetime is 15 minutes
  - Refresh token is stored in an HttpOnly, SameSite=Strict cookie (Secure in production); only its hash is stored in the database
  - A login (session) lasts up to 6 hours, after which the user must sign in again
  - Refresh tokens rotate on every use. A token used again within 10 seconds of rotation is treated as a two-tab race, not an attack
  - Changing or resetting a password signs out other sessions (reset: all sessions; change: all except the current one)
- Login:
  - Incorrect username and incorrect password give the same error (and take the same time), to prevent username enumeration
  - After 3 failed passwords for a username, or 10 from one IP within 15 minutes, a CAPTCHA is required
  - After 10 failed passwords for a username within 15 minutes, login is temporarily blocked
  - Closed accounts cannot log in
- Password reset:
  - Requires a CAPTCHA and sends a single-use link to the student's verified .edu email. The link expires after 30 minutes
  - The response is identical whether or not the account exists
  - Limits: 3 requests per account per hour, 10 per IP per hour

### Verification
- User must submit their full name, date of birth, email (which may be their .edu email), and provide either their zipcode or allow the site to access their browser location (approximate).
  - First name max 30 characters, last name max 50 characters
  - Date of birth must be on or after 1940-01-01, and the user must be at least 14 years old
  - Browser location is rounded to 2 decimal places for privacy
- User must provide their institution, entering key words and picking from results from the [DoE's College Scorecard API](https://collegescorecard.ed.gov/data/api-documentation/). They must indicate if this is not their primary institution.
  - Institution search is rate limited per IP (20 searches per minute), since each uncached search uses third-party API quota
- User must provide their degree level, current major(s) (optional for undecided students), and current minor(s) (optional).
  - Majors must be chosen from the selected institution's program list (max 20, each at most 100 characters). Degree level is taken from the first major
  - Minors: max 20, each at most 100 characters
  - Duplicate majors or minors are rejected
- User must choose between verification via studid.io using SSO to their institution and 6-digit OTP to their .edu email address.
  - The .edu email address must belong to the selected institution (domain checked against the institution's known domains)
  - SSO confirms affiliation only; it never verifies the student on its own. After SSO, the student still confirms their .edu email with an OTP
  - If studid.io returns an affiliations list containing "faculty" or "staff" (or "employee" without "student"), then redirect to manual document upload auth. Student workers ("employee" with "student") are treated as students.
  - If verification via studid.io is unsuccessful, the user cannot find their institution, or the returned affiliations doesn't match the selected institution, then redirect to OTP auth.
  - Email addresses that look like staff or faculty (e.g. contain "faculty", "dean", "registrar", "admin", a title prefix like "dr.", or a first.last-style name) are flagged. A flagged address cannot be verified by OTP alone:
    - If SSO has not been completed, the user is prompted to complete SSO (or use manual verification)
    - If SSO returned a "student" affiliation, an OTP is then allowed
    - If SSO returned no "student" affiliation, the user must use manual verification or a different .edu address
  - SSO results are kept for 1 hour. A studid.io verification session expires after 1 hour
  - Each institutional identity (studid.io entity + identifier) and each .edu address can be linked to only one account
  - OTP auth: 6-digit codes, maximum 5 generations, 60-second cooldown
    - Codes expire after 5 minutes. Only a keyed hash of the code is stored
    - Maximum 5 codes per email address per hour, and 15 per student per day
    - 3 incorrect codes lock OTP for 15 minutes (manual verification remains available)
    - If the email cannot be sent, the user is offered manual verification
    - Changing institution invalidates any pending OTP or SSO attempt
- Manual verification (document upload):
  - User uploads a current enrolment document: PDF only, maximum 5 MiB
  - An administrator approves or denies it, optionally with a message to the student. Review is done through the admin API (command-line script), as there is no admin page yet
  - After a decision, the document is permanently deleted. Each denial counts toward the student's denial total
  - After 3 denials, manual verification is no longer available and the student must contact support
  - Limit: 10 manual verification requests per student per hour
- Account status:
  - "pending": registered but not yet verified. The student can only access the verification and account pages
  - "open": verified. Full access to the application
  - "denied" / "closed": cannot complete automatic verification. Closed accounts cannot log in
  - A verified student cannot restart verification
- CAPTCHAs generated using [ALTCHA](https://pypi.org/project/altcha/) and validation is required for 'sensitive' actions, including registration, login (after repeated failures), password reset, and account deactivation (soft delete).
  - Each CAPTCHA is single-use and expires after 5 minutes

### Profile
- After verifying themselves, users will be able to properly access the application and make profile additions and changes.
- The student will be prompted to select interests from a list, and will be allowed to write in their own interests (up to 50, maximum of 100 characters each)
  - Short items (up to 3 words) are treated as interest tags (e.g. "coding"); longer items are treated as free text describing the student
  - There will be a mechanism to automatically add interests to the selectable list, TBD.
- Students can change their password (current password required) and deactivate their account from their profile.

### Account Deactivation and Deletion
- Deactivation (soft delete) requires the current password and a CAPTCHA. It sets `deleted_timestamp`, marks the account as self-deactivated, and signs the student out everywhere
- Logging in within 30 days restores a self-deactivated account. After 30 days it cannot be restored through login
- Accounts removed in any other way cannot be restored through login
- Deactivated accounts are hidden from application features (e.g. password reset, messaging)
- Failed password confirmations on deactivation count toward the same lockout as login (10 per 15 minutes)

---

## Access Control and Abuse Protection
- Application pages and data (dashboard, reviews, appointments, messaging) are only for verified students ("open" status); logged-out users are sent to login and unverified students to verification
- Student data endpoints check that the signed-in student owns the data being requested
- Per-client limits (per IP): 20 logins per minute, 10 signups per hour, 30 CAPTCHA requests per minute. Limits return HTTP 429 with a `Retry-After` header
- Request validation errors do not echo submitted values back, to protect personal data
- Browser origins are restricted to the configured frontend origin for both REST and WebSocket access
- The deployed site additionally uses Cloudflare (US-only geoblocking, DDoS protection, rate limiting)
- Emails (OTP codes, password resets) are sent from no-reply@mail.sca-app.me through Mailjet

---

## Recommendations / Responses
- Recommendations are given based on user interests, profile, and event content and context (and inferences made by the ML recommendation engine and the AI chatbot).
  - Event matching compares the student's interests (expanded with related terms) and free text with event text using semantic similarity (sentence embeddings)
  - An ML theme score adds a small bonus (+0.05) to events matching the student's interests
  - Events starting within 3 days get a boost (+0.1)
  - Events below a 30% match score are not shown
  - Only events today or later, within the next 30 days, are shown (dates use Wichita time, America/Chicago)
  - Events matching the student's dislikes are removed
- Each recommendation and response will be accompanied by links to the content on the platform (if one exists), and links to the source(s) of the information (e.g. for events, this could be the event portal; for information, it could be the university webpage).
  - Chatbot answers use structured campus data (events, dining, courses, professors, deadlines) first. Where the RAG pipeline is enabled, it adds source-grounded answers from campus documents
  - Weather-based recommendations (via the [NWS API](https://www.weather.gov/documentation/services-web-api)) and 1-100 confidence scores are not part of the final prototype

---

## Reviews
- Only verified students can read or write reviews, and only for their own institution.
- Review types: educational (course offering and/or instructor), dining, and campus resource.
  - Resource types: "academic", "campus facilities", "tech support", "parking", "internet/WiFi", "management", "club/org", "fundraising"
- Rating 1-5; title max 40 characters; comment max 500 characters; up to 8 tags, each at most 30 characters.
- Students can post anonymously. Anonymous reviews show a generated display name, never the student's username.
- A student can review each item once ("You already reviewed this").
- Students can upvote, downvote, or clear their vote on others' reviews, but not on their own.
- Live [RateMyProfessors](https://www.ratemyprofessors.com/) reviews can be shown next to local reviews and optionally included in the scores
  - RateMyProfessors results are cached for 10 minutes, with a 20-second timeout per request
  - Filters can exclude negative reviews, reviews older than a set number of years, or non-recent semesters
- Reviews can be filtered by type, source (local / RateMyProfessors), rating range, date range, tags, and keyword, and sorted by date, rating, or net votes.
- Professors can be compared side by side, optionally for a single course.

---

## Appointments
- Students can request an appointment with a professor by choosing a date and time and giving a reason (maximum 300 characters).
- Requests are saved as "pending" and appear in the student's request history. Statuses: "pending", "approved", "rejected", "cancelled".
- A request is not a confirmed booking.

---

## Student Messaging
- Messaging is separate from university groups. Only verified students enrolled at a university can message each other, and only within that university.
- Direct conversations: one conversation per pair of students per university. Messaging yourself is not allowed.
- Group conversations: name max 75 characters; the creator is the owner; 1-30 other members can be added when it is created.
- Only the owner can add members. An owner must transfer ownership before leaving the group.
- Messages: text only, cannot be blank, maximum 2,000 characters. History shows the most recent 50 messages at most.
- Messages are sent through the REST API. WebSocket connections are only for real-time notifications:
  - The client requests a single-use ticket (valid for 30 seconds, for one conversation) and sends it as the first message within 5 seconds of connecting
  - Connections are short-lived (about 30 seconds), and access is rechecked periodically and before each notification
  - Any additional message from the client closes the connection
  - Only a hash of the ticket is stored