# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

0.1.1 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: PHPStan at level 5 with a day-one baseline (15 errors), `config.platform.php` pinned to `Requires PHP` 8.1, a prod-only `vendor/composer/installed.json`, the fleet exclusion list in `.distignore` and `.gitattributes`, and `mai-sites.json` gitignored.

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.
- Worth a look in the baseline: a `sprintf()` with more values than placeholders and a `sleep()` given a float, both in `classes/class-cli.php`, and `UrlFetcher::fetch_url()` with a path that returns nothing.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-redirect-fixer` prints only the plugin name.
- `composer install && composer stan` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- No test suite. No Herd site symlinks this plugin.

## Gotchas

- The plugin is a WP-CLI command. PHPStan has no WP-CLI stubs, so the `WP_CLI` calls sit in the baseline.
- `composer.json` autoloads `classes/` (PSR-4 plus classmap). Rerun `composer dump-autoload --no-dev` after adding a class.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
- `.distignore` and `.gitattributes` must stay byte-identical to mai-accordion's (the fleet source).
