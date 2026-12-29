**Claude, Codex, and other LLMs/AI: Do NOT edit this document directly. If I ask you to make changes do it in a new document such as `db-revision-001.md`**


# Preliminary Database Design

## References 

See docs/brainstorming/concept.md for more discussion of desired functionality.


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


## Tables

### user_types [SEEDED]

- name
- level
- paid 
- assignable_to_user
  - can this level be assigned to a user? mostly exists for "not_logged_in" which wouldn't make sense to assign to a user


callers should use `level` or `paid` if possible, rather than a specific user type, unless they really need to e.g. distinguish between a paid member and a lifetime member

for the most part, only member types with `paid`==`true` can contribute to the site by participating in forums, posting FOPs, etc.  

seeded data: 

```
id, name, level, paid, assignable_to_user
0, "not_logged_in", false, 0
1, "free_member", false, 10
2, "paid_member", true, 20
3, "lifetime_member", true, 20
4, "site_moderator", true, 30
5, "admin", true, 40
6, "superuser", true, 999
```

### users [AUDITABLE] [SOFT_DELETION]

- handle (varchar, required, unique)
  - friendly name visible to other users
- gender_id (int)
- gender_description (varchar)
  - if the user would like to explain more about their gender identity
- date_of_birth_fuzzed (date)
  - When a `user` is created, randomly choose a `date_of_birth_fuzzed` date that is +/- 365 days of `pii.date_of_birth_actual`. `date_of_birth_fuzzed` will be used to calculate an approximate age shown to other users. (If we showed other users a true age based on `pii.date_of_birth_actual`, observers could determine their actual DOB by noting when their displayed age changes)
- identifies_as_trans (bool)

### user_handles

Users can pay to change their handles. They can switch back to their previously-used handles and back again when desired. A user cannot change their handle to a handle used by another user at any point in time. We cannot rely solely on the `users` audit table because audit information may not be retained indefinitely

