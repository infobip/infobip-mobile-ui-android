# Infobip Mobile UI Android

Library provides reusable, stateless Compose screen composables built on top
of [Infobip Mobile Bepo Android](https://github.com/infobip/infobip-mobile-bepo-android) building
blocks.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Integration](#integration)
- [Screen Composable Pattern](#screen-composable-pattern)

---

## Overview

Infobip Mobile UI Android provides reusable,
stateless [Jetpack Compose](https://developer.android.com/compose) screen composables for building
Android applications with a consistent Infobip look and feel. It is built on top
of [Infobip Mobile Bepo Android](https://github.com/infobip/infobip-mobile-bepo-android) — a
Material 3 design system that provides themed primitives (buttons, text fields, cards, switches,
dialogs, and more).

This library sits one layer above BEPO, combining those primitives into ready-to-use screen-level
composables:

```
BEPO (primitives)          →  BepoButton, BepoTextField, BepoCard, BepoTheme ...
Mobile UI (screens)        →  ExampleScreen, CallScreen, ChatScreen ...
Consumer (app)             →  State management, navigation, business logic
```

Adding `infobip-mobile-ui-android` as a dependency automatically brings in BEPO transitively —
consumers get the full design system out of the box.

## Features

- **Stateless composables** — screen state is provided as a data class, user actions as lambda
  callbacks
- **No ViewModel** — consumers own the state management and business logic
- **No navigation** — consumers handle routing; screens are pure UI
- **Themed via BepoTheme** — all components use BEPO design tokens (colors, typography, shapes) with
  full light/dark mode support
- **Built on Material 3** — leverages [Material Design 3](https://m3.material.io) components and
  guidelines
- **Transitive BEPO dependency** — a single Gradle dependency gives access to both screen
  composables and all BEPO primitives
- **API documentation** — Dokka-generated Javadoc published alongside the AAR on Maven Central for
  IDE auto-complete and documentation popups

## Requirements

| Requirement       | Version    |
|-------------------|------------|
| Android minSdk    | 23         |
| Android compileSdk| 36         |
| Kotlin            | 2.0.20     |
| Compose BOM       | 2026.03.01 |
| Java (toolchain)  | 17         |

## Integration

Add the dependency to your `build.gradle(.kts)`:

```kotlin
// Screens — BEPO comes transitively
implementation("com.infobip:infobip-mobile-ui-android:1.0.0")
```

To pin BEPO independently:

```kotlin
implementation("com.infobip:infobip-mobile-bepo-android:1.0.0")
implementation("com.infobip:infobip-mobile-ui-android:1.0.0")
```

## Screen Composable Pattern

Every screen composable follows this API pattern:

```kotlin
@Composable
fun ExampleScreen(
    state: ExampleScreenState,
    onAction: () -> Unit,
)

data class ExampleScreenState(
    val title: String,
    val isLoading: Boolean,
)
```
