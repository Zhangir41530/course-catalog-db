# course-catalog-db

PostgreSQL schema for the course catalog (Lab 6, “Advanced Web Technologies”).

## How to run

PostgreSQL 16 or newer is required. Once, as the `postgres` superuser:

    CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
    CREATE DATABASE course_catalog OWNER catalog_app;

Then, from the project folder (it stops at the first error):

    psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f schema.sql
    psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
    psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f queries.sql

The password `change-me` is for teaching; real projects keep passwords out of git.

## Schema

    erDiagram
        COURSES ||--o{ ENROLLMENTS : "course enrollments"
        STUDENTS ||--o{ ENROLLMENTS : "student enrollments"
        COURSES {
            text id PK "course slug"
            text title
            text description
            integer credits
            boolean is_elective
            integer likes
        }
        STUDENTS {
            bigint id PK
            text name
            text email UK
        }
        ENROLLMENTS {
            bigint id PK
            text course_id FK
            bigint student_id FK
            timestamptz enrolled_at
        }

The schema consists of three tables: `courses`, `students`, and `enrollments`. `enrollments` acts as an associative junction table implementing a many-to-many relationship between `courses` and `students` via two one-to-many relationships (`courses` to `enrollments` and `students` to `enrollments`).

## Design decisions

- **`courses.id` (`text` slug) vs `students.id` (`bigint` identity):** Human-readable slugs like `modern-frontend` make course URLs clean and self-descriptive without extra lookups, and course identifiers rarely change. Students need an auto-incrementing surrogate `bigint` key because names and emails can change, while integer IDs are compact and fast to join.
- **`ON DELETE RESTRICT` on `enrollments.course_id` vs `ON DELETE CASCADE` on `enrollments.student_id`:** Deleting a course that still has active student enrollments is blocked (`RESTRICT`) to prevent accidental loss of academic records. Deleting a student record automatically cleans up their dependent enrollment entries (`CASCADE`).
- **`timestamptz` vs `timestamp` and `text` vs `varchar(n)`:** `timestamptz` stores timestamps in UTC and converts them to the client session's time zone, avoiding timezone and DST ambiguity. In PostgreSQL, `text` and `varchar(n)` share the exact same internal storage, so `text` avoids arbitrary length truncation while domain limits are enforced via `CHECK` constraints.

## Constraint violation log

Commands were run with `\set VERBOSITY verbose`.

| # | What we violate | SQLSTATE | Constraint | API response |
|---|-----------------|----------|------------|--------------|
| 1 | NULL in courses.title | 23502 | NOT NULL on column `title` (`COLUMN NAME: title`) | `422` (or `500` if Pydantic failed to reject empty input) |
| 2 | courses.credits = 0 | 23514 | `courses_credits_check` | `422` |
| 3 | courses.likes = -1 | 23514 | `courses_likes_check` | `500` (likes are incremented server-side with `likes + 1`, so negative values indicate an internal bug) |
| 4 | a one-letter student name | 23514 | `students_name_check` | `422` |
| 5 | a duplicate student email | 23505 | `students_email_key` | `409 Conflict` |
| 6 | a duplicate course id | 23505 | `courses_pkey` | `409 Conflict` |
| 7 | a repeated enrollment in a course | 23505 | `enrollments_course_id_student_id_key` | `409 Conflict` |
| 8 | enrolling in a nonexistent course | 23503 | `enrollments_course_id_fkey` | `404` (course not found) |
| 9 | enrolling a nonexistent student | 23503 | `enrollments_student_id_fkey` | `404` (student not found) |
| 10 | deleting a course that has enrollments | 23503 | `enrollments_course_id_fkey` | `409 Conflict` (course with enrollments cannot be deleted) |
| 11 | deleting a student (cascade) | — (no error) | `enrollments_student_id_fkey` (`ON DELETE CASCADE`) | No error: deleting Daniyar cascaded to his 3 enrollments (`6` -> `3`), and `ROLLBACK` restored all `6` |

**Why check constraints in the database if Pydantic already validates them in code?** Direct SQL sessions, administrative scripts, migrations, or other services can write to PostgreSQL bypassing the FastAPI layer. Database constraints guarantee data integrity as a final line of defense regardless of how data enters the tables.

## Index: EXPLAIN before and after

Query: `SELECT * FROM enrollments WHERE student_id = 777;`
Database `idx_demo`: 500 courses, 20,000 students, 50,000 enrollments.

| | Before the index | After the index |
|---|------------------|-----------------|
| Access method | `Seq Scan` | `Bitmap Heap Scan` / `Bitmap Index Scan` (`enrollments_student_id_idx`) |
| cost | `0.00..1042.00` | `4.31..15.59` |
| Rows Removed by Filter | `49997` | `0` |
| Execution Time | `3.284 ms` | `0.063 ms` |

    -- Before index
    Seq Scan on enrollments  (cost=0.00..1042.00 rows=3 width=34)
      Filter: (student_id = 777)

    -- After index
    Bitmap Heap Scan on enrollments  (cost=4.31..15.59 rows=3 width=34)
      Recheck Cond: (student_id = 777)
      ->  Bitmap Index Scan on enrollments_student_id_idx  (cost=0.00..4.31 rows=3 width=0)
            Index Cond: (student_id = 777)

Answers to the questions:

1. **Why didn't PostgreSQL create an index on `enrollments.student_id`, although there are indexes on `email` and `course_id`?** PostgreSQL automatically creates indexes for `PRIMARY KEY` and `UNIQUE` constraints (`students_email_key` and the composite unique index `enrollments_course_id_student_id_key`), but never for `FOREIGN KEY` columns automatically. A composite index on `(course_id, student_id)` supports searches by its leading column `course_id`, not standalone searches by `student_id`.
2. **Why does a primary-key lookup on `courses` (six rows) use `Seq Scan`, while on `enrollments` (50 thousand rows) it goes through an index?** The entire 6-row `courses` table fits into a single 8 KB data page, so reading that one page sequentially (`cost=0.00..1.07`) is faster and cheaper than traversing a B-tree index page plus a heap page. For 50,000 rows in `enrollments`, a sequential scan reads hundreds of pages, making the index far cheaper.
3. **Name two operations that an index on `student_id` will speed up.** Querying all enrollments belonging to a specific student (`WHERE student_id = ...`), and cascading deletes (`ON DELETE CASCADE`) when a student row is deleted from `students`.

## Transaction

Scenario: enroll a new student in a course — two inserts in one transaction.

- **The second insert failed:** Inserting `'Madina Ospanova'` succeeded inside the open transaction (`*>`), whereas inserting into `enrollments` with `'no-such-course'` failed with a foreign key error (`enrollments_course_id_fkey`). PostgreSQL put the transaction into an aborted state (`!>`), ignoring all further commands until `ROLLBACK;`, which undid the first insert as well (`count = 0`).
- **Window B saw:** `0` rows for `madina@example.com` before `COMMIT` (under default `read committed` isolation, uncommitted changes from Window A are invisible to other sessions), and `1` row immediately after Window A executed `COMMIT;`.
- **What would have happened without a transaction if the second insert had failed?** The first `INSERT` would have committed independently, leaving an orphaned student record in `students` with no corresponding enrollment.

## Self-review against the checklist

| What to check | Result |
|---------------|--------|
| Keys | yes — `courses.id`, `students.id`, and `enrollments.id` are primary keys; `enrollments.course_id` and `enrollments.student_id` are foreign keys |
| Types | yes — `bigint` for generated IDs, `timestamptz` for `enrolled_at`, `boolean` for `is_elective`, `integer` for `credits` and `likes`, `text` for strings |
| Required values | yes — all required columns (`title`, `description`, `credits`, `is_elective`, `likes`, `name`, `email`, `course_id`, `student_id`, `enrolled_at`) are `NOT NULL` |
| Constraints | yes — `CHECK` constraints enforce `credits > 0`, `likes >= 0`, and `char_length(name) >= 2`; `UNIQUE` constraints protect `students.email` and `(course_id, student_id)` |
| Deletion | yes — `ON DELETE RESTRICT` on `enrollments.course_id` and `ON DELETE CASCADE` on `enrollments.student_id` |
| Normalization | yes — 3NF schema with separate `courses`, `students`, and `enrollments` tables and no duplicated attributes or multi-value cells |
| Indexes and names | yes — consistent `snake_case` naming (`courses`, `students`, `enrollments`, `course_id`, `student_id`) and an explicit foreign key index `enrollments_student_id_idx` |