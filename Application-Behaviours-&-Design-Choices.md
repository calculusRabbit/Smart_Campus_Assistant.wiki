## Registration

### Authentication
- User must create an account with a unique username and a password to proceed with verification.
- Username: minimum 5 characters, maximum 30 characters. Accepted characters: A-Z, a-z, 0-9, _,, -, @ !
  - Forbidden phrases (both cases): "admin", "system", "alert" 
- Password: minimum 8 characters, maximum 128 characters (to support randomly generated passwords from managers). Requirements (at least 1): uppercase character, lowercase character, digit, special character from this list (between double quotes): " !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~"
- JWT: access token lifetime is 15 minutes

### Verification
- User must submit their full name, date of birth, email (which may be their .edu email), and provide either their zipcode or allow the site to access their browser location (approximate).
- User must provide their institution, entering key words and picking from results from the [DoE's College Scorecard API](https://collegescorecard.ed.gov/data/api-documentation/). They must indicate if this is not their primary institution.
- User must provide their degree level, current major(s) (optional for undecided students), and current minor(s) (optional).
- User must choose between verification via studid.io using SSO to their institution and 6-digit OTP to their .edu email address.
  - If studid.io returns an affiliations list containing "faculty", then redirect to manual document upload auth.
  - If verification via studid.io is unsuccessful, the user cannot find their institution, or the returned affiliations doesn't include student (and faculty), then redirect to OTP auth.
  - OTP auth: 6-digit codes, maximum 5 generations, 60-second cooldown
- CAPTCHAs generated using [ALTCHA](https://pypi.org/project/altcha/) and validation is required for 'sensitive' actions, including registration, account deactivation (soft delete), and account data deletion (hard delete).

### Profile
- After verifying themselves, users will be able to properly access the application and make profile additions and changes.
- The student will be prompted to select interests from a list, and will be allowed to write in their own interests (up to 50, maximum of 200 characters each)
  - There will be a mechanism to automatically add interests to the selectable list, TBD.

---

## Recommendations / Responses
- Recommendations are given based on user interests, profile, weather (via [NWS API](https://www.weather.gov/documentation/services-web-api)), and event content and context (and inferences made by the ML recommendation engine and the AI chatbot).
- Each recommendation and response will be accompanied by links to the content on the platform (if one exists), links to the source(s) of the information (e.g. for events, this could be the event portal; for information, it could be the university webpage), and a confidence score from 1-100 (1 meaning not at all confident of the suggestion / response accuracy, 100 being completely confident).