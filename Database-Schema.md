## Notes

- As much database-side validation will be done as possible (in addition to client-side and backend validation), to maximise data accuracy, integrity, and validity.
  - This is mainly done using constraints and PostGres's POSIX regex.
- Content deletion is separate from permanent account deletion; deleted_timestamp is used for soft deletion
- Permanently deleting a student account deletes both the user account and student profile, including reviews, replies, votes, etc. via cascading
- Usernames are case-insensitive (unique index on lower(username))

### Naming conventions

- Basic convention: start with uppercase letter for table names (entities), and lowercase letter for everything else. Use snake case for multiple words everywhere.
- For common field names that are one word, use “<table>_field”. For instance, “Locations.location_id”.
- If multiple words, use the field name (and only add something if they could be confused with other field names). For instance, “Events.event_description”
- For field names that should be unique across the database, simply use the field name. For instance, “Dining.cuisine”.

***

<br/>

## Table `schools`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `school_id` | `int4` | Primary Identity |  |
| `school_name` | `text` | Unique | Max length: 150 |
| `location_id` | `int4` | Nullable | FK --> Locations(location_id) |
| `scorecard_id` | `int4` | Nullable Unique | College Scorecard ID |

## Table `users`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `username` | `text` | Primary | Length: 5–30, case-insensitive unique |
| `account_type` | `text` | Nullable | "admin" / "student" |
| `hashed_password` | `text` |  |  |
| `created_timestamp` | `timestamptz` | Nullable |  |
| `deleted_timestamp` | `timestamptz` | Nullable |  |
| `self_deactivated` | `bool` |  | Default: false, preserves student verification status if they deactivate their own account |

## Table `departments`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `department_id` | `int4` | Primary Identity |  |
| `school_id` | `int4` | Nullable | FK --> Schools(school_id) |
| `department_name` | `text` | Nullable | e.g. "School of Computing", Max length: 50 |
| `department_code` | `text` | Nullable | e.g. "CS", "AC", Max length: 14 |

- Unique: school_id + department_name, school_id + department_code

## Table `locations`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `location_id` | `int4` | Primary Identity |  |
| `open_hours` | `jsonb` | Nullable | See example below |
| `address_street` | `text` | Nullable | NULL for virtual events, Max length: 49 |
| `address_room` | `text` | Nullable | Max length: 9 |
| `city` | `text` | Nullable | NULL for virtual events, Max length: 40 |
| `state_code` | `bpchar(2)` | Nullable | 2-letter uppercase state code |
| `zipcode` | `varchar(10)` | Nullable | 5-digit ZIP, optional 4-digit extension |
| `location_notes` | `text` | Nullable | Special info about location, Max length: 249 |
| `location_status` | `text` | Nullable | "active" / "closed permanently" / "closed temporarily" |
| `on_campus` | `bool` |  |  |
| `school_id` | `int4` | Nullable | FK --> Schools(school_id), University associated with / near location |
| `department_id` | `int4` | Nullable | FK --> Departments(department_id), Associated department, e.g. for offices |

- open_hours: E.g. M–F 9 am–12 pm, 1 pm–5 pm; Sat 9 am–2 pm; Sun closed (0 = Sunday):
  - `[{"days": [0], "times": []}, {"days": [1,2,3,4,5], "times": [["09:00", "12:00"], ["13:00", "17:00"]]}, {"days": [6], "times": [["09:00", "14:00"]]}]`

## Table `events`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `event_id` | `int4` | Primary Identity |  |
| `event_name` | `text` |  | Max length: 150 |
| `event_time` | `tstzmultirange` | Nullable | Date/time ranges, supports breaks and multi-day events |
| `time_recurring` | `jsonb` | Nullable | Recurring events, see example below |
| `event_location` | `int4` | Nullable | FK --> Locations(location_id) |
| `event_description` | `text` | Nullable | Max length: 500 |
| `event_creator` | `text` | Nullable | FK --> Users(username) |
| `event_tags` | `_text` | Nullable | e.g. "academic", "free food", "free with student ID" |
| `event_department` | `int4` | Nullable | FK --> Departments(department_id) |
| `only_students` | `bool` | Nullable |  |
| `event_images` | `_text` | Nullable | Max 15 items |
| `public_cost` | `numeric(8,2)` | Nullable | -1.00 for a price range |
| `student_cost` | `numeric(8,2)` | Nullable | -1.00 for a price range |
| `event_org` | `text` | Nullable | Max length: 100 |
| `event_source` | `text` | Nullable | Max length: 75 |
| `source_id` | `text` | Nullable | Max length: 100 |
| `source_url` | `text` | Nullable | Max length: 300 |
| `event_cost` | `text` | Nullable | Free-text cost, e.g. price range, Max length: 100 |
| `event_location_text` | `text` | Nullable | Free-text location from source, Max length: 200 |

