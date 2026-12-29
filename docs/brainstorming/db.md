# Preliminary Database Design

All tables have the following, unless otherwise stated:

- id (autoincrement, primary key)
- created_at (timestamp, not null)
- updated_at (timestamp, nullable)
- deleted_at (timestamp, nullable) # for soft deletes



- users
  - 
- pii # this table is 1:1 with users, but is in another table so that it's explicit when referencing pii
  - date_of_birth
