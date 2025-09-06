# HPAdocHUB — Changelog
All notable changes to this web app will be documented here.

This project adheres to [Semantic Versioning](https://semver.org/) (MAJOR.MINOR.PATCH).

## [1.5.3] — 2025-09-05
### Added
- **Tech Support** site role access: gated access to `/admin/admin_functions.php` and `/admin/techsupport.php`.
- **Token-based password reset** flow:
  - `/users/forgot/` issues a one-time token and sends a reset link.
  - `/users/reset/` consumes the token, lets users set a new password (no current password), clears `must_change_password`, and redirects to `/dashboard/`.
  - Auto-creation + indexes for `password_resets` table.
- **Profile upgrades**:
  - “Your Site Roles” section (label + rights badges for Editor/Admin/Super Admin).
  - “Badges Earned” panel with the same hover tooltips as top nav.
- **Bug tracker modal** improvements:
  - Shows **Reported Bug Summary** (date, reporter, summary) and **Resolution Data** (date, resolver, comment) when available.
- **Bug badge module**:
  - Display in top nav and profile.
  - Config toggle `BUG_BADGE_ICON` (`'fa'` vs `'svg'`) to switch icon renderer.

### Changed
- Top-nav userbox: refined role badges and avatar handling.
- Dashboard copy + layout polish; responsive tweaks for bug tracker filters and tables.

### Fixed
- PHP syntax error in `/common/bug_badges.php` (arrow in parameter list).
- Reliable session bootstrap across shared hosts.
- Avatar URL/file resolution edge cases.

### Security
- Password reset uses **single-use**, **time-limited** tokens; prior tokens invalidated on issuance.
- **Enumeration-safe** responses for forgot-password requests.
- CSRF tokens on relevant forms.
- `must_change_password` cleared only after a successful reset.

### Database / Migration Notes
- Ensures `password_resets(token)` **unique index** and `password_resets(user_id)` index exist.
- Ensures `datausers.must_change_password` column exists (auto-added where needed).

### Upgrade Steps
1. Deploy code and include `/common/version.php` with:
   - `define('HPADOC_HUB_VERSION', '1.5.3');`
2. Visit `/users/forgot/` once to let the page auto-create the `password_resets` table/indexes (if not already present).
3. Clear any opcode/page caches.

-->