- Exactly one of event_time / time_recurring, event_time must be non-null
- Unique: event_source + source_id

- time_recurring: E.g. Taco Tuesday/Thursday, 4/14/26–12/31/26 (inclusive):
  - `{"start": "2026-04-14", "end": "2026-12-31", "schedule": [{"days": [2,4], "times": [["12:00", "14:00"]]}]}`

## Table `dining`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `dining_id` | `int4` | Primary Identity |  |
| `dining_name` | `text` |  | Max length: 75 |
| `location_id` | `int4` | Nullable | FK --> Locations(location_id) |
| `cuisine` | `_text` | Nullable | e.g. "indian", "chinese", "korean" |
| `reservations` | `bool` | Nullable | Accepts reservations? |
| `event_status` | `bool` | Nullable | Open to hosting events? |

## Table `courses`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `course_id` | `int4` | Primary Identity |  |
| `course_code` | `varchar(15)` |  | e.g. "CS", "BIO", "HUM" |
| `department_id` | `int4` |  | FK --> Departments(department_id) |
| `course_number` | `varchar(10)` |  | e.g. "400", "797W", "898AB" |
| `course_name` | `text` |  | Max length: 75 |
| `course_description` | `text` | Nullable | Max length: 1000 |
| `course_credits` | `float4` |  | 0–50, fractional credits allowed |

- Unique: department_id + course_code + course_number

## Table `sessions`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `session_id` | `int4` | Primary Identity |  |
| `school_id` | `int4` |  | FK --> Schools(school_id) |
| `session_name` | `text` |  | e.g. "fall", "spring", "summer session I", Max length: 50 |
| `academic_year` | `int2` |  | Session start year, min: 1960 |
| `session_start` | `date` |  | First day (inclusive) |
| `session_end` | `date` |  | Last day (inclusive), after session_start |

- Unique: school_id + session_name + academic_year

## Table `instructors`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `instructor_id` | `int4` | Primary Identity |  |
| `instructor_fname` | `text` |  | Max length: 29 |
| `instructor_lnames` | `text` |  | Max length: 49 |
| `instructor_department` | `int4` |  | FK --> Departments(department_id) |
| `instructor_email` | `text` | Unique | .edu email |
| `instructor_office` | `int4` | Nullable | FK --> Locations(location_id) |
| `instructor_hours` | `jsonb` | Nullable | Same format as locations.open_hours |

## Table `offerings`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `offering_id` | `int4` | Primary Identity |  |
| `course_crn` | `varchar(10)` | Nullable | Text to preserve leading zeros |
| `course_id` | `int4` |  | FK --> Courses(course_id) |
| `school_id` | `int4` |  | FK --> Schools(school_id) |
| `location_id` | `int4` | Nullable | FK --> Locations(location_id) |
| `class_timings` | `jsonb` | Nullable | Same format as locations.open_hours, NULL for asynchronous classes |
| `offering_session` | `int4` |  | FK --> Sessions(session_id) |
| `primary_instructor` | `int4` | Nullable | FK --> Instructors(instructor_id) |
| `secondary_instructor` | `int4` | Nullable | FK --> Instructors(instructor_id) |

- Unique: offering_session + course_crn
- offering_session must belong to school_id
- primary_instructor and secondary_instructor must be different

## Table `students`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `student_id` | `int4` | Primary Identity |  |
| `username` | `text` | Unique | FK --> Users(username) |
| `first_name` | `text` |  | Max length: 30 |
| `last_names` | `text` |  | Max length: 50 |
| `dob` | `date` |  | Min: 1940-01-01, age 14+ validated in backend |
| `edu_email` | `text` | Nullable Unique | .edu email |
| `zipcode` | `varchar(10)` | Nullable | 5-digit ZIP, optional 4-digit extension |
| `latitude_approx` | `float4` | Nullable | Rounded to 2 decimal places for privacy |
| `longitude_approx` | `float4` | Nullable | Rounded to 2 decimal places for privacy |
| `account_status` | `text` |  | "pending" / "open" / "denied" / "closed" |
| `created_at` | `timestamptz` | Nullable |  |
| `interests` | `_text` | Nullable | Max 50 items |
| `likes_free_text` | `text` | Nullable | Max length: 200 |
| `dislikes` | `_text` | Nullable | Max 50 items |
| `account_denied` | `int4` | Nullable | Number of authentication denials, min: 0 |
| `deleted_timestamp` | `timestamptz` | Nullable |  |
| `studid_entity_id` | `text` | Nullable | Identity provider (SSO) entity ID |
| `studid_identifier` | `text` | Nullable | Student's identifier at the identity provider |

