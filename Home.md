# PostgreSQL-8.4 LTS

This repository includes a long-term-support (LTS) branch (REL8_4_LTS) for the 8.4 release of PostgreSQL. 

## Affiliation

This is not an official branch by the PostgreSQL Global Development Group (PGDG), but a community effort by credativ GmbH. The official support for PostgreSQL-8.4 has ended with version 8.4.22 in mid-2014. 

For the official git repository including development and all officially maintained branches, see http://git.postgresql.org/gitweb/?p=postgresql.git

## Release Policy

Branch releases of the 8.4LTS branch are planned along or shortly after the official backbranch releases.

## Versioning

The releases are called 8.4.22lts1 (corresponding to a theoretical official 8.4.23), 8.4.22lts2 and so on, to distinguish them from the official PostgreSQL-8.4 stable releases.

## Releases

### 8.4.22lts1 (2015-02-12)

This release includes applicable changes from 9.0.19.

Release: https://github.com/credativ/postgresql-lts/releases/tag/REL8_4_22LTS1

Release Notes: https://github.com/credativ/postgresql-lts/wiki/Release_Notes_8_4_22LTS1

### 8.4.22lts2 (2015-05-22)

This release includes applicable changes from 9.0.20.

Release: https://github.com/credativ/postgresql-lts/releases/tag/REL8_4_22LTS2

Release Notes: https://github.com/credativ/postgresql-lts/wiki/Release_Notes_8_4_22LTS2

### 8.4.22lts3 (2015-06-05)

This release includes applicable changes from 9.0.21.

Release: https://github.com/credativ/postgresql-lts/releases/tag/REL8_4_22LTS3

Release Notes: https://github.com/credativ/postgresql-lts/wiki/Release_Notes_8_4_22LTS3

### 8.4.22lts4 (2015-06-15)

This release includes applicable changes from 9.0.22.

Release: https://github.com/credativ/postgresql-lts/releases/tag/REL8_4_22LTS4

Release Notes: https://github.com/credativ/postgresql-lts/wiki/Release_Notes_8_4_22LTS4

### 8.4.22lts5 (2015-10-16)

This release includes applicable changes from 9.0.23.

Release: https://github.com/credativ/postgresql-lts/releases/tag/REL8_4_22LTS5

Release Notes: https://github.com/credativ/postgresql-lts/wiki/Release_Notes_8_4_22LTS5

## Backpatching-Policy

We are continuing the backpatching policy of the upstream PostgreSQL project. In particular, we are only backpatching commits to the 9.0 (REL9_0_STABLE) branch, as long as they are applicable to 8.4.

## Skipped Changes

The following commits from the REL9_0_STABLE branch were identified as unnecessary for 8.4 and not backpatched:

### 8.4.22lts1

