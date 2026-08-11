# autofix-scenario1-maven

Autofix demo — scenario 1: a plain Maven artifact with a vulnerable direct dependency.

Direct dependency: `com.fasterxml.jackson.core:jackson-databind@2.12.1` (CVE-2026-54515).

Flow: this repo's `pom.xml` is built and uploaded to a maven-local repo on the JFrog platform,
tagged with `vcs.*` properties pointing back here. Xray flags the CVE; clicking **Fix** in the
Xray UI dispatches a `jfrog-auto-fix` event to `.github/workflows/jfrog-auto-fix.yml`, which bumps
`jackson-databind` in `pom.xml` and opens a PR.