- zipcode or both latitude_approx and longitude_approx required
- Unique: studid_entity_id + studid_identifier (when studid_identifier is not NULL)
- edu_email is also unique case-insensitively

## Table `enrolments`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `enrolment_id` | `int4` | Primary Identity |  |
| `student_id` | `int4` |  | FK --> Students(student_id) |
| `school_id` | `int4` |  | FK --> Schools(school_id) |
| `majors` | `_text` | Nullable |  |
| `minors` | `_text` | Nullable |  |
| `is_primary` | `bool` |  | Primary university, default: true |
| `degree_seeking` | `bool` |  | Default: true |
| `first_semester` | `int4` | Nullable | FK --> Sessions(session_id), First session at school |
| `last_semester` | `int4` | Nullable | FK --> Sessions(session_id), Anticipated last session at school |
| `degree_level` | `text` | Nullable | Length: 1–100 (after trimming whitespace) |

- Unique: student_id + school_id
- At most one primary enrolment per student
- first_semester / last_semester must belong to school_id

## Table `deadlines`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `deadline_id` | `int4` | Primary Identity |  |
| `student_id` | `int4` | Nullable | FK --> Students(student_id) |
| `deadline_action` | `text` |  |  |
| `deadline_datetime` | `timestamptz` |  |  |
| `deadline_description` | `text` | Nullable |  |

## Table `reviews_generic`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `review_id` | `int4` | Primary Identity |  |
| `student_id` | `int4` |  | FK --> Students(student_id) |
| `school_id` | `int4` |  | FK --> Schools(school_id) |
| `rating` | `numeric` |  | 1–5, increments of 0.5 |
| `review_tags` | `_text` | Nullable |  |
| `review_title` | `text` |  | Max length: 40 |
| `review_comment` | `text` |  | Max length: 500 |
| `upvote_count` | `int4` |  |  |
| `downvote_count` | `int4` |  |  |
| `anonymous` | `bool` |  |  |
| `anonymous_username` | `text` | Nullable | e.g. "Campus_Reviewer07", max length: 35 |
| `submitted` | `timestamptz` |  |  |
| `attachments` | `_text` | Nullable | Max 5 items |
| `deleted_timestamp` | `timestamptz` | Nullable |  |

## Table `review_replies`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `reply_id` | `int4` | Primary Identity |  |
| `review_id` | `int4` |  | FK --> Reviews_generic(review_id) |
| `parent_id` | `int4` | Nullable | FK --> Review_replies(reply_id), Parent reply, NULL for top-level comments |
| `replier_id` | `int4` |  | FK --> Students(student_id) |
| `anonymous_reply` | `bool` |  |  |
| `anonymous_username` | `text` | Nullable | Same format as reviews_generic.anonymous_username, max length: 35 |
| `reply_content` | `text` |  | Max length: 250 |
| `reply_attachments` | `_text` | Nullable | Max 2 items |
| `upvote_count` | `int4` |  |  |
| `downvote_count` | `int4` |  |  |
| `reply_time` | `timestamptz` |  |  |

- parent_id must belong to the same review

## Table `review_votes`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `vote_id` | `int4` | Primary Identity |  |
| `review_id` | `int4` | Nullable | FK --> Reviews_generic(review_id) |
| `reply_id` | `int4` | Nullable | FK --> Review_replies(reply_id) |
| `voter_id` | `int4` |  | FK --> Students(student_id) |
| `is_upvote` | `bool` |  | true = upvote, false = downvote |
| `vote_time` | `timestamptz` |  |  |

- Exactly one of review_id/reply_id
- One vote per student per review/reply

