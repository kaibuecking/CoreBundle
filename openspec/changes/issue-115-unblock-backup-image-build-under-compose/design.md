## Context

SensIQue PR #20 (issue #18) contains the Contao 4.13 bridge extension upgrades. Its repository validation workflow reaches the backup Docker image build, where `backup/composer.json` requires `phpmailer/phpmailer ^6.11`. Composer 2.10 rejects the available releases `v6.11.0`, `v6.11.1`, and `v6.12.0` because they match security advisories.

Issue #6 recorded `phpmailer/phpmailer` as a direct application dependency targeted at `^6.12` for the later platform change. That decision covers `contao/composer.json`, not the standalone backup image baseline. This change must unblock the backup image without mixing into issue #18 or silently weakening advisory enforcement.

The analysis workspace is the `kaibuecking/corebundle` repository and has no `backup/` directory or network/GitHub access. Therefore the exact Windows/CI advisory identifiers, the available unaffected release, and the backup code's PHPMailer usage must be captured from the SensIQue application revision during implementation. This design fixes the remediation policy and verification gates; it does not fabricate a target version.

## Goals / Non-Goals

**Goals:**

- Make the backup image resolve only advisory-free Composer dependencies under Composer 2.10's default audit policy.
- Keep the remediation isolated to the backup dependency baseline and independently revertible.
- Preserve or explicitly retire backup mail functionality based on observed usage.
- Make validation and image-build success reproducible from the lockfile.

**Non-Goals:**

- Ignoring advisories, lowering `audit.block-insecure`, using `--no-audit`, or changing CI security policy.
- Changing `contao/composer.json`, issue #18 bridge constraints, Contao 5 targets, or the application PHPMailer decision.
- Vendoring PHPMailer or manually patching vendor code.
- Copying SMTP credentials, message content, or production data into the change.

## Decisions

### Security policy is never weakened

No remediation may use `audit.ignore`, `audit.block-insecure: false`, `--no-audit`, `--no-check-all`, a patched vendor copy, or a fake platform package. The backup project must pass Composer 2.10's default advisory behavior. Rejecting `^6.11` also means none of `v6.11.0`, `v6.11.1`, or `v6.12.0` may remain as the resolved or pinned backup version.

### Remediation is evidence-gated and minimal

During implementation, capture from the SensIQue revision:

1. The contents and constraint history of `backup/composer.json` and `backup/composer.lock`.
2. The exact Composer 2.10 advisory output and advisory identifiers for `phpmailer/phpmailer`.
3. The list of releases that Composer accepts without advisories and supports on the backup image's PHP version.
4. Whether backup scripts, Dockerfiles, cron entries, or configuration actually load or reference PHPMailer.

Decision order:

1. If an unaffected PHPMailer release accepted by Composer 2.10 exists, require and lock that release (or its safe maintained line) and verify backup mail compatibility.
2. If no unaffected PHPMailer release exists and the backup baseline does not use it, remove `phpmailer/phpmailer` from `backup/composer.json` and refresh the lockfile.
3. If the dependency is used and no unaffected PHPMailer release exists, replace it with a maintained, advisory-free mailer (or an available system transport) with equivalent backup behavior, or block and record the blocker rather than retaining an affected version.

The selected target must be verified from advisory metadata at implementation time; no version is assumed in this analysis.

### Keep issue #18 independent

The backup manifest and lockfile change is a separate commit/change from the issue #18 bridge upgrades. No `contao/` constraint changes, Contao bridge templates, or #18 lockfile edits are included. Rollback is restoring the previous backup manifest and lockfile and rebuilding the backup image; no schema or data migration is involved.

### Verification covers build and runtime

A clean `composer install` in `backup/` must pass under Composer 2.10 with the default audit policy, the repository validation workflow must pass, and the backup Docker image must build. If backup mail code remains, a staging or manual smoke test must confirm the backup mail path after the update; if the dependency was removed as unused, the evidence scan must support removal.

## Risks / Trade-offs

- **No fixed PHPMailer release may exist in the available metadata.** Mitigation: remove the dependency when unused or replace it with a maintained alternative; never pin an advisory-affected release or suppress the audit.
- **Backup PHPMailer usage may be hidden in shell, cron, or container entrypoints.** Mitigation: search the whole backup image source and config, not only PHP files, before removing the dependency.
- **The backup image may run an older PHP version.** Mitigation: select a target version compatible with the image's actual PHP version and verify the container build.
- **The backup workspace is absent in the analysis repository.** Mitigation: record exact evidence to collect from the SensIQue revision and block implementation decisions that depend on unavailable advisory metadata.

## Migration Plan (Follow-up, Not This Change)

1. In a SensIQue working copy, capture the backup baseline and advisory evidence.
2. Apply the selected minimal remediation to `backup/composer.json` and `backup/composer.lock`.
3. Run a clean backup install under Composer 2.10, the repository validation workflow, and the backup Docker build.
4. If backup mail code is retained, run the backup mail smoke test; otherwise record the usage scan as removal evidence.
5. Commit separately from issue #18 bridge upgrades and record the old lockfile as the rollback point.
