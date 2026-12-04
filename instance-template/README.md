# Understory instance

Make your own from this template: **Use this template** on
[nulib-ds/understory-template](https://github.com/nulib-ds/understory-template),
or `gh repo create <owner>/<name> --template nulib-ds/understory-template`.
It is republished on every Understory release, with that release's
`understory.yml`, so a new repo starts on the latest version.

One Understory instance: its configuration, its branding, and the release it
runs. There is no source code here. The code is
[nulib-ds/understory](https://github.com/nulib-ds/understory), and
`understory.yml` is one of its published releases.

| File | What it is |
|---|---|
| `samconfig.yaml` | The stack's name, region and every parameter. |
| `understory.yml` | The Understory release this instance runs: a packaged CloudFormation template. Never edit it; `scripts/upgrade` replaces it. |
| `understory.yml.sha256` | Its published checksum. |
| `branding/` | This instance's look. See `branding/README.md`. |
| `scripts/upgrade`, `scripts/verify` | Take a release, and check the one you have. |
| `.github/workflows/deploy.yml`, `github-deploy-role.yml` | Optional: deploy on every push to `main`. |

## Where releases come from

Every release is published to one place, `understory-releases-<region>`, and
`scripts/upgrade` reads it for this instance's region. `sam deploy` then has
CloudFormation and Lambda copy that release's code from it into your own
functions. Your running instance never reads it again until its next deploy,
but every update and every rollback does, which is why NU never deletes or
overwrites anything there.

Until a release bucket is public, an account it was shared with reads it with
its own credentials:
`UNDERSTORY_RELEASES='s3://understory-releases-{region}' scripts/upgrade <version>`.

## What you need

- An AWS account, and credentials for it in your shell (`aws sts get-caller-identity` answers).
- The [SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html).
- Nothing else: no Docker, no Node, no build.

## First deploy

1. Edit `samconfig.yaml`: `stack_name` (yours: it names buckets, which S3
   needs unique across all of AWS; past 27 characters it also needs
   `SearchCollectionName`), `s3_prefix`,
   `region`, `AdminEmail` and `InstitutionName`.
2. Decide on a custom domain now, if you want one. Every IIIF id embeds its
   host, so a domain added later changes every published URL. Without one,
   the stack uses generated `*.cloudfront.net` names.
3. Take a release: `scripts/upgrade <version>`. A repo made from the template
   already has the latest one, so this step is for any other version or
   region.
4. Deploy: `sam deploy`. It takes 20 to 30 minutes, mostly CloudFront.
5. `AdminEmail` receives a temporary password. Sign in at the `AdminUrl`
   output and choose your own. Invite everyone else from the Users screen.
   `AdminEmail` is read only on that first deploy; in a public repo, set it
   back to `""` rather than leave a person's address committed.
6. For production, turn on backups of the IIIF bucket: see "Backups" below.

## Upgrading

1. Read the release's notes. A section headed **Upgrading** is a step of your own.
2. `scripts/upgrade <version>`.
3. Review the diff of `understory.yml`: it is the infrastructure that will change.
4. Commit and deploy. CloudFormation rolls back a failed update, including the
   admin UI.

## Branding

Edit `branding/` and deploy. Everything in it ships with the deploy, through
CloudFormation, so a branding change is reviewed and rolled back like any
other.

## Backups

Optional, and recommended for production: AWS Backup takes a snapshot of the
whole IIIF bucket every day or week, and keeps each one for a set number of
days. It is a safety net for two cases: the bucket's files are deleted, or
they are damaged (say, by a bad release), and putting back the whole bucket as
it was on a recent day is easier than repairing it. It does not undo a single
edit, and nothing in the admin UI uses it.

**Backed up:** the IIIF bucket: the documents (working and published), the
image TIFFs, and the audio and video renditions.
**Not backed up:** the source bucket (original uploads), users, and the search
indexes. Republishing a collection rebuilds its search index. The stack's
settings are this repo.

### Turning it on

1. In `samconfig.yaml`:

   ```yaml
   - BackupSchedule=daily          # or weekly (Sundays); none turns it off
   - BackupRetentionDays=30        # how long each backup is kept
   - BackupAlertEmail=""           # optional: emailed when a backup fails
   ```

   This file is public, so an alert address should be a shared list, not a
   person's.
2. `sam deploy`. The change set adds versioning and a lifecycle rule to the
   IIIF bucket, and four new resources: a backup vault (`<stack>-backup`),
   a role, a plan and a selection. An alert address adds three more.
3. If you set `BackupAlertEmail`, AWS emails it a confirmation link. Click it,
   or no alert will ever arrive.
4. The first backup runs at 05:00 UTC. The next day, check it:

   ```bash
   STACK=<your stack_name>
   aws backup list-recovery-points-by-backup-vault --backup-vault-name "$STACK-backup" \
     --query 'RecoveryPoints[].[CreationDate,Status,BackupSizeInBytes]' --output table
   ```

5. Try one restore into a scratch bucket, and delete the scratch bucket
   after. A backup is only proven once
   it has been restored.

Turning it on also turns on versioning for the IIIF bucket, because AWS Backup
requires it. Nothing in Understory reads old versions, and a lifecycle rule
deletes each one a day after it is replaced, so versioning costs about a day's
worth of changes.

### What it costs

AWS Backup charges about $0.05 per GB a month in us-east-1. Each file is
billed as at least 128 KB, which matters only for the many small JSON
documents. The first backup copies everything, and each later one only what
changed. So 30 days of daily backups cost about one copy of the bucket plus 30
days of changes: about $5 a month for a 100 GB bucket. A restore costs about
$0.02 per GB. There are also small S3 request charges each time a backup runs.

### Restoring

Restoring is a back-end job, done in the AWS console and a terminal, in the
instance's account. Before any restore:

- Ask curators to stop editing until it is done.
- Fix the cause first: if a release damaged the files, go back to the
  previous release (`scripts/upgrade <previous version>`, then deploy).
  Otherwise it will damage them again.
- Pick the backup. In AWS Backup, open **Backup vaults**, then
  `<stack>-backup`. The recovery points are listed newest first. Choose the
  last one taken before the problem. Every change made after it is lost.

**A restore never overwrites a file.** It skips every key the destination
bucket already has. So it brings back deleted files, but it does not undo
damaged ones. For those, restore into a new bucket and copy back from there.
A restore's destination must have versioning on, so make a scratch bucket
that way first. In the restore form, choose the stack's role, named in its
`BackupRoleArn` output (`<stack>-AWSBackupRole-…`). The console offers its
Default role first, which has no S3 permissions, so the restore fails with
access denied.

**Afterwards,** clear the CDN's cache (a CloudFront invalidation of `/*` on
the stack's `IIIFDistributionId`), and publish each collection again so that
search matches the restored documents.

### Turning it off

Set `BackupSchedule=none` and deploy. That removes the plan, so no more
backups are taken. The vault and the role stay, as they do when the stack is
deleted, and each backup still expires on its own date. Once the vault is
empty, delete it and the role by hand if you like. The IIIF bucket stays
versioned (S3 can only suspend versioning, never turn it off), and the
lifecycle rule goes on clearing old versions after a day.

A changed `BackupRetentionDays` applies only to backups taken after the
change.