## Table `reviews_educational`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `review_id` | `int4` | Primary | FK --> Reviews_generic(review_id) |
| `student_id` | `int4` |  | FK --> Students(student_id) |
| `offering_id` | `int4` | Nullable | FK --> Offerings(offering_id) |
| `instructor_id` | `int4` | Nullable | FK --> Instructors(instructor_id) |
| `department_id` | `int4` | Nullable | FK --> Departments(department_id) |
| `class_method` | `text` | Nullable | "in-person" / "hybrid" / "online" / "online with in-person exams" |
| `student_tips` | `text` | Nullable | Max length: 100 |

- At least one of: offering_id, instructor_id, department_id
- student_id must match the generic review author

## Table `reviews_dining`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `review_id` | `int4` | Primary | FK --> Reviews_generic(review_id) |
| `dining_id` | `int4` |  | FK --> Dining(dining_id) |
| `ordered_items` | `_text` |  | Item names, Min 1 item |
| `diner_count` | `int4` | Nullable | Min: 1, default: 1 |
| `spent_range` | `int4range` |  | Spending range, e.g. 10–20 |
| `order_method` | `text` |  | "dine-in" / "drive-through" / "pickup" / "delivery" / "other app delivery" |
| `cleanliness_rating` | `numeric` | Nullable | 1–5, increments of 0.5 |
| `service_rating` | `numeric` | Nullable | 1–5, increments of 0.5 |
| `spiciness_rating` | `numeric` | Nullable | 1–5, increments of 0.5 |
| `recommended_food` | `_text` | Nullable |  |
| `avoid_food` | `_text` | Nullable |  |
| `accommodates_diets` | `_text` | Nullable | See dietary tags below |
| `drive_through` | `bool` | Nullable |  |
| `quick_service` | `bool` | Nullable |  |
| `recommend_couples` | `bool` | Nullable |  |
| `recommend_groups` | `bool` | Nullable |  |

- accommodates_diets: "halal", "vegan", "vegetarian", "hindu", "pescetarian", "kosher", "lactose-intolerant", "gluten-free"

## Table `dining_items`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `item_id` | `int4` | Primary Identity |  |
| `dining_id` | `int4` |  | FK --> Dining(dining_id) |
| `item_name` | `text` |  | Max length: 99 |
| `item_price` | `numeric(8,2)` |  | > 0 |
| `item_calories` | `int4` | Nullable | 1–8000 kcal |
| `item_ingredients` | `_text` | Nullable |  |
| `dietary_tags` | `_text` | Nullable | Same tags as reviews_dining.accommodates_diets |
| `entered_by` | `text` | Nullable | FK --> Users(username) |

## Table `reviews_resources`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `review_id` | `int4` | Primary | FK --> Reviews_generic(review_id) |
| `resource_type` | `text` |  | "academic" / "campus facilities" / "tech support" / "parking" / "internet/WiFi" / "management" / "club/org" / "fundraising" |
| `campus_staff` | `_text` | Nullable | Named campus staff |

## Table `authentications`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `authentication_id` | `int4` | Primary Identity |  |
| `student_id` | `int4` |  | FK --> Students(student_id) |
| `status` | `text` |  | "pending" / "approved" / "denied" |
| `documents` | `_text` | Nullable | Max 5 items |
| `admin_message` | `text` | Nullable | Max length: 250 |
| `submitted_time` | `timestamptz` |  |  |
| `reviewed_time` | `timestamptz` | Nullable | At or after submitted_time |
| `last_resend` | `timestamptz` | Nullable |  |
| `resend_count` | `int4` | Nullable | Min: 0 |
| `method` | `text` |  | Default: "manual" |
| `reason` | `text` | Nullable |  |

- documents cleared after "pending" --> "approved" / "denied", denial increments students.account_denied
- The same status change also deletes the matching authentication_documents row, so a review closed any other way (SQL, scripts) cannot leave an uploaded document behind

## Table `notifications`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `notification_id` | `int4` | Primary Identity |  |
| `username` | `text` |  | FK --> Users(username) |
| `notification_title` | `text` |  | Max length: 50 |
| `notification_message` | `text` | Nullable | Max length: 500 |
| `sent_time` | `timestamptz` |  |  |
| `read_time` | `timestamptz` | Nullable | NULL if unread, at or after sent_time |

