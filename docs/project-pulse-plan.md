# Project Pulse Implementation Plan

## Summary

Build a lightweight, static Project Pulse dashboard for Mona’s contributor team. The dashboard will present multiple project cards with owner, status, recent activity, priority, and polished responsive styling. Implementation must remain framework-free and run locally through VS Code.

## Agent Responsibilities

- **Orchestrator:** Coordinates phases, reviews integration, and validates the final handoff.
- **Planner:** Defines sequencing and file ownership. This plan performs that role.
- **Designer:** Owns visual hierarchy, responsive behavior, accessibility, status and priority treatments, and `app/styles.css`.
- **Coder:** Implements HTML structure and JavaScript, creates project JSON data, and configures `.vscode/launch.json`.

## Ordered Implementation Steps

### 1. Establish the Dashboard Contract

The Coder and Designer should agree on:

- Project JSON field names.
- Card markup hooks, especially `.project-card`.
- Container hooks, especially `.dashboard`.
- Status and priority badge conventions.
- Loading and error presentation.

### 2. Create the Data and Visual Foundation

Work may begin in parallel:

- **Coder** owns `app/project-data.json`.
- **Designer** owns `app/styles.css`.
- **Coder** also owns `.vscode/launch.json`.

The initial data should include a top-level `projects` array containing at least three realistic projects. Every project must include:

- `name`
- `owner`
- `status`
- `recentActivity`
- `priority`

### 3. Implement the HTML Dashboard

**Primary owner:** Coder  
**File:** `app/index.html`

The Coder will:

- Add the exact title `Project Pulse`.
- Include semantic page structure and a main `.dashboard` region.
- Reference `styles.css`.
- Fetch or otherwise load `project-data.json`.
- Render each project with the `project-card` class.
- Display status, recent activity, and priority.
- Include loading and data-error states.
- Use accessible headings, labels, and status text.

### 4. Complete and Integrate the Styling

**Primary owner:** Designer  
**File:** `app/styles.css`

The Designer will:

- Create a clear responsive card grid.
- Use `border-radius`, `box-shadow`, readable typography, and consistent spacing.
- Style status badges and priority indicators with sufficient contrast.
- Support desktop and narrow mobile widths.
- Respect reduced-motion preferences and keyboard focus states.
- Keep styling deterministic and tied to `.dashboard` and `.project-card`.

### 5. Configure the VS Code Launch Preview

**Primary owner:** Coder  
**File:** `.vscode/launch.json`

Configure:

- Name: `Run Project Pulse Dashboard`
- Working directory: `${workspaceFolder}/app`
- Command: `python3 -m http.server 5500`
- `serverReadyAction` opening `http://localhost:%s/index.html`
- Strict JSON with no comments

The configuration must open `index.html`, not a directory listing.

### 6. Integrate and Review

The Coder creates the implementation, then the Orchestrator reviews:

- File references
- JSON structure
- Rendering behavior
- Launch behavior
- Visual and responsive quality
- Accessibility basics

## File Assignments

| File | Owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder | Semantic structure, data loading, card rendering, loading/error states |
| `app/styles.css` | Designer | Responsive layout, visual hierarchy, card and badge styling, accessibility |
| `app/project-data.json` | Coder | Top-level `projects` array and project fields |
| `.vscode/launch.json` | Coder | Serve `app/` on port 5500 and open `index.html` |

## Dependencies

- `app/index.html` depends on the data shape in `app/project-data.json`.
- `app/index.html` depends on the agreed `.dashboard` and `.project-card` CSS hooks.
- `app/styles.css` depends on the planned card and badge markup.
- `.vscode/launch.json` depends on `app/index.html` existing.
- Integration validation depends on all four files being complete.

## Parallel Work

The following work can run in parallel after the data contract is established:

- Coder creates `app/project-data.json`.
- Designer creates `app/styles.css`.
- Coder creates `.vscode/launch.json`.

After the data and markup contract is finalized:

- Coder implements `app/index.html`.
- Designer may make final CSS refinements without changing JSON or HTML ownership.

## Sequential Work

- Define markup and JSON field contracts before HTML implementation.
- Create HTML and CSS before end-to-end browser validation.
- Create the launch configuration only after the app files exist.
- Integrate first, then run validation.
- Orchestrator performs final review only after implementation is complete.

## Edge Cases

- JSON fetch failure or malformed data must produce a visible, contributor-friendly error.
- Missing project fields should not break the whole dashboard.
- Status labels should remain readable without relying on color alone.
- Priority should communicate urgency through text and visual treatment.
- Long names or activity descriptions must wrap correctly.
- The layout must remain usable on narrow viewports.
- The launch server must return to `index.html` rather than `/`.

## Validation Expectations

### Static Validation

- `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist.
- `app/index.html` contains `Project Pulse`.
- `app/index.html` references `styles.css` and `project-data.json`.
- `app/index.html` renders cards with `project-card`.
- Status, `recentActivity`, and priority are visible.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- `python3 -m json.tool app/project-data.json` succeeds.
- `python3 -m json.tool .vscode/launch.json` succeeds.

### Launch Validation

- Launch name is exactly `Run Project Pulse Dashboard`.
- Launch cwd is `${workspaceFolder}/app`.
- Server command is `python3 -m http.server 5500`.
- `serverReadyAction` opens `http://localhost:%s/index.html`.
- Browser navigation shows Project Pulse rather than a directory listing.

### Visual and Accessibility Validation

- Project cards are clearly separated and readable.
- Status badges and priority treatments are visually distinct.
- Layout adapts at common desktop and mobile widths.
- Headings and interactive elements follow an accessible hierarchy.
- Text contrast and focus states are visibly adequate.

## Open Questions

- The brief does not prescribe project count or sample project names; use a small, realistic set.
- The palette and brand style are not specified; use accessible neutral and accent colors.
- No framework or build tooling is required or recommended.
- No persisted editing or filtering behavior is required unless added as an explicit extension.
