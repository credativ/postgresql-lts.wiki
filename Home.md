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

### 8.4.22lts1

Release: https://github.com/credativ/postgresql-lts/releases/tag/REL8_4_22LTS1

Release Notes: https://github.com/credativ/postgresql-lts/wiki/Release_Notes_8_4_22LTS1

## Backpatching-Policy

We are continuing the backpatching policy of the upstream PostgreSQL project. In particular, we are only backpatching commits to the 9.0 (REL9_0_STABLE) branch, as long as they are applicable to 8.4.

## Skipped Changes

The following commits from the REL9_0_STABLE branch were identified as unnecessary for 8.4 and not backpatched:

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

## Open Issues

The following commits from the REL9_0_STABLE branch were identified as relevant, but were not yet addressed:

* f5e4e92f "Fix corner case where SELECT FOR UPDATE could return a row twice." (code is totally different in 8.4, but bug exists, see http://www.postgresql.org/message-id/20141211.192721.173418729.horiguchi.kyotaro@lab.ntt.co.jp)
* 3a206336 "Fix column-privilege leak in error-message paths" (most hunks do not apply to 8.4, but the changes in ri_triggers.c need to be analyzed again)
* Translations have not been addressed.