# TaskFlow Data Models

This document defines the backend domain model and PostgreSQL schema for TaskFlow v1. It is a design specification; implementation lives in `backend/src/db/schema.ts` and generated Drizzle migrations.

## 1. Modeling conventions

- Primary keys are UUIDs (`uuid`).
- Timestamps use `timestamptz` and default to `now()`.
- Calendar due dates use `date` (`YYYY-MM-DD`) because the UI shows date-only due dates.
- Enums are stored as PostgreSQL enums or checked text values.
- All list responses are scoped to the authenticated user's accessible workspaces.
- Money/currency is out of scope.
- Soft delete is out of scope for v1.

## 2. Entity relationship overview

```text
User ──< Session? (deferred)          User >── WorkspaceMember ──> Workspace
  │                                      │
  │                                      └── role: owner | admin | member
  │
  ├── created projects / tasks / comments
  └── assigned tasks

Workspace ──< Project ──< Task ──< Comment
     │             │       │
     │             │       └── TaskAssignee ──> User
     │             └── ProjectLead/ProjectMember (deferred membership model if needed)
     └── WorkspaceMember ──> User

Activity ──> Workspace, optional Project/Task, actor User
```

For v1, project access is inherited from workspace membership. `project.lead_id` references the user shown as "Project lead" in the design; project-specific member overrides are deferred.

## 3. Enums

### `workspace_role`

| Value | Meaning |
| --- | --- |
| `owner` | Full control, including workspace deletion and ownership transfer (deferred). |
| `admin` | Can manage members and all workspace content. |
| `member` | Can view workspace content and collaborate on projects/tasks. |

### `project_status`

| Value | UI label | Design color | Meaning |
| --- | --- | --- | --- |
| `on_track` | On track | green | Healthy project |
| `at_risk` | At risk | orange | Needs attention |
| `off_track` | Off track | red | Blocked/delayed |
| `completed` | Completed | green | Finished |

The dashboard also shows "Overdue Tasks", which is derived from task due dates and is not a project status.

### `project_view`

| Value | UI label |
| --- | --- |
| `board` | Board view |
| `list` | List view |
| `timeline` | Timeline |

This is a user preference or request filter, not stored project data by default. Store on user preferences only if required later.

### `task_status` (Kanban column)

| Value | UI label | Design color | Behavior |
| --- | --- | --- | --- |
| `todo` | To do | grey | Default new-task column |
| `in_progress` | In progress | blue | Active work |
| `in_review` | In review | orange | Awaiting review |
| `done` | Done | green | Terminal work column |

### `task_priority`

| Value | Meaning |
| --- | --- |
| `low` | Low priority |
| `medium` | Normal priority (default) |
| `high` | High priority |
| `urgent` | Immediate attention |

The Figma board cards display category chips such as Website, Design, Content, Research, Product. These are modeled as labels/tags, not priority.

### `activity_type`

| Value | Meaning |
| --- | --- |
| `task_created` | A task was created |
| `task_updated` | A task was updated |
| `task_completed` | A task moved to `done` |
| `task_assigned` | A task assignee changed |
| `project_created` | A project was created |
| `project_updated` | A project was updated |
| `member_added` | A member joined a workspace |

## 4. Tables

### `users`

Registered people who can authenticate and be assigned work.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK, default `gen_random_uuid()` | Public user id |
| `email` | `text` | NOT NULL, UNIQUE, normalized lowercase | Login identifier |
| `name` | `text` | NOT NULL | Display name |
| `avatar_url` | `text` | NULL | Optional avatar URL; UI currently uses initials |
| `password_hash` | `text` | NOT NULL | Argon2id hash; never returned |
| `created_at` | `timestamptz` | NOT NULL, default now | |
| `updated_at` | `timestamptz` | NOT NULL, default now | Updated by services |
| `deleted_at` | `timestamptz` | NULL | Reserved; not used in v1 |

Indexes: unique on `email`; optional index on `deleted_at` if soft delete is introduced.

### `workspaces`

Top-level tenant. The design shows "Acme Studio" as the current workspace and a "Free workspace" plan label.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `name` | `text` | NOT NULL, max 120 chars | e.g. "Acme Studio" |
| `slug` | `text` | NOT NULL, UNIQUE | URL-safe identifier |
| `description` | `text` | NULL | |
| `plan` | `text` | NOT NULL, default `'free'` | e.g. `free`, `pro`; no billing in v1 |
| `owner_id` | `uuid` | NOT NULL → `users.id` | Owner user |
| `created_at` | `timestamptz` | NOT NULL, default now | |
| `updated_at` | `timestamptz` | NOT NULL, default now | |

Indexes: unique `slug`, index `owner_id`.

### `workspace_members`

Join table that gives users access to workspaces and defines their workspace role.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `workspace_id` | `uuid` | NOT NULL → `workspaces.id` ON DELETE CASCADE | |
| `user_id` | `uuid` | NOT NULL → `users.id` ON DELETE CASCADE | |
| `role` | `workspace_role` | NOT NULL, default `'member'` | |
| `joined_at` | `timestamptz` | NOT NULL, default now | |

Indexes: unique (`workspace_id`, `user_id`); index `user_id`.

### `projects`

Projects shown in the sidebar, dashboard progress list, and Kanban board.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `workspace_id` | `uuid` | NOT NULL → `workspaces.id` ON DELETE CASCADE | Tenant boundary |
| `name` | `text` | NOT NULL, max 160 chars | e.g. "Website Redesign" |
| `description` | `text` | NULL | Board subtitle: "A fresh look for the Acme Studio website." |
| `status` | `project_status` | NOT NULL, default `'on_track'` | Health status pill |
| `lead_id` | `uuid` | NULL → `users.id` | Project lead shown in dashboard |
| `start_date` | `date` | NULL | |
| `due_date` | `date` | NULL | |
| `progress` | `integer` | NOT NULL, default 0 | 0–100; see progress rule below |
| `created_by` | `uuid` | NOT NULL → `users.id` | |
| `created_at` | `timestamptz` | NOT NULL, default now | |
| `updated_at` | `timestamptz` | NOT NULL, default now | Drives "Updated 2 hours ago" |

Indexes: (`workspace_id`, `updated_at`), (`workspace_id`, `status`), `lead_id`.

Progress rule: derive `progress` from completed tasks when tasks exist; if no tasks exist, keep the stored value (useful for seeded/prototype data). Expose `progress` as an integer 0–100 and enforce that range in Zod and a database CHECK constraint.

### `tasks`

Work items shown in dashboard tables and Kanban cards.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `workspace_id` | `uuid` | NOT NULL → `workspaces.id` ON DELETE CASCADE | Denormalized for fast scoped queries; must match project workspace |
| `project_id` | `uuid` | NOT NULL → `projects.id` ON DELETE CASCADE | Owning project |
| `title` | `text` | NOT NULL, max 200 chars | e.g. "Research competitor websites" |
| `description` | `text` | NULL | Long task detail |
| `status` | `task_status` | NOT NULL, default `'todo'` | Kanban column |
| `priority` | `task_priority` | NOT NULL, default `'medium'` | Not visible on v1 card but useful for filters |
| `due_date` | `date` | NULL | Displayed as "Dec 18", "Today" |
| `start_date` | `date` | NULL | Optional for timeline view |
| `position` | `integer` | NOT NULL, default 0 | Sort order within a Kanban column |
| `created_by` | `uuid` | NOT NULL → `users.id` | |
| `completed_at` | `timestamptz` | NULL | Set when status becomes `done` |
| `created_at` | `timestamptz` | NOT NULL, default now | |
| `updated_at` | `timestamptz` | NOT NULL, default now | |

Indexes: (`project_id`, `status`, `position`), (`workspace_id`, `due_date`), (`workspace_id`, `status`), `created_by`. Add partial index for `due_date < today AND status <> 'done'` if the database supports immutable index predicates; otherwise compute overdue counts in queries.

Constraints:

- `position >= 0`.
- `workspace_id` must equal `projects.workspace_id`; enforce in the service on writes.
- When `status = 'done'`, set `completed_at` if null; when moving out of `done`, clear `completed_at`.

### `task_assignees`

Many-to-many assignment. Kanban cards show one primary avatar plus "+ 2", so multiple assignees are required.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `task_id` | `uuid` | NOT NULL → `tasks.id` ON DELETE CASCADE | |
| `user_id` | `uuid` | NOT NULL → `users.id` ON DELETE CASCADE | Must be a workspace member |
| `assigned_by` | `uuid` | NULL → `users.id` | Audit |
| `created_at` | `timestamptz` | NOT NULL, default now | |

Indexes: unique (`task_id`, `user_id`); index `user_id`.

### `labels`

Reusable task category chips: Website, Design, Content, Research, Product, etc.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `workspace_id` | `uuid` | NOT NULL → `workspaces.id` ON DELETE CASCADE | Label names are workspace-scoped |
| `name` | `text` | NOT NULL, max 50 chars | Displayed in card chips |
| `color` | `text` | NULL | Token name or hex; backend stores raw value |
| `created_at` | `timestamptz` | NOT NULL, default now | |

Indexes: unique (`workspace_id`, lower(`name`)).

### `task_labels`

Join table between tasks and labels.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `task_id` | `uuid` | NOT NULL → `tasks.id` ON DELETE CASCADE | |
| `label_id` | `uuid` | NOT NULL → `labels.id` ON DELETE CASCADE | Label workspace must match task workspace |

Indexes: primary key (`task_id`, `label_id`); index `label_id`.

### `comments`

Task discussion. Not visible on the provided frames but required for a complete task model.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `task_id` | `uuid` | NOT NULL → `tasks.id` ON DELETE CASCADE | |
| `author_id` | `uuid` | NOT NULL → `users.id` | |
| `body` | `text` | NOT NULL, max 5000 chars | |
| `created_at` | `timestamptz` | NOT NULL, default now | |
| `updated_at` | `timestamptz` | NOT NULL, default now | |

Indexes: (`task_id`, `created_at`).

### `activities`

Recent activity feed shown on the dashboard.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `workspace_id` | `uuid` | NOT NULL → `workspaces.id` ON DELETE CASCADE | |
| `actor_id` | `uuid` | NOT NULL → `users.id` | "Sarah Chen" |
| `type` | `activity_type` | NOT NULL | "completed a task" |
| `project_id` | `uuid` | NULL → `projects.id` ON DELETE SET NULL | |
| `task_id` | `uuid` | NULL → `tasks.id` ON DELETE SET NULL | |
| `metadata` | `jsonb` | NOT NULL, default `{}` | Title/label snapshot for rendering |
| `created_at` | `timestamptz` | NOT NULL, default now | Drives "2 min ago" |

Indexes: (`workspace_id`, `created_at DESC`), `actor_id`.

### `notifications` (deferred)

The top bar has a bell with an unread dot. Defer implementation until the UI phase defines behavior. If added later: `user_id`, `type`, `payload`, `read_at`, `created_at`.

## 5. Derived data and API computations

These values do not need dedicated stored columns unless performance requires it.

| Concept | Derivation |
| --- | --- |
| Dashboard `totalProjects` | Count projects in accessible workspaces |
| Dashboard `tasksCompleted` | Count tasks with `status = done` in accessible workspaces |
| Dashboard `teamMembers` | Count distinct workspace members in current workspace |
| Dashboard `overdueTasks` | Count tasks with `status <> done` and `due_date < current_date` |
| Project progress | `round(100 * done tasks / total tasks)`; fallback to stored `progress` if no tasks |
| Task "Today" label | `due_date = current_date` |
| Card assignee overflow | `assignees.length - 1` shown as "+ N" |
| Updated "2 hours ago" | Humanized from `updated_at` |

Dashboard comparison values such as "+12% vs last month" require a snapshot table for historical stats. Defer until reporting requirements are confirmed; omit these fields rather than returning fake data.

## 6. Seed data aligned with Figma

Useful development seed values:

- Workspace: `Acme Studio`, plan `free`.
- User: `Davit Grdzelishvili` (initials `D`), owner.
- Other users: Sarah Chen (`SC`), Alex Morgan (`AM`), Mia Johnson (`MJ`), Noah Williams (`NW`).
- Projects: Website Redesign (on track), Mobile App (on track/green), Brand Identity (at risk/orange), Marketing Campaign.
- Task statuses: To do, In progress, In review, Done.
- Labels: Website, Design, Content, Research, Product, Marketing, Brand Identity.
- Sample tasks: "Research competitor websites", "Homepage wireframes", "User journey map", "Prepare brand guidelines", "Update landing page copy".

Seed data must never be inserted into production by default.

## 7. Integrity rules to enforce in services

1. `project.workspace_id` and `task.workspace_id` must match the authenticated workspace context.
2. A task's `project_id` must reference a project in the same workspace as `task.workspace_id`.
3. Assignees and label IDs must belong to the task's workspace.
4. A user can only be assigned to a task if they are a member of that workspace.
5. `position` values within a Kanban column should be normalized after create/update/move to `0..n-1`.
6. Creating/updating/deleting domain data writes an `activities` row where relevant.
7. Deleting a workspace cascades to projects, tasks, memberships, labels, and activity rows.

## 8. Migration checklist

- Enable/verify `pgcrypto` for `gen_random_uuid()` if needed by the Neon database.
- Create enums before tables that use them.
- Add CHECK constraints for `progress` 0–100 and `position >= 0`.
- Add foreign keys with explicit `ON DELETE` behavior.
- Add the indexes listed above.
- Commit generated migrations under `backend/drizzle/`.
