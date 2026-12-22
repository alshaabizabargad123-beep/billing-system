# Changelog

All notable changes to this project are recorded here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow semantic versioning (`fix:` patch, `feat:` minor, breaking change major).

## [Unreleased]

### Added
- System specification `docs/SPEC.md` (English translation of the Arabic application guide `docs/sources/system-explanation-ar.pdf`, structured as numbered requirements and verified against the legacy source).
- Repository guide (`AGENTS.md`), English `README.md`, design system (`DESIGN.md`), rebuild plan (`docs/REBUILD_PLAN.md`), decision register (`docs/DECISIONS.md`), and legacy audit (`docs/LEGACY_AUDIT.md`).
- Agent skills under `.agents/skills/` (git workflow, grilling, handoff, code review, TDD, domain modelling, PR writing, and related).
- Git pre-push hook blocking direct pushes to `main` and editor/git configuration.
