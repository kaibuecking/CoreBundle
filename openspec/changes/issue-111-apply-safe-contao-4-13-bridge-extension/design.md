## Context

SensIQue#6 evaluated the direct non-con4gis extensions against the locked Contao `4.13.58` application baseline (application revision `b6ff330b66c37349c299028138433c2a764e2bde`) and approved only patch-level bridge upgrades plus one conditional Altcha minor before the Contao 5.7 platform upgrade in SensIQue#8. This change executes those approved bridges in the SensIQue application repository.

Current locked versions and approved bridge targets:

| Package | Locked today | Bridge target | 4.13 support evidence | Targeted check |
| --- | --- | --- | --- | --- |
| `terminal42/contao-fineuploader` | `3.5.4` | `3.5.5` | Target declares `contao/core-bundle ^4.13 \|\| ^5.0` | Certificate upload, avatar upload, template override, stored file/thumbnail |
| `netzmacht/contao-font-awesome-inserttag` | `2.2.0` | `2.2.1` | Target declares `contao/core-bundle ^4.9 \|\| ^5.0` | Every used `{{fa::...}}` variant and direct `fa fa-*` icon with CSS load |
| `madeyourday/contao-rocksolid-antispam` | `v2.1.2` | `v2.1.3` | Target declares `contao/core-bundle ^4.13 \|\| ^5.0 \|\| ^6.0` | Legitimate form submit accepted and spam submit blocked |
| `madeyourday/contao-rocksolid-slider` | `v2.2.9` | `v2.2.10` | Target declares `contao/core-bundle ^4.13 \|\| ^5.0` | Slider content element rendering |
| `markocupic/contao-altcha-antispam` | `0.6.9` | `0.7.3` (conditional) | Target declares `contao/core-bundle ^4.13 \|\| ^5.0` | Config keys, challenge render, valid/invalid/expired solve |

`kartik-v/bootstrap-fileinput` is a `dev-master` Composer requirement, while `contao/templates/member_register.html5` loads the checked-in `contao/files/kartik-v/bootstrap-fileinput` asset through `files/kartik-v/...` (backed by `contao/web/files/kartik-v -> ../../files/kartik-v`). The Composer requirement is removed without touching the checked-in asset or template paths.

## Goals / Non-Goals

**Goals:**

- Apply exactly the SensIQue#6-approved Contao 4.13 bridge versions in `contao/composer.json` and `contao/composer.lock`.
- Keep every target within its explicit Contao 4.13 support boundary and stop before the Contao 5 boundary.
- Gate the Altcha minor upgrade on verification of existing config keys and challenge markup.
- Run one targeted feature check per bridge, `composer validate`, a reviewable lockfile diff, and an image build.
- Preserve lockfile-only rollback and zero database/content migration.

**Non-Goals:**

- Upgrading Contao core or any package version that requires Contao 5.2 or newer.
- Changing con4gis packages, Notification Center, cron bundle, Leads, or Font Awesome Inserttag 2.2.3.
- Running a global dependency sweep or updating unrelated lockfile entries.
- Changing application code, templates, tests, build, deployment, or runtime configuration.
- Running or adding database/content migrations.

## Decisions

### The SensIQue#6 bridge set is the exact execution boundary

Only the five approved bridge packages and the Kartik Composer-requirement removal are in scope. Target constraints are set so the manifest permits the approved bridge target while the lockfile records the exact target version. No bridge is applied for `bugbuster/contao-cron-bundle`, Font Awesome Inserttag `2.2.3`, Leads `3.x`, Notification Center `2.x`, `madeyourday/contao-rocksolid-columns`, or the con4gis 8/projects 5/groups 2.10/forum 5 boundary; those remain with SensIQue#8.

### Updates are targeted and the lock diff is reviewable

Composer updates are limited to the named package changes and run from `contao/`. A global `composer update` is not used. The `contao/composer.lock` diff is reviewed to confirm only the bridge targets, the Kartik requirement removal, and their legitimate transitive resolution consequences changed; unrelated version drift rejects the update.

### Altcha is conditionally upgraded after a review gate

Before applying `markocupic/contao-altcha-antispam` `0.7.3`, the implementer reviews the existing `contao/config/config.yaml` keys (`algorithm: 'SHA-256'`, `range_min: 1000`, `range_max: 10000`, `challenge_expiry: 3600`) and the rendered challenge markup against the `0.7.3` behavior. If the configuration tree or challenge markup is incompatible, the package stays at `0.6.9`, no config/template workaround is added, and the blocker is reported. If compatible, the upgrade runs the challenge render, valid-solve, and invalid/expired-solve checks.

### Each bridge has one targeted feature check

Because these features are largely data- or configuration-driven and no application test suite covers them, validation uses the targeted checks defined in the SensIQue#6 regression/rollback plan against staging with a restored/anonymized database where needed. Checks record commands/queries and pass/fail results only; they do not copy production data, certificates, avatars, credentials, or row payloads into the repository.

### Rollback is lockfile-only and no migration is expected

All approved bridges are patch-level except the gated Altcha minor, and no schema or content migration is expected. Rollback reverts `contao/composer.json` and `contao/composer.lock` together, rebuilds/redeploys the previous image, and re-runs the affected targeted check. If a bridge unexpectedly writes data, restore the pre-bridge staging snapshot before retrying.

### Validation and evidence gaps remain explicit

The implementer runs `composer validate --no-check-publish` in `contao/`, reviews the lock diff, builds the image from the updated lock, and records the result of each targeted feature check. Database/staging state is not available in the analysis environment, so those feature checks must be executed in staging or reported as not run with the blocker; code search alone is not presented as proof for data-driven RockSolid behavior.

## Risks / Trade-offs

- **Altcha `0.7.3` is a minor upgrade.** Config keys or challenge markup may change. Mitigation: review gate; defer and keep `0.6.9` if incompatible.
- **RockSolid antispam and slider usage is data/configuration-driven.** Code search cannot prove usage or content shape. Mitigation: staging checks against restored data for form protection and slider content.
- **Targeted Composer update can still move transitive packages.** Mitigation: inspect the full lockfile diff and reject unrelated drift.
- **Feature checks require staging and an anonymized database.** Mitigation: run them operationally before completion or record the unexecuted check and blocker; never commit production data.
- **Bridge regression may surface an unexpected incompatibility.** Mitigation: stop, revert Composer files, and defer the package to SensIQue#8 instead of expanding application changes.

## Migration Plan

1. Record the baseline `contao/composer.json`, `contao/composer.lock`, lock hash, and current image tag/digest.
2. Review the Altcha config keys and challenge markup before touching the Altcha package.
3. Apply the named bridge updates and Kartik requirement removal in SensIQue `contao/` only.
4. Run `composer validate --no-check-publish`, review the lockfile diff, and rebuild the image.
5. Run the targeted feature check for each upgraded package and for the Kartik asset.
6. If any check fails, revert `contao/composer.json` and `contao/composer.lock`, redeploy the previous image, and report the failure.
7. Confirm no database/content migration was required and no application/build/configuration files changed.
8. Rollback touches only `contao/composer.json` and `contao/composer.lock` plus image redeployment; no schema or content restoration is planned, and only an unexpected data write triggers the pre-bridge staging snapshot restore.
