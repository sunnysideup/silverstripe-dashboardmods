# Breaking changes: 5 -> main

Compared: `5` (ccdeede) -> `main` (50f4562), generated 2026-12-07.

## Summary

The `main` branch requires Silverstripe CMS 6 and replaces the `silverstripe/dashboard` dependency with the fork `sunnysideup/dashboard`. No PHP, database or config changes are in the diff.

## Breaking changes

### Composer

- `silverstripe/recipe-cms` constraint changed from `^4.0 || ^5.0` to `^6.0`. Sites on Silverstripe 4 or 5 can no longer install this module. Fix: upgrade the site to CMS 6 first.
- `silverstripe/framework` is now required at `^6.3.10`. Fix: make sure the project uses framework 6.3.10 or newer.
- `silverstripe/dashboard` (`*`) was removed and replaced with `sunnysideup/dashboard` at `dev-main`. Projects may end up with a different dashboard package. They may also need `minimum-stability: dev` or an explicit constraint to install a dev branch. Fix: replace `silverstripe/dashboard` with `sunnysideup/dashboard` in your project and check the stability settings.

### Templates

- `templates/DashboardPanel.ss`: a missing closing `</a>` was added for the configure link (inside `Dashboard.CanConfigurePanels`). Markup and layout of the panel header may change. This is a bug fix, but CSS or JS that relied on the old broken HTML may behave differently (unconfirmed).