## Table `groups`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `group_id` | `int4` | Primary Identity |  |
| `group_name` | `text` |  | Max length: 75 |
| `group_description` | `text` | Nullable |  |
| `group_owner` | `text` | Nullable | FK --> Users(username) |
| `is_verified` | `bool` | Nullable |  |
| `created_at` | `date` | Nullable |  |
| `school_id` | `int4` | Nullable | FK --> Schools(school_id) |
| `department_id` | `int4` | Nullable | FK --> Departments(department_id) |
| `group_type` | `text` |  | "class" / "club" / "year" / "major" / "college" / "other" |
| `group_contact` | `jsonb` | Nullable | e.g. "email", "phone_number", "contact_name" |
| `group_links` | `jsonb` | Nullable | e.g. "website", "instagram", "facebook" |
| `source` | `text` | Nullable | Max length: 75 |
| `source_id` | `text` | Nullable | Max length: 100 |

- Unique: source + source_id

## Table `memberships`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `username` | `text` | Primary | FK --> Users(username) |
| `group_id` | `int4` | Primary | FK --> Groups(group_id) |
| `roles` | `_text` | Nullable | e.g. "member", "owner" |
| `membership_start` | `timestamptz` |  |  |
| `membership_end` | `timestamptz` | Nullable | At or after membership_start |
| `membership_status` | `text` |  | "active" / "pending" / "denied" / "cancelled" |
| `documents` | `_text` | Nullable | Proof of membership |

## Table `registrations`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `student_id` | `int4` | Primary | FK --> Students(student_id) |
| `offering_id` | `int4` | Primary | FK --> Offerings(offering_id) |
| `study_group` | `bool` | Nullable | Wants a study group/buddy? |
| `auditing` | `bool` | Nullable |  |

## Table `event_responses`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `response_id` | `int4` | Primary Identity |  |
| `username` | `text` |  | FK --> Users(username) |
| `event_id` | `int4` |  | FK --> Events(event_id) |
| `response_time` | `timestamptz` |  |  |
| `user_action` | `text` |  | "saved" / "dismissed" / "opened" |

## Table `scraped_information`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `chunk_id` | `int4` | Primary Identity |  |
| `source_urls` | `_text` |  |  |
| `content` | `text` |  |  |
| `embedding` | `vector` | Nullable | 384 dimensions |
| `information_title` | `text` | Nullable | Max length: 100 |
| `content_hash` | `text` | Nullable |  |
| `scraped_timestamp` | `timestamptz` | Nullable |  |

## Table `event_embeddings`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `event_id` | `int4` | Primary | FK --> Events(event_id) |
| `embedding` | `vector` |  | 384 dimensions |
| `embed_text_hash` | `text` |  | |
| `model_name` | `text` |  | Embedding model |
| `embedded_at` | `timestamptz` | Nullable |  |

## Table `attendance`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `student_id` | `int4` | Primary | FK --> Students(student_id) |
| `offering_id` | `int4` | Primary | FK --> Offerings(offering_id) |
| `attendance_date` | `date` | Primary |  |
| `student_present` | `bool` |  |  |

- Registration required for student_id + offering_id

## Table `auth_sessions`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `session_id` | `uuid` | Primary |  |
| `username` | `text` |  | FK --> Users(username) |
| `created_at` | `timestamptz` |  |  |
| `expires_at` | `timestamptz` |  | After created_at |
| `revoked_at` | `timestamptz` | Nullable |  |
| `refresh_hash` | `text` | Nullable Unique | Hash of current refresh token |
| `prev_refresh_hash` | `text` | Nullable | Hash of previous refresh token (rotation) |
| `refresh_rotated_at` | `timestamptz` | Nullable |  |

## Table `password_resets`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `token_hash` | `text` | Primary | Single-use reset link |
| `username` | `text` | Unique | FK --> Users(username) |
| `expires_at` | `timestamptz` |  |  |

- Unique username: one active reset link per user

## Table `appointments`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `appointment_id` | `int4` | Primary Identity |  |
| `student_id` | `int4` |  | FK --> Students(student_id) |
| `instructor_id` | `int4` |  | FK --> Instructors(instructor_id) |
| `appointment_date` | `date` |  |  |
| `appointment_time` | `time` |  |  |
| `reason` | `varchar(300)` |  | Length: 1–300 (after trimming whitespace) |
| `status` | `varchar(20)` |  | "pending" / "approved" / "rejected" / "cancelled", default: "pending" |
| `created_at` | `timestamptz` |  |  |

- Requests only; a request is not a confirmed professor booking

