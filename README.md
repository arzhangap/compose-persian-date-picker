# Compose Persian Date Picker

[![Farsi](https://img.shields.io/badge/lang-farsi-green.svg)](https://github.com/arzhangap/compose-persian-date-picker/blob/master/README.fa.md)

**Compose Persian Date Picker** is an Android library that makes it easy to integrate a Jalali (Persian) Date Picker into Jetpack Compose applications.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e7fcb14b-a40b-46b5-98cb-69921f16967e" alt="Compose Persian Date Picker preview" width="350" />
</p>

## Table of Contents

1. [Features](#features)
2. [Installation](#installation)
3. [Usage](#usage)
4. [Customization](#customization)
5. [Contributing](#contributing)
6. [Support](#support)
7. [License](#license)

---

## Features

- Easy integration with Jetpack Compose.
- Scrollable date selection.
- Lightweight and efficient.
- Material Design 3 support.
- Customizable colors, typography, and appearance.

## Installation

### 1. Add the JitPack repository

Add JitPack to your project-level `settings.gradle.kts` file:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)

    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

### 2. Add the dependency

Add the following dependency to your app-level `build.gradle.kts` file:

```kotlin
dependencies {
    implementation("com.github.arzhangap:compose-persian-date-picker:1.0.0")
}
```

## Usage

### 1. Create a Date Picker State

Use `rememberPersianDatePickerState()` to create and remember the date picker state.

```kotlin
val datePickerState = rememberPersianDatePickerState()
```

### 2. Display the Date Picker

Pass the state to the `PersianDatePicker` composable:

```kotlin
PersianDatePicker(
    persianDatePickerState = datePickerState
)
```

### 3. Open and Close the Dialog

Use `toggleDialog()` to control the visibility of the date picker dialog.

```kotlin
Button(
    onClick = { datePickerState.toggleDialog() }
) {
    Text(text = "Open")
}
```

### 4. Retrieve the Selected Date

Access the selected date through `chosenDate`. You can use the `string()` extension function to get its formatted string representation.

```kotlin
Text(
    text = datePickerState.chosenDate.string()
)
```

`chosenDate` is nullable. You can provide a fallback string for cases where no date has been selected:

```kotlin
Text(
    text = datePickerState.chosenDate.string("No date selected")
)
```

## Customization

Customize the appearance of the date picker using its available parameters.

```kotlin
PersianDatePicker(
    // Other parameters...
    dialogColor = MaterialTheme.colorScheme.surfaceContainer,
    headerBackgroundColor = Color.Unspecified,
    textColor = MaterialTheme.colorScheme.onSurface,
    dayIconColor = Color.Transparent,
    selectedDayIconColor = MaterialTheme.colorScheme.primary,
    textColorHighlight = Color.Unspecified,
    actionBtnTextColor = MaterialTheme.colorScheme.primary,
    dayOfWeekLabelColor = MaterialTheme.colorScheme.primary,
    fontFamily = FontFamily.Default,
    actionBtnFontSize = 16.sp
)
```

You can use `Color.Unspecified` to retain the default color behavior where supported.

## Contributing

Contributions are welcome!

To contribute:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and ensure they follow the project's coding conventions.
4. Submit a pull request with a clear description of your changes.

## Support

If you find this library useful, consider supporting its development by buying me a coffee or leaving a ⭐ on the repository.

<p align="center">
  <a href="https://www.coffeebede.com/arzhangap">
    <img src="https://coffeebede.ir/DashboardTemplateV2/app-assets/images/banner/default-yellow.svg" alt="Buy me a coffee" width="300" />
  </a>
</p>

## License

```text
Copyright 2024 arzhangap (Arzhang Alvandi Pour)

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
