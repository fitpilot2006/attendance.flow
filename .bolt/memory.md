# Project memory

## Product intent & audience

- Project: **Attendance.flow** — an attendance tracking/management application (inferred from repo name).
- Source: private GitHub repository (`github.com/ahadeerr3-max/Attendance.flow`, main branch).
- Intended workflow: preserve and validate an existing codebase, not create new.

## Brand personality & voice

- Not yet observed — no code or UI has been seen.

## Visual design & UX direction

- Not yet observed — no code or UI has been seen.

## Decisions, constraints & rationale

- **Git is blocked in this Bolt workspace** — `git clone` is impossible; archive download is the only fallback.
- **Repository is private** and no GitHub credentials are present in the environment; unauthenticated archive/API requests return 404.
- User explicitly requires: clone from main branch, preserve full folder structure / source / config / history, no starter templates, no redesign or removal of existing features.
- User wants: dependency install, TypeScript checks, lint checks (if configured), production build, and runtime inspection of pages/workflows.
- Current state: **clone failed; workspace has no project files yet.** No install/build/test/run has been possible.

## Open questions & assumptions

- Tech stack, framework, and language details unknown until code is available.
- Whether lint is configured is unconfirmed.
- How files will be delivered into the workspace (manual upload/ZIP or token-authenticated download) is pending user action.
- Once code arrives: identify missing files, broken imports, runtime errors, and non-working features without modifying existing behavior.