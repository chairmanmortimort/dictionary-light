# Submission: Dictionary

Light Tool Library metadata - paste into the **Add Tool** form.

| Field | Value |
|---|---|
| **Title** | Dictionary |
| **GitHub Repo** | https://github.com/chairmanmortimort/dictionary-light |
| **Description** | An English dictionary for the Light Phone III, powered by Wiktionary. Search any word and read its definitions. No account, no ads, no tracking. |
| **Tags** | Education *(provisional)* |

## Checklist
- [x] versionCode bumped (8)
- [x] Built with the latest `light-sdk` gitlink — `caf6f41` (the `v0.2.15` release tag; `sdkVersion=0.2.15` in `gradle.properties`)
- [x] Public repo created
- [x] >=1 screenshot added (required for approval)
- [x] Description <= 255 chars

## Build artifact
- **Release APK (minified + shrink + arm64-v8a):** `Dictionary-1.3.4-release.apk`
  - Package: `com.mortimort.dictionary` / `serverPackage = com.lightos`
  - versionName = 1.3.4, versionCode = 8 (verified inside the APK via aapt2)
- **Debug APK:** `Dictionary-1.3.4-debug.apk`
- **Source:** `tool/src/main/kotlin/com/mortimort/dictionary/`

## What's new in 1.3.4
- Light SDK v0.2.15; text entry migrated to `LightScreen.editText`/`LightTextField`.
- Tool package renamed to `com.mortimort.dictionary`.
- 1.3.1–1.3.3 features carried forward: recents on a dedicated page, synonym navigation, `<ref>` cleanup, expanded recents, layout fixes.
