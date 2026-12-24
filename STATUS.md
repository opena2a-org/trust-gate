# Status: retired

This action is retired: it checks no dependencies, and its one step fails every run. Use the `audit` command of ai-trust in its place: [Gate a project's AI dependencies in CI](https://github.com/opena2a-org/ai-trust#gate-a-projects-ai-dependencies-in-ci).

**Stage:** retired
**Maintenance horizon:** no feature work and no new release from this repository; status reviewed at each change in the table below
**Maintainer wanted:** no

## Stage definitions

- **stable**: production-ready, semver honored, breaking changes documented, security patches triaged within 24 hours.
- **beta**: feature-complete or near, breaking changes possible with notice, actively developed.
- **experimental**: early stage, breaking changes expected, use at your own risk.
- **reference-only**: spec or reference implementation, not intended for production use.
- **retired**: no longer does its original job and gets no further development; the status page names the replacement.

## Status changes

| Date | Stage | Reason |
|---|---|---|
| 2026-05-24 | stable | initial STATUS.md (org lifecycle introduction) |
| 2026-11-19 | reference-only | stage corrected after a release-readiness review: not intended for production use; no new release is cut from this repository. |
| 2026-12-24 | retired | stage set to match the action, retired on 2026-10-31: the dependency check was removed and [ai-trust](https://github.com/opena2a-org/ai-trust#gate-a-projects-ai-dependencies-in-ci) is the replacement. |
