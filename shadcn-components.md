# TaskFlow (Figma) — shadcn/ui Component Install Plan

> **Status:** Future UI reference only. Current work is backend/API + database. Do not install or implement frontend components until the frontend phase begins.

Source reviewed via Figma MCP (`TalkToFigma`):
- **Document:** `Page 1` (`0:1`)
- **Frames:** `01 — Overview Dashboard` (`2:21`), `02 — Project Kanban Board` (`2:229`), `03 — Design System & Components` (`2:513`)
- **Design-system notes found in Figma:** color palette (Primary/Ink/Canvas/Success/Warning/Danger/Purple/Blue), typography (Inter; H1 32/Bold, H2 24/SemiBold, Body 14/Regular, Caption 11/Medium), button spec (`Radius 9px · Height 42px · 12px horizontal padding`), status badges, task card pattern.

> Note: No local Figma components/styles were exposed by the MCP (`get_local_components` = 0, `get_styles` empty), so this plan is inferred from the frame content and the design-system frame.

## UI scale / design tokens to align before installing components

Configure shadcn theme/tokens to match the Figma scale (do this in global CSS / theme config when the app is initialized):

| Token | Figma value | shadcn mapping |
|---|---|---|
| Font | Inter | `--font-sans` / project font |
| Base radius | 9px (buttons/cards) | `--radius: 0.5625rem` (9px) |
| Control height (primary actions) | 42px | Button/Input height ~ `h-[42px]` or Tailwind `h-10`/`h-11` adjusted to spec |
| Type scale | 32 / 24 / 14 / 11 | Tailwind/theme type tokens (`text-[32px]`, `text-2xl`, `text-sm`, `text-[11px]`) |
| Spacing rhythm | 12px horizontal button padding; compact dashboard gaps | use `gap-*` / padding tokens consistently (4/8/12/16/24) |
| Semantic colors | Primary, Ink, Canvas, Success, Warning, Danger, Purple, Blue | map to `--primary`, `--foreground`, `--background`, status/badge semantic tokens |

## Recommended shadcn components to install

### 1) Core layout / navigation (seen in both screens)
| shadcn component | Why it's needed (from Figma) | Priority |
|---|---|---|
| `sidebar` | Left app shell: workspace switcher, nav items (Overview/Projects/My Tasks/Team/Reports), "Your Projects" list, settings, user footer. | High |
| `breadcrumb` | Top context trail (`Workspace / Overview`, `Projects / Website Redesign`). | High |
| `separator` | Dividers in sidebar/header/sections. | High |
| `scroll-area` | Scrollable sidebar/project lists and kanban/content areas. | Medium |
| `sheet` | Mobile/off-canvas version of sidebar and future detail panels. | Medium |
| `collapsible` | Optional: collapsible sidebar groups ("Workspace", "Your Projects"). | Low |

### 2) Actions & inputs
| shadcn component | Why it's needed (from Figma) | Priority |
|---|---|---|
| `button` | Primary/Secondary/Destructive/Disabled actions (`Create project`, `Add new task`, `+ Add a task`). Matches Figma button spec. | High |
| `input` | Base text input primitive. | High |
| `input-group` | Search field with leading icon (`Search anything...`) in top bar. | High |
| `label` | Form fields for create-project/create-task flows (implied). | Medium |
| `textarea` | Task/project description fields (implied by card descriptions/forms). | Medium |
| `select` | Workspace/project filters/selectors (workspace switcher / future filters). | Medium |
| `dropdown-menu` | Workspace menu (`Acme Studio ▾`), card/row "more" menus, user menu. | High |
| `dialog` | Create project / add task / confirmations (implied actions). | Medium |
| `form` | Structured forms with validation for create/edit flows. | Medium (when forms are built) |

### 3) Data display / task UI
| shadcn component | Why it's needed (from Figma) | Priority |
|---|---|---|
| `card` | Stat cards (Total Projects/Tasks Completed/Team Members), task cards, kanban column containers/panels. | High |
| `badge` | Status pills (`In progress`, `In review`, `Completed`, `At risk`, `Planning`, `On track`) and small count indicators. | High |
| `avatar` | User avatar in top bar/sidebar footer; assignee avatars on task cards (`SC`, `MJ`, `NW`, `AM`, `D`, "+2"). | High |
| `tabs` | Board view / List view / Timeline switcher on project screen. | High |
| `table` | "List view" for tasks/projects (implied by view switcher). | Medium |
| `tooltip` | Icon-only actions (bell, more, settings, view controls) and compact metadata. | Medium |
| `skeleton` | **Loading states** for dashboard stats, task cards, table rows, and kanban columns (use in `loading.tsx` and data-fetching boundaries). | High |
| `empty` | **Empty/no-data states** for pages/sections with no projects, no tasks, no search results, or an empty kanban column. Include icon/illustration, title, description, and CTA. | High |
| `progress` | Optional: project/task completion visuals (not shown explicitly, but common for this dashboard). | Low |

### 4) Date / workflow helpers (likely next)
| shadcn component | Why it's needed (from Figma) | Priority |
|---|---|---|
| `calendar` | Due-date picking/editing for tasks (`Dec 18`, `Dec 19`, etc.). | Medium |
| `popover` | Hosts calendar/date picker, quick actions, lightweight menus. | Medium |
| `command` | "Search anything..." can evolve into command palette / quick switcher. | Low/Medium |
| `kbd` | Optional: command-palette shortcut hint. | Low |

## Suggested install order (practical)

Install the high-priority set first (covers both Figma screens):

```bash
# Run with the project's package runner (npx/pnpm/bun) after the app is initialized.
npx shadcn@latest add sidebar button card badge avatar input input-group breadcrumb dropdown-menu tabs separator scroll-area tooltip skeleton empty
```

Then add the common workflow/form set:

```bash
npx shadcn@latest add dialog sheet table select textarea label form popover calendar command
```

Optional/later:

```bash
npx shadcn@latest add collapsible progress kbd
```

## Component-to-Figma mapping (quick reference)

- **App shell:** `sidebar`, `breadcrumb`, `separator`, `scroll-area`, `dropdown-menu`, `avatar`
- **Top bar:** `input-group`/`input`, `button`, `avatar`, `tooltip`, `dropdown-menu`
- **Dashboard stats:** `card`, `badge` (delta/status), `skeleton`
- **Kanban board:** `card`, `badge`, `avatar`, `button`, `dropdown-menu`, `tabs`, `scroll-area`
- **Task card:** `card`, `badge`, `avatar`, `dropdown-menu`, `tooltip` (due date/meta icons)
- **Project/view controls:** `tabs`, `button`, `select` (future filters)
- **Create/edit flows (implied):** `dialog`/`sheet`, `form`, `input`, `textarea`, `select`, `calendar`, `popover`, `button`

## Implementation notes

- Use **existing shadcn variants/sizes** first; only adjust theme tokens for the Figma radius/height (9px / 42px).
- Prefer **semantic colors** (`bg-primary`, `text-muted-foreground`, status tokens) over raw hex values.
- Use **`lucide-react` icons** (or project icon library) for grid/folder/calendar/users/chart/settings/search/bell/plus/more.
- The Figma shows **Board/List/Timeline** views; `tabs` is the right shadcn primitive, with `table` powering List view.
- For kanban columns/cards, compose shadcn primitives (`card`, `badge`, `button`, `dropdown-menu`, `avatar`, `scroll-area`) rather than installing a non-existent "kanban" component.
