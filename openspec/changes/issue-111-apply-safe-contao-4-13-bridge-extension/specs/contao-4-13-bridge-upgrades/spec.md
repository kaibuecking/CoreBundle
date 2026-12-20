## Purpose

Execute the SensIQue#6-approved Contao 4.13 bridge extension upgrades in the SensIQue application repository with one targeted regression check per upgraded package, explicit Altcha gating, lockfile review, image build validation, and lockfile-only rollback while preserving the Contao 5 boundary.

## ADDED Requirements

### Requirement: Only approved Contao 4.13 bridge changes are applied
The change SHALL update only the SensIQue Composer manifest and lockfile for the approved bridge targets: `terminal42/contao-fineuploader` to `3.5.5`, `netzmacht/contao-font-awesome-inserttag` to `2.2.1`, `madeyourday/contao-rocksolid-antispam` to `v2.1.3`, `madeyourday/contao-rocksolid-slider` to `v2.2.10`, conditional `markocupic/contao-altcha-antispam` to `0.7.3`, and removal of the `kartik-v/bootstrap-fileinput` Composer requirement. No other dependency SHALL be upgraded, and no package requiring Contao 5 SHALL be installed.

#### Scenario: Applying the approved bridge set
- **WHEN** the implementation updates the SensIQue dependency files
- **THEN** each approved package is locked at its target version and every target release still supports Contao `4.13`

#### Scenario: Encountering a deferred or Contao-5-only package
- **WHEN** a candidate update would install `bugbuster/contao-cron-bundle`, `netzmacht/contao-font-awesome-inserttag` `2.2.3`, `terminal42/contao-leads` `3.x`, `terminal42/notification_center` `2.x`, `madeyourday/contao-rocksolid-columns` `v2.1.3`, or any con4gis 8/forum 5 package
- **THEN** the package is not changed and remains deferred to SensIQue#8

#### Scenario: Detecting unrelated lockfile drift
- **WHEN** the `contao/composer.lock` diff contains a package version change not attributable to the approved bridges or Kartik removal
- **THEN** the update is rejected or re-applied narrowly so unrelated dependency versions remain unchanged

### Requirement: Fineuploader upgrade preserves uploads
The change SHALL upgrade `terminal42/contao-fineuploader` from `3.5.4` to `3.5.5` and SHALL verify certificate and avatar upload behavior, the overridden frontend template, and stored file/thumbnail handling.

#### Scenario: Fineuploader bridge regression
- **WHEN** `terminal42/contao-fineuploader` is locked at `3.5.5` and the targeted check runs
- **THEN** certificate upload, avatar upload, the `fineuploader_frontend.html5` template override, and stored file/thumbnail rendering succeed

#### Scenario: Fineuploader check fails
- **WHEN** the upload regression check fails
- **THEN** the Composer files are reverted and the failure is reported instead of changing application code or templates

### Requirement: Font Awesome inserttag upgrade renders all icon variants
The change SHALL upgrade `netzmacht/contao-font-awesome-inserttag` from `2.2.0` to `2.2.1` and SHALL verify every used inserttag variant and direct Font Awesome icon class renders with the application Font Awesome CSS asset.

#### Scenario: Font Awesome bridge regression
- **WHEN** `netzmacht/contao-font-awesome-inserttag` is locked at `2.2.1` and the affected pages are rendered
- **THEN** the used `{{fa::book 2x}}`, `{{fa::search}}`, `{{fa::pencil}}`, `{{fa::square-o}}`, `{{fa::square}}`, and `{{fa::arrow-up 2x}}` inserttags and direct `fa fa-*` icons render, and `/assets/font-awesome/css/font-awesome.min.css` loads

### Requirement: RockSolid antispam upgrade protects and accepts forms
The change SHALL upgrade `madeyourday/contao-rocksolid-antispam` from `v2.1.2` to `v2.1.3` and SHALL verify legitimate form submissions are accepted and spam submissions remain blocked.

#### Scenario: RockSolid antispam bridge regression
- **WHEN** `madeyourday/contao-rocksolid-antispam` is locked at `v2.1.3` and the targeted form check runs
- **THEN** a legitimate submission is accepted, a spam submission is blocked, and existing form protection settings are preserved

### Requirement: RockSolid slider upgrade renders stored content
The change SHALL upgrade `madeyourday/contao-rocksolid-slider` from `v2.2.9` to `v2.2.10` and SHALL verify stored slider content elements render correctly.

#### Scenario: RockSolid slider bridge regression
- **WHEN** `madeyourday/contao-rocksolid-slider` is locked at `v2.2.10` and pages with slider content are rendered
- **THEN** the slider content elements render with working slides, navigation, and styles

### Requirement: Altcha upgrade is gated by config and markup review
The change SHALL upgrade `markocupic/contao-altcha-antispam` from `0.6.9` to `0.7.3` only after reviewing the existing `algorithm`, `range_min`, `range_max`, and `challenge_expiry` configuration keys and the current challenge markup against the target release behavior, and SHALL verify challenge rendering plus valid, invalid, and expired challenge handling.

#### Scenario: Altcha review passes
- **WHEN** the config-key and challenge-markup review confirms compatibility with `0.7.3`
- **THEN** the package is upgraded to `0.7.3` and the challenge render, valid-solve, and invalid/expired-solve checks run

#### Scenario: Altcha review finds incompatibility
- **WHEN** the config-key or challenge-markup review finds an incompatibility with `0.7.3`
- **THEN** the package stays at `0.6.9`, no config or template workaround is added, and the blocker is reported for a later decision

#### Scenario: Altcha regression fails after upgrade
- **WHEN** the upgrade to `0.7.3` fails the challenge regression check
- **THEN** the Composer files are reverted to `0.6.9` and the failure is reported

### Requirement: Kartik Composer requirement is removed without breaking the asset
The change SHALL remove the `kartik-v/bootstrap-fileinput` Composer requirement from `contao/composer.json` and `contao/composer.lock`, SHALL keep the checked-in `contao/files/kartik-v/bootstrap-fileinput` asset and existing template paths, and SHALL verify the avatar/certificate fileinput UI loads from the checked-in path.

#### Scenario: Kartik requirement removal regression
- **WHEN** the Composer requirement is removed and the avatar/certificate widget is opened
- **THEN** the fileinput scripts and theme load from `files/kartik-v/bootstrap-fileinput` and the UI works without a Composer-installed package

### Requirement: Validation, build, and lockfile-only rollback are enforced
The change SHALL run `composer validate --no-check-publish` in `contao/`, SHALL produce a reviewable `contao/composer.lock` diff, SHALL build the application image from the updated lock, and SHALL document lockfile-only rollback. The change SHALL NOT run database or content migrations and SHALL NOT modify application code, templates, tests, build, deployment, or runtime configuration.

#### Scenario: Completing validation
- **WHEN** the bridge updates are complete
- **THEN** `composer validate --no-check-publish` passes, the lockfile diff shows only the approved changes, and the image build succeeds

#### Scenario: Rolling back a failed bridge
- **WHEN** validation, the image build, or a targeted feature check fails
- **THEN** `contao/composer.json` and `contao/composer.lock` are reverted together, the previous image is rebuilt/redeployed, and the affected targeted check is re-run without a database or content migration

#### Scenario: Checking scope and migration boundaries
- **WHEN** the implementation is reviewed
- **THEN** no database/content migration, application code, template, test, build, deployment, or configuration change was made, and rollback requires only restoring the Composer manifest/lock and previous image

## Commit Message
chore(deps): apply safe Contao 4.13 bridge extension upgrades (#18)
