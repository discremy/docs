---
order: 300
---

# Changelog

## 2026-03

### Added

- Optional MySQL module support via `@discremy/mysql`.
- Standalone API for external usage in `@discremy/mysql`.
- Premium CLI preflight style with structured checks.

### Changed

- MongoDB integration moved to `@discremy/mongodb` optional package.
- Core boot process validates optional modules before startup.
- Loader notices for missing command folders are clearer and less noisy.
- Logger output upgraded with professional visual style.

### Notes

- Keep only the modules enabled that your bot actually needs.
- For production docs, update this page for every release cycle.
