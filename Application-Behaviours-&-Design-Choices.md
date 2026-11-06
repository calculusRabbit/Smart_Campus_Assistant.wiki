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
  - If verification via studid.io is unsuccessful, the user cannot find their institution, or the returned affiliations doesn't include student (and faculty), then redirect to OTP auth

---