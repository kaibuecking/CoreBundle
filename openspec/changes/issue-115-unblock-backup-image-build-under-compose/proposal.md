## Why

SensIQue PR #20 (issue #18) is blocked by the repository validation workflow during the backup Docker image build. `backup/composer.json` requires `phpmailer/phpmailer ^6.11`, but Composer 2.10 rejects the available versions (`v6.11.0`, `v6.11.1`, `v6.12.0`) because they are affected by security advisories.

The backup image must build under Composer's default security-advisory policy without disabling advisories, ignoring advisories, or weakening validation for other repositories or packages. The remediation belongs to the standalone backup dependency baseline and must stay separate from the Contao 4.13 bridge extension upgrades in issue #18.

## What Changes

- Inventory the backup Composer baseline: `backup/composer.json`, its lockfile, the resolved PHPMailer version, the blocking advisory report, and whether backup scripts actually use PHPMailer.
- Select an evidence-backed safe remediation for the backup baseline: an unaffected PHPMailer release accepted by Composer 2.10, or removal/replacement of the dependency when no unaffected release is available or the backup code does not use it.
- Update only the backup dependency baseline and lockfile so a clean install resolves only advisory-free versions under the default audit policy.
- Verify that the repository validation workflow, backup image Docker build, and any affected backup mail behavior pass after the change.
- Record an independent, revertible baseline change and keep all issue #18 bridge upgrades out of scope.
- Do not disable or ignore security advisories globally, in the backup project, or in CI.

## Capabilities

### New Capabilities

- `backup-dependency-security`: A reproducible, advisory-free Composer dependency baseline for the backup image that passes standard validation and build without weakening security policy.

### Modified Capabilities

None.

## Impact

- This OpenSpec change directory only; no application, backup, build, deployment, or configuration files are modified by the proposal itself.
- Follow-up implementation is limited to the backup dependency baseline (`backup/composer.json`, `backup/composer.lock`) and any backup mail code strictly required for compatibility with the selected dependency.
- No changes to `contao/composer.json`, Contao bridge upgrades, issue #18, platform requirements, advisory configuration, or global CI verification.
- The current CoreBundle workspace does not contain a `backup/` directory. Evidence from the SensIQue backup baseline must be captured from the target application revision before implementation; missing evidence is recorded rather than guessed.
