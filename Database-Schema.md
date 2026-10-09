[ERD for sca_database_v0.4.0.sql](https://github.com/user-attachments/assets/8deaddff-764c-4c56-9b7c-16cee78e4534)

---

## Table `schools`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `school_id` | `int4` | Primary Identity |
| `school_name` | `text` |  Unique |
| `location_id` | `int4` |  Nullable |

## Table `users`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `username` | `text` | Primary |
| `account_type` | `text` |  Nullable |
| `hashed_password` | `text` |  |
| `created_timestamp` | `timestamptz` |  Nullable |
| `deleted_timestamp` | `timestamptz` |  Nullable |

## Table `departments`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `department_id` | `int4` | Primary Identity |
| `school_id` | `int4` |  Nullable |
| `department_name` | `text` |  Nullable |
| `department_code` | `text` |  Nullable |

## Table `locations`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `location_id` | `int4` | Primary Identity |
| `open_hours` | `jsonb` |  Nullable |
| `address_street` | `text` |  Nullable |
| `address_room` | `text` |  Nullable |
| `city` | `text` |  Nullable |
| `state_code` | `bpchar` |  Nullable |
| `zipcode` | `varchar` |  Nullable |
| `location_notes` | `text` |  Nullable |
| `location_status` | `text` |  Nullable |
| `on_campus` | `bool` |  |
| `school_id` | `int4` |  Nullable |
| `department_id` | `int4` |  Nullable |

## Table `events`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `event_id` | `int4` | Primary Identity |
| `event_name` | `text` |  |
| `event_time` | `tstzmultirange` |  Nullable |
| `time_recurring` | `jsonb` |  Nullable |
| `event_location` | `int4` |  Nullable |
| `event_description` | `text` |  Nullable |
| `event_creator` | `text` |  Nullable |
| `event_tags` | `_text` |  Nullable |
| `event_department` | `int4` |  Nullable |
| `only_students` | `bool` |  Nullable |
| `event_images` | `_text` |  Nullable |
| `public_cost` | `numeric` |  Nullable |
| `student_cost` | `numeric` |  Nullable |
| `event_org` | `text` |  Nullable |
| `event_source` | `text` |  Nullable |
| `source_id` | `text` |  Nullable |
| `source_url` | `text` |  Nullable |
| `event_cost` | `text` |  Nullable |
| `event_location_text` | `text` |  Nullable |

## Table `dining`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `dining_id` | `int4` | Primary Identity |
| `dining_name` | `text` |  |
| `location_id` | `int4` |  Nullable |
| `cuisine` | `_text` |  Nullable |
| `reservations` | `bool` |  Nullable |
| `event_status` | `bool` |  Nullable |

## Table `courses`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `course_id` | `int4` | Primary Identity |
| `course_code` | `varchar` |  |
| `department_id` | `int4` |  |
| `course_number` | `varchar` |  |
| `course_name` | `text` |  |
| `course_description` | `text` |  Nullable |
| `course_credits` | `float4` |  |

## Table `sessions`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `session_id` | `int4` | Primary Identity |
| `school_id` | `int4` |  |
| `session_name` | `text` |  |
| `academic_year` | `int2` |  |
| `session_start` | `date` |  |
| `session_end` | `date` |  |

## Table `instructors`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `instructor_id` | `int4` | Primary Identity |
| `instructor_fname` | `text` |  |
| `instructor_lnames` | `text` |  |
| `instructor_department` | `int4` |  |
| `instructor_email` | `text` |  Unique |
| `instructor_office` | `int4` |  Nullable |
| `instructor_hours` | `jsonb` |  Nullable |

## Table `offerings`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `offering_id` | `int4` | Primary Identity |
| `course_crn` | `varchar` |  Nullable |
| `course_id` | `int4` |  |
| `school_id` | `int4` |  |
| `location_id` | `int4` |  Nullable |
| `class_timings` | `jsonb` |  Nullable |
| `offering_session` | `int4` |  |
| `primary_instructor` | `int4` |  Nullable |
| `secondary_instructor` | `int4` |  Nullable |

## Table `students`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `student_id` | `int4` | Primary Identity |
| `username` | `text` |  Unique |
| `first_name` | `text` |  |
| `last_names` | `text` |  |
| `dob` | `date` |  |
| `email` | `text` |  Unique |
| `edu_email` | `text` |  Nullable Unique |
| `zipcode` | `varchar` |  Nullable |
| `latitude_approx` | `float4` |  Nullable |
| `longitude_approx` | `float4` |  Nullable |
| `account_status` | `text` |  |
| `created_at` | `timestamptz` |  Nullable |
| `interests` | `_text` |  Nullable |
| `likes_free_text` | `text` |  Nullable |
| `dislikes` | `_text` |  Nullable |
| `account_denied` | `int4` |  Nullable |
| `deleted_timestamp` | `timestamptz` |  Nullable |

## Table `enrolments`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `enrolment_id` | `int4` | Primary Identity |
| `student_id` | `int4` |  |
| `school_id` | `int4` |  |
| `majors` | `_text` |  Nullable |
| `minors` | `_text` |  Nullable |
| `is_primary` | `bool` |  |
| `degree_seeking` | `bool` |  |
| `first_semester` | `int4` |  Nullable |
| `last_semester` | `int4` |  Nullable |

## Table `deadlines`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `deadline_id` | `int4` | Primary Identity |
| `student_id` | `int4` |  Nullable |
| `deadline_action` | `text` |  |
| `deadline_datetime` | `timestamptz` |  |
| `deadline_description` | `text` |  Nullable |

## Table `reviews_generic`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `review_id` | `int4` | Primary Identity |
| `student_id` | `int4` |  |
| `school_id` | `int4` |  |
| `rating` | `numeric` |  |
| `review_tags` | `_text` |  Nullable |
| `review_title` | `text` |  |
| `review_comment` | `text` |  |
| `upvote_count` | `int4` |  |
| `downvote_count` | `int4` |  |
| `anonymous` | `bool` |  |
| `anonymous_username` | `text` |  Nullable |
| `submitted` | `timestamptz` |  |
| `attachments` | `_text` |  Nullable |
| `deleted_timestamp` | `timestamptz` |  Nullable |

## Table `review_replies`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `reply_id` | `int4` | Primary Identity |
| `review_id` | `int4` |  |
| `parent_id` | `int4` |  Nullable |
| `replier_id` | `int4` |  |
| `anonymous_reply` | `bool` |  |
| `anonymous_username` | `text` |  Nullable |
| `reply_content` | `text` |  |
| `reply_attachments` | `_text` |  Nullable |
| `upvote_count` | `int4` |  |
| `downvote_count` | `int4` |  |
| `reply_time` | `timestamptz` |  |

## Table `review_votes`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `vote_id` | `int4` | Primary Identity |
| `review_id` | `int4` |  Nullable |
| `reply_id` | `int4` |  Nullable |
| `voter_id` | `int4` |  |
| `is_upvote` | `bool` |  |
| `vote_time` | `timestamptz` |  |

## Table `reviews_educational`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `review_id` | `int4` | Primary |
| `student_id` | `int4` |  |
| `offering_id` | `int4` |  Nullable |
| `instructor_id` | `int4` |  Nullable |
| `department_id` | `int4` |  Nullable |
| `class_method` | `text` |  Nullable |
| `student_tips` | `text` |  Nullable |

## Table `reviews_dining`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `review_id` | `int4` | Primary |
| `dining_id` | `int4` |  |
| `ordered_items` | `_text` |  |
| `diner_count` | `int4` |  Nullable |
| `spent_range` | `int4range` |  |
| `order_method` | `text` |  |
| `cleanliness_rating` | `numeric` |  Nullable |
| `service_rating` | `numeric` |  Nullable |
| `spiciness_rating` | `numeric` |  Nullable |
| `recommended_food` | `_text` |  Nullable |
| `avoid_food` | `_text` |  Nullable |
| `accommodates_diets` | `_text` |  Nullable |
| `drive_through` | `bool` |  Nullable |
| `quick_service` | `bool` |  Nullable |
| `recommend_couples` | `bool` |  Nullable |
| `recommend_groups` | `bool` |  Nullable |

## Table `dining_items`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `item_id` | `int4` | Primary Identity |
| `dining_id` | `int4` |  |
| `item_name` | `text` |  |
| `item_price` | `numeric` |  |
| `item_calories` | `int4` |  Nullable |
| `item_ingredients` | `_text` |  Nullable |
| `dietary_tags` | `_text` |  Nullable |
| `entered_by` | `text` |  Nullable |

## Table `reviews_resources`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `review_id` | `int4` | Primary |
| `resource_type` | `text` |  |
| `campus_staff` | `_text` |  Nullable |

## Table `authentications`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `authentication_id` | `int4` | Primary Identity |
| `student_id` | `int4` |  |
| `status` | `text` |  |
| `documents` | `_text` |  Nullable |
| `admin_message` | `text` |  Nullable |
| `submitted_time` | `timestamptz` |  |
| `reviewed_time` | `timestamptz` |  Nullable |
| `last_resend` | `timestamptz` |  Nullable |
| `resend_count` | `int4` |  Nullable |

## Table `notifications`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `notification_id` | `int4` | Primary Identity |
| `username` | `text` |  |
| `notification_title` | `text` |  |
| `notification_message` | `text` |  Nullable |
| `sent_time` | `timestamptz` |  |
| `read_time` | `timestamptz` |  Nullable |

## Table `groups`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `group_id` | `int4` | Primary Identity |
| `group_name` | `text` |  |
| `group_description` | `text` |  Nullable |
| `group_owner` | `text` |  Nullable |
| `is_verified` | `bool` |  Nullable |
| `created_at` | `date` |  Nullable |
| `school_id` | `int4` |  Nullable |
| `department_id` | `int4` |  Nullable |
| `group_type` | `text` |  |
| `group_contact` | `jsonb` |  Nullable |
| `group_links` | `jsonb` |  Nullable |
| `source` | `text` |  Nullable |
| `source_id` | `text` |  Nullable |

## Table `memberships`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `username` | `text` | Primary |
| `group_id` | `int4` | Primary |
| `roles` | `_text` |  Nullable |
| `membership_start` | `timestamptz` |  |
| `membership_end` | `timestamptz` |  Nullable |
| `membership_status` | `text` |  |
| `documents` | `_text` |  Nullable |

## Table `registrations`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `student_id` | `int4` | Primary |
| `offering_id` | `int4` | Primary |
| `study_group` | `bool` |  Nullable |
| `auditing` | `bool` |  Nullable |

## Table `event_responses`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `response_id` | `int4` | Primary Identity |
| `username` | `text` |  |
| `event_id` | `int4` |  |
| `response_time` | `timestamptz` |  |
| `user_action` | `text` |  |

## Table `scraped_information`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `chunk_id` | `int4` | Primary Identity |
| `source_urls` | `_text` |  |
| `content` | `text` |  |
| `embedding` | `vector` |  Nullable |
| `information_title` | `text` |  Nullable |
| `content_hash` | `text` |  Nullable |
| `scraped_timestamp` | `timestamptz` |  Nullable |

## Table `event_embeddings`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `event_id` | `int4` | Primary |
| `embedding` | `vector` |  |
| `embed_text_hash` | `text` |  |
| `model_name` | `text` |  |
| `embedded_at` | `timestamptz` |  Nullable |

## Table `attendance`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `student_id` | `int4` | Primary |
| `offering_id` | `int4` | Primary |
| `attendance_date` | `date` | Primary |
| `student_present` | `bool` |  |

