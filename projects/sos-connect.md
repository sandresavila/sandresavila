# SOS Connect — Android development and software quality

[Back to profile](../README.md) · [Perfil en español](../README_ES.md)

**Context:** collaborative academic Android project. Initial development: August–November 2024. A separate quality assurance stage took place in 2026.

## Purpose and technology

An Android application for emergency alerts, contact management and geolocation, developed with Kotlin and Firebase. The later quality work used JUnit, Espresso, Android Lint and MobSF, along with refactoring and controlled test doubles.

## Contribution

Santiago Andrés Ávila Bohórquez participated in collaborative development and subsequent quality assessment. Work involved reviewing functional behavior, improving maintainability, automating tests and documenting security findings. The application was a team project; this case does not claim sole authorship.

## Documented verification

The academic validation records document **20 passing unit tests** and **7 passing instrumented tests** in an isolated Android API 34 environment during 2026. The instrumented setup used local test doubles and excluded the real Firebase configuration. These are documented historical results, not tests rerun during publication of this portfolio.

The evaluated scenarios included emergency flow behavior and controlled dependencies. Static analysis and a MobSF assessment informed refactoring and security review. Repository rules and laboratory tests do not demonstrate that the same controls were deployed in production or that the application is free of vulnerabilities.

## Access and limitations

The collaborative repository belongs to another contributor and is private. This case contains a professional summary of the holder's contributions and aggregate test outcomes. It does not reproduce source code, restricted reports, personal contacts, location records, Firebase identifiers or credentials. No public fork, code release or third-party repository modification was performed.
