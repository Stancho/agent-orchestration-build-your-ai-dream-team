# Project Pulse final handoff

Project Pulse is a small static dashboard that shows Mona's team projects: owner, status, recent
activity, priority and an optional short summary. It is three static files in `app/` plus a
VS Code launch configuration. There are no build tools or dependencies.

## Who did what

| Agent | What they did |
| --- | --- |
| Orchestrator | Split the work into phases and gave each agent its file scope. Saved the Planner's plan to `docs/project-pulse-plan.md`, because the Planner is read-only. Ran Designer and Coder in parallel, reviewed the combined result, ran validation and wrote this handoff. Wrote no app code. |
| Planner | Wrote the implementation plan: agents, file ownership, the shared data and markup contract, ordered phases, edge cases, validation expectations and open questions. Wrote no files, since it is read-only. |
| Designer | Owns `app/styles.css`. Built the theme, the `.dashboard` layout, the responsive `.project-grid`, the `.project-card` styling (rounded corners, shadow, hover/focus lift), status and priority badges, focus states and reduced-motion handling. Ran in parallel with the Coder. |
| Coder | Owns `app/index.html`, `app/project-data.json` and `.vscode/launch.json`. Wrote the markup and the inline script that fetches and renders the data, the sample data for 5 projects, and the launch configuration in strict JSON. Ran in parallel with the Designer. |

## Files

| Path | Owner | Contents |
| --- | --- | --- |
| `app/index.html` | Coder | Page titled "Project Pulse". Links `styles.css` and fetches `project-data.json`. Renders one `.project-card` per project inside `.dashboard`, using `textContent` (no `innerHTML`). Shows loading, error (with a `file://` hint) and empty states. |
| `app/styles.css` | Designer | Theme custom properties, `.dashboard`, `.project-grid` (`repeat(auto-fill, minmax(280px, 1fr))`), `.project-card`, badges, `:focus-visible`, `prefers-reduced-motion`. |
| `app/project-data.json` | Coder | `{"projects": [...]}` with 5 projects. Covers every status (On track, At risk, Blocked, Completed) and every priority (High, Medium, Low). |
| `.vscode/launch.json` | Coder | One configuration, "Run Project Pulse Dashboard". |

`.vscode/tasks.json` was not changed.

## How to run it

1. Open the **Run and Debug** view in VS Code (Ctrl+Shift+D / Cmd+Shift+D).
2. Pick **"Run Project Pulse Dashboard"** in the configuration dropdown and press the green
   play button (or F5).
3. The configuration (`type: node-terminal`) runs `python3 -m http.server 5500` with
   `cwd` set to `${workspaceFolder}/app`, so it serves `app/` on port 5500.
4. When the terminal prints `Serving HTTP on ... port 5500`, `serverReadyAction` opens
   `http://localhost:5500/index.html`, so you see the dashboard and not a directory listing.
   In Codespaces, port 5500 is forwarded automatically.
5. When you're done, stop the preview (the Stop button, or Ctrl+C in its terminal) so port 5500
   is free again.

If nothing opens, open the forwarded port 5500 from the Ports panel and add `/index.html`.
If the terminal shows "Address already in use", a previous preview is still running. Stop it
first.

## Dashboard validation results

Run on 2026-12-22 against the files in the working tree.

| Check | Result |
| --- | --- |
| `python3 -m json.tool app/project-data.json` | PASS |
| `python3 -m json.tool .vscode/launch.json` | PASS (strict JSON, no comments) |
| Every project has `name`, `owner`, `status`, `recentActivity`, `priority` | PASS: all 5 projects have every field, and each one is non-empty |
| `app/index.html` contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority` | PASS (7/7) |
| `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow` | PASS (4/4) |
| `app/project-data.json` contains `projects`, `name`, `owner`, `status`, `recentActivity`, `priority` | PASS (6/6) |
| `.vscode/launch.json` contains `Run Project Pulse Dashboard`, `index.html`, `python3 -m http.server 5500`, `${workspaceFolder}/app`, `http://localhost:%s/index.html` | PASS (5/5) |
| `app/index.html` uses no `innerHTML` | PASS (0 occurrences) |
| HTTP: `index.html`, `styles.css`, `project-data.json` | PASS: all three returned 200 with `text/html`, `text/css` and `application/json`. The served title is "Project Pulse" and the served JSON has 5 projects. See the note on port 5500 below. |
| Port 5500 free after stopping the server | NOT CONFIRMED. See the note below. |
| `bash scripts/validate-exercise.sh` | Exit code 1: 2 of the template checks failed and all other checks passed. See below. |
| Headless render (5 `.project-card` elements) | UNVERIFIED: no headless browser (Chromium, Chrome, Firefox or Playwright) is installed. |

