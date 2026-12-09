# Aurora Glass v0.5.4 — Pelican 1.x compatibility

**Panel constraint:** `^1.0.0` · **Plugin API:** 1 · **Panels:** admin, app, server.

- Allow stable Pelican 1.x versions, excluding 2.0.0.
- Keep native theme selection, Filament base CSS and appearance settings intact. No core changes, migrations or new dependencies.
- The official theme and settings contracts are unchanged from rc.5 to 1.0.0.
- Run automated syntax, CSS, theme isolation and archive checks before release. Live 1.0.0 and later minor version validation remains pending.

Install `Aurora-Glass-0.5.4.zip`. The update feed lists the 1.0.0 target; Pelican Hub publication is separate. Use v0.5.3 on rc.5.

## Previous release

# Aurora Glass v0.5.3 — Pelican Panel rc.5 compatibility

**Target:** Pelican Panel `1.0.0-rc.5` (6 December 2026), plugin API 1 and the `app`, `admin` and `server` panels.

## Changes
- Update strict plugin compatibility to rc.5, bump metadata, automated assertions and package/release filenames.
- Compared Pelican rc.4 and rc.5: `HasTheme`, `HasPluginSettings`, `ThemeService`, and `EnvironmentWriterTrait` have identical source.
- Preserve the existing active-only CSS, native Filament styling, 25 saved appearance settings, and four presets.
- No core changes, migrations, new runtime dependencies or permission changes.

## Distribution
`Aurora-Glass-0.5.3.zip` is installable; `Aurora-Glass-0.5.3-source.zip` includes sources and tests. Package build emits `SHA256SUMS.txt` and `update.json`. GitHub Releases do not automatically update Pelican Hub's hosted update feed.

## Validation
GitHub Actions checks PHP syntax, theme contract, browser CSS and archive integrity. **Live rc.5 end-to-end verification is pending**, notably account devices, Filament 2FA, schedule forms, delayed file loading, Monaco theme, mobile console scrolling and restricted permissions. Keep Aurora v0.5.2 for Pelican rc.4.
