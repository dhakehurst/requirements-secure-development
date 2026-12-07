# A1 Kotlin and Gradle Annex

Part of the Secure Development Requirements for Libraries, version 0.13 (draft), 2026-12-07. Read
the [README](README.md) first: it gives the wording rules, the working model, the terms and the
sources.

## Scope

Applies to repositories written in Kotlin and built with Gradle: Kotlin Multiplatform (JVM,
JavaScript, WebAssembly, Native) or Kotlin for the JVM only. In a JVM-only repository, entries
marked *Multiplatform only* do not apply, and the parts of other entries about JS, wasm or native
targets do not apply. It adds no requirements: the first part says how the requirements of document
01 are met, and the second part says how the guidance of document 02 is applied. KMP-22 and KMP-23
are used only in the set for applications. There is no separate checklist: the checklist of document
01 is the only one.

Tool and plug-in names are given as examples of what is in common use. Use the current maintained
version, and check that a named option still exists in that version before relying on it.

## Practices for the Requirements

Each of these says how a requirement of document 01 is met in a Kotlin repository.
Where one is not followed, the requirement still has to be met another way.

- **KMP-01 Versions in one catalogue.** All dependency and plug-in versions are in the Gradle
  version catalogue (`gradle/libs.versions.toml`), as exact versions. No dynamic versions (`+`,
  `latest.release`, ranges) and no snapshot versions in release builds. *Implements:* DEP-02.
- **KMP-02 Gradle dependency verification.** `gradle/verification-metadata.xml` is committed, with
  SHA-256 checksums (and PGP keys where the publisher signs) for every artefact, including plug-ins
  and their dependencies. The build fails on a missing or wrong checksum. Updating the file is part
  of the same reviewed change that updates the dependency, and is never done to make an unexplained
  failure go away. The adoption guide gives the order of steps that regenerates the file correctly.
  *Implements:* DEP-02, AGT-06.
- **KMP-03 Repositories declared centrally.** Repositories are declared only in
  `settings.gradle.kts` (`dependencyResolutionManagement` with `repositoriesMode` set to fail on
  project repositories, and `pluginManagement`). Private or internal repositories use content
  filtering (`exclusiveContent` or `content { includeGroup(...) }`) so that a public repository
  cannot supply an internal group name. `mavenLocal()` is not used in release builds; where a
  snapshot build needs it (KMP-24), it is limited by content filtering to the other repository's
  group. *Implements:* DEP-01.
- **KMP-04 JavaScript and WebAssembly lock file.** *Multiplatform only.* The npm (or yarn) lock file
  that the Kotlin Gradle plug-in keeps for JS and wasm targets (in `kotlin-js-store/`) is committed,
  and the build is set to fail when the lock file does not match. npm packages are dependencies like
  any other (DEP-03, DEP-05). *Implements:* DEP-02.
- **KMP-06 Gradle wrapper verified.** The Gradle wrapper is committed with `distributionSha256Sum`
  set in `gradle-wrapper.properties`, and CI validates the wrapper jar (for example with the Gradle
  wrapper validation action). *Implements:* DEP-02, LIB-16.
- **KMP-07 Vulnerability scan covers all targets.** The vulnerability scan covers the JVM
  dependencies and the npm dependencies of JS and wasm targets (for example OSV-Scanner on the
  Gradle and npm lock files, or the OWASP Dependency-Check Gradle plug-in). *Implements:* DEP-05.
- **KMP-08 SBOM covers all targets.** The SBOM is produced by the build (for example with the
  CycloneDX Gradle plug-in) and includes the npm dependencies of JS and wasm targets. The SBOM names
  the supplier (check that the tool fills it in; some leave it empty unless it is set) and is
  reproducible (KMP-11). Where the registry does not take SBOMs (for example the Gradle Plugin
  Portal), it is attached to the release on the hosting platform (DEP-09). *Implements:* DEP-09.
- **KMP-12 No secrets in Gradle files.** Credentials are not put in `gradle.properties`,
  `local.properties`, build scripts or start scripts in the repository. In CI they come from the CI
  system's protected secrets (for example as `ORG_GRADLE_PROJECT_` environment variables set by the
  CI job); on a developer computer from the user's own Gradle home or a key store, never from a file
  in the repository. *Implements:* SRC-07.
