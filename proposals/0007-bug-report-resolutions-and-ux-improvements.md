# 0007: Resolution Error Handling, ArgLine Interpolation, Test Selection, and CLI Diagnostics

Status: proposed, 2026-12-04
Date: 2026-12-04

## Overview

This proposal addresses user feedback and bug reports from real-world usage of rayvn (`rvn`). It prioritizes and specifies fixes for resolution resiliency, test execution interpolation, test filtering, error diagnostics, and cache hints.

All examples and coordinates in this document use generic Maven naming (e.g., `org.example:app`, `com.acme.lib:drt-extensions`, `https://repo.example.com/maven2`).

---

## Prioritised Summary of Issues

| Priority | Issue | Type | Decision |
|---|---|---|---|
| **P1 (High)** | **1. 401/403 HTTP status aborts repository resolution** | Bug | **Fix**: Treat 401/403 response on a repository as a repository-level access failure; continue searching remaining configured repositories. |
| **P2 (Medium)** | **4. No option to run a single test class** | Feature Gap | **Fix**: Implement `-Dtest=ClassName` and `--test <pattern>` filtering for `rvn test` and `rvn verify`. |
| **P3 (Medium)** | **3b. Unresolved `@{argLine}` placeholders crash test JVM** | Bug | **Fix**: Interpolate/sanitize `@{...}` properties in `<argLine>` (e.g., JaCoCo late-binding parameters) to empty strings if unresolved. |
| **P4 (Low-Med)** | **5. Unclear error when `-m` is used without workspace root POM** | UX Bug | **Fix**: Improve CLI error message to state "no pom.xml in `<cwd>`; -m/--projects requires a workspace root POM". |
| **P5 (Low)** | **6. `rayvn.toml` in parent directory ignored** | UX | **By Design**: Maintain current POM-relative `rayvn.toml` lookup; add diagnostic warning when a parent `rayvn.toml` is detected. |
| **P6 (Low)** | **2. `~/.m2/repository` not used by default** | By Design | **By Design**: Maintain repo cache isolation (Proposal 0001); improve error hints pointing users to `RAYVN_RO_REPO`. |

---

## Detailed Specifications

### Priority 1: Multi-Repository Resolution Resiliency (HTTP 401/403 handling)

#### Problem
Currently, during dependency resolution (`rvn lock`), encountering an HTTP 401 (Unauthorized) or HTTP 403 (Forbidden) response from one remote repository immediately aborts the resolution process with a fatal error:

```text
error: https://repo.example.com/maven2/com/acme/drt-extensions/1.0/drt-extensions-1.0.pom: HTTP 401; check credentials for repository 'example-repo'
```

This prevents rayvn from attempting to resolve the artifact from subsequent repositories in the configured repository list, local read-only caches, or public mirrors.

#### Specification
- **Repository Failover**: A 401/403 HTTP response from a specific repository shall mark that repository as unable to supply the requested artifact for that candidate lookup.
- Resolution shall continue checking subsequent repositories in the reactor/POM repository list.
- **Consolidated Error Report**: If all repositories are exhausted without successfully locating or downloading the required POM/artifact, rayvn shall fail resolution with a aggregated error listing all attempted repositories and their respective responses (e.g., 401, 403, 404, or connection timeout).

---

### Priority 2: Single Test Class Selection (`-Dtest` / `--test`)

#### Problem
When running `rvn test` or `rvn verify`, rayvn executes all test classes matching default inclusion patterns. Developers cannot easily target a single test class or test pattern (e.g., `mvn test -Dtest=SmokeTest`).

#### Specification
- Add `--test <pattern>` / `-t <pattern>` to `rvn test` and `rvn verify` CLI arguments.
- Support standard Maven property parameter `-Dtest=<pattern>`.
- Patterns support standard Maven Surefire syntax:
  - Exact class name: `FlexTransitSmokeTest` or `com.example.FlexTransitSmokeTest`
  - Glob pattern: `*SmokeTest`, `Flex*`
  - Comma-separated lists: `TestA,TestB`
- When specified, only matching test classes are executed by the JUnit Console Launcher.

---

### Priority 3: `@{argLine}` Property Interpolation in Test JVM Execution

#### Problem
In standard Maven POMs, plugins like JaCoCo use `@` syntax (`@{argLine}`) for late-binding properties in Surefire `<argLine>` configuration:

```xml
<argLine>@{argLine} -Xmx1024m</argLine>
```

When JaCoCo is not executed beforehand, Maven Surefire evaluates unresolved `@{argLine}` to an empty string. Currently, rayvn passes literal `@{argLine}` to the test JVM argument list, causing JVM launch failures (`could not open '{argLine}'`).

#### Specification
- When interpolating test JVM arguments from `<argLine>`, rayvn shall recognize `@{...}` property syntax.
- Any `@{prop}` placeholder that is not defined in active properties shall resolve to an empty string (rather than passing the literal `@{prop}` string to `java`).

---

### Priority 4: Clear CLI Error Diagnostics for Missing Workspace Root

#### Problem
Executing `rvn lock -m sub-module` in a directory containing `sub-module/pom.xml` without a root `pom.xml` in the current working directory yields an unhelpful OS error:

```text
error: module pom not found: pom.xml: No such file or directory (os error 2)
```

#### Specification
- Before attempting workspace module resolution, check for the presence of `pom.xml` in `<cwd>`.
- If `<cwd>/pom.xml` does not exist, display a clear user-facing error message:
  ```text
  error: no pom.xml found in current working directory (<cwd>); -m / --projects requires a workspace root pom.xml
  ```

---

### Priority 5 & 6: Diagnostic Hints and Workspace Documentation

#### Specification
1. **`RAYVN_RO_REPO` Hint on Missing Artifacts**:
   - When artifact resolution fails across all repositories, rayvn shall append a helpful diagnostic hint:
     ```text
     hint: locally installed artifacts (mvn install) require setting RAYVN_RO_REPO=$HOME/.m2/repository
     ```
2. **Unreferenced Parent `rayvn.toml` Warning**:
   - If `rvn` is run in a sub-directory containing a `pom.xml`, and a parent directory contains a `rayvn.toml` that is not adjacent to the active root `pom.xml`, log a diagnostic notice under `rvn info` or verbose logs:
     ```text
     note: parent directory contains rayvn.toml which is not used (rayvn.toml must be adjacent to the active pom.xml)
     ```

---

## Verification Plan

1. **Unit Tests**:
   - Add unit tests in `src/repos.rs` verifying repository fallback when HTTP 401/403 outcomes occur.
   - Add unit tests in `src/pom.rs` or test execution runner verifying `@{argLine}` property stripping.
   - Add unit tests for `-Dtest` / `--test` CLI argument parsing in `src/cli.rs`.
2. **Regression Testing**:
   - Run `cargo test` across all modules to ensure all existing and new unit tests pass cleanly.
