## Why

SensIQue#6 approved a narrow set of Contao 4.13 bridge extension upgrades that reduce drift toward the Contao 5.7 target while keeping the current Contao 4.13.58 platform stable. Those upgrades were deferred from the analysis change and are now tracked by SensIQue#18. Contao-5-only releases and the con4gis/Notification Center platform boundary remain with SensIQue#8.

## What Changes

- Upgrade `terminal42/contao-fineuploader` from `3.5.4` to `3.5.5` in the SensIQue Composer manifest and lockfile, and verify certificate/avatar upload behavior.
- Upgrade `netzmacht/contao-font-awesome-inserttag` from `2.2.0` to `2.2.1`, and verify all used inserttag and direct `fa fa-*` icon variants render with the application Font Awesome asset.
- Upgrade `madeyourday/contao-rocksolid-antispam` from `v2.1.2` to `v2.1.3`, and test legitimate and spam form submissions.
- Upgrade `madeyourday/contao-rocksolid-slider` from `v2.2.9` to `v2.2.10`, and render slider content.
- Upgrade `markocupic/contao-altcha-antispam` from `0.6.9` to `0.7.3` only after reviewing the existing config keys and challenge markup, then verify valid, invalid, and expired challenges.
- Remove the `kartik-v/bootstrap-fileinput` Composer requirement while retaining the checked-in `contao/files/kartik-v/bootstrap-fileinput` asset, and verify the fileinput UI still loads from the checked-in path.
- Run one targeted feature check per upgraded package from the SensIQue#6 regression/rollback plan, `composer validate`, a reviewable lockfile diff, and an image build.
- Keep rollback lockfile-only and perform no database or content migration.

## Capabilities

### New Capabilities

- `contao-4-13-bridge-upgrades`: Controlled execution of the SensIQue#6-approved Contao 4.13 bridge extension upgrades, per-package feature regression checks, lockfile review/build validation, conditional Altcha gate, and lockfile-only rollback without crossing the Contao 5 boundary.

### Modified Capabilities

None.

## Impact

- Implementation changes only the SensIQue application Composer manifest (`contao/composer.json`) and lockfile (`contao/composer.lock`); the checked-in Kartik asset and its existing web symlink remain in place.
- No application source, template, DCA, test, build, deployment, or runtime configuration change is expected. If a bridge requires such a change to pass, stop and roll back rather than extending scope.
- No database schema or content migration is performed; rollback reverts the Composer files and redeploys the previous image.
- CoreBundle and Forum repositories require no implementation change for this bridge-only scope.
- Deferred to SensIQue#8: Contao 5 upgrade, con4gis 8, Notification Center 2, cron bundle, Leads disposition, Font Awesome Inserttag 2.2.3, and all other non-approved dependency updates.

## Non-Goals

- No Contao 5 core upgrade or any release requiring Contao 5.x.
- No con4gis 8, Notification Center 2, cron bundle, Leads, or Font Awesome Inserttag 2.2.3 changes.
- No database or content migration.
- No unrelated dependency sweep or global `composer update`.
- No application code, template, test, build, deployment, or configuration changes.