When viewing a user's profile, users can see that user's past handles (they're never secret)

If we eventually allow hard deletion of user data, their previous user_handles must still remain in this table so that they can't be re-used by another member (to avoid identity theft)

When searching this table for duplicates when a member is choosing a handle, we should check for unicode lookalikes (probably an app-level thing?)

- handle (varchar)
- user_id (int, foreign key)
- banned (bool, default false)
  - indicates that this handle has been banned by administrators (because of offensive content, etc)

### pii [AUDITABLE]

This table is `has_one` with users. We store this data in a separate table for human readability purposes so that it's clear when PII (personally identifying info) is being accessed, so that it's not accidentally exposed.

Table name should be `pii` not `piis`

- user_id (foreign key, primary key)
- date_of_birth_actual (date) 
- first_name
- last_name

### genders [LOOKUP TABLE]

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

### locations

When we ascertain a new location for a user, whether through autolocation or direct user input, upsert it to this table. 

The most recent user-supplied or user-confirmed location is assumed to be the user

- location_source_id
- latitude (decimal)
- longitude (decimal)
- user_supplied_text (varchar, nullable)
  - if location_source_id==2 ("user_supplied") this is the text the user entered
- user_confirmed (bool, nullable)
  - if location_source_id==1 ("auto_geolocated") a value of `true` means the user has manually confirmed the suggested location

### location_sources [LOOKUP TABLE]

- description

[SEEDED] values are

```
id, description
1, "auto_geolocated"
2, "user_supplied"
```

"user_supplied" is a location the user manually entered

"auto_geolocated" is a location obtained via IP address lookup or other


### permission_levels [LOOKUP TABLE]

- description (varchar)
- description_self (varchar)
- description_others (varchar, nullable)

[SEEDED] values:

```
id, description, description_self, description_others
0, "public", "Public", null
5, "public_human", "Public (Human)", null
10, "logged_in_members", "All community members", null
20, "paid_members", "All active community supporters", null
30, "following", "Only members I follow", "Only members they follow"
40, "private", "Private, except people I choose", "Private"
```

public_human excludes search engines, agents, etc (users should know that this is best-effort, not a guarantee)

### permission_items [LOOKUP TABLE]

- description_display_self (varchar, not null)
  - label used when managing own data
- description_display_others (varchar, nullable)
  - label used when viewing others' data
  - if null, fallback to `description_display_self`

We should populate this during initial user account creation
  
[SEEDED] values:

```
id, description, description_display_self, description_display_others, description_display_self_long, default_permission_level_id, minimum_permission_level_id
1, "age_approximate", "Approximate age", null, null, 5, null
2, "identifies_as_trans", "Trans?", null, null, 5, null
3, "gender", "Gender", null, null, 5, null
4, "interests", "Things I enjoy", "Things they enjoy", null, 5, null
5, "interests_nsfw", "Things I enjoy (NSFW)", "Things they enjoy (NSFW)", null, 20, 10
6, "fops", "Friends-Only Pictures (FOPs)", null, "Only paid members can view FOPs, 30, 20
7, "location_city", "Your city/town", "Their city/town", 5, null
8, "location_state", "Your state/province/prefecture", "Their state/province/prefecture", 5, null
9, "location_country", "Your country", "Their country", 5, null
10, "location_nearest_big_city", "Your nearest big city", "Their nearest big city", 5, null
11, "location_region", "Your region", "Their region", 5, null
12, "age_range", "Your age range", "Their age range", "Vague age description such as '20s' or 'Somewhere around 40'", 5, null
13, "profile_quips_sfw", "Profile quips", null, null, 20, 20
14, "profile_quips_flirty", "Profile quips (flirty)", null, null, 20, 20
15, "profile_quips_nsfw", "Profile quips (NSFW)", null, null, 20, 20
16, "reactions_nsfw", "Recieve NSFW reactions", null, null, 20, 20
```

The concept behind the "location_*" items is to respect user privacy, allowing them to disclose location to other users with the level of transparency desired. Some may want to share their city/town; others may want to keep it vague like "Northeast USA"
"location_nearest_big_city" 

"location_nearest_big_city" is the nearest city within X miles with a population of at least Y (values to be determined later)

`minimum_permission_level_id` - users cannot lower the permission level below this for the given item. example: FOPs can't be shared with anything less than a paid member

### regions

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

### spiciness_levels [SEEDED] [LOOKUP]

```
id, description
0, "SFW"
10, "Flirty"
20, "NSFW"
```

### permission_overrides [AUDITABLE]

Represents a permission override for a specific user. For example, I might want my FOPs private except for members I specifically tag.

If I'm viewing information for a user who has overridden their privacy settings just for me, we should tell the viewer that in the UI (so they feel special)

- permission_item_id (int, not null)
- user_id (int, not null)
- other_user_id (int, not null)


### relationship_types [LOOKUP]

[SEEDED] values

```
id, description
1, "Friends"
2, "Dating/Whatever"
```

### relationships_sought [AUDITABLE]

- user_id
- relationship_type_id (int, foreign key)
- permission_level_id (int, foreign key)
- user_note (varchar, nullable)
  - User's own elaboration
- gender_id (int, nullable)
  - `null` is the default means they're open to this relationship with all genders

### interests [LOOKUP] [SEEDED]

Represent predefined user interests

- description (varchar)
- nsfw (bool, default false)
- active (bool, default true)
  - admins might "retire" old activities by setting active to false so we don't break referential integrity

[SEEDED] data:

```
id, description, spiciness_level
1, "Gaming", 0
2, "Playing sports", 0
3, "Reading", 0
4, "Bukakke", 20
5, "Banging Ralph's Mom", 20
6, "Rough sex", 20
7, "S&M", 20
```

(This is expected to expand greatly)

### user_interests [AUDITABLE]

- user_id (not null, FK)
- interest_id (nullable)
  - must be null if description is present
- description (varchar, nullable)
  - represents user-entered interest description
  - must be null if interest_id is present
- user_note (varchar, nullable)
  - A user might want to elaborate 
  - Example: they picked "Gaming" as an interest, and would like to say what kind of games"
- permission_level
  
Constraint: Exactly one of (interest_id, description) MUST be present. 

### images

Images can belong to multiple entities. 

(???) should include metadata provided by rails image upload??? what are they???

- parent_type
  - class name of thing it belongs to
- parent_id
  - id of thing it belongs to
- is_fop (boolean)
  - only used if it belongs to user
- caption (varchar, nullable)
  - user-entered caption
  - not used for forum posts

### reaction_defaults

```
id, reaction, spiciness_level_id
1, "👍", 0
2, "❤️", 0
3, "🤓", 0
4, "🔥", 0
4, "🍆", 20
5, "💦", 20
```

### reactions

Users can react to posts, photos, etc

UI will encourage them to use the reactions in `reaction_defaults` but they can use any emoji they like (sort of like Slack, but only one reaction per user per item)

- user_id
- reactable_type
  - type of thing they're reacting to
- reactable_id
  - id of thing they're reacting to
- reaction (varchar)
- indexes
  - (user_id, reactable_type, reactable_id) (unique)

### profile_quip_types [SEEDED] [LOOKUP]

Canned comments you can leave on somebody's profile. Because people are shy and/or lazy (sometimes) so we provide defaults

```
id, description, spiciness_level_id
1, "You're cool", 0
2, "You're a cutie", 10
3, "Hold me in your strong arms. Call me 'cupcake.'", 10
4, "Let's bone. Immediately.", 20
```

### profile_quips

- user_id_from (int, FK on users)
- user_id_to (int, FK on users)
- profile_quip_type_id

### forums_default [SEEDED]

on app creation, these are the default forums

```
id, description, spiciness_level_id
```

### forums [AUDITABLE]

- name (varchar)
- description (varchar)
- active (bool)
- read_only (bool)
- spiciness_level_id (int, FK)
- forum_rules (array[varchar], default=[])
  - An array of rules created by the moderator(s) of the forum
- display_order (int, nullable)
  - can only be set by powerusers or higher
  - items with explicit display_order will be sorted by items with null display_order
- user_profile_id (int, FK on users, nullable)
  - A user can have public posts/discussions on their profile. We treat it as a special type of forum.
  - if `user_profile_id==nil` then it's a regular forum that doesn't belong to a specific user profile
- indexes
  - name (unique)
  - user_profile_id (unique)
- minimum_viewing_permission_level_id
  - minimum permission needed to view posts
- minimum_posting_permission_level_id
  - minimum permission needed to make posts
- images (varchar)
  - one of "none", "allowed", or "required" (for a 4chan style image forum)

### forum_names 

A history table of previous forum names, so we can ensure uniqueness over time. Audit table won't suffice because it won't have infinite retention (???)

- forum_id (int, FK on forums)
- name (varchar)
- user_id (int, FK on users)

### forum_moderators [SOFT DELETEABLE]

Forums can have multiple moderators

- user_id (int)
- forum_id (int)
- user_id_created_by (int)
- user_id_updated_by (int)

### forum_post [AUDITABLE] [SOFT DELETABLE]

- forum_id
- parent_forum_post_id (int, nullable, FK on forum_post)
  - id of the post being replied to. if `null` it's a top level post in the forum
- message (varchar)
- pinned (bool, default false)
  - denotes that the message has been pinned to the top of the forum
- moderator_announcement (bool, default false)
  - if `true` denotes that a message represents a mod announcement
  - a mod may also wish to simply post normally/socially, not in the act of making an official announcement, and so in that case `moderator_announcement` would be false (like "distinguished" mod posts on reddit)


### linked_items

Users can reference forums, users, and perhaps other entities in the future.

Use cases:
- A forum post can mention other forum(s) with `#foo` syntax where "foo" is the forum name
- A forum post can mention user(s) with `@foo` syntax where "foo" is a username
- (Future planned feature) users might be automatically tagged in a photo 
- A user would like to see all the places they've been mentioned

- object_id_from (int, polymorphic)
- object_type_from (varchar, polymorphic)
- object_type_to (int, polymorphic)
- object_type_to (varchar, polymorphic)

For example, if forum_post 123 mentions user 456 and forum 789 we'd create the following rows:

```
object_id_from, object_type_from, object_type_to, object_type_to
123, forum_post, 456, user
123, forum_post, 789, forum
```

the app is responsible for parsing content at save time and populating this table (or removing links that no longer exist, such as if a user edits a forum post to remove a link to another forum)

### moderation_action_types [SEEDED]

- description (varchar)
  - human readable label
- minimum_user_type_id
  - (???) there are special cases here; ex: a user can act as moderator of their own profile forum 
- note_required (bool)
  - whether the person performing this action must submit note explaining it
- allowed_object_types (array[varchar])
  - types of objects this action can apply to
  - if null, can apply to all moderatable objects
- reasons (array[varchar])
  - if populated, the user performing this action can select one or more of the items in `reasons` via checkboxes to explain their action
- minimum_reason_count (int, nullable)
  - if `reasons` and `minimum_reason_count` are populated, user must choose at least that many reasons
- reasons_show_other (bool)
  - if `reasons` is populated and `reasons_show_other` is true, show an "Other (Explain)" option in addition to the other `reasons`
  
```
id, description, minimum_user_type_id, note_required, allowed_object_types, reasons, reasons_show_other
1, "Flag for moderator review", 10, true, [], ["Inappropriate", "Abusive", "CSAM"], true
2, "Moderator note", 30, true, [], [], false
100, "Moderator removal", 30, false, [], ["Inappropriate", "Abusive", "CSAM", "AI Slop", "Spam"], true
101, "Moderator unremoval", 30, false, [], [], false
200, "Moderator lock", 30, false, [], ["Inappropriate", "Abusive", "CSAM", "Flame War", "Spam"], true
201, "Moderator unlock", 30, false, [], [], false
300, "Temp ban", 40, true, ["user", "forum"], [], false
301, "Permaban", 40, true, ["user", "forum"], [], false
302, "Unban", 40, true, ["user", "forum"], [], false
400, "User picture approval", 30, false, ["picture"], [], false
401, "User picture denied", 30, false, ["picture"], ["NSFW pics belong in FOPs", "Not a real photo", "Suspected AI"]
```


### moderation_actions

Use cases:
- Moderators (or higher) can leave discussion notes or perform actions on a particular thread, post, user profile, picture, etc
- Users can flag items (threads, posts, etc) for moderator review

- object_id (int, polymorphic)
- object_type (int, polymorphic)
- note (varchar, nullable)
  - optional human readable note explaining the action
-
