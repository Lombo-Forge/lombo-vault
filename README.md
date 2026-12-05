<p align="center"><img src="assets/banner.svg" alt="LomboVault" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/github/license/Lombo-Forge/lombo-vault"></a>
  <a href="https://github.com/Lombo-Forge/lombo-vault/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/Lombo-Forge/lombo-vault/ci.yml?branch=main&label=CI"></a>
  <a href="https://github.com/Lombo-Forge/lombo-vault/actions/workflows/codeql.yml"><img alt="CodeQL" src="https://img.shields.io/github/actions/workflow/status/Lombo-Forge/lombo-vault/codeql.yml?branch=main&label=CodeQL"></a>
  <a href="https://github.com/Lombo-Forge/lombo-vault/releases"><img alt="Release" src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-vault?include_prereleases"></a>
  <img alt="Python 3.12+" src="https://img.shields.io/badge/python-3.12%2B-blue">
  <a href="https://ko-fi.com/datlombardo"><img alt="Support on Ko-fi" src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white"></a>
</p>

# LomboVault

Makes an encrypted ([age](https://age-encryption.org)) backup of the config and databases of a self-hosted media stack, keeps the last few, and **every so often restores the newest one into a scratch folder and checks every file against the checksums written when it was made**. If the restore fails, it tells you. A backup you have never restored is a hope, not a backup; the drill is the point of this tool.

> **Status: not release-ready.** Tested with a stand-in `age` and the real `age` 1.2.1, and on one real server three backups succeeded (two by hand, one through its systemd unit) and a partial drill (nothing decrypted, so not a pass) found it intact; a scheduled backup there failed once (see [what is not verified](#what-is-not-verified)). In temporary folders, backup, drill and a restore by hand have passed with the released image. A full restore has not been proven on that server, and there has been no independent review. `DRY_RUN=true` (the default) only holds back the deleting of old backups: backups and any pre-backup command still run. Keep it until you have read the output of `plan`.

```text
$ lombo-vault drill
restore drill: OK: backup 20261121T043000Z (0.9 days old) was decrypted and unpacked; all 1432 files (212884710 bytes) match the checksums written at backup time
```

## Contents

- [When to use restic or borg instead](#when-to-use-restic-or-borg-instead)
- [What it does and does not do](#what-it-does-and-does-not-do)
- [Install in a minute](#install-in-a-minute)
- [Commands](#commands)
- [Settings](#settings)
- [Scheduling](#scheduling)
- [Plugging it into your own monitoring](#plugging-it-into-your-own-monitoring)
- [What stays the same in 1.x](#what-stays-the-same-in-1x)
- [What is not verified](#what-is-not-verified)
- [FAQ](#faq)
- [Go further](#go-further)
- [Contributing and licence](#contributing-and-licence)

## When to use restic or borg instead

Use [restic](https://restic.net) or [borg](https://www.borgbackup.org) if you want any of these: deduplication and snapshots of large or many-times-changing data, backing up to cloud or remote storage, mounting an old snapshot, pruning by "daily, weekly, monthly", or a tool with years of field testing and a large community. They are better backup tools than this one will ever be, and both have their own `check` and restore commands.

LomboVault is for a narrower job: **small** data (app settings, databases, compose files; not the media), written as whole encrypted files you can copy anywhere, plus a restore drill that reports by webhook. If you already use restic or borg, you do not need this. If you want a second, simple, boring copy that you can open with one `age` command, or a drill that runs without you remembering, it may fit.

## What it does and does not do

- `backup` packs the folders and files you list into a compressed tar, **pipes it through the `age` program** (never its own crypto), and writes it into the backup folder under a temporary name, then renames it. Next to it goes a manifest: the SHA-256 of the archive and of every file inside.
- The tool holds only age **public** keys (recipients). `backup` never reads a private key. The private key is only named (as a file path) for the drill.
- `drill` restores the newest complete backup into a scratch folder, hashes every restored file, compares with the manifest, deletes the scratch folder and reports `OK`, `PARTIAL` or `FAIL` (exit code 1 on fail) by webhook and ping.
- **Retention** keeps the newest N complete backups. It only ever deletes files whose names match the tool's own pattern (`lombovault_<time>.tar.gz.age`, `.manifest.json` and their old temp files) inside the backup folder; anything else you put there is never touched. It is a **dry run until you set `DRY_RUN=false`**, and a failed backup never deletes anything.
- It **refuses** a backup folder that is inside a source (or a source inside the backup folder), a key file or scratch folder inside a source, and a backup that would hold **no files at all** (a wrong path, a missing mount, an `EXCLUDE` that matches everything). A source that is a symlink is followed. `EXCLUDE` names are matched only below each source, never against the folders above it.
- **Give the backup folder to this tool alone.** Retention counts and deletes every file in it that has the tool's name pattern with a real date, so a second instance (other sources or keys) or backups copied in by hand count towards each other's `KEEP`. Stamps dated more than a day ahead (a wrong clock) are never counted and the drill fails on them.

What it does **not** do: it does not snapshot live databases by itself (it has two hooks for that: a command that runs before the backup and one after, see [docs/how-it-works.md](docs/how-it-works.md#live-databases) for `sqlite3 .backup`, `pg_dump` and stop/start recipes), does not keep daily, weekly and monthly generations (one rule: the newest `KEEP`), does not deduplicate, does not upload anywhere, does not restore over live data for you (the restore is one documented `age` + `tar` command, in [docs/setup.md](docs/setup.md)), and does not store or guard your private key. **If you lose the private key, the backups are unreadable, forever.** Read [docs/security.md](docs/security.md).

A `PARTIAL` drill result means the drill checked that the newest backup is fresh, intact (its checksum matches) and really starts as an age file, but could **not decrypt it** because no key file is set on that machine. It is not a pass: the exit code is 0, but the drill ping goes to the `/fail` address, so a monitor on that ping stays red until a key is set.

## Install in a minute

1. Install [age](https://age-encryption.org) (`apt install age`, or the release from its site). The Docker image has it.
2. Make a key pair **on a machine you trust**, and put the private key in your password manager before anything else:
   ```sh
   age-keygen -o vault-key.txt      # prints the public key (age1...)
   ```
3. Copy `.env.example` to `.env`; fill in `LOMBO_VAULT_SOURCES`, `LOMBO_VAULT_BACKUP_DIR` (outside every source, ideally another disk) and `LOMBO_VAULT_RECIPIENTS` (the public key only).
4. Check and look before doing:
   ```sh
   lombo-vault doctor
   lombo-vault plan
   lombo-vault backup
   ```
5. Prove it: put the private key file where the drill can read it (`LOMBO_VAULT_KEY_FILE`, chmod 600; or run the drill from another machine with the backups copied over) and run `lombo-vault drill`.
6. Schedule both ([below](#scheduling)), then set `LOMBO_VAULT_DRY_RUN=false` when you trust what `plan` says it will delete.

Details: [docs/setup.md](docs/setup.md).

## Commands

| Command | What it does |
|---|---|
| `lombo-vault doctor` | Checks settings, the `age` program, that your recipients are accepted, the folders and (if set) that the key opens a test message. Exit code 1 if something fails. |
| `lombo-vault plan` | Shows what a backup would contain and what retention would delete. Writes nothing. |
| `lombo-vault backup` | Makes one backup, pings, then applies retention (deleting only when `DRY_RUN=false`). |
| `lombo-vault drill` | The restore drill. Exit 0 for `OK` and `PARTIAL`, 1 for `FAIL`. Only `OK` pings the success address. |
| `lombo-vault list` | Lists the backups, newest first, and flags unfinished ones. |
| `lombo-vault prune` | Applies retention alone (deleting only when `DRY_RUN=false`). |

## Settings

Everything is an environment variable with the `LOMBO_VAULT_` prefix, listed with defaults in [.env.example](.env.example).

| Setting | Default | What |
|---|---|---|
| `SOURCES`, `BACKUP_DIR`, `RECIPIENTS` | required | What to back up, where it goes, the age public keys. |
| `KEEP` | `7` | Complete backups kept. |
| `EXCLUDE` | none | Globs of names to leave out. |
| `AGE_BIN`, `KEY_FILE`, `MAX_AGE_DAYS`, `SCRATCH_DIR` | `age`, none, `10`, system temp | The age program; the private key file for the drill; how old the newest backup may be; where the drill unpacks. |
| `WEBHOOK_URL`, `PING_URL`, `DRILL_PING_URL` | none | Alerts and healthchecks-style pings. |
| `DRY_RUN` | `true` | `true` only lists what retention would delete; a backup is always written. Strictly `true` or `false`. |
| `ALLOW_SAME_DISK` | `false` | `true` allows a backup folder on the same disk as a source. Strictly `true` or `false`. |
| `PRE_BACKUP_COMMAND` | none | A program (no shell) run before the sources are read; if it fails, no backup is made. It runs even with `DRY_RUN=true` (a backup is always written). |
| `POST_BACKUP_COMMAND` | none | A program run after every backup, also a failed one; if it fails you are alerted and the exit code is 1. |
| `COMMAND_TIMEOUT_SECONDS` | `60` | Time limit for each of the two commands (1 to 3600). |
| `STATUS_FILE` | none | Absolute path of the status JSON ([docs/contracts.md](docs/contracts.md)); outside every source. |

 A bad value stops the app at start-up and names the variable. `backup` refuses a backup folder on the same disk as a source (the backup would die with the data) and `doctor` shows FAIL, unless `LOMBO_VAULT_ALLOW_SAME_DISK=true`. Note that `DRY_RUN` only controls **deleting old backups**: a backup is always written.

## Scheduling

The tool runs once and exits; let cron or a systemd timer call it (examples in [docs/setup.md](docs/setup.md)): `backup` nightly, `drill` weekly or monthly. Give each its own ping URL (healthchecks-style) so silence is noticed.

## Plugging it into your own monitoring

Vault tells your monitor three ways, and each needs something from you:

| What you want | How | What you add yourself |
|---|---|---|
| "The last backup failed" | An alert on the webhook, a `/fail` ping, exit code 1 | A webhook URL or a ping URL from a service you run or use. |
| "The backup is stale or never ran" | `STATUS_FILE`: `backup.last_success` is the time of the last good backup | A monitor that reads the file and goes red when it is too old (a `jq` line is in [docs/contracts.md](docs/contracts.md#reading-it-from-a-monitor)), or a ping with a grace period on the service side. A dead timer sends nothing, so only a check for silence catches it. |
| "The restore drill failed or has not run" | The same file's `drill` half, the drill ping, exit code 1 | The same, with a longer limit (a monthly drill: about 45 days). `partial` means nothing was decrypted. |
| "The copy elsewhere is old" | Not known to Vault | Your copy job's own ping, or a check of the newest file's age at the far end ([docs/setup.md](docs/setup.md#7-copy-the-backups-elsewhere)). |
| "The database inside is healthy" | Not proved by the drill | A `PRAGMA integrity_check` (or the database's own check) in your `PRE_BACKUP_COMMAND` script on the copy it makes; a failing check stops the backup ([recipe](docs/how-it-works.md#live-databases)). |
| Daily, weekly and monthly generations | Only the newest `KEEP` are kept | A second instance on its own folder scheduled monthly ([docs/how-it-works.md](docs/how-it-works.md#retention)), or restic or borg. |
| A job that starts before the backup | `PRE_BACKUP_COMMAND` | Your own script, for example a database copy or a `docker stop`. |

The status file's exact shape, the version rule, the exit codes and the ping behaviour are in [docs/contracts.md](docs/contracts.md). A backup holds every secret in the files you list (a `.env`, tokens, databases), protected by the key alone: see [docs/security.md](docs/security.md).

## What stays the same in 1.x

The command names and their options, the `LOMBO_VAULT_*` setting names and what they mean, and the status file and exit codes in [docs/contracts.md](docs/contracts.md) will not change in 1.x. New commands, settings and fields can be added, and a new setting has a default that
keeps the old behaviour. Something that has to go is named in the release notes of the release before it is removed.

## What is not verified

- On a real server: three backups succeeded, two by hand and one through the systemd unit (about 12,600 files, 4.3 GB to 3.1 GB, with `sqlite3 .backup` copies and a `pg_dump` made first), and one partial drill ran (not a pass: nothing was decrypted); the one run started by the timer at 05:00 failed, cause not yet known (0.3.5 adds age's exit code or signal to that message). No restore with decryption, and no check that real app databases restore usable. SQLite files copied while an app is writing can be inconsistent; the tool does not prevent that by itself (the `sqlite3 .backup` and `pg_dump` recipes in [docs/how-it-works.md](docs/how-it-works.md) are untried against real apps).
- The pre and post commands and the status file are tested with stand-in programs and the stand-in `age`, not against a real monitor. A command that starts background children can outlive its time limit.
- The real `age` 1.2.1 (Debian package) was exercised in a throwaway container: backup, drill, two recipients, wrong key, a flipped byte and a truncated file. No other age version, no `rage`, no SSH-key recipients (not supported), no passphrase mode (not supported).
- The same-disk refusal is tested with made-up device ids, never with two real disks. It compares device ids only, so it cannot see network shares, bind mounts, overlay filesystems or disk pools (see [docs/security.md](docs/security.md)).
- The webhook and ping were tested against a local server, not a real Discord, Slack or healthchecks service.
- The later safety fixes (symlinked or empty sources, wrong clocks, junk file names, bad alert addresses, the drill's size and file-type checks) are covered by tests with the stand-in `age`; the real-`age` suite was re-run after them. Disk-full and power-cut behaviour, two truly simultaneous runs, and a damaged-but-complete newest backup (only the drill, not retention, notices one) were reasoned about, not tested.
- The manifest is not encrypted and holds an unsalted checksum of every file (see [docs/security.md](docs/security.md)).
- Files with extended attributes, ACLs and hard links are not preserved; ownership is stored but only restored by a root restore.
- No independent review. The threat model is in [docs/security.md](docs/security.md).

## FAQ

**Why a whole new archive every time?** Simplicity: each file stands alone, so deleting an old one cannot break a newer one. It suits data measured in megabytes or a few gigabytes.

**Where should the backups go?** Not on the disk that holds the data they protect, and not only in the same house. Copy the encrypted files elsewhere with your own tool. They are safe to copy because they are encrypted. [docs/setup.md](docs/setup.md#7-copy-the-backups-elsewhere) has an rsync and an rclone recipe, and [who should run it](docs/setup.md#6-who-runs-it).

**Can I use my SSH key?** Not in this version: only `age1...` public keys.

**What does the drill prove?** That the newest backup decrypts with your key and unpacks to files identical to those at backup time. It does not prove the apps start from them. See [docs/security.md](docs/security.md).

## Go further

The quick start above is the whole app; nothing here is needed to use it. When you want more:

- **Tune it:** every setting is in [Settings](#settings) and [.env.example](.env.example).
- **Build it into your own dashboard:** [docs/contracts.md](docs/contracts.md): the status file for a monitor, and the commands around a backup for live databases.
- **Change what it does:** open this repository in a coding agent and ask for the change; its `adapt` skill
  (`.claude/skills/adapt/`) keeps the safety checks in place. How the code is laid out: [docs/architecture.md](docs/architecture.md).
- **Wire it into a whole server**, next to the other Lombo-Forge apps, the way the author's is:
  [the map](https://github.com/Lombo-Forge/lombo/blob/main/docs/integrate.md).

## Contributing and licence

Contribution, security and conduct rules come from the [Lombo-Forge organisation](https://github.com/Lombo-Forge/.github). Licensed under [GPL-3.0](LICENSE). Not affiliated with or endorsed by the age, restic, borg or Jellyfin projects.
