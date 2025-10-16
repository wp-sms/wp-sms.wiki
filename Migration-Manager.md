Coordinates schema/data changes when the plugin is upgraded. Ensures idempotent, versioned upgrades across single and multisite installs.

- **Primary location**: `includes/class-wpsms-install.php` → `upgrade()`
- **Version flag**: `wp_sms_db_version` option
- **Supporting example**: `src/Admin/LicenseManagement/LicenseMigration.php`

## How it works
- On `plugins_loaded`, `plugin_upgrades()` runs and delegates to `upgrade()` on each site (via `executeOnSingleOrMultiSite`).
- `upgrade()` inspects the stored DB version and applies conditional changes:
  - Add/modify columns (e.g., add `status`, `response` to `{prefix}sms_send`)
  - Fix charset/collation mismatches
  - Create new tables (e.g., OTP tables)
- Finally, it updates `wp_sms_db_version` to the current `WP_SMS_VERSION`.

## Writing a new migration
1. Determine the version gate (e.g., `< 4.1.0`).
2. Check the environment (table/column existence) before altering.
3. Apply schema or data changes.
4. Keep operations idempotent.
5. Update the stored version.

## Example: License data migration
`src/Admin/LicenseManagement/LicenseMigration.php` encapsulates license-related upgrade steps (e.g., option reshaping, data moves). Use focused migration classes for complex domain-specific changes and call them from `upgrade()`.

## Multisite behaviour
Migrations run per-site using `switch_to_blog(...)` to ensure each blog’s tables and options are updated consistently.

## Best Practices
- Guard every change with existence checks.
- Prefer small, incremental steps over large, multi-purpose changes.
- Log (or add admin notices) on exceptional states; fail safely.
- Test both fresh install and upgrade-from-previous scenarios.

## References
- `includes/class-wpsms-install.php`
- `src/Admin/LicenseManagement/LicenseMigration.php`
- WordPress `dbDelta()` and `switch_to_blog()` docs
