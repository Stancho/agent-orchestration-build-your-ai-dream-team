# Project Pulse implementation plan

## Summary

Project Pulse is a small static dashboard that shows contributors Mona's team projects: which
are active, who owns each one, current status, recent activity, priority/risk, and a short
summary. It is three static files in `app/`, plus a VS Code launch configuration that serves
`app/` with `python3 -m http.server 5500` and opens `index.html`, so you see the dashboard and
not a directory listing.

Sources: `.github/project-pulse-brief.md`, `docs/agent-team.md`, `.github/agents/*.agent.md`,
`.github/steps/3-step.md`, `.github/workflows/3-step.yml`.

Today `app/` is empty, `.vscode/` has only `tasks.json` (leave it alone), and nothing builds.

## Agents and responsibilities

| Agent | Responsibility in this build |
| --- | --- |
| Orchestrator | Splits this plan into phases, gives each agent its file scope, runs the parallel phase, checks the combined result, and later writes `docs/final-handoff.md`. Writes no app code. |
| Planner | Wrote this plan. Writes no code. |
| Designer | Owns the look, layout and accessibility: `app/styles.css`, the `.dashboard` / `.project-card` styles, status and priority badges, responsive grid, contrast, focus states. Reviews the markup in `app/index.html` for accessibility but does not edit it. |
| Coder | Owns implementation: `app/index.html` (markup and inline rendering script), `app/project-data.json`, and `.vscode/launch.json` (strict JSON). Applies any markup fixes the Designer asks for. |

## File assignments

Each file has exactly one owner, so no two agents ever edit the same file.

| File | Owner | Reviewer | Notes |
| --- | --- | --- | --- |
| `app/index.html` | Coder | Designer (accessibility review, read-only) | Exact title "Project Pulse"; links `styles.css`; fetches `project-data.json`; renders `.project-card` elements inside `.dashboard`. |
| `app/styles.css` | Designer | Coder (checks class names match) | Must contain `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and a responsive layout. |
| `app/project-data.json` | Coder | Designer (checks status/priority values match badge classes) | Top-level `"projects"` array; each item has `name`, `owner`, `status`, `recentActivity`, `priority`. |
| `.vscode/launch.json` | Coder | Orchestrator | Strict JSON, no comments. Configuration named "Run Project Pulse Dashboard". |
| `.vscode/tasks.json` | Nobody | — | Existing file. Do not modify. |

## Shared contract (lets the Designer and Coder work in parallel)

Both agents build against this contract. Neither changes it without asking the Orchestrator.

### Data shape (`app/project-data.json`)

    {
      "projects": [
        {
          "name": "string",
          "owner": "string",
          "status": "On track | At risk | Blocked | Completed",
          "recentActivity": "string (one short sentence)",
          "priority": "High | Medium | Low",
          "summary": "string (optional, contributor-friendly, 1–2 sentences)"
        }
      ]
    }

- Include 4–6 projects covering every status value and every priority value.
- `summary` is optional. It covers the brief's "short contributor-friendly summary".

### Markup and class names (`app/index.html` ↔ `app/styles.css`)

    body
      header.dashboard-header        → h1 "Project Pulse" + short subtitle
      main.dashboard
        p.dashboard-message           → loading / error / empty state (aria-live="polite")
        ul.project-grid               → list of cards
          li > article.project-card
            h2.project-card__name
            p.project-card__owner
            span.status-badge.status-badge--{on-track|at-risk|blocked|completed}
            span.priority-badge.priority-badge--{high|medium|low}
            p.project-card__summary   (only when summary exists)
            div.project-card__activity → label "Recent activity" + text

- Status and priority values become badge modifiers in lowercase with spaces turned into
  hyphens ("At risk" → `at-risk`).
- A badge must never rely on colour alone: the text label is always shown.

## Ordered implementation steps

### Phase 0 — Contract confirmation (sequential, Orchestrator)
1. The Orchestrator gives both agents the shared contract above. No files are created.

### Phase 1 — Build (parallel: Designer and Coder)
The file scopes don't overlap and both sides follow the contract, so these run at the same time.

- **1A. Designer → `app/styles.css`**
  - Theme set with CSS custom properties (colours, spacing, radius, shadow).
  - `.dashboard` layout: max-width container, padding, readable line length.
  - `.project-grid`: CSS grid with `repeat(auto-fill, minmax(280px, 1fr))`; a single column on
    narrow screens.
  - `.project-card`: background, `border-radius`, `box-shadow`, padding, hover/focus-within lift.
  - `.status-badge--*` and `.priority-badge--*` colours that meet WCAG AA contrast (4.5:1 for text).
    High priority should stand out visually, for example a stronger accent or left border.
  - Styles for `.dashboard-message` states, a visible `:focus-visible`, and
    `prefers-reduced-motion` handling.
  - Also style `.dashboard-header`, `.project-card__*`, `.status-badge` and `.priority-badge`.
- **1B. Coder → `app/project-data.json`**
  - Valid JSON in the contract shape, with realistic sample projects for Mona's team.
- **1C. Coder → `.vscode/launch.json`**
  - Strict JSON, no comments, `"version": "0.2.0"`.
  - One configuration named `"Run Project Pulse Dashboard"`.
  - Recommended shape: `"type": "node-terminal"` (built into VS Code, so no Python extension
    is needed), `"request": "launch"`, `"command": "python3 -m http.server 5500"`,
    `"cwd": "${workspaceFolder}/app"`.
  - `serverReadyAction`: `"pattern": "Serving HTTP on .* port ([0-9]+)"`,
    `"uriFormat": "http://localhost:%s/index.html"`, `"action": "openExternally"`.
- **1D. Coder → `app/index.html`** (after 1B, so it can be tested against real data)
  - `<!DOCTYPE html>`, `lang="en"`, viewport meta, `<title>Project Pulse</title>`,
    `<link rel="stylesheet" href="styles.css">`.
  - Inline `<script>` (no extra JS file, to stay within the assigned files) that calls
    `fetch("project-data.json")`, checks `response.ok`, and confirms `data.projects` is an array.
  - Renders one `article.project-card` per project and visibly shows `status`,
    `recentActivity` and `priority` (field names appear in the script, as the Step 3 check needs).
  - Builds elements with `document.createElement` and `textContent`, never `innerHTML` with
    data, to avoid injection.
  - Shows loading, error (including a hint when opened via `file://`) and empty states in
    `.dashboard-message`.
  - Optional: a summary line in the header, e.g. "5 projects · 1 blocked · 2 high priority".

