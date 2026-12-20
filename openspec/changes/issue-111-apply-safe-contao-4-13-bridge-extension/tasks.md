# Tasks

## 1. Baseline And Gates

- [ ] 1.1 Record the SensIQue revision, current `contao/composer.json`/`contao/composer.lock` hash, and current image tag/digest.
  - blocked: no SensIQue application checkout exists in this CoreBundle repository (verified `git ls-files` and filesystem: no `contao/` directory, `contao/composer.json`, or `contao/composer.lock`), and no image runtime/tag/digest source is available; only the SensIQue revision is recorded in `design.md`.
- [ ] 1.2 Confirm the locked baseline matches the SensIQue#6 evidence set for the five bridge packages and `kartik-v/bootstrap-fileinput`.
  - blocked: no `contao/composer.lock` exists in this CoreBundle checkout (verified by `git ls-files`), so the locked baseline for the five bridge packages and Kartik cannot be inspected.
- [ ] 1.3 Review `contao/config/config.yaml` Altcha keys (`algorithm`, `range_min`, `range_max`, `challenge_expiry`) and current challenge markup against the `0.7.3` behavior; record the gate result.
  - blocked: no `contao/config/config.yaml`, templates, or Altcha package source exists in this workspace (only the CoreBundle checkout is present), so the config-key and challenge-markup review cannot be performed.
- [ ] 1.4 If the Altcha review finds an incompatibility, keep `0.6.9`, record the blocker, and exclude the Altcha upgrade from this change.
  - blocked: the section 1 Altcha compatibility gate could not be executed because the SensIQue `contao/config/config.yaml` and target package source are absent from this workspace.

## 2. Apply Approved Composer Bridges

- [ ] 2.1 Update `contao/composer.json` constraints only as needed to allow the approved bridge targets.
  - blocked: no `contao/composer.json` exists in this CoreBundle repository (verified with `git ls-files` and filesystem listing); the proposal records that CoreBundle requires no implementation change for this bridge-only scope.
- [ ] 2.2 Run a targeted Composer update in `contao/` for `terminal42/contao-fineuploader` to `3.5.5`; do not run a global update.
  - blocked: no `contao/` application directory or `contao/composer.json`/`contao/composer.lock` exists in this workspace to run the targeted Composer update against; only CoreBundle's root `composer.json` is present.
- [ ] 2.3 Update `netzmacht/contao-font-awesome-inserttag` to `2.2.1`.
  - blocked: no `contao/` application directory or `contao/composer.json`/`contao/composer.lock` exists in this workspace to apply the targeted package update.
- [ ] 2.4 Update `madeyourday/contao-rocksolid-antispam` to `v2.1.3`.
  - blocked: no `contao/` application directory or `contao/composer.json`/`contao/composer.lock` exists in this workspace to apply the targeted package update.
- [ ] 2.5 Update `madeyourday/contao-rocksolid-slider` to `v2.2.10`.
  - blocked: no `contao/` application directory or `contao/composer.json`/`contao/composer.lock` exists in this workspace to apply the targeted package update.
- [ ] 2.6 Update `markocupic/contao-altcha-antispam` to `0.7.3` only if the section 1 gate passed.
  - blocked: no `contao/` application directory or `contao/composer.json`/`contao/composer.lock` exists in this workspace, and the conditional section 1 Altcha gate could not be run.
- [ ] 2.7 Remove the `kartik-v/bootstrap-fileinput` requirement from `contao/composer.json` and the lockfile while keeping the checked-in `contao/files/kartik-v/bootstrap-fileinput` asset and existing template paths unchanged.
  - blocked: no `contao/composer.json`, `contao/composer.lock`, or checked-in `contao/files/kartik-v/bootstrap-fileinput` asset exists in this CoreBundle checkout.
- [ ] 2.8 Confirm no package outside the approved bridge set, Altcha gate, and Kartik removal changed in `contao/composer.lock`; reject and redo the update if unrelated drift appears.
  - blocked: no `contao/composer.lock` exists in this workspace and no bridge updates could be applied, so no lockfile diff can be confirmed.

