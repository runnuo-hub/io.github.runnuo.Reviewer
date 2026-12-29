# Evidence reviewer

Summarize accepted evidence for a monitoring report.

This repository contains the Nuo Hub recipe for the **agent** package
`reviewer`. Its public distribution ID is `io.github.runnuo.Reviewer`.

- [Package manifest](package.toml) records the version, target, content digest and file hashes.
- [Listing](metainfo.toml) describes the package and its publisher.
- [Accepted submission](https://github.com/runnuo-hub/hub/pull/7) documents the source, permissions and verification.

The [registry](https://github.com/runnuo-hub/registry) pins a specific
recipe commit for each release. A recipe commit does not publish a package.
When the signed catalog includes this package, open **Marketplace** in
Nuo Desktop or use `nuo package install reviewer` to review the installation.
