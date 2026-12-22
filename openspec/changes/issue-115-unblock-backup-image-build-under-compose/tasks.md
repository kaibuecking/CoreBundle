# Tasks

## 1. Evidence

- [ ] 1.1 Locate `backup/composer.json`, `backup/composer.lock`, and the backup Docker/CI files in the SensIQue revision; record the revision used.
- [ ] 1.2 Capture the Composer 2.10 advisory failure and advisory identifiers for `phpmailer/phpmailer ^6.11`, including why `v6.11.0`, `v6.11.1`, and `v6.12.0` are rejected.
- [ ] 1.3 List PHPMailer releases accepted under the default advisory policy and compatible with the backup image's PHP version.
- [ ] 1.4 Scan backup scripts, Dockerfiles, cron entries, and configuration for actual PHPMailer usage.

## 2. Remediation

- [ ] 2.1 Choose the minimal safe remediation: an unaffected PHPMailer release, removal of the unused dependency, or a maintained replacement when no unaffected release exists.
- [ ] 2.2 Reject any option that ignores advisories, disables `audit.block-insecure`, uses `--no-audit`, vendors patched code, or retains an affected version.
- [ ] 2.3 Update only `backup/composer.json` and `backup/composer.lock` (plus backup mail code only if compatibility requires it).
- [ ] 2.4 Keep the backup baseline change separate from issue #18 and do not modify `contao/composer.json` or bridge extension constraints.

## 3. Verification

- [ ] 3.1 Run a clean `composer install` in `backup/` with Composer 2.10 and default audit policy; confirm it succeeds.
- [ ] 3.2 Run the repository validation workflow and confirm the backup image build passes.
- [ ] 3.3 If backup mail code remains, smoke-test the backup mail path and confirm delivery behavior.
- [ ] 3.4 Confirm the resulting lockfile resolves only advisory-free versions and that a clean rebuild reproduces it.
- [ ] 3.5 Confirm no credentials, SMTP secrets, message content, or production data were added.

## 4. Validation

- [ ] 4.1 Run `openspec validate issue-115-unblock-backup-image-build-under-compose --type change --strict --json --no-interactive`.
- [ ] 4.2 Fix all ERROR entries and rerun validation until it passes.