## Table `authentication_documents`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `authentication_id` | `int4` | Primary | FK --> Authentications(authentication_id) |
| `content` | `bytea` |  | Max 5 MiB (5,242,880 bytes) |

- Uploaded verification documents are stored in the database for now (private, small files)
- Deleted when the authentication is approved / denied

## Table `enrollment_otps`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `student_id` | `int4` | Primary | FK --> Students(student_id) |
| `email` | `text` |  | .edu email |
| `code_hash` | `text` |  |  |
| `failures` | `int4` |  | 0–3, default: 0 |
| `expires_at` | `timestamptz` |  |  |
| `last_sent` | `timestamptz` |  |  |
| `consumed` | `bool` |  | Default: false |
| `school_id` | `int4` | Nullable | FK --> Schools(school_id) |
| `challenge_id` | `uuid` | Nullable |  |
| `locked_until` | `timestamptz` | Nullable |  |

## Table `captcha_challenges`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `signature` | `text` | Primary |  |
| `action` | `text` |  |  |
| `expires_at` | `timestamptz` |  |  |

## Table `studid_verifications`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `student_id` | `int4` | Primary | FK --> Students(student_id) |
| `verification_id` | `uuid` | Unique |  |
| `secret_token` | `text` |  |  |
| `expires_at` | `timestamptz` |  | Default: 1 hour after creation |
| `school_id` | `int4` | Nullable | FK --> Schools(school_id) |

## Table `student_sso_evidence`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `student_id` | `int4` | Primary | FK --> Students(student_id) |
| `school_id` | `int4` |  | FK --> Schools(school_id) |
| `entity_id` | `text` |  | Identity provider entity ID |
| `identifier` | `text` | Nullable |  |
| `affiliations` | `_text` |  |  |
| `expires_at` | `timestamptz` |  |  |

## Table `verification_flags`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `student_id` | `int4` | Primary | FK --> Students(student_id) |
| `school_id` | `int4` |  | FK --> Schools(school_id) |
| `email` | `text` |  | .edu email |
| `reasons` | `_text` |  | Min 1 item |
| `created_at` | `timestamptz` |  |  |

## Table `chat_conversations`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `conversation_id` | `int8` | Primary Identity |  |
| `school_id` | `int4` |  | FK --> Schools(school_id) |
| `conversation_type` | `text` |  | "direct" / "group" |
| `conversation_name` | `varchar(75)` | Nullable | Required (non-blank) for group conversations |
| `direct_user_1` | `text` | Nullable | FK --> Users(username), NULL for group conversations |
| `direct_user_2` | `text` | Nullable | FK --> Users(username), NULL for group conversations |
| `created_by` | `text` |  | FK --> Users(username) |
| `created_at` | `timestamptz` |  |  |

- Direct conversations require both direct_user_1 and direct_user_2, with direct_user_1 < direct_user_2 (alphabetical order, so each pair has one canonical ordering)
- Unique: school_id + direct_user_1 + direct_user_2
- Separate from groups/memberships

## Table `chat_members`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `conversation_id` | `int8` | Primary | FK --> Chat_conversations(conversation_id) |
| `username` | `text` | Primary | FK --> Users(username) |
| `member_role` | `text` |  | "owner" / "member", default: "member" |
| `joined_at` | `timestamptz` |  |  |

- Only the two declared participants can be members of a direct conversation (enforced by trigger)

## Table `chat_messages`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `message_id` | `int8` | Primary Identity |  |
| `conversation_id` | `int8` |  | FK --> Chat_conversations(conversation_id) |
| `sender_username` | `text` |  | FK --> Users(username) |
| `message_text` | `text` |  | Not blank, max length: 2000 |
| `sent_at` | `timestamptz` |  |  |

## Table `chat_socket_tickets`

### Columns

| Name | Type | Constraints | Notes |
|------|------|-------------|-------|
| `ticket_hash` | `bpchar(64)` | Primary | Lowercase hex (SHA-256 style) hash of the ticket ID |
| `conversation_id` | `int8` |  | FK --> Chat_conversations(conversation_id) |
| `username` | `text` |  | FK --> Users(username) |
| `session_id` | `uuid` |  | Auth session the ticket was issued for |
| `issued_at` | `timestamptz` |  |  |
| `expires_at` | `timestamptz` |  | After issued_at |
| `consumed_at` | `timestamptz` | Nullable | NULL until used |

- Single-use WebSocket connection tickets. Only a hash of the ticket ID is stored, never the original JWT