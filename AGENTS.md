# AGENTS.md

`cuioss-parent-pom` (`de.cuioss:cui-parent-pom`) is the parent POM and BOM aggregator for CUI open-source Java
projects. There is no Java source and the build resolves no dependencies, so a green `./mvnw verify` does not prove
that a version or an enforcer rule works for consumers.

Module names that mislead: `quarkus-bom` holds the JSF-on-Quarkus extensions, not the Quarkus platform;
`microprofile-bom` is for projects without the Quarkus platform; `version.quarkus` is set in `cui-quarkus-parent`.

## Build

- After any change: `./mvnw -B --no-transfer-progress verify`
- Install locally: `./mvnw clean install`
- Maven site: `./mvnw site:site site:stage`
- SNAPSHOTs deploy automatically from `main`.

The release of this repository uses the `release-pom` profile. The `pre-commit`, `coverage`, `release`,
`release-snapshot`, `javadoc` and `sonar` profiles are defined in `cui-java-parent` for descendant projects and do
nothing here.

## POM Rules

- Java 25 or higher and Maven 3.8.0 or higher are enforced. The wrapper stays on Maven 3.9.x (the reason is in
  `.github/dependabot.yml`).
- Define a dependency version as a property in the BOM module that manages it. Add plugin configuration to
  `pluginManagement` with a version property.
- The `io.smallrye.config:*` and `org.jboss.resteasy:*` versions in `microprofile-bom` must equal what
  `io.quarkus:quarkus-bom:${version.quarkus}` manages. Never raise them on their own. Check with
  `python3 .github/scripts/check-quarkus-alignment.py --repo .`
- `version.cui.parent` (root `pom.xml`) holds the released parent version and the release plugin bumps it; do not edit
  it. Consumers import the BOMs with `${version.cui.parent}`.
- Licence headers are stamped with the open range `${project.inceptionYear}-present`. Keep the explicit `<year>`
  override: without it the plugin uses the inception year alone and restamps every descendant's headers.
- Every descendant project must declare its own `<inceptionYear>`; otherwise it inherits this parent's year and stamps
  a copyright year from before its first commit.

## CI and Releases

The workflows are thin callers of the reusable workflows of `cuioss/cuioss-organization`; configure them in
`.github/project.yml`. Pin every action by commit SHA. `quarkus-alignment.yml` is the exception to the thin callers: a
local workflow that runs the alignment check on every PR and on the merge queue, and guards `release.yml`. It fails
closed: "cannot determine" blocks.

Merging a change of `release.current-version` in `.github/project.yml` releases to Maven Central. Never run
`release:prepare` or `release:perform` by hand. The release procedure, including its pre-release checks, is in
`.claude/skills/release/SKILL.md`.

## Git Workflow

`main` is protected. Never push to it directly.

1. Create a branch (`feature/`, `fix/` or `chore/` prefix): `git checkout -b <branch-name>`
2. Commit: `git add <files> && git commit -m "<message>"`
3. Push: `git push -u origin <branch-name>`
4. Open the PR: `gh pr create --repo cuioss/cuioss-parent-pom --head <branch-name> --base main --title "<title>" --body "<body>"`
5. Wait for CI and the automated review: `gh pr checks --watch`
6. Read the review comments, both inline (`gh api repos/cuioss/cuioss-parent-pom/pulls/<pr-number>/comments`) and summary
   (`gh pr view <pr-number> --comments`). For each one:
   - clearly valid and fixable: fix it, commit, push, reply explaining the fix, and resolve the comment
   - disagree or out of scope: reply explaining why, then resolve the comment
   - uncertain (not 100% confident): ask the user before acting

   Every comment gets a reply (the fix, or the reason for not fixing) and is resolved.
7. Do not enable auto-merge unless the user explicitly asks. Wait for their approval.
8. After the merge: `git checkout main && git pull`

## Temporary Files

Put all temporary and generated files in `.plan/temp/`.
