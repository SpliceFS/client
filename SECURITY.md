# Security policy

## Use at your own risk

- Version 0 of any software from BlueRival or its subsidiaries is strictly for non-production use.
  You use it at your own risk.
- You also use our production software, version 1 and newer, at your own risk. None of our software
  has a warranty.

## Reporting a vulnerability

Do not open a public issue for a security problem.

Report it privately through GitHub: open the repository's **Security** tab and choose
**Report a vulnerability**. Include the version, a description of the problem and, if you can,
the steps to reproduce it.

We read every report. There is no service level (SLA) for version 0: we do not promise when a
report is answered or when a problem is fixed. If we publish an advisory, it credits the
reporter, unless they ask not to be named.

## Supported versions

Until 1.0.0, only the latest release receives security fixes, with no promise of a time.

## Scope

In scope: the client serving wrong file contents.

Problems in the server (reading files outside a shared directory, authentication, tokens,
crafted requests) are reported the same way in the
[server repository](https://github.com/SpliceFS/server).

Out of scope: the replication tool that keeps nodes in step, and the reverse proxy in front
of a node.
