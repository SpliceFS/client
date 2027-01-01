# Changelog

Every merge into `main` is a release with its own version. This file has one heading per
version, newest first, and says what that version changed for the people who install and run
the SpliceFS client, `splicefs`.

About SpliceFS, with links to the change log of every part: https://bluerival.com/oss/splicefs

## [0.5.55] - 2027-01-01

- Internal: the change log links to the new page about SpliceFS, https://bluerival.com/oss/splicefs.

## [0.5.54] - 2027-01-01

- The security policy says that version 0 is strictly for non-production use, and that all our
  software is used at your own risk and has no warranty.
- The security policy no longer promises a time for an answer or a fix for version 0.

## [0.5.53] - 2026-11-20

- Internal: the client's FreeBSD tests use the FreeBSD image's boot template.

## [0.5.52] - 2026-11-19

- Faster: on macOS, a mount left behind by a client that stopped is removed in about 2 seconds
  instead of 10.

## [0.5.51] - 2026-11-19

- Internal: the client's pull requests no longer run the cross-repo integration jobs.

## [0.5.50] - 2026-11-19

- Internal: the cluster scenarios are fast core tests.

## [0.5.49] - 2026-11-19

- Faster: on macOS, the first read of a file no longer waits for a full flush of the disk.

## [0.5.48] - 2026-11-19

- Internal: the client passes the type-aware linter.

## [0.5.47] - 2026-11-19

- Faster: reading a file that is already in the cache no longer waits for the disk on every open and
  close.

## [0.5.46] - 2026-11-19

- Internal: the client uses the protocol code of the common library.

## [0.5.45] - 2026-11-19

- Internal: a pull request tests the program itself, without packaging or fuzzing.

## [0.5.44] - 2026-11-19

- Internal: every workflow job has a time limit.

## [0.5.43] - 2026-11-19

- Internal: packaging lives only in the packages repository.

## [0.5.42] - 2026-11-19

- Internal: the client's packages are built and tested by the packages repository.

## [0.5.41] - 2026-11-18

- Internal: the client's FUSE tests run as an ordinary user.

## [0.5.40] - 2026-11-18

- Internal: a passing failure of the container registry no longer fails a build.

## [0.5.39] - 2026-11-18

- `splicefsctl` run as root (also through sudo) always reaches the system-wide client.

## [0.5.38] - 2026-11-18

- Internal: the client's packages are built and published by the packages repository; a client
  release publishes the programs.

## [0.5.37] - 2026-11-18

- Internal: a dependency is updated. Nothing changes for users.

## [0.5.36] - 2026-11-18

- Running the client as yourself on Linux or FreeBSD uses your own folders:
  ~/.config/splicefs/client for the configuration and ~/.cache/splicefs for the cache.

## [0.5.35] - 2026-11-17

- Releases include the plain programs for every system and CPU type, listed in the signed checksums.

## [0.5.34] - 2026-11-17

- Internal: releases build in parallel and publish only after every build has finished.

## [0.5.33] - 2026-11-17

- Internal: package tests run on server images of each target system, with its service manager
  running.

## [0.5.32] - 2026-11-17

- Building from source needs Go 1.27 or newer.

## [0.5.31] - 2026-11-17

- Internal: fuzzing runs in the go image, one parallel CI job per package.

## [0.5.30] - 2026-11-17

- Internal: every build and test part runs in prebuilt images as its own parallel CI job;
  integration runs in five parallel parts; FreeBSD runs on prepared machine images.

## [0.5.29] - 2026-11-16

- Internal: the FreeBSD package build runs every release again (the v0.5.27 release failed there).

## [0.5.28] - 2026-11-16

- Internal: builds take their version from the VERSION file, so pull request packages carry the
  version they will be released as.

## [0.5.27] - 2026-11-16

- The client is now two programs: `splicefs` runs the client (its `mount TARGET...` is now `--target
  TARGET`), and the new `splicefsctl` has `umount`, `status` and `mount CLUSTER:PATH TARGET`.
  Packages install both, `mount.splicefs` is now `splicefsctl`, and services start `splicefs` with
  no command.

## [0.5.26] - 2026-11-16

- Internal: the compatibility test uses the oldest released server of the series instead of
  requiring MAIN.MINOR.0.

## [0.5.25] - 2026-11-15

- Internal: the health check tests no longer depend on a real timer.

