# Upgrading from Aurora Glass 0.4.0 to 0.4.2

Aurora Glass 0.4.2 no longer uses the `aurora_glass_settings` database table. Settings now belong to Pelican's `.env` file and are read from `config/aurora-glass.php`. The old database table is **not** deleted by the update.

## Before updating

1. Back up your Pelican `.env` and database. Do not share the full `.env` file publicly; it contains secrets.
2. If you changed your 0.4.0 theme settings, export the existing JSON object:

```sql
SELECT settings FROM aurora_glass_settings WHERE id = 1;
```

3. For each key in the JSON, put its corresponding key/value into the Pelican `.env` file, using uppercase `AURORA_GLASS_` followed by the field name. Example: `light_bg` becomes `AURORA_GLASS_LIGHT_BG`. Color values should be in double quotes, e.g. `AURORA_GLASS_LIGHT_BG="#eef1f7"`. Numeric settings can be written unquoted.
4. Do not delete any preexisting `.env` keys. Avoid changing other panel settings.
5. Install/update Aurora Glass 0.4.2. Check that the appearance settings page shows the same values. Save the form, then reload the panel.
6. If a Laravel config cache was created manually, run `php artisan config:clear` in the Pelican panel directory. If the new stylesheet does not appear, check that Node.js 22+ and Yarn/Corepack are available and rebuild with `yarn install && yarn build`.

## Existing table

The old `aurora_glass_settings` table may remain as unused data. Keep it as a fallback backup until the appearance is fully verified. This version intentionally does not include SQL code or an uninstall migration to drop it.

## New installations

No migration or manual `.env` editing is required. Install the theme, open plugin settings, select a preset or fine-tune values and save.

## Upgrading to 0.5.0 — Pelican theme picker

Aurora Glass v0.5.0 requires **Pelican Panel v1.0.0-rc.3** and its official `HasTheme` interface. On rc.2, keep Aurora Glass v0.4.2. The plugin keeps the same ID (`aurora-glass`) and all 25 `.env`-backed settings.

For rc.3, update using Pelican's normal plugin import/update workflow, select Aurora Glass in the native theme picker, then verify the dark and light palettes, settings persistence and native server pages. Other switchable themes can remain enabled. The dynamic CSS and stylesheet are active only while Aurora is selected. No migrations, core patches or permission changes are included.

The old release's Filament CSS import is intentionally removed because the native selector adds theme CSS to Filament's existing styles rather than replacing them.

## v0.5.1 glass styling regression fix

On Pelican rc.3, Aurora Glass v0.5.0 can appear partially unstyled because scoped design variables did not match the scope root. v0.5.1 restores them without modifying your `AURORA_GLASS_*` settings or Pelican core. Upgrade with the native plugin manager, select Aurora and refresh the browser to use the rebuilt theme assets. Keep v0.4.2 for rc.2.

## Aurora Glass v0.5.2 for Pelican rc.4

Pelican Panel v1.0.0-rc.4 was released on 19 November 2026. Aurora Glass v0.5.1 used an exact rc.3 compatibility constraint, so on rc.4 the plugin may be reported as incompatible. v0.5.2 changes the constraint to rc.4 without changing the theme ID, CSS design or any of the 25 `AURORA_GLASS_*` settings.

Back up your current settings before updating, upgrade the panel using its official procedure, then update Aurora through the native plugin manager with `Aurora-Glass-0.5.2.zip`. Verify Aurora is selected in the native theme picker and check the console, files, forms and glass cards in dark and light appearance. If you remain on rc.3, keep Aurora Glass v0.5.1; do not edit the version constraint manually. This release does not alter Pelican core files or perform migrations.

## Aurora Glass v0.5.3 for Pelican rc.5

Pelican Panel v1.0.0-rc.5 was released on 6 December 2026. This update adjusts the exact compatibility target without changing saved appearance settings. Back up settings, update through Pelican's plugin manager, then check account devices and 2FA, schedule forms, file list/Monaco and mobile console on staging. Keep Aurora v0.5.2 for rc.4.
