# Tasks

## 1. Baseline And Gates

- [ ] 1.1 Record the SensIQue revision, current `contao/composer.json`/`contao/composer.lock` hash, and current image tag/digest.
- [ ] 1.2 Confirm the locked baseline matches the SensIQue#6 evidence set for the five bridge packages and `kartik-v/bootstrap-fileinput`.
- [ ] 1.3 Review `contao/config/config.yaml` Altcha keys (`algorithm`, `range_min`, `range_max`, `challenge_expiry`) and current challenge markup against the `0.7.3` behavior; record the gate result.
- [ ] 1.4 If the Altcha review finds an incompatibility, keep `0.6.9`, record the blocker, and exclude the Altcha upgrade from this change.

## 2. Apply Approved Composer Bridges

- [ ] 2.1 Update `contao/composer.json` constraints only as needed to allow the approved bridge targets.
- [ ] 2.2 Run a targeted Composer update in `contao/` for `terminal42/contao-fineuploader` to `3.5.5`; do not run a global update.
- [ ] 2.3 Update `netzmacht/contao-font-awesome-inserttag` to `2.2.1`.
- [ ] 2.4 Update `madeyourday/contao-rocksolid-antispam` to `v2.1.3`.
- [ ] 2.5 Update `madeyourday/contao-rocksolid-slider` to `v2.2.10`.
- [ ] 2.6 Update `markocupic/contao-altcha-antispam` to `0.7.3` only if the section 1 gate passed.
- [ ] 2.7 Remove the `kartik-v/bootstrap-fileinput` requirement from `contao/composer.json` and the lockfile while keeping the checked-in `contao/files/kartik-v/bootstrap-fileinput` asset and existing template paths unchanged.
- [ ] 2.8 Confirm no package outside the approved bridge set, Altcha gate, and Kartik removal changed in `contao/composer.lock`; reject and redo the update if unrelated drift appears.

## 3. Targeted Feature Checks

- [ ] 3.1 Fineuploader: verify certificate upload, avatar upload, `fineuploader_frontend.html5` template override, and stored file/thumbnail against staging data.
- [ ] 3.2 Font Awesome Inserttag: render all used `{{fa::...}}` variants (`book 2x`, `search`, `pencil`, `square-o`, `square`, `arrow-up 2x`) plus a direct `fa fa-*` icon and confirm the application Font Awesome CSS loads.
- [ ] 3.3 RockSolid antispam: verify a legitimate form submission is accepted and a spam submission is blocked, with form settings preserved.
- [ ] 3.4 RockSolid slider: render stored slider content elements and confirm slides, navigation, and styles work.
- [ ] 3.5 Altcha (if upgraded): verify config keys, challenge render, valid solve accepted, and invalid/expired challenge rejected.
- [ ] 3.6 Kartik asset: open the avatar/certificate fileinput UI and confirm it loads from the checked-in `files/kartik-v/bootstrap-fileinput` path, not a Composer vendor path.
- [ ] 3.7 Record command/query and pass/fail results without committing production data, certificates, avatars, credentials, or row payloads.

## 4. Validation And Rollback

- [ ] 4.1 Run `composer validate --no-check-publish` in `contao/`.
- [ ] 4.2 Review the complete `contao/composer.lock` diff for the approved targets, legitimate transitive changes, and absence of unrelated upgrades.
- [ ] 4.3 Build the application image from the updated lock.
- [ ] 4.4 Confirm no application code, template, DCA, test, build, deployment, configuration, or database/content migration change was made.
- [ ] 4.5 On any failure, revert `contao/composer.json` and `contao/composer.lock` together, rebuild/redeploy the previous image, re-run the affected targeted check, and report the failure.
- [ ] 4.6 Confirm rollback requires only the Composer manifest/lock reversion and image redeployment; restore the pre-bridge staging snapshot only if a bridge unexpectedly wrote data.

## 5. Validation Commands

- [ ] 5.1 `openspec validate issue-111-apply-safe-contao-4-13-bridge-extension --type change --strict --json --no-interactive`