## [0.5.24] - 2026-11-15

- Starting a second client on the same configuration while one runs is now always refused, also
  right after a crash.

## [0.5.23] - 2026-11-15

- Internal: tests prove the client keeps running after its mounts end by a round trip with the run
  loop. Nothing changes for users.

## [0.5.22] - 2026-11-15

- Internal: a macOS test no longer declares a slow but healthy unmount hung. Nothing changes for
  users.

## [0.5.21] - 2026-11-15

- Internal: NFS and FUSE tests no longer depend on how fast the machine is. Nothing changes for
  users.

## [0.5.20] - 2026-11-15

- Internal: the cluster scenarios make the fault happen before the reader continues, by signal
  instead of a fixed pause. Nothing changes for users.

## [0.5.19] - 2026-11-15

- Internal: the FreeBSD test proves a reload was applied before it checks the service. Nothing
  changes for users.

## [0.5.18] - 2026-11-15

- Internal: the compatibility test waits for the server's published release, not just its tag.
  Nothing changes for users.

## [0.5.17] - 2026-11-15

- Internal: an interrupted FreeBSD image unpack is no longer mistaken for a cached image. Nothing
  changes for users.

## [0.5.16] - 2026-11-14

- Internal: contributors are told to merge `main` down to fix a branch the bot cannot rebuild.
  Nothing changes for users.

## [0.5.15] - 2026-11-14

- Internal: whoever changes the client keeps its shared code current by hand. Nothing changes for
  users.

## [0.5.14] - 2026-11-14

- Internal: a failed release, merge or scheduled check opens an issue that emails the owner. Nothing
  changes for users.

## [0.5.13] - 2026-11-14

- Internal: the cache lock test no longer depends on timing. Nothing changes for users.

## [0.5.12] - 2026-11-14

- On Linux and FreeBSD, a program reads the new content of a file that was replaced on the servers,
  instead of old content the kernel still held in memory.

## [0.5.11] - 2026-11-14

- The protocol names the server and client version headers and the digests a block request carries.

## [0.5.10] - 2026-11-14

- Only one splicefs process at a time may use a cache folder; a second one is refused before it
  touches the folder.

## [0.5.9] - 2026-11-14

- On macOS, a program reading a file gets one version of it from start to end, even when the file is
  replaced on the servers during the read.

## [0.5.8] - 2026-11-14

- Internal: a failed release, merge or scheduled check opens an issue that emails the owner. Nothing
  changes for users.

## [0.5.7] - 2026-11-14

- Internal: a release uploads the package files before the index files that name them, and stops at
  the first failed step. Nothing changes for users.

## [0.5.6] - 2026-11-14

- Internal: a release refuses a tag that is not on main or does not match `VERSION`. Nothing changes
  for users.

## [0.5.5] - 2026-11-14

- On macOS, `splicefs umount` removes a mount left behind by a client that crashed or was killed,
  and `splicefs mount` says to run it instead of hanging on that folder.

## [0.5.4] - 2026-11-14

- Internal: a release of the shared code now opens the pull request that moves the server to it, and
  the server's release does the same for the client.

## [0.5.3] - 2026-11-14

- Internal: each test runs once per change, on the pull request. The checks on `main` and the tests
  inside the release are gone. Nothing changes for users.

## [0.5.2] - 2026-11-14

- Internal: the long test steps report how long each of their parts took. Nothing changes for users.

## [0.5.1] - 2026-11-14

- Internal: a release now updates the Homebrew formula. Nothing changes for users.

## [0.5.0] - 2026-11-14

- The client now also compares a digest of the last 64 KiB of a file when it decides whether copies
  on different servers are the same file. Before, two copies with the same size, time and first 64
  KiB that differed further in were taken for one file, and a read could return a mix of both.
- This client needs servers of version 0.5.0 or newer, and says so when a server is older.
- After the upgrade every cached file is downloaded once more, because what identifies a copy of a
  file has changed.

## [0.4.7] - 2026-11-14

- Internal: the checks now run 35 situations with real servers, among them servers that stop during
  a read, files that change while mounted, and servers that hold different folder trees. Nothing
  changes for users.
- Internal: a release now waits for earlier releases to end, so two releases can no longer overlap.
  Nothing changes for users.

## [0.4.6] - 2026-11-14

- Internal: the checks now run the real client against three real servers, including servers that
  are down and servers that hold different files. Nothing changes for users.