## 3. Targeted Feature Checks

- [ ] 3.1 Fineuploader: verify certificate upload, avatar upload, `fineuploader_frontend.html5` template override, and stored file/thumbnail against staging data.
  - blocked: no SensIQue application runtime, staging host, or anonymized staging database is available in this environment (only a CoreBundle source checkout; no `docker` command installed), so upload flows cannot be executed.
- [ ] 3.2 Font Awesome Inserttag: render all used `{{fa::...}}` variants (`book 2x`, `search`, `pencil`, `square-o`, `square`, `arrow-up 2x`) plus a direct `fa fa-*` icon and confirm the application Font Awesome CSS loads.
  - blocked: no SensIQue application runtime, templates, or web host is available in this workspace to render the inserttags and load `/assets/font-awesome/css/font-awesome.min.css`.
- [ ] 3.3 RockSolid antispam: verify a legitimate form submission is accepted and a spam submission is blocked, with form settings preserved.
  - blocked: no SensIQue application runtime or staging form/database environment is available in this workspace to submit legitimate and spam test forms.
- [ ] 3.4 RockSolid slider: render stored slider content elements and confirm slides, navigation, and styles work.
  - blocked: no SensIQue application runtime, staging content/database, or web host is available in this workspace to render stored slider content elements.
- [ ] 3.5 Altcha (if upgraded): verify config keys, challenge render, valid solve accepted, and invalid/expired challenge rejected.
  - blocked: the Altcha upgrade is conditional on the unexecuted section 1 gate, and no SensIQue runtime or staging environment exists in this workspace to test challenge rendering and solving.
- [ ] 3.6 Kartik asset: open the avatar/certificate fileinput UI and confirm it loads from the checked-in `files/kartik-v/bootstrap-fileinput` path, not a Composer vendor path.
  - blocked: no SensIQue runtime/web host and no checked-in `contao/files/kartik-v/bootstrap-fileinput` path exist in this CoreBundle workspace to open the fileinput UI.
- [ ] 3.7 Record command/query and pass/fail results without committing production data, certificates, avatars, credentials, or row payloads.
  - blocked: no targeted feature check could be executed because no SensIQue application, staging database, or image runtime is available in this environment.

## 4. Validation And Rollback

- [ ] 4.1 Run `composer validate --no-check-publish` in `contao/`.
  - blocked: no `contao/` directory or `contao/composer.json` exists in this CoreBundle repository (verified via `git ls-files`), so the required check cannot be run from the affected package directory.
- [ ] 4.2 Review the complete `contao/composer.lock` diff for the approved targets, legitimate transitive changes, and absence of unrelated upgrades.
  - blocked: no `contao/composer.lock` exists in this workspace and no bridge updates were applied, so there is no lockfile diff to review.
- [ ] 4.3 Build the application image from the updated lock.
  - blocked: no updated `contao/composer.lock`, application image build definition, or container runtime (`docker` not found) exists in this workspace.
- [x] 4.4 Confirm no application code, template, DCA, test, build, deployment, configuration, or database/content migration change was made.
- [ ] 4.5 On any failure, revert `contao/composer.json` and `contao/composer.lock` together, rebuild/redeploy the previous image, re-run the affected targeted check, and report the failure.
  - blocked: no bridge update could be applied and no application image could be built or redeployed in this environment, so the rollback path could not be exercised.
- [ ] 4.6 Confirm rollback requires only the Composer manifest/lock reversion and image redeployment; restore the pre-bridge staging snapshot only if a bridge unexpectedly wrote data.
  - blocked: no deployment or pre-bridge staging snapshot is accessible in this environment to verify rollback/data-write behavior for the SensIQue application.

## 5. Validation Commands

- [x] 5.1 `openspec validate issue-111-apply-safe-contao-4-13-bridge-extension --type change --strict --json --no-interactive`
