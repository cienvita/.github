# Stability stages

Every Cienvita open source project is at one of four stages. The stage
says what you can count on if you use the project.

| Stage | What you can count on |
| --- | --- |
| **Experimental** | Nothing. It is an experiment: it may not work, anything can change at any time, and it may be abandoned. Do not rely on it. |
| **Alpha** | It works for us in regular use and has tests that run on every change. Its interface can still change between releases, so pin a version if you depend on it. |
| **Beta** | It does what it is meant to do. Breaking changes are rare and are announced before the release that makes them, and bugs get fixed. It can be used for real work with some care. |
| **GA** | Version 1.0 or later. It follows [semantic versioning](https://semver.org): a breaking change comes only with a new major version. |

"Interface" means whatever other people build on: commands and options,
output, config and file formats, network protocols, and a library's
public API.

## Moving up a stage

- **Experimental to alpha:** we use it ourselves regularly and intend to
  keep it, and it has tests that run in CI.
- **Alpha to beta:** the interface has stopped changing, and every
  release lists its breaking changes in the release notes.
- **Beta to GA:** three months of use outside Cienvita with no breaking
  change, and a security review where the project handles secrets,
  cryptography or untrusted input.

A project can also move down, for example when it is no longer used or
looked after.

## Versions

A project stays below version 1.0 until it is GA. Version 1.0 is the GA
release.

A crate or package can be at a different stage from the project it
belongs to: a library that was split out of an alpha command can still
be experimental. Its own README says so.

## Where the stage is shown

- A `stability` badge, the first badge in the README, linking to this
  page.
- A notice at the top of the README, linking to this page.
- The start of the repository description, for example `Alpha: ...`.
- A repository topic: `experimental`, `alpha`, `beta` or `ga`.

A repository that shows no stage is experimental.