## [0.4.5] - 2026-11-14

- Internal: added a check that runs the real client against released servers. Nothing changes for
  users.
- This version was not published as packages: its release started while the one before was still
  running and was stopped at the publish step. Version 0.4.6 contains it.

## [0.4.4] - 2026-11-14

- The client now refuses a server that is too old and says so, for example: "server HOST runs
  splicefsd 0.3.3, and this client (0.4.4) needs splicefsd 0.4 or newer". With the same first
  version number, a client works with every server whose second number is equal or higher.
- A server older than 0.4.0 does not report its version and is refused. Upgrade the servers to 0.4.0
  or newer before this client.

## [0.4.3] - 2026-11-13

- Documentation: the change log now has one entry per version, back to 0.1.0. All parts of SpliceFS
  are shown side by side at `splicefs.org/changelog`.

## [0.4.2] - 2026-11-13

- Internal: test downloads are retried and failures are reported more clearly. Nothing changes for
  users.

## [0.4.1] - 2026-11-13

- Documentation: now names FreeBSD where it names the other systems, and gives the FreeBSD reload
  command.

## [0.4.0] - 2026-11-13

- FreeBSD packages are published as a signed package repository, one for each FreeBSD ABI, under
  `packages.splicefs.org/client/freebsd`. It is signed with the same RSA key as the Alpine
  repository.

## [0.3.4] - 2026-11-12

- Internal: the macOS mount tests no longer fail when several test runs overlap. Nothing changes for
  users.

## [0.3.3] - 2026-11-12

- Internal: pre-release checks now reject compiled programs, large files and private names in the
  repository. Nothing changes for users.

## [0.3.2] - 2026-11-12

- Internal: the release scripts are now checked with a shell script linter. Nothing changes for
  users.

## [0.3.1] - 2026-11-12

- When the answer to `--help` or `--version` cannot be written, the program now says so and exits
  with status 1.

## [0.3.0] - 2026-11-12

- The client runs on FreeBSD 14 and 15, with the same FUSE mounts as on Linux.
- On FreeBSD the configuration is in `/usr/local/etc/splicefs/client`, the control socket is under
  `/var/run` and mounts use `noatime`. A hung mount cannot be aborted, and a forced unmount also
  ends open files.
- The FreeBSD package is not published yet.

## [0.2.4] - 2026-11-12

- openSUSE Leap 15.6 is no longer supported, because its vendor ended its support on 2026-04-30. A
  system is supported only while its own vendor supports it.

## [0.2.3] - 2026-11-12

- A cluster that lists no nodes is now used through the address in its cluster file, as its only
  node. A single server works without setting its public address, instead of failing with `0 nodes
  listed, none usable`.

## [0.2.2] - 2026-11-12

- Internal: two unreliable tests no longer depend on timing. Nothing changes for users.

## [0.2.1] - 2026-11-12

- Internal: a new test installs the package on every supported system under its real service
  manager. Nothing changes for users.

## [0.2.0] - 2026-11-12

- The client logs in, renews its token and fetches the node list at the cluster host, and it fetches
  the node list every minute instead of every 5 minutes. Only file contents, listings and statistics
  go to the node hosts.
- If the cluster host cannot be reached, the client keeps the node hosts it knows until its login
  runs out, and recovers by itself when the host answers again. Rejected credentials are final.

## [0.1.1] - 2026-11-12

- Internal: a script used to publish releases is now executable. Nothing changes for users.

## [0.1.0] - 2026-11-12

- First release of the client. `splicefs mount`, `splicefs umount` and `splicefs status` manage the
  mounts; a mount shows a merged directory tree, using FUSE on Linux and the built-in NFS client on
  macOS.
- A block cache on disk lets the client read completely cached files while no node can be reached.
  The client also starts and mounts while no server can be reached, and recovers by itself when one
  answers.
- The configuration is a set of files in `/etc/splicefs/client`: `conf.d/*.yaml`, `clusters.d/` (one
  file per cluster) and `mounts.d/` (one file per mount). `splicefs config check` and `splicefs
  config show` check and print it.
- Packages named `splicefs-client` are built for amd64 and arm64 as deb (Debian, Ubuntu), rpm (Red
  Hat family) and apk (Alpine). They install the program and its service, and signed repositories
  are at `packages.splicefs.org/client`.
