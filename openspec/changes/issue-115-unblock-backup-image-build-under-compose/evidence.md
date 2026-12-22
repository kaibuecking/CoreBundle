# Evidence and Blocker Record

## Materialized repository

- Repository: `github.com/kaibuecking/corebundle`
- Materialized revision: `2b70fd6f1668103d8f9eeae602089de206ad20af` (`origin/feature/issue-115-unblock-backup-image-build-under-compose`)
- Scope inspected: whole repository, all local and remote refs/tags present in this checkout.

## Verified findings

- The workspace contains no `backup/` directory, `backup/composer.json`, or `backup/composer.lock`.
- `git ls-tree -r --name-only HEAD`, `git log --all -- backup`, and object-path inspection found no `backup/` path in the repository history.
- No backup Dockerfile, compose file, cron entry, container entrypoint, or CI workflow exists in this repository.
- The SensIQue application revision referenced by the change is not materialized in this execution workspace. Only the `kaibuecking/corebundle` repository is present and writable.
- Available local tools: PHP `8.5.0` and Composer `2.10.3`. The backup Composer project itself is unavailable.

## Missing evidence (not fabricated)

- SensIQue application revision and the state/history of `backup/composer.json` and `backup/composer.lock` (task 1.1).
- Composer 2.10 advisory output and advisory identifiers for `phpmailer/phpmailer ^6.11`, including the reasons `v6.11.0`, `v6.11.1`, and `v6.12.0` are rejected (task 1.2).
- PHPMailer releases accepted under the default advisory policy and compatible with the backup image's PHP version (task 1.3).
- PHPMailer usage scan across backup scripts, Dockerfiles, cron entries, and configuration (task 1.4).

## Remediation and verification status

No backup manifest, lockfile, mail code, or CI/configuration file was modified. The remediation tasks (2.1-2.4), clean install/image verification tasks (3.1-3.5), and mail smoke test cannot be executed or evidenced without the SensIQue backup project. No advisory suppression, `--no-audit`, or vendor patch was introduced.

This evidence record contains only package metadata, repository paths, aggregate findings, and non-sensitive classifications. No credentials, SMTP secrets, message content, or production data were added.