* d5e70c73 "MSVC: Substitute $(top_builddir) in REGRESS_OPTS." (code doesn't exist in 8.4)
* 44c51832 "Fix psql \s to work with recent libedit, and add pager support." (code doesn't exist in 8.4)
* 1f89fc21 "Handle border = 3 in expanded mode" (code doesn't exist in 8.4)
* 31021e7b "Fix core dump in pg_dump --binary-upgrade on zero-column composite type." (code doesn't exist in 8.4)
* 681dbe7d "Fix race condition between hot standby and restoring a full-page image." (hot-standby specific bufix)
* 9880fea4 "Allow "dbname" from connection string to be overridden in PQconnectDBParams" (code doesn't exist in 8.4)
* 662eebdc "Fix planning of SELECT FOR UPDATE on child table with partial index." (not an 8.4 bug, see http://www.postgresql.org/message-id/20141211.192938.41300495.horiguchi.kyotaro@lab.ntt.co.jp)
* 961df185 "Fix file descriptor leak after failure of a \setshell command in pgbench." (code doesn't exist in 8.4)
* a2969bd7 "Fix off-by-one loop count in MapArrayTypeName, and get rid of static array." (code doesn't exist in 8.4)
* d168d0e6 "Recognize Makefile line continuations in fetchRegressOpts()." (code doesn't exist in 8.4)
* 93d7706c "Fix volatile-safety issue in asyncQueueReadAllNotifications()." (code doesn't exist in 8.4)
* da8954b7 "Fix BuildIndexValueDescription for expressions" (code doesn't exist in 8.4)
* b09ca883 "doc: Improve claim about location of pg_service.conf" (code doesn't exist in 8.4)

### 8.4.22lts2

 * 248c096 "Fix assorted inconsistent function declarations." (functions do not exit in 8.4.)
 * 4ae178f "pg_upgrade:  quote directory names in delete_old_cluster script" (no pg_upgrade in 8.4)
 * c99ef9a "Fix misuse of memcpy() in check_ip()." (got removed later on in e48ce4f)
 * 2eb59ad "Fix incorrect markup in documentation of window frame clauses." (markup does not exist in 8.4)
 * 6997f22 "Fix ExecOpenScanRelation to take a lock on a ROW_MARK_COPY relation." (8.4 has no unlocked relations in the list)
 * 72bbca2 "Fix GEQO to not assume its join order heuristic always works." (follow-up fix for a change not in 8.4)
 * f1d75167 "Backport "Expose fsync_fname as a public API"." (fsync_fname does not exist in 8.4)
 * 30ba0d0c "Recursively fsync() the data directory after a crash." (depends on f1d75167)
 * 262fbcb9 "Fix some problems with patch to fsync the data directory." (follow-up commit to 30ba0d0c)
 * ba7bee83 "Backport "Add pgreadlink() on Windows to read junction points"." (follow-up commit to 30ba0d0c)
 * b93c8ea "Fix incorrect checking of deferred exclusion constraint after a HOT update." (exclusion constraints were introduced in 9.0)
 * df161c9 "pg_upgrade:  force timeline 1 in the new cluster" (no pg_upgrade in 8.4)
 * 2194aa9 "pg_upgrade:  only allow template0 to be non-connectable" (no pg_upgrade in 8.4)
 * bd1cfde "Fix RBM_ZERO_AND_LOCK mode to not acquire lock on local buffers." (fix for skipped change 681dbe7d)
 * 89c8fb65 "Fix error message in pre_sync_fname." (follow-up commit to 30ba0d0c)
 * 557fcfa "psql: fix \connect with URIs and conninfo strings" (code does not exist in 8.4)
 * 396ef6f "Remove workaround for ancient incompatibility between readline and libedit." (trade-off between old and new installations)
 * 82e0d6e "Reconsider when to wait for WAL flushes/syncrep during commit." (bug only triggers with syncrep, which is not in 8.4)
 * ce2fcc5 "Fixed array handling in ecpg." (requires several changes which have not been back-patched to 8.4 in earlier releases)

### 8.4.22lts3

 * e4a04e5a "Fix fsync-at-startup code to not treat errors as fatal." (follow-up fix to a commit not in 8.4)
 * bf2f20c0 "Remove special cases for ETXTBSY from new fsync'ing logic." (follow-up change to a commit not in 8.4)

### 8.4.22lts4

 * dbd99c7f "Fix incorrect order of database-locking operations in InitPostgres()." (code does not exist in 8.4)

### 8.4.22lts5

 * e1ca691f "Avoid hot standby cancels from VAC FREEZE" (code does not exist in 8.4 and got reverted anyway)
 * 2cb58109 "Revoke incorrectly applied patch version" (reverts e1ca691f which got skipped)
 * 6087bf1a "Fix null pointer dereference in "\c" psql command" (This is a fix for skipped change 557fcfa)
 * 6718f07a "Fix postmaster's handling of a startup-process crash" (Hot standby-related change)
 * 2d8c136e "Blacklist xlc 32-bit inlining" (Depends on an earlier change which did not get backported to 8.4)
 * 47ae6bc5 "Fix compiler warning about unused function in non-readline case." (Does not apply to 8.4)

## Open Issues

The following commits from the REL9_0_STABLE branch were identified as relevant, but were not yet addressed:

### 8.4.22lts1

* f5e4e92f "Fix corner case where SELECT FOR UPDATE could return a row twice." (code is totally different in 8.4, but bug exists, see http://www.postgresql.org/message-id/20141211.192721.173418729.horiguchi.kyotaro@lab.ntt.co.jp)
* 3a206336 "Fix column-privilege leak in error-message paths" (most hunks do not apply to 8.4, but the changes in ri_triggers.c need to be analyzed again)
* Translations have not been addressed.

### 8.4.22lts2

* c981e599 "Recommend include_realm=1 in docs" (documentation only fix, but shoul be checked whether functionality is present in 8.4)
* 725d7ca1 "Fix docs typo" (follow-up fix for c981e599)
* Translations have not been addressed.

### 8.4.22lts5

 * 44297a05 "Let compiler handle size calculation of bool types." (depends on several other ECPG changes which have not been backpatched so far)