**Port 5500 note:** Port 5500 was already in use before validation started. The process holding
it is `python3 -m http.server 5500` (PID 35117), started at 14:08 from `app/` in a VS Code
integrated terminal, most likely an earlier "Run Project Pulse Dashboard" preview. Because of
that, the validation server could not bind ("Address already in use"). The 200 responses on
port 5500 came from that existing server, which serves the same `app/` directory. The
pre-existing process was left running because it belongs to a user terminal. To check that a
fresh server starts and stops cleanly, the same test was run on port 5501: all three files
returned 200, and the port was free after the server stopped. Port 5500 stays occupied until
that preview is stopped.

**`scripts/validate-exercise.sh` note:** the two failed checks are about the template, not the
dashboard:
- "Learner answer files are tracked in the template": this check expects a clean template, but
  this learner repository has already committed `app/*`, `.vscode/launch.json` and
  `docs/*.md` in earlier steps.
- "README explains Project Pulse story": `README.md` (last changed by "Start exercise") doesn't
  mention "Project Pulse".

Neither failure comes from a change made during the build, and no template files were changed.
All checks on workflows, steps, launch configuration and the dashboard passed.

## Next steps for handoff

### Known issues

- **Unused message modifiers:** `app/index.html` only applies `dashboard-message--error`.
  `app/styles.css` also defines `dashboard-message--loading` and `dashboard-message--empty`
  (and `[data-state]` variants), but nothing uses them, so the loading and empty states get the
  base `.dashboard-message` style.
- **Unmeasured badge contrast:** the Designer's badge contrast ratios are estimates and haven't
  been measured against WCAG AA (4.5:1).
- **`:has()` progressive enhancement:** the coloured priority edge on cards uses
  `.project-card:has(.priority-badge--high)` and `--medium`. Browsers without `:has()` won't
  show the edge, but the priority badge text is still visible.
- **Rendering not verified automatically:** no headless browser was available, so the 5 cards
  were not confirmed in a rendered page.
- **Port 5500 in use:** an earlier preview server (PID 35117) is still running on port 5500.
  Stop it before starting "Run Project Pulse Dashboard" again.
- **Open questions from the plan are still unresolved:**
  1. Should `summary` be optional or required? It is currently optional, and one project has none.
  2. Are the status wordings (On track / At risk / Blocked / Completed) and priority wordings
     (High / Medium / Low) the ones Mona's team uses?
  3. Is `node-terminal` acceptable as the launch type? The alternative, `debugpy`, needs the
     Python extension.
  4. Should cards be sorted (for example Blocked/High first)? They currently keep data order.

### Next steps

1. Stop the existing preview on port 5500, then run "Run Project Pulse Dashboard" from Run and
   Debug. Check that 5 cards appear with status badges, priority badges and recent activity.
2. Do the manual checks from the plan: the layout reflows to one column on narrow widths,
   keyboard focus is visible, there is one `h1`, and badge text is readable.
3. Measure badge contrast with a contrast checker. The Designer adjusts `app/styles.css` if
   any badge is below 4.5:1.
4. Decide on the loading and empty modifiers. Either the Coder applies them in
   `app/index.html`, or the Designer removes them from `app/styles.css`.
5. Answer the four open questions and send any changes to the file owner.
6. Stop the preview server afterwards. The learner handles any git staging or committing.
