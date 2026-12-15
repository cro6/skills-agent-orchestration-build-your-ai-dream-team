# Project Pulse implementation plan

## Summary

Build Mona's Project Pulse as a small, static, browser-based dashboard. The app must
present multiple projects in a clear card layout, show project ownership, status,
recent activity, and priority, and run through VS Code without displaying a server
directory listing.

Repository conventions observed:

- The repository is currently a static exercise workspace with no existing `app/`
  implementation or JavaScript build system.
- The agent workflow is documented in `docs/agent-team.md`.
- The dashboard requirements are defined in
  `.github/project-pulse-brief.md`.
- Use plain HTML, CSS, and browser JavaScript; do not introduce frameworks or
  dependencies that the repository does not already contain.
- Keep implementation changes inside `app/index.html`, `app/styles.css`,
  `app/project-data.json`, and `.vscode/launch.json`.

## Implementation phases

### Phase 1: Establish the data contract

Create `app/project-data.json` with a top-level `projects` array. Include at least
three contributor-facing projects so the dashboard demonstrates active, completed,
and at-risk states.

Each object must use this shape:

```json
{
  "name": "Project name",
  "owner": "Contributor name",
  "status": "Active",
  "recentActivity": "Short recent update",
  "priority": "High"
}
```

Use consistent status and priority vocabulary across records, such as `Active`,
`Planning`, `At Risk`, and `Completed` for status and `High`, `Medium`, and `Low`
for priority. Keep values deterministic and readable.

**Primary owner:** Coder

**File assignment:** `app/project-data.json`

**Depends on:** Requirements in `.github/project-pulse-brief.md`

### Phase 2: Define the dashboard structure

Create `app/index.html` with:

- A visible page title whose exact text is `Project Pulse`.
- A `.dashboard` container.
- A `<link>` to `styles.css`.
- A reference to `project-data.json`, loaded through browser JavaScript with a
  deterministic in-page render flow.
- Semantic sections for the dashboard heading and project collection.
- A `<div>` or `<article>` with the class `project-card` for each rendered project.
- Project name and owner text.
- Visible status, recentActivity, and priority values.
- An accessible loading state and an explicit fetch/data error state.
- No sample project cards that would remain disconnected from `project-data.json`;
  every visible card should come from the JSON data.

**Primary owner:** Coder

**File assignment:** `app/index.html`

**Depends on:** Approved data field contract from Phase 1

### Phase 3: Apply the visual design

Create `app/styles.css` for a polished, contributor-friendly dashboard.

The Designer owns these decisions:

- Page background and typography.
- Dashboard maximum width and spacing.
- Project-card layout, including a responsive grid.
- Border radius and subtle box shadow using `.project-card`.
- A clear visual hierarchy for project name, owner, status, activity, and priority.
- Status and priority badges with distinct but accessible color treatments.
- A high-contrast, readable mobile layout and keyboard/focus-visible support.
- A `.dashboard` selector that establishes the main dashboard layout.
- A `.project-card` selector that makes cards visibly distinct.
- Responsive behavior for wide, tablet, and narrow viewports.
- Reduced-motion behavior and sufficient text contrast.

Implementation rules:

- Use `border-radius`, `box-shadow`, and a responsive layout.
- Avoid fixed-height cards that truncate important text.
- Reuse CSS variables or clear named values for repeated colors and spacing.
- Keep the interface readable without JavaScript styling dependencies.
- Do not change `app/index.html`, `app/project-data.json`, or
  `.vscode/launch.json`.

**Primary owner:** Designer

**File assignments:** `app/styles.css` only

**Depends on:** Dashboard hooks from Phase 2: `.dashboard`, `.project-card`, and
stable text/markup fields

### Phase 4: Add the VS Code launch configuration

Create `.vscode/launch.json` as strict JSON with no comments.

Add a launch configuration named exactly `Run Project Pulse Dashboard` that:

- Serves the app from the `app/` directory.
- Uses `python3 -m http.server 5500`.
- Sets `cwd` to `${workspaceFolder}/app`.
- Uses `serverReadyAction` to open `http://localhost:%s/index.html`.
- Targets `index.html`, rather than a directory listing.

The configuration may use VS Code's launch/debug server tooling if that is the
repository's native pattern, but the command and URL behavior must be deterministic.

**Primary owner:** Coder

**File assignment:** `.vscode/launch.json`

**Depends on:** `app/index.html` existing and Phase 2 markup being stable

### Phase 5: Integrate and validate

The Orchestrator reviews all four files together, confirms that the markup, CSS,
JSON data, and launch behavior agree, and resolves any integration issue found.

The Coder performs syntax and runtime checks. The Designer verifies layout,
accessibility, and responsive behavior. The Orchestrator documents the final
handoff after all blockers are resolved.

**File assignments:** `app/index.html`, `app/styles.css`,
`app/project-data.json`, and `.vscode/launch.json`

**Depends on:** Phases 1-4

## Designer responsibilities

The Designer owns visual and accessibility decisions for Project Pulse:

- Define information hierarchy and contributor-friendly reading flow.
- Create a polished first view, not a bare HTML page.
- Specify project-card structure and responsive grid behavior.
- Define status and priority affordances.
- Ensure readable typography, spacing, focus states, and contrast.
- Create `.dashboard` and `.project-card` CSS hooks.
- Verify that the UI remains usable at desktop, tablet, and phone widths.
- Recommend concrete fixes for visual or accessibility defects.
- Keep changes limited to `app/styles.css`.