### Phase 2 — Integration review (sequential)
2. The Designer reviews the rendered `app/index.html` (read-only) for heading order, landmarks,
   badge labelling, contrast and keyboard focus, and returns a list of fixes.
3. The Coder applies the markup fixes in `app/index.html`. If a fix needs CSS, the Designer makes
   it in `app/styles.css`. These run one after the other, never at the same time.

### Phase 3 — Validation (sequential, Orchestrator)
4. The Orchestrator runs the checks below and reports the results. Nothing is staged or committed.

## Dependencies

| Task | Depends on | Why |
| --- | --- | --- |
| 1A styles.css | Phase 0 contract | Needs the class names. |
| 1B project-data.json | Phase 0 contract | Needs the data shape. |
| 1C launch.json | nothing beyond Phase 0 | Doesn't depend on app content; needs `index.html` to exist only at runtime. |
| 1D index.html | 1B (soft), Phase 0 | Rendering is built against the data shape; testing it needs the data file. |
| Phase 2 review | 1A + 1D | The Designer can only review once markup and styles both exist. |
| Phase 2 fixes | Phase 2 review | Fixes come from the review findings. |
| Phase 3 validation | all of the above | Checks the combined result. |

## Parallel work decisions

- **In parallel:** Designer (1A `app/styles.css`) alongside Coder (1B → 1D, plus 1C). The file
  scopes don't overlap and the shared contract removes the data dependency.
- **In order:** within the Coder track, 1B before 1D. 1C can happen anywhere in the Coder track.
- **In order:** Phase 2 review → fixes → Phase 3 validation. These depend on earlier output, and
  fixes may touch files owned by different agents.
- **Never in parallel:** two agents editing the same file. If the Designer wants markup changes,
  they go to the Coder.

## Edge cases

- **Opened via `file://`:** `fetch` fails. Show a clear error telling the user to run
  "Run Project Pulse Dashboard".
- **Directory listing instead of the dashboard:** prevented by `cwd: ${workspaceFolder}/app` plus
  the `/index.html` URI.
- **Port 5500 already in use:** the server exits with "Address already in use". Note it in the
  handoff; the fix is to stop the earlier preview.
- **`serverReadyAction` never fires:** happens if Python output is buffered and the pattern never
  shows up. `node-terminal` uses a real terminal, so output should appear. As a fallback, open the
  forwarded port 5500 manually in Codespaces.
- **Codespaces:** `localhost:5500` is auto-forwarded; `openExternally` opens the forwarded URL.
- **Bad data:** missing `projects`, a non-array value, missing fields, or unknown status/priority
  values. Render a neutral badge (no modifier) and a "—" placeholder instead of failing.
- Empty `projects` array → friendly empty state.
- Long names or activity text → wrap without overflowing cards (`overflow-wrap: anywhere`).
- Narrow viewports (≤ 360px) → single column with readable padding.
- Reduced motion → no hover transitions.

## Validation expectations

Automated or scriptable (Coder and Orchestrator):
- `python3 -m json.tool app/project-data.json` succeeds.
- `python3 -m json.tool .vscode/launch.json` succeeds (proves there are no comments).
- `app/index.html` contains: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`,
  `status`, `recentActivity`, `priority`.
- `app/styles.css` contains: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- `app/project-data.json` contains `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`.
- `.vscode/launch.json` contains `Run Project Pulse Dashboard`, `index.html`,
  `python3 -m http.server 5500`, `${workspaceFolder}/app`, `http://localhost:%s/index.html`.
- From `app/`: `python3 -m http.server 5500` then `curl -s localhost:5500/index.html` returns
  the page and `curl -s localhost:5500/project-data.json` returns the JSON.
- `bash scripts/validate-exercise.sh` still passes, so no template files were changed.

Manual (learner, via Run and Debug):
- "Run Project Pulse Dashboard" opens the browser at `/index.html` and shows the dashboard.
- Every project appears as a card with visible status and priority badges and recent activity.
- The layout reflows from several columns to one on narrow widths.
- Keyboard focus is visible, there is one `h1`, and badge text is readable.
- Stop the preview server afterwards.

## Out of scope

- No build tools, frameworks, extra JS files or package manifests.
- No changes to `.vscode/tasks.json`, `.github/`, `.devcontainer/`, or `scripts/`.
- No git staging, committing or pushing. The learner controls git.

## Open questions

1. Should `summary` be required for every project, or stay optional? (The plan assumes optional.)
2. Are the status values (On track / At risk / Blocked / Completed) and priority values
   (High / Medium / Low) acceptable, or does Mona's team use other wording?
3. Is `node-terminal` acceptable as the launch type? The alternative, `debugpy`, needs the
   Python extension, which isn't in `devcontainer.json`.
4. Should the dashboard sort cards, for example Blocked/High first, or keep the data order?
   (The plan assumes data order.)