- **KMP-13 CI runs every target.** CI runs the tests of every supported target (for example
  `jvmTest`, `jsTest`, `wasmJsTest`, native test tasks), not only the JVM, in every module. The
  task `allTests` runs only the tests of multiplatform modules, so in a build that also has
  JVM-only modules (for example a Gradle plug-in or a KSP processor) CI also runs their `test`
  tasks, or runs `check`. For a Gradle plug-in or a Kotlin compiler plug-in, the supported targets
  also include the supported Gradle and Kotlin versions, which the documentation states (LIB-13).
  CI runs functional tests that apply the plug-in in a real build (for example with Gradle
  TestKit), at least with the lowest and the highest supported version of each; a plug-in that
  supports only one version of each says so and is tested with it. *Implements:* TST-01, LIB-13.
- **KMP-21 Publishing to Maven Central or the Gradle Plugin Portal.** Libraries are published to
  Maven Central; Gradle plug-ins are published to Maven Central or the Gradle Plugin Portal (with
  the `com.gradle.plugin-publish` plug-in). Publishing is done from CI only, with the publishing
  credentials in CI secrets. Artefacts are signed with the Gradle signing plug-in using an
  in-memory key from CI secrets, with sources and documentation jars, complete POM metadata
  (licence, source repository, developers) and Gradle module metadata. *Implements:* LIB-01,
  BLD-06, DEP-08.

## Guidance

These are not requirements. They say how the guidance of document 02 is applied in a Kotlin
repository, and agents follow them unless there is a reason not to.

- **KMP-05 Dependency locking.** Gradle dependency locking (`gradle.lockfile`) is turned on for the
  resolved configurations, so that the exact resolved versions, including transitive ones, are in
  the repository and can be read by vulnerability scanners. *Guidance:* document 02, section 6.
- **KMP-09 Toolchains fixed.** The JDK version is fixed with a Gradle Java toolchain, and the Kotlin
  version with the plug-in version in the catalogue. Toolchain download, if used, comes only from a
  trusted source. *Guidance:* document 02, section 8.
- **KMP-10 Warnings as errors.** The Kotlin compiler option `allWarningsAsErrors` is on for all
  targets, with recorded suppressions (`@Suppress` with a comment saying why). *Guidance:* document
  02, section 5.
- **KMP-11 Reproducible archives.** Archive tasks set `isPreserveFileTimestamps = false` and
  `isReproducibleFileOrder = true`, and build-time values (date, host, user) are not written into
  artefacts. SBOMs are reproducible as well: no random serial number, and the commit time as their
  timestamp. A release dry run in CI that builds again from clean and compares every file shows it
  (document 02, section 8). *Guidance:* document 02, section 8.
- **KMP-14 Static analysis.** detekt (with its formatting rules or ktlint) runs in CI with a
  committed configuration and baseline (see the adoption guide), and CodeQL or an equivalent
  security analyser runs on the JVM code. In a multiplatform module, where detekt reports no source,
  its task is given the module's `src` directory. *Guidance:* document 02, section 3, 5.
- **KMP-15 Safe serialisation.** kotlinx.serialization is used with explicit types. Polymorphic
  deserialisation of untrusted data accepts only a closed set of registered subclasses (sealed
  classes or an explicit serializers module). Java serialisation (`ObjectInputStream`) is not used
  for untrusted data. *Guidance:* document 02, section 5.
- **KMP-16 Parsers with limits.** XML parsers have external entities and DTDs turned off; JSON, YAML
  and other parsers have limits on size and depth. *Guidance:* document 02, section 4, 5.
- **KMP-17 Bounded coroutines.** Coroutines use structured concurrency: no `GlobalScope` for work
  started by input, timeouts on network and long-running calls, and cancellation passed on.
  *Guidance:* document 02, section 5.
- **KMP-18 Platform code reviewed as security code.** *Multiplatform only.* `expect`/`actual`
  implementations that touch files, processes, network, cryptography or secrets are treated as
  security-relevant code (document 02, section 4), and each platform implementation is tested.
  *Guidance:* document 02, section 4.
- **KMP-19 Cryptography per platform.** Cryptography uses the platform's vetted implementation (for
  example the JDK providers on the JVM, the Web Crypto API in the browser) or a maintained
  multiplatform library, never code written in the repository. *Guidance:* document 02, section 5.
- **KMP-20 Coverage and API documentation in the build.** Coverage is measured with Kover and API
  documentation is generated with Dokka. *Guidance:* document 02, section 7, 12.
- **KMP-24 Builds that use another repository's snapshot.** Where a repository depends on an
  unreleased snapshot of another repository of the same owner (a chain of snapshots), CI builds that
  snapshot from the other repository's matching in-work branch and installs it into the runner's
  local Maven repository. `mavenLocal()` is used only for snapshot builds and is limited to the
  other repository's group (KMP-03); nothing is published, and a release build never uses it
  (DEP-01, DEP-02). *Guidance:* document 02, section 8.
