# Tasks

## 1. Evidence

- [ ] 1.1 Locate `backup/composer.json`, `backup/composer.lock`, and the backup Docker/CI files in the SensIQue revision; record the revision used.
  - blocked: Only the `kaibuecking/corebundle` repository is materialized at `2b70fd6f`; no SensIQue application revision is present. Verified no `backup/` path exists in the working tree, `HEAD`, any local/remote ref, or repository history (recorded in `evidence.md`).
- [ ] 1.2 Capture the Composer 2.10 advisory failure and advisory identifiers for `phpmailer/phpmailer ^6.11`, including why `v6.11.0`, `v6.11.1`, and `v6.12.0` are rejected.
  - blocked: The SensIQue `backup/` Composer project and advisory metadata are unavailable; recording identifiers without them would fabricate evidence.
- [ ] 1.3 List PHPMailer releases accepted under the default advisory policy and compatible with the backup image's PHP version.
  - blocked: The backup image PHP version and the backup Composer baseline are unavailable in this workspace.
- [ ] 1.4 Scan backup scripts, Dockerfiles, cron entries, and configuration for actual PHPMailer usage.
  - blocked: No `backup/` directory, backup Docker/CI files, scripts, cron entries, or configuration exist in the materialized CoreBundle repository.

## 2. Remediation

- [ ] 2.1 Choose the minimal safe remediation: an unaffected PHPMailer release, removal of the unused dependency, or a maintained replacement when no unaffected release exists.
  - blocked: Depends on tasks 1.1-1.4; the SensIQue backup manifest, advisory results, and usage scan are unavailable, so no target version or disposition can be chosen.
- [ ] 2.2 Reject any option that ignores advisories, disables `audit.block-insecure`, uses `--no-audit`, vendors patched code, or retains an affected version.
  - blocked: No remediation option can be reviewed until tasks 1.1-1.4 produce the backup baseline; no such weakening change was applied.
- [ ] 2.3 Update only `backup/composer.json` and `backup/composer.lock` (plus backup mail code only if compatibility requires it).
  - blocked: `backup/composer.json` and `backup/composer.lock` are absent from this repository; the SensIQue working copy is not materialized.
- [ ] 2.4 Keep the backup baseline change separate from issue #18 and do not modify `contao/composer.json` or bridge extension constraints.
  - blocked: No backup baseline change could be produced because the SensIQue backup project is unavailable; `contao/composer.json` and bridge constraints are absent and untouched here.

## 3. Verification

- [ ] 3.1 Run a clean `composer install` in `backup/` with Composer 2.10 and default audit policy; confirm it succeeds.
  - blocked: No `backup/` Composer project exists in the materialized repository; Composer 2.10.3 and PHP 8.5.0 are available but there is no manifest or lockfile to install.
- [ ] 3.2 Run the repository validation workflow and confirm the backup image build passes.
  - blocked: The materialized CoreBundle repository has no backup image Dockerfile or repository validation/CI workflow to run.
- [ ] 3.3 If backup mail code remains, smoke-test the backup mail path and confirm delivery behavior.
  - blocked: No backup mail code or backup image exists in the materialized repository, and no SensIQue staging/runtime is provisioned.
- [ ] 3.4 Confirm the resulting lockfile resolves only advisory-free versions and that a clean rebuild reproduces it.
  - blocked: No resulting `backup/composer.lock` or backup image build context is available in this workspace.
- [x] 3.5 Confirm no credentials, SMTP secrets, message content, or production data were added.
  - evidence: `git status`/`git diff` and `evidence.md` inspection show only change-directory documentation with repository paths, metadata, and aggregate blocker findings; no sensitive operational data.

## 4. Validation

- [x] 4.1 Run `openspec validate issue-115-unblock-backup-image-build-under-compose --type change --strict --json --no-interactive`.
- [x] 4.2 Fix all ERROR entries and rerun validation until it passes.
