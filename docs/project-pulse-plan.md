# Project Pulse implementation plan

Prepared by the **Planner** at the request of the **Orchestrator**.

## Goal

Build **Project Pulse**, a small static dashboard that helps Mona's contributors quickly see which projects are active, who owns them, their current status, recent activity and priority/risk, in a polished card-based UI that runs from VS Code.

## Implementation phases

1. **Phase 1 – Data and design direction (parallel)**
   - Coder creates `app/project-data.json` with a top-level `projects` array.
   - Designer defines layout, information hierarchy, status badge and priority treatment, and accessibility rules.
2. **Phase 2 – Markup and styling (parallel, separate files)**
   - Coder implements `app/index.html` (structure, data loading and card rendering).
   - Designer implements `app/styles.css` (`.dashboard`, `.project-card`, badges, responsive grid).
3. **Phase 3 – Runnable configuration**
   - Coder creates `.vscode/launch.json` with the **Run Project Pulse Dashboard** configuration.
4. **Phase 4 – Integration and validation**
   - Orchestrator checks that the pieces fit together and runs the validation below.

## File assignments

| File | Owner | Purpose |
| --- | --- | --- |
| `app/project-data.json` | Coder | Project data: `name`, `owner`, `status`, `recentActivity`, `priority` for each project. |
| `app/index.html` | Coder (with Designer guidance on markup semantics) | Page title "Project Pulse", links `styles.css`, fetches `project-data.json`, renders one `.project-card` per project. |
| `app/styles.css` | Designer | Polished visual design: `.dashboard` layout, `.project-card` cards with `border-radius` and `box-shadow`, status/priority badges, responsive layout. |
| `.vscode/launch.json` | Coder | Strict JSON launch configuration that serves `app/` with `python3 -m http.server 5500` and opens `http://localhost:%s/index.html`. |

## Designer responsibilities

- Information hierarchy: project name first, then owner, status, priority and recent activity.
- Accessible markup guidance: landmarks (`header`, `main`), headings, sufficient color contrast, status not conveyed by color alone (text labels on badges).
- Responsive grid that works from mobile to wide screens.
- Owns `app/styles.css`.

## Coder responsibilities

- Owns `app/project-data.json`, `app/index.html` and `.vscode/launch.json`.
- Load data with `fetch('project-data.json')` and render cards; show a clear error message if loading fails.
- Keep code simple, deterministic and comment-free in JSON files.

## Dependencies

- `app/index.html` depends on the data shape in `app/project-data.json` (field names).
- `app/index.html` and `app/styles.css` share class names (`dashboard`, `project-card`, badge classes); the Designer's class contract must be agreed before Phase 2 finishes.
- `.vscode/launch.json` depends on all files existing in `app/` so the server opens `index.html`, not a directory listing.

## Parallel work decisions

- **Parallel:** `app/project-data.json` and the design direction (Phase 1); `app/index.html` and `app/styles.css` (Phase 2), because their file scopes do not overlap.
- **Sequential:** `.vscode/launch.json` after the app files exist; validation after all files are complete.

## Validation expectations

- `app/project-data.json` parses as JSON and has a top-level `projects` key; every project has `name`, `owner`, `status`, `recentActivity` and `priority`.
- `app/index.html` contains the title "Project Pulse", references `styles.css` and `project-data.json`, and renders visible `project-card` elements showing status, recentActivity and priority.
- `app/styles.css` includes `.dashboard`, `.project-card`, `border-radius`, `box-shadow` and a responsive layout.
- `.vscode/launch.json` parses as strict JSON, is named **Run Project Pulse Dashboard**, serves from `app/` and opens `index.html`.
- Running the launch configuration shows the dashboard in the browser.
