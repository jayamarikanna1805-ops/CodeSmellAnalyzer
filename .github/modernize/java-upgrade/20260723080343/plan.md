# Upgrade Plan: CodeSmellAnalyzer (20260723080343)

- **Generated**: 2026-07-23
- **HEAD Branch**: N/A
- **HEAD Commit ID**: N/A

## Available Tools

**JDKs**
- JDK 22.0.2: `C:\Users\Admin\.jdks\openjdk-22.0.2\bin` (current project JDK, used for baseline)
- JDK 25.0.1: `C:\Program Files\Java\jdk-25\bin` (target JDK, used for upgrade and validation)

**Build Tools**
- Maven 3.9.16: `C:\apache-maven-3.9.16\bin`
- Maven Wrapper: not present

> Version control is unavailable in this workspace; changes will remain uncommitted in the working directory.

## Guidelines

> Note: You can add any specific guidelines or constraints for the upgrade process here if needed, bullet points are preferred.

## Options

- Working branch: appmod/java-upgrade-20260723080343
- Run tests before and after the upgrade: true

## Upgrade Goals

- Upgrade the Java runtime and compilation target from Java 22 to Java 25, the latest LTS release.

## Technology Stack

| Technology/Dependency | Current | Min Compatible Version | Why Incompatible |
| --------------------- | ------- | ----------------------- | ---------------- |
| Java | 22 (effective environment) | 25 | User requested Java 25 LTS |
| Maven | 3.9.16 | 3.9+ | Compatible; no upgrade required |
| JavaParser Core | 3.27.1 | 3.27.1 | Compatible with Java 25 source parsing; no upgrade required |
| Maven Compiler Plugin | Maven default | 3.11+ recommended | Explicit plugin configuration makes Java 25 release behavior reproducible |

## Derived Upgrades

- Add an explicit Maven compiler release of `25` so the project compiles against the requested runtime regardless of Maven/JDK defaults.
- Add a current Maven Compiler Plugin version compatible with Java 25 to make compilation behavior deterministic.
- No Spring, Jakarta EE, Kotlin, Gradle, wrapper, CI/CD, or application configuration migrations are applicable to this project.

## Impact Analysis

### Dependency Changes

| File | Dependency | Current | Action | Target | Reason |
|------|------------|---------|--------|--------|--------|
| `pom.xml` | `maven-compiler-plugin` | Not explicitly configured | add | 3.14.1 | Explicit Java 25 compiler configuration and reliable modern JDK support |
| `pom.xml` | `maven.compiler.release` | Not defined | add | 25 | Set the Java source, target, and platform API level to Java 25 |
| `pom.xml` | `com.github.javaparser:javaparser-core` | 3.27.1 | keep | 3.27.1 | No upgrade is required for the Java runtime change |

### Source Code Changes

| File | Location | Current | Required Change | Reason |
|------|----------|---------|-----------------|--------|
| `src/main/java/com/project/CodeSmellAnalyzer.java` | all code | Uses standard Java APIs and JavaParser 3.27.1 | No source change required | No Java 25-incompatible API or internal JDK usage found |
| `src/main/java/com/project/Main.java` | all code | Uses standard Java APIs | No source change required | No Java 25-incompatible API usage found |

### Configuration Changes

| File | Property/Setting | Current | Required Change | Reason |
|------|------------------|---------|-----------------|--------|
| `pom.xml` | compiler release | Not defined | Add `<maven.compiler.release>25</maven.compiler.release>` | Enforce Java 25 compilation |

### CI/CD Changes

No CI/CD files were found in the project scope, so no CI/CD changes are required.

### Risks & Warnings

- **Runtime selection**: The current shell previously used a different Java runtime, so `JAVA_HOME` must point to JDK 25 during validation. **Mitigation**: Run Maven with the explicit JDK 25 path and verify the compiler release.
- **No automated tests**: The project contains no test sources. **Mitigation**: Require successful test-phase execution and perform a packaged application smoke check with the sample input.
- **Version control unavailable**: The workspace is not a Git repository. **Mitigation**: Record all changes and verification results in the upgrade progress and summary artifacts.

## Upgrade Steps

- Step 1: Setup Environment
  - **Rationale**: Confirm the already-installed target JDK and Maven toolchain before changing project configuration.
  - **Changes to Make**: Use JDK 25.0.1 and Maven 3.9.16; no installation is required.
  - **Verification**: Confirm JDK 25 and Maven 3.9.16 are available; expected result is both tools available.

- Step 2: Setup Baseline
  - **Rationale**: Establish pre-upgrade build and test status on the current JDK 22.
  - **Changes to Make**: None; execute the baseline checks.
  - **Verification**: `mvn clean compile test-compile -q` and `mvn clean test -q` on JDK 22. Expected result: build and tests pass.

- Step 3: Configure Java 25 Compilation
  - **Rationale**: Apply the required project-level runtime target change in one compilable Maven configuration update.
  - **Changes to Make**: Apply all Dependency Changes and Configuration Changes in `pom.xml`.
  - **Verification**: `mvn clean test-compile -q` on JDK 25. Expected result: main and test code compile successfully.

- Step 4: CVE Validation and Dependency Hardening
  - **Rationale**: Validate the direct dependency set after the runtime upgrade and patch any reported vulnerable dependency while preserving compatibility.
  - **Changes to Make**: Scan `com.github.javaparser:javaparser-core:3.27.1`; upgrade only if the CVE scan reports a patched compatible version.
  - **Verification**: Run the CVE scan, then `mvn clean test-compile -q` and a second CVE scan if a dependency changes. Expected result: no unresolved fixable CVEs and compilation succeeds.

- Step 5: Final Validation
  - **Rationale**: Confirm the target JDK, full Maven lifecycle, tests, and application behavior after all changes.
  - **Changes to Make**: Resolve any build/test issues found during validation; no known source rewrite is expected.
  - **Verification**: Run `mvn clean test -q` on JDK 25 and execute the packaged analyzer against `sample/Student.java`. Expected result: 100% of discovered tests pass and the application reports the sample smells.
