# Changelog

## [Unreleased]

### Added
- Added `env_node` to `.gitignore` to exclude the local Node.js environment from version control.
- Added `__pycache__/` and `*.pyc` to `.gitignore` to exclude Python cache and compiled files.
- Updated `README.md` to recommend running `npm audit fix` after installing frontend dependencies.

### Changed
- Switched frontend Node.js/npm setup to use `nodeenv` for a local, project-specific Node.js environment (`env_node`) instead of requiring a global Node.js installation. This improves reproducibility and avoids system-level conflicts. Updated documentation and setup instructions accordingly.

### Fixed
- Clarified that backend Django commands should use the correct path (e.g., `python backend/manage.py migrate`).

### Security
- Ran `npm audit fix` and `npm audit fix --force` to address frontend dependency vulnerabilities.

