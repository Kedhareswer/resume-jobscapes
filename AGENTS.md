# AGENTS.md

## Project
ResumeForge Desktop is a local-first Tauri (Rust) + React app for resume editing, ATS scoring, JobSpy search, and Gemini-driven tailoring.

## Architecture Rules
- Frontend: `src/` (React + TypeScript + Zustand).
- Backend: `src-tauri/src/` (Rust commands/services/repository).
- Shared API contracts must stay aligned between:
  - `src/types/domain.ts`
  - `src-tauri/src/models.rs`

## Command Surface (Tauri)
- Resume: `resume_create`, `resume_list`, `resume_get`, `resume_update`, `resume_list_versions`, `resume_restore_version`, `resume_import`, `resume_export`
- Jobs: `job_search`, `job_save`
- ATS: `ats_score`
- AI: `ai_tailor_resume`, `ai_generate_cover_letter`
- Diff: `diff_apply`, `diff_reject`, `diff_apply_cover_letter`, `diff_reject_cover_letter`

## UI Engineering Rules
- Use global design tokens only; do not hardcode one-off route colors when an existing token fits.
- Reuse shared components in `src/components/ui/` and `src/components/layout/` before introducing page-specific widgets.
- Keep shell variants consistent:
  - Left rail shell for dashboard/settings
  - Top nav shell for jobs
  - Workspace shell for ATS/diff/cover letter/resume studio
- Preserve explicit AI acceptance flow: no auto-apply patches.
- Create and Edit must both route into `/resumes/:resumeId/studio` (single editor experience).
- Studio imports must use real user-selected file paths only (native picker or dropzone), never fixed paths.
- `/ats` and `/diff` must gate actions until required real resume/job context is selected.

## Data and Privacy
- Local-first only: no signup/account dependency.
- SQLite stores canonical records.
- Resume/JD content should only leave device during explicit AI calls.
- Never persist API keys in plaintext database files.

## Implementation Expectations
- Keep services focused (`services/*_service.rs`) and commands thin.
- Preserve immutable-style resume version semantics when adding patch application logic.
- Handle JobSpy constraints (Indeed/LinkedIn filter limitations) in frontend guardrails.
- Always return typed, normalized objects to frontend.
- No runtime synthetic fallback data for JobSpy, ATS, or AI flows; return explicit actionable errors.

## Verification
Before claiming work complete:
1. `npm run build`
2. `cargo check --manifest-path src-tauri/Cargo.toml`
3. Route smoke pass for `/`, `/jobs`, `/diff`, `/ats`, `/cover-letter`, `/settings`
4. Keyboard/focus visibility checks for nav, list selection, and patch actions
5. Resume Studio checks: create->studio navigation, edit->studio navigation, autosave indicator, snapshot restore
6. `npm run check:runtime-real`

## Non-Goals for v1
- Cloud sync
- Auto-apply
- Multilingual beyond English
- Linux packaging
