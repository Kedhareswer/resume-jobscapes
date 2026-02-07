# CLAUDE.md

## ResumeForge: Developer Context

ResumeForge is a desktop application focused on accelerating job seekers from resume import to tailored resume + cover letter output.

### v1 Product Scope
- Resume/CV builder and editor
- Job search (JobSpy) with saveable snapshots
- ATS report with deterministic scoring categories
- Gemini-assisted tailoring (suggestions only)
- Red/green diff review with explicit accept/reject
- Cover letter generation with the same diff workflow

### Tech Stack
- Tauri 2.x + Rust backend
- React + TypeScript + Vite frontend
- SQLite local database
- Embedded Python bridge for `python-jobspy`
- Gemini Developer API for AI suggestions

### Engineering Conventions
- Rust commands define backend API boundary for UI.
- Domain models in Rust and TS should evolve together.
- Prefer deterministic ATS numeric logic; use AI only for explanation and rewrite suggestions.
- Keep strict real-only runtime behavior: fail fast when external integrations are unavailable.

### Current Status
- Foundation through cover-letter patch lifecycle is implemented.
- Phase 6 UI overhaul introduces a tokenized dark desktop design system and route shell variants.
- Reusable component architecture now drives all screens for consistency and maintainability.
- DOCX/PDF import/export are implemented with best-effort extraction/rendering.
- Resume Studio now replaces legacy editor with per-resume route `/resumes/:resumeId/studio`.
- Create/Edit actions both open the studio; free-flow drag/resize canvas editing + autosave + version history are available.
- DOCX/PDF import maps extracted content into structured sections with import warnings when confidence is low.
- ATS and Diff routes now require real selected resume/job context before actions are enabled.
- Job search and Gemini flows return explicit runtime errors instead of synthetic fallback output.

### Phase 6 Constraints
- Backend resume command surface includes get/update/version/restore for studio persistence.
- Preserve explicit user approval for all AI-generated edits.
- Maintain local-first behavior and privacy defaults.
- Keep visual fidelity high to references while preserving product brand identity.

### Next Priorities
1. UI polish pass (micro-interactions, spacing harmonization, accessibility refinements).
2. Performance pass (memoization, list virtualization for large job sets).
3. Packaging hardening for bundled Python + cross-platform release QA.
4. Optional visual regression CI integration for screenshot checks.
