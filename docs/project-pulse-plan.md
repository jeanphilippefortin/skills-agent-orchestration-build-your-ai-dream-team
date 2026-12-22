# Project Pulse implementation plan

## Summary

Build Mona's lightweight static Project Pulse dashboard so contributors can quickly scan active projects, owners, statuses, recent activity, priority or risk, and short summaries. The implementation is a small browser app with `app/index.html`, `app/styles.css`, `app/project-data.json`, and a VS Code preview configuration in `.vscode/launch.json`.

The repository currently has no `app/` directory or `.vscode/launch.json`; all four implementation files must be created or added in the appropriate later phase. The plan follows the repository's Planner output expectations and assigns each file to a single responsible implementation role.

## Ordered implementation steps

1. **Establish the dashboard contract.**
   - Confirm that `app/project-data.json` is the source of project records.
   - Define the JSON shape and at least three representative projects so the Coder has data and the Designer has realistic content for visual states.
   - No existing app code or framework conventions need to be preserved.

2. **Designer: create the visual and accessibility direction.**
   - Own design decisions for `app/index.html` and `app/styles.css`.
   - Define the information hierarchy: page title, dashboard introduction or summary area, responsive project-card grid, status badges, owner text, recent activity, and priority treatment.
   - Specify accessible semantics and states, readable contrast, visible focus behavior, reduced-motion behavior if animation is used, and responsive behavior from wide screens through narrow screens.
   - Use a polished dashboard treatment rather than a bare page, with visible cards, rounded corners, shadows, clear spacing, and consistent typography.
   - The Designer may provide the markup structure and styling guidance, but file ownership remains explicit:
     - `app/index.html`: page structure and project-card markup/hooks.
     - `app/styles.css`: `.dashboard`, `.project-card`, badge, priority, responsive, and accessibility styling.

3. **Coder: create the project data.**
   - Create `app/project-data.json` with a top-level `projects` array.
   - Include `name`, `owner`, `status`, `recentActivity`, and `priority` in every project.
   - Use consistent, valid values and deterministic project ordering.
   - Avoid comments and invalid JSON.

4. **Coder: implement the dashboard.**
   - Create `app/index.html` with the exact visible title `Project Pulse`.
   - Link `styles.css` and load or reference `project-data.json`.
   - Render visible project cards with the `project-card` class.
   - Show project name, owner, status, `recentActivity`, and priority for each record.
   - Use clear failure handling for unavailable or malformed data so the page reports an explicit user-facing error rather than silently appearing blank.
   - Keep JavaScript simple and deterministic if fetching data directly is necessary for the static app.

5. **Designer and Coder: integrate the visual and implementation work.**
   - Coder owns final markup and code behavior but follows the Designer's approved hierarchy and styling.
   - Designer owns final CSS decisions and validates that status, priority, spacing, cards, and responsive layout remain readable.
   - Resolve markup/CSS mismatches through the smallest change needed and keep each file's ownership unchanged.

6. **Coder: add runnable VS Code configuration.**
   - Create `.vscode/launch.json` as strict JSON with no comments.
   - Add the configuration name exactly `Run Project Pulse Dashboard`.
   - Configure it to run `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`.
   - Add `serverReadyAction` so it opens `http://localhost:%s/index.html`, ensuring the dashboard is shown instead of a directory listing.

7. **Orchestrator: integrate and validate the complete result.**
   - Review all four implementation files together.
   - Confirm navigation and launch behavior open the dashboard directly.
   - Produce the final handoff only after validation passes.

## File assignments

| File | Primary owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder | Create the exact `Project Pulse` title, semantic page structure, stylesheet and data references, and data-driven or explicit project-card rendering using `project-card`. |
| `app/styles.css` | Designer | Create `.dashboard`, `.project-card`, status/priority treatments, responsive layout, readable contrast, spacing, `border-radius`, `box-shadow`, and accessible interaction/focus states. Coder may fix markup integration only; CSS remains Designer-owned. |
| `app/project-data.json` | Coder | Create a top-level `projects` array with valid project objects containing `name`, `owner`, `status`, `recentActivity`, and `priority`. |
| `.vscode/launch.json` | Coder | Create strict launch JSON for port 5500, the `app/` working directory, the required launch name, and direct opening of `/index.html`. |

## Agent responsibilities

- **Orchestrator:** coordinates phases, prevents overlapping file edits, approves handoffs, and performs integrated review.
- **Planner:** researches repository context, produces this ordered plan, and identifies dependencies, sequencing, ownership, risks, and validation requirements. This plan was not written by an invoked Planner agent because that invocation was rejected by the runtime.
- **Designer:** owns visual, information-hierarchy, accessibility, responsive, card, badge, priority, and CSS decisions.
- **Coder:** implements HTML behavior, JSON data, and launch configuration; keeps code clear and deterministic; performs targeted validation.

## Dependencies

- `app/project-data.json` must have the agreed top-level `projects` shape before Coder can complete data-driven rendering.
- `app/index.html` depends on the final fields in `app/project-data.json` and the CSS hooks in `app/styles.css`.
- `app/styles.css` depends on the final markup structure and card classes in `app/index.html`, but visual direction can begin independently once the field contract is fixed.
- `.vscode/launch.json` depends on `app/index.html` existing so its ready URL can target a real dashboard entry point.
- Integrated validation depends on all four implementation files being complete.

## Work that can run in parallel

- Designer may define page hierarchy and `app/styles.css` direction while Coder creates `app/project-data.json`, because CSS has no dependency on the specific project values.
- Coder may draft `app/index.html` markup contracts while Designer completes visual decisions, provided both agree on `.dashboard`, `.project-card`, and the required fields.
- Launch-configuration work can be prepared once `app/index.html` and the `app/` directory are known, but it should be written after Coder confirms the entry file name.
- Repository-content validation can be planned in parallel with implementation, but final execution must wait for files to exist.

## Work that must run sequentially

1. Establish the JSON field contract.
2. Create the agreed markup hooks and data shape.
3. Complete `app/index.html`, `app/styles.css`, and `app/project-data.json`.
4. Create `.vscode/launch.json` targeting `/index.html`.
5. Integrate and run validation.

Do not let Designer edit JSON or launch files, or Coder redesign CSS outside the explicit integration scope, because overlapping ownership would create conflicting edits.

## Edge cases to handle

- The JSON file must remain valid even if project count or text changes.
- Missing, extra, or malformed project fields must not leave cards partially undefined without a clear data-error path.
- Empty project arrays must show an explicit empty state rather than an unexplained blank dashboard.
- Status and priority values need stable, readable badge treatment and should not rely on color alone.
- Long project names or activity text must wrap or truncate safely without breaking the card grid.
- The layout must remain usable on mobile widths and at high zoom.
- The launch server must start from `app/`; a launch URL that opens only the server root will be incorrect.
- Fixed width assumptions, low contrast, missing focus states, and hover-only information should be avoided.
- External network dependencies should not be required for the static dashboard.

## Validation expectations

- Confirm these files exist: `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`.
- Validate strict JSON with `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`.
- Parse `app/project-data.json` and verify the top-level key is `projects`; every project must include `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Verify `app/index.html` contains the exact title `Project Pulse`, references `styles.css` and `project-data.json`, uses `project-card` class names, and displays status, recent activity, and priority.
- Verify `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and a responsive layout.
- Verify `.vscode/launch.json` uses strict JSON, names the configuration `Run Project Pulse Dashboard`, sets `cwd` to `${workspaceFolder}/app`, uses `python3 -m http.server 5500`, and opens `http://localhost:%s/index.html`.
- Run the VS Code launch configuration and confirm the browser displays the dashboard frontend, not a directory listing.
- Review at desktop and narrow viewport sizes for card layout, readable text, badge contrast, and overflow.
- Confirm no server remains running after manual preview testing.

## Open questions

- Preferred project count and sample names are not specified; use a small, representative set unless Mona supplies final content.
- Priority terminology is not prescribed; use clear values such as `High`, `Medium`, or `Low` consistently.
- Status terminology is not prescribed; use a clear limited set while keeping JSON values and badge styling maintainable.
- A short page-level summary is desirable but not structurally required; it may be added only if it improves information hierarchy without crowding the cards.
