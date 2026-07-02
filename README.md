<div align="center">

# 📱 QR Code Generator — Jetpack Compose

**A customizable, dependency-light QR code generator for Jetpack Compose — colors, dot shapes, and a center overlay.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![minSdk](https://img.shields.io/badge/minSdk-26-3DDC84?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Material 3](https://img.shields.io/badge/Material%203-757575?style=flat-square&logo=materialdesign&logoColor=white)
![Stars](https://img.shields.io/github/stars/ahmetbostanciklioglu/QR_Code_GeneratorCompose?style=flat-square&color=6E48AA)

</div>

## 📖 Overview

A `QrCodeView` composable that renders a QR code from any string and draws it directly onto a Compose `Canvas`. It's built to be **customizable** — swap the color palette, change the dot shape, and drop custom content (like a logo) into the center — while keeping a clean, testable encoder abstraction.

## ✨ Features

- 🎨 **Custom colors** — supply your own palette via `QrCodeColors` (defaults to black & white).
- 🔵 **Dot shapes** — render modules as squares or circles with `DotShape`.
- 🖼️ **Center overlay** — place a logo or any composable in the middle (auto-limited to 25% of the QR size).
- 🧪 **Testable encoding** — the `QrEncoder` interface (default `ZxingQrEncoder`) can be stubbed in tests.
- 🧩 **Pure Compose** — drawn with `Canvas`, no external UI views.

## 🛠️ Usage

```kotlin
QrCodeView(
    data = "https://github.com/ahmetbostanciklioglu",
    modifier = Modifier.size(240.dp),
    colors = QrCodeColors.default(),
    dotShape = DotShape.Square,
) {
    // optional center overlay (e.g. a logo)
}
```

## 🚀 Getting Started

```bash
git clone https://github.com/ahmetbostanciklioglu/QR_Code_GeneratorCompose.git
```

Open the project in **Android Studio**, let Gradle sync, then run the `app` configuration on a device or emulator (API 26+).

## 📋 Requirements

- Android Studio (latest)
- minSdk 26 · compileSdk / targetSdk 35
- Kotlin + Jetpack Compose + Material 3

## 🧑‍💻 Author

**Ahmet Bostancıklıoğlu** — [@ahmetbostanciklioglu](https://github.com/ahmetbostanciklioglu) · ahmetbostancikli@gmail.com

> ⭐ If this helped you, consider giving the repo a star!
