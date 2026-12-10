# Localization

In-app language switching for iOS. When the user taps a language, the **whole app**
changes immediately, without a restart. It uses the Observation framework (iOS 17+)
and supports both legacy `.strings` files and **String Catalogs (`.xcstrings`)**.

[![Swift](https://img.shields.io/badge/Swift-6.2+-orange.svg)](https://swift.org)
[![Platform](https://img.shields.io/badge/iOS-17%2B-blue.svg)](https://developer.apple.com/ios/)
[![SPM](https://img.shields.io/badge/SPM-compatible-brightgreen.svg)](https://swift.org/package-manager/)

## Highlights

- **Switch the whole app instantly.** Picking a language updates everything —
  including plain `Text("key")`, `NSLocalizedString`, and UIKit — with no restart.
- **One modifier.** `.localized()` injects the manager *and* the SwiftUI `\.locale`,
  so strings, dates, numbers, and plurals all follow the selected language.
- **Drop-in UI.** `LanguagePicker` renders a ready-made settings list with flags +
  native names and a checkmark on the active language.
- **Modern & convenient.** `@Observable` manager, `callAsFunction`, and a
  `String.localized` shorthand.

## Installation

```swift
.package(url: "https://github.com/anvyxhq/Localization.git", branch: "main")
```

> The latest tagged release uses the old module names, not the `Anvyx*` names. Use the `main` branch until the next tagged release.

## Setup

Add `.lproj` files (or a String Catalog) to your **app** target — e.g.
`en.lproj/Localizable.strings`, `vi.lproj/Localizable.strings` — then:

```swift
import AnvyxLocalizationKit

@main
struct MyApp: App {
    @State private var l10n = LocalizationManager.shared
    var body: some Scene {
        WindowGroup {
            ContentView()
                .localized(l10n)   // ← inject manager + environment locale
        }
    }
}
```

## Switching language (Settings screen)

Tapping a row switches the app immediately:

```swift
NavigationStack {
    LanguagePicker()
        .navigationTitle("Language")
}
```

…or do it manually from anywhere:

```swift
l10n.setLanguage("vi")   // app updates instantly, choice is persisted
```

## Reading strings

```swift
LocalizedText("welcome_title")        // SwiftUI, live-updating
Text(l10n("welcome_title"))           // callAsFunction
"items_count".localized(5)            // String sugar + format args
```

## How instant switching works

`LocalizationManager` (default `systemWide: true`) swizzles `Bundle.main` to point
at the selected language bundle, while `.localized()` updates the environment
`\.locale`. SwiftUI re-renders and every localized lookup resolves to the chosen
language — no app relaunch. Pass `systemWide: false` to limit switching to
`LocalizedText` / `l10n(...)` only.

## Requirements

- iOS 17+ · Swift 6.2+ (Xcode 26+)

## License

MIT
