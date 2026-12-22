## Purpose

Provide an advisory-free, reproducible Composer dependency baseline for the backup image that passes standard repository validation and Docker image builds without weakening security policy or mixing into issue #18 bridge upgrades.

## ADDED Requirements

### Requirement: The backup advisory failure is evidenced and scoped
The change SHALL record the backup Composer manifest and lockfile state, the `phpmailer/phpmailer` constraint, the Composer 2.10 rejection of affected releases, and the backup dependency's observed usage before selecting a remediation.

#### Scenario: Recording the blocking baseline
- **WHEN** an implementer inspects the backup baseline at the SensIQue revision
- **THEN** the evidence identifies `backup/composer.json`, the `^6.11` constraint, the rejected `v6.11.0`, `v6.11.1`, and `v6.12.0` releases, the advisory identifiers, and the backup files that reference PHPMailer

#### Scenario: Backup workspace is unavailable during analysis
- **WHEN** the analysis environment does not contain the `backup/` directory or network advisory metadata
- **THEN** the missing evidence is recorded explicitly and no target version or usage claim is fabricated

### Requirement: Security-advisory enforcement is never weakened
The remediation SHALL pass Composer's default security-advisory policy and SHALL NOT ignore advisories, disable advisory blocking, bypass audit checks, vendor patched packages, or alter global verification configuration.

#### Scenario: Reviewing the remediation diff
- **WHEN** a reviewer inspects the backup manifest, lockfile, CI workflow, and build configuration
- **THEN** no advisory ignore entry, disabled `audit.block-insecure`, `--no-audit`, `--no-check-all`, patched vendor copy, or global audit-policy exception is present

#### Scenario: Retaining the current constraint
- **WHEN** the backup baseline still requires `phpmailer/phpmailer ^6.11`
- **THEN** the change is not accepted because it resolves to an advisory-affected release

### Requirement: The backup baseline resolves to an advisory-free dependency set
The change SHALL ensure the backup Composer baseline resolves only dependency versions not matched by Composer security advisories and supported by the backup image's PHP runtime.

#### Scenario: An unaffected release is available
- **WHEN** Composer metadata provides a PHPMailer release accepted under the default advisory policy
- **THEN** `backup/composer.json` and `backup/composer.lock` resolve to that unaffected release or safe maintained line

#### Scenario: No unaffected release is available or PHPMailer is unused
- **WHEN** no unaffected PHPMailer release is compatible with the backup image, or the backup baseline does not use PHPMailer
- **THEN** the dependency is removed or replaced with a maintained advisory-free option and no affected version remains in the lockfile

### Requirement: Backup validation and image build pass
The change SHALL allow a clean backup Composer install, the repository validation workflow, and the backup Docker image build to complete under Composer 2.10's default policy.

#### Scenario: Clean backup install
- **WHEN** a clean `composer install` runs in `backup/` with Composer 2.10
- **THEN** dependency installation and the default advisory check complete without the PHPMailer advisory failure

#### Scenario: Repository validation and image build
- **WHEN** the repository validation workflow runs for the separate backup change
- **THEN** the workflow and backup image build pass, and the resulting lockfile is reproducible on a clean rebuild

### Requirement: Backup mail behavior is preserved or removal is justified
The change SHALL verify any remaining backup mail path after remediation, or SHALL rely on recorded evidence that PHPMailer is unused before removing it.

#### Scenario: PHPMailer remains in the backup image
- **WHEN** backup code still uses PHPMailer or its replacement
- **THEN** a staging or manual smoke test verifies the backup mail behavior after the baseline update

#### Scenario: PHPMailer is removed
- **WHEN** PHPMailer is removed as unused
- **THEN** the recorded usage scan shows no backup script, container entrypoint, cron entry, or configuration references it

### Requirement: The remediation stays separate from issue #18
The change SHALL modify only the backup dependency baseline and SHALL remain independent of the issue #18 Contao bridge extension upgrades.

#### Scenario: Comparing the change with issue #18
- **WHEN** a reviewer inspects the backup remediation diff
- **THEN** no `contao/composer.json` bridge constraint, Contao upgrade, or unrelated extension change is included

#### Scenario: Rolling back the backup remediation
- **WHEN** the backup image verification fails
- **THEN** restoring the previous backup manifest and lockfile and rebuilding reverts the change without a data or schema migration

### Requirement: Sensitive operational data is excluded
The change SHALL NOT contain production credentials, SMTP secrets, database dumps, attachment files, message content, or personal data.

#### Scenario: Reviewing artifacts and evidence
- **WHEN** a reviewer inspects the change and its recorded verification output
- **THEN** only package metadata, file paths, advisory identifiers, aggregate build results, and non-sensitive classifications are present

## Commit Message
fix(backup): unblock image build with advisory-free dependency baseline (#115)
