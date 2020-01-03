Users

| column name| data type| details|
| ---------- |----------| -------|
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| name | string | not null |
| lat | float | |
| long | float | |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |


Groups

| column name| data type| details|
| ---------- |----------| -------|
| id | integer | not null, primary key |
| name | string | not null, indexed, unique |
| description | text | not null, indexed, min length: 50|
| lat | float | not null, indexed |
| long | float | not null, indexed |
| category_id | integer | not null, foreign key, indexed |
| image_url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* category_id references Categories

Categories

| column name| data type| details|
| ---------- |----------| -------|
| id | integer | not null, primary key |
| type | string | not null, indexed, unique|
| created_at | datetime | not null |
| updated_at | datetime | not null |

Memberships (groups/users joins)

| column name| data type| details|
| ---------- |----------| -------|
| id | integer | not null, primary key |
| group_id | integer | not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |
| member_type_id | integer | indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* Group and Users have many to many association through this table
* member_type_id is a foreign key for Member Types which will include organizers, admins, etc

Member Types

| column name| data type| details|
| ---------- |----------| -------|
| id | integer | primary key, not null |
| title | string | not null, unique|
| created_at | datetime | not null |
| updated_at | datetime | not null |
* Organizer, admin, normal member

Events

| column name| data type| details|
| ---------- |----------| -------|
| id | integer | not null, primary key|
| group_id | integer | not null, indexed, foreign key|
| title | string | not null, indexed, unique |
| description | text | not null, indexed, min length: 50 |
| max_attendance | integer | |
| recurring_event_id | integer | not null , foreign_key, indexed|
| start_time | datetime | not null |
| end_time | datetime | not null |
| address | string | not null |
| lat | float | not null, indexed |
| long | float | not null, indexed |
| category_id | integer | not null, foreign key, indexed |
| image_url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* group_id is a foreign key for Groups
* category_id references Categories



Recurring Events Type

| column name| data type| details|
| ---------- |----------| -------|
| id | integer | not null, primary key |
| type | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

RSVPs (event/users joins table)

| column name| data type| details|
| ---------- |----------| -------|
| id | integer | not null, primary key |
| event_id | integer | not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |
| is_organizer | boolean | not null, indexed |
| is_attendee | boolean | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* Event and Users have many to many association through this table
* user_id is a foreign key for user
* event_id is a foreign key for event