# TaskFlow — Entity Relationship Diagram

Concise ERD for the v1 PostgreSQL schema. Column details, CHECK constraints, indexes, and cascade rules are in [`architecture.md`](./architecture.md#6-database-schema).

```mermaid
erDiagram
    USERS ||--o{ WORKSPACE_MEMBERS : "joins"
    USERS ||--o{ WORKSPACES : "owns"
    USERS ||--o{ TASKS : "creates"
    USERS ||--o{ PROJECTS : "creates"
    USERS |o--o{ PROJECTS : "leads"
    USERS ||--o{ TASK_ASSIGNEES : "is assigned"
    USERS |o--o{ TASK_ASSIGNEES : "assigns"
    USERS ||--o{ COMMENTS : "writes"
    USERS ||--o{ ACTIVITIES : "performs"

    WORKSPACES ||--o{ WORKSPACE_MEMBERS : "has"
    WORKSPACES ||--o{ PROJECTS : "contains"
    WORKSPACES ||--o{ TASKS : "scopes"
    WORKSPACES ||--o{ LABELS : "defines"
    WORKSPACES ||--o{ ACTIVITIES : "records"

    PROJECTS ||--o{ TASKS : "contains"
    PROJECTS |o--o{ ACTIVITIES : "about"

    TASKS ||--o{ TASK_ASSIGNEES : "has"
    TASKS ||--o{ TASK_LABELS : "tagged"
    TASKS ||--o{ COMMENTS : "has"
    TASKS |o--o{ ACTIVITIES : "about"

    LABELS ||--o{ TASK_LABELS : "applied to"

    USERS {
        uuid id PK
        text email UK "lowercase, unique"
        text name
        text avatar_url "nullable"
        text password_hash "never returned"
        timestamptz created_at
        timestamptz updated_at
    }

    WORKSPACES {
        uuid id PK
        text name
        text slug UK "lowercase kebab"
        text description "nullable"
        text plan "free | pro"
        uuid owner_id FK "-> users.id"
        timestamptz created_at
        timestamptz updated_at
    }

    WORKSPACE_MEMBERS {
        uuid id PK
        uuid workspace_id FK "-> workspaces.id, cascade"
        uuid user_id FK "-> users.id, cascade"
        workspace_role role "owner | admin | member"
        timestamptz joined_at
    }

    PROJECTS {
        uuid id PK
        uuid workspace_id FK "-> workspaces.id, cascade"
        text name
        text description "nullable"
        project_status status "on_track | at_risk | off_track | completed"
        uuid lead_id FK "nullable -> users.id"
        date start_date "nullable"
        date due_date "nullable"
        integer progress "0-100, fallback when no tasks"
        uuid created_by FK "-> users.id"
        timestamptz created_at
        timestamptz updated_at
    }

    TASKS {
        uuid id PK
        uuid workspace_id FK "-> workspaces.id, cascade"
        uuid project_id FK "-> projects.id, cascade"
        text title
        text description "nullable"
        task_status status "todo | in_progress | in_review | done"
        task_priority priority "low | medium | high | urgent"
        date start_date "nullable"
        date due_date "nullable"
        integer position "0-based within project+status"
        uuid created_by FK "-> users.id"
        timestamptz completed_at "non-null iff status = done"
        timestamptz created_at
        timestamptz updated_at
    }

    TASK_ASSIGNEES {
        uuid id PK
        uuid task_id FK "-> tasks.id, cascade"
        uuid user_id FK "-> users.id, cascade"
        uuid assigned_by FK "nullable -> users.id"
        timestamptz created_at
    }

    LABELS {
        uuid id PK
        uuid workspace_id FK "-> workspaces.id, cascade"
        text name "unique per workspace, case-insensitive"
        text color "nullable #RRGGBB"
        timestamptz created_at
    }

    TASK_LABELS {
        uuid task_id PK,FK "-> tasks.id, cascade"
        uuid label_id PK,FK "-> labels.id, cascade"
        timestamptz created_at
    }

    COMMENTS {
        uuid id PK
        uuid task_id FK "-> tasks.id, cascade"
        uuid author_id FK "-> users.id"
        text body "1-5000 chars"
        timestamptz created_at
        timestamptz updated_at
    }

    ACTIVITIES {
        uuid id PK
        uuid workspace_id FK "-> workspaces.id, cascade"
        uuid actor_id FK "-> users.id"
        activity_type type "task_created | task_updated | task_completed | task_assigned | project_created | project_updated | member_added | member_role_changed | member_removed"
        uuid project_id FK "nullable -> projects.id, set null"
        uuid task_id FK "nullable -> tasks.id, set null"
        jsonb metadata "render snapshot, default {}"
        timestamptz created_at
    }
```

## Relationship notes

- **Tenancy:** `WORKSPACES` is the tenant boundary. `PROJECTS`, `TASKS`, `LABELS`, and `ACTIVITIES` each carry a non-null `workspace_id` that cascades on workspace delete. `TASKS.workspace_id` duplicates `PROJECTS.workspace_id` for query scoping; services guarantee they match.
- **Membership and roles:** `WORKSPACE_MEMBERS` is the many-to-many join between `USERS` and `WORKSPACES`, with `role` in (`owner`, `admin`, `member`). Unique on `(workspace_id, user_id)`; a partial unique index on `(workspace_id) WHERE role = 'owner'` allows at most one owner per workspace. Project access is inherited from workspace membership; `PROJECTS.lead_id` is a designation, not a separate membership.
- **Task ordering:** Tasks are grouped by `(project_id, status)` and ordered by `position` (`0..n-1`, contiguous). Assignees are many-to-many via `TASK_ASSIGNEES` (unique on `(task_id, user_id)`); labels are many-to-many via `TASK_LABELS` (composite primary key).
- **Deletion:** `workspaces` → cascades to memberships, projects, tasks, labels, activities; `projects` → cascades tasks (and their assignees/labels/comments); `tasks` → cascades assignees/labels/comments; `labels` → cascades task_labels. `activities.project_id` / `activities.task_id` become `NULL` when the referenced row is deleted. Users have no delete endpoint in v1; authored rows use `RESTRICT`.
- **Derived values (not columns):** overdue = `due_date < CURRENT_DATE AND status <> 'done'`; effective project progress = `round(100 * done / total)` when the project has tasks, otherwise stored `projects.progress`; comment count = count of `comments` per task; `isEdited` = `comments.updated_at > comments.created_at`.
- **Column names** in the diagram are logical; SQL columns use `snake_case` as shown.
