# GrimAC Versioning Guide

Grim's public Gradle build computes the project version from `build.gradle.kts`, `BuildConfig.kt`, and `VersionUtil.kt`.

The current base version in `Grim-public` is `2.3.74`. Normal non-release builds append git metadata; release builds do not.

## Project Version Format

```text
<base-version>[-<branch>]-<commit>[+<modifiers>]
```

Examples:

```text
2.3.74
2.3.74-17d4d2f
2.3.74-feature_x-17d4d2f
2.3.74-17d4d2f+lite
2.3.74-feature_x-17d4d2f+lite-no_relocate
```

`release=true` returns only the base version:

```text
2.3.74
```

Branches named `main` or the configured main branch are omitted. The default configured main branch is `2.0`, unless `GRIM_MAIN_BRANCH` is set.

## Jar File Names

Shadow jars use:

```text
grimac-<project>-<project-version>.jar
```

Examples:

```text
grimac-bukkit-2.3.74-17d4d2f.jar
grimac-fabric-2.3.74-feature_x-17d4d2f+lite.jar
```

## Build Flags

Flags are resolved in this order:

1. JVM system properties, such as `-Drelease=true`
2. Gradle project properties, such as `-Prelease=true`
3. Environment variables, such as `RELEASE=true`

Current flags:

| Flag | Environment alias | Default | Version impact |
| --- | --- | --- | --- |
| `shadePE` | `SHADE_PE` | `true` | `false` adds `+lite` |
| `relocate` | `RELOCATE_JAR` | `true` | `false` adds `+no_relocate` |
| `release` | `RELEASE` | `false` | `true` removes branch, commit, and modifiers |
| `mavenLocalOverride` | `MAVEN_LOCAL_OVERRIDE` | `false` | no version-string modifier |

Examples:

```bash
./gradlew build -Prelease=true
./gradlew build -PshadePE=false -Prelocate=false
SHADE_PE=false RELOCATE_JAR=false ./gradlew build
./gradlew build -Drelease=true
```

`printVersion` prints the computed version:

```bash
./gradlew printVersion
```