The Designer should provide the visual direction and acceptance details before
styling, but must not edit data or application behavior.

## Coder responsibilities

The Coder owns implementation mechanics for Project Pulse:

- Create valid top-level `projects` data in `app/project-data.json`.
- Implement the semantic dashboard markup in `app/index.html`.
- Load and parse `project-data.json` in the browser.
- Render one visible `.project-card` per project.
- Show name, owner, status, recentActivity, and priority values.
- Implement loading and fetch/error states with explicit, useful text.
- Preserve deterministic behavior and concise, understandable JavaScript.
- Create `.vscode/launch.json` as strict JSON.
- Set the launch name exactly to `Run Project Pulse Dashboard`.
- Configure the launch to serve `app/` and open `/index.html`.
- Keep changes limited to `app/index.html`, `app/project-data.json`, and
  `.vscode/launch.json`.

The Coder should implement the Designer's selected CSS hooks and visual contract
without redesigning or changing design-only files.

## Dependencies

1. `app/project-data.json` must exist before browser rendering can be exercised,
   but its schema can be agreed in parallel with markup planning.
2. `app/index.html` depends on the JSON field names and on CSS hooks.
3. `app/styles.css` depends on stable markup in `app/index.html`; it should not
   invent data fields or application state.
4. `.vscode/launch.json` depends on `app/index.html` and `app/` being present.
5. Final validation depends on all four files being complete.

## Parallel work decisions

### Can run concurrently

- **Coder - data and structure:** Create `app/project-data.json` and the initial
  semantic structure in `app/index.html`.
- **Designer - visual direction:** Define and implement `app/styles.css` once the
  stable `.dashboard`, `.project-card`, heading, and field markup contracts are
  known.
- **Coder - launch setup:** Create `.vscode/launch.json` after `app/index.html`
  is present; this can happen while final CSS work is in progress because the
  file scopes do not overlap.
- **Validation preparation:** The Designer and Coder may prepare viewport,
  accessibility, JSON, and launch checks while implementation is finishing.

### Must run sequentially

- JSON schema approval precedes final card rendering behavior.
- `app/index.html` markup and CSS hooks should be stable before final responsive
  CSS refinement.
- `.vscode/launch.json` should not be finalized until the app entry file exists.
- Final integration review starts only after all implementation files exist.

## Edge cases and failure states

- `project-data.json` contains malformed JSON: show a fetch/data error, not a
  blank dashboard.
- The HTTP request fails: show a readable error state and do not attempt to
  render undefined project values.
- `projects` is missing, not an array, or empty: show an explicit empty or invalid
  data state.
- A project record omits a required field: skip or reject the malformed record
  and surface an explicit data error instead of silently showing empty cards.
- Narrow screens: cards stack in a single readable column and text does not overflow.
- Long names or activity text: cards grow naturally rather than clipping content.
- Long priority/status values: badges wrap or remain readable without shifting
  the card layout unpredictably.
- Reduced motion: avoid nonessential motion or animation.

## Validation expectations

Run concrete checks after implementation.

### File and syntax checks

1. Confirm these files exist:
   - `app/index.html`
   - `app/styles.css`
   - `app/project-data.json`
   - `.vscode/launch.json`
2. Validate JSON with:

   ```bash
   python3 -m json.tool app/project-data.json
   python3 -m json.tool .vscode/launch.json
   ```

   Both commands must exit successfully and emit valid JSON.

3. Search `app/index.html` for the exact title `Project Pulse`, a
   `styles.css` reference, a `project-data.json` reference, and
   `.project-card` rendering behavior or class usage.
4. Search `app/styles.css` for `.dashboard`, `.project-card`, `border-radius`,
   `box-shadow`, and responsive media-query behavior.

### Data checks

Confirm `app/project-data.json` has a top-level `projects` array. Parse the file
and verify that every project record contains:

- `name`
- `owner`
- `status`
- `recentActivity`
- `priority`

Confirm at least one card can be rendered for each project and that no required
field is blank or omitted.

### Runtime and launch checks

1. Open the VS Code Run and Debug panel.
2. Select `Run Project Pulse Dashboard`.
3. Start the configuration and confirm VS Code launches
   `http://localhost:5500/index.html` or equivalent local port rendering.
4. Stop the server after verification.
5. Confirm the browser shows the Project Pulse dashboard and not a directory
   listing.
6. Confirm cards appear only from `project-data.json`, and every card shows
   status, recentActivity, and priority.

### Visual and accessibility checks

- Check desktop, tablet, and narrow viewport widths; cards must remain readable
  and no horizontal overflow should appear.
- Check that status and priority remain visually distinguishable.
- Check keyboard focus and sufficient text contrast for badges and card content.
- Check loading and error states by temporarily blocking or malformed-loading
  the JSON, then restoring the valid file.
- Confirm the interface remains a polished Project Pulse dashboard rather than a
  bare document or server directory.

## Open questions

No open questions are required for implementation. The repository brief is
deterministic: use the four assigned files, plain static web technologies, the
named launch configuration, the required JSON schema, and the visible dashboard
data fields. If the project brief changes, the Orchestrator should update this plan
before implementation continues.
