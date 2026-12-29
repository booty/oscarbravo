# Preliminary Database Design


## Conventions

- All tables have the following, unless otherwise stated:
  - id (autoincrement, primary key)
  - created_at (timestamp, not null)
  - updated_at (timestamp, nullable)
  - deleted_at (timestamp, nullable) # for soft deletes
- Naming conventions:
  - `*_id` - Per ActiveRecord conventions, `foo_id` represents a foreign key on table `foos`
  - `*_self` - typically refers to a human-readable label seen when managing one's own information
  - `*_others` - typically refers to a human_readable label seen when viewing anothers information
    - when e.g. `foo_self` and `foo_others` are present, and `foo_others` is null, fall back to `foo_self`
- All fields are NOT NULLABLE unless otherwise noted
- [SEEDED] denotes tables that need to be initially seeded for the app to function
- [LOOKUP TABLE] 
  - denotes a table with a limited set of lookup values
  - `id` is the primary key but is not autoincrement. 
  - should not receive a corresponding ActiveRecord model (???) 
- [SOFT_DELETION] 
  - table has a `deleted_at` (timestamp, nullable, default `null`) column representing the time at which the record was soft deleted
- [AUDITABLE]
  - table should store a change history via `paper_trail` or other gem we choose
- [REACTABLE]
  - other users can submit reactions to this (for example, they can "like" it)
- (???)
  - Everything in this document is up for discussion, but items marked (???) particularly need discussion
- Indexes
  - All foreign keys should be indexed
  - For other indexes, we'll wait until we discover common query patterns

## users [AUDITABLE] [SOFT_DELETION]

- handle (varchar, required, unique)
  - friendly name visible to other users
- gender_id (int)
- gender_description (varchar)
  - if the user would like to explain more about their gender identity
- date_of_birth_fuzzed (date)
  - When a `user` is created, randomly choose a `date_of_birth_fuzzed` date that is +/- 365 days of `pii.date_of_birth_actual`. `date_of_birth_fuzzed` will be used to calculate an approximate age shown to other users. (If we showed other users a true age based on `pii.date_of_birth_actual`, observers could determine their actual DOB by noting when their displayed age changes)
- identifies_as_trans (bool)

## user_handles

Users can pay to change their handles. They can switch back to their previously-used handles and back again when desired. A user cannot change their handle to a handle used by another user at any point in time. We cannot rely solely on the `users` audit table because audit information may not be retained indefinitely

When viewing a user's profile, users can see that user's past handles (they're never secret)

If we eventually allow hard deletion of user data, their previous user_handles must still remain in this table so that they can't be re-used by another member (to avoid identity theft)

When searching this table for duplicates when a member is choosing a handle, we should check for unicode lookalikes (probably an app-level thing?)

- handle (varchar)
- user_id (int, foreign key)
- banned (bool, default false)
  - indicates that this handle has been banned by administrators (because of offensive content, etc)

## pii [AUDITABLE]

This table is `has_one` with users. We store this data in a separate table for human readability purposes so that it's clear when PII (personally identifying info) is being accessed, so that it's not accidentally exposed.

Table name should be `pii` not `piis`

- user_id (foreign key, primary key)
- date_of_birth_actual (date) 
- first_name
- last_name

## genders [LOOKUP TABLE]

- description
- description_display

[SEEDED] values are:

```
id, description, description_display
1, "male", "Male"
2, "female", "Female"
3, "agender", "Naaah / I dunno / Fluid"
4, "self_described", "Let me tell you about it..."
```

In the UI, we should let users know that this representation is evolving and we welcome their feedback!

## locations

When we ascertain a new location for a user, whether through autolocation or direct user input, upsert it to this table. 

The most recent user-supplied or user-confirmed location is assumed to be the user

- location_source_id
- latitude (decimal)
- longitude (decimal)
- user_supplied_text (varchar, nullable)
  - if location_source_id==2 ("user_supplied") this is the text the user entered
- user_confirmed (bool, nullable)
  - if location_source_id==1 ("auto_geolocated") a value of `true` means the user has manually confirmed the suggested location

## location_sources [LOOKUP TABLE]

- description

[SEEDED] values are

```
id, description
1, "auto_geolocated"
2, "user_supplied"
```

"user_supplied" is a location the user manually entered

"auto_geolocated" is a location obtained via IP address lookup or other


## permission_levels [LOOKUP TABLE]

- description (varchar)
- description_self (varchar)
- description_others (varchar, nullable)

[SEEDED] values:

```
id, description, description_self, description_others
1, "public", "Public", null
2, "logged_in_members", "All community members", null
3, "paid_members", "All active community supporters", null
4, "following", "Only members I follow", "Only members they follow"
5, "private", "Private, except people I choose", "Private"
```

## permission_items [LOOKUP TABLE]

- description_display_self (varchar, not null)
  - label used when managing own data
- description_display_others (varchar, nullable)
  - label used when viewing others' data
  - if null, fallback to `description_display_self`

We should populate this during initial user account creation
  
[SEEDED] values:

```
id, description, description_display_self, description_display_others, description_display_self_long, default_permission_level_id
1, "age_approximate", "Approximate age", null, null, 1
2, "identifies_as_trans", "Trans?", null, null, 1
3, "gender", "Gender", null, null, 1
4, "enjoys", "Things I enjoy", "Things they enjoy", null, 1
5, "enjoys_nsfw", "Things I enjoy", "Things they enjoy", null, 3
6, "fops", "Friends-Only Pictures (FOPs)", null, null, 4
7, "location_city", "Your city/town", "Their city/town", 1
8, "location_state", "Your state/province/prefecture", "Their state/province/prefecture", 1
9, "location_country", "Your country", "Their country", 1
10, "location_nearest_big_city", "Your nearest big city", "Their nearest big city", 1
11, "location_region", "Your region", "Their region", 1
12, "age_range", "Your age range", "Their age range", "Vague age description such as '20s' or 'Somewhere around 40'", 1
```

The concept behind the "location_*" items is to respect user privacy, allowing them to disclose location to other users with the level of transparency desired. Some may want to share their city/town; others may want to keep it vague like "Northeast USA"
"location_nearest_big_city" 

"location_nearest_big_city" is the nearest city within X miles with a population of at least Y (values to be determined later)

## regions

[LOOKUP TABLE]

- description (varchar, not null)
- description_long (varchar, nullable)
  - if `null`, fall back to `description` 

[SEEDED] values

```
id, description, description_long
1, "NE USA", "Northeast USA"
2, "SE USA", "Southeast USA"
3, "NW USA", "Northwest USA"
4, "SW USA", "Southwest USA"
```

## permission_overrides [AUDITABLE]

Represents a permission override for a specific user. For example, I might want my FOPs private except for members I specifically tag.

If I'm viewing information for a user who has overridden their privacy settings just for me, we should tell the viewer that in the UI (so they feel special)

- permission_item_id (int, not null)
- user_id (int, not null)
- other_user_id (int, not null)


## relationship_types [LOOKUP]

[SEEDED] values

```
id, description
1, "Friends"
2, "Dating/Whatever"
```

## relationships_sought [AUDITABLE]

- user_id
- relationship_type_id (int, foreign key)
- permission_level_id (int, foreign key)
- user_note (varchar, nullable)
  - User's own elaboration
- gender_id (int, nullable)
  - `null` is the default means they're open to this relationship with all genders

##
