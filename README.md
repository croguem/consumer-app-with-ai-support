# Consumer app with AI support

An iOS app for browsing and searching practical tips, saving items, and using an AI assistant for follow-up guidance. The app layout groups the feed, search, saved items, and assistant flow alongside content resources and tests.

## Repository layout

The files below map to components in the private project. Each file is a reference placeholder. Build configuration, code, and data are kept private.

### App and assistant

- [`TipsApp/`](TipsApp/) — [`TipsApp.swift`](TipsApp/TipsApp.swift), [`AppIdentity.swift`](TipsApp/AppIdentity.swift), [`AssistantFlow.swift`](TipsApp/AssistantFlow.swift), [`AssistantSheet.swift`](TipsApp/AssistantSheet.swift), [`AppPrototype.swift`](TipsApp/AppPrototype.swift), [`SplashView.swift`](TipsApp/SplashView.swift), [`SettingsStandard.swift`](TipsApp/SettingsStandard.swift), [`Info.plist`](TipsApp/Info.plist), [`PrivacyInfo.xcprivacy`](TipsApp/PrivacyInfo.xcprivacy)

### Search and saved items

- [`TipsApp/`](TipsApp/) — [`SavedItemsView.swift`](TipsApp/SavedItemsView.swift), [`SavedItemsStore.swift`](TipsApp/SavedItemsStore.swift), [`SearchStore.swift`](TipsApp/SearchStore.swift), [`SearchView.swift`](TipsApp/SearchView.swift), [`TipSearch.swift`](TipsApp/TipSearch.swift), [`TipStore.swift`](TipsApp/TipStore.swift)

### Content resources

- [`TipsApp/Content/`](TipsApp/Content/) — [`api.js`](TipsApp/Content/api.js), [`explainers.json`](TipsApp/Content/explainers.json), [`glossary.json`](TipsApp/Content/glossary.json), [`search-synonyms.json`](TipsApp/Content/search-synonyms.json), [`tips.json`](TipsApp/Content/tips.json)

### Project and tests

- [`TipsApp.xcodeproj/`](TipsApp.xcodeproj/) — [`project.pbxproj`](TipsApp.xcodeproj/project.pbxproj)
- Repository root — [`TipsApp.xctestplan`](TipsApp.xctestplan), [`Smoke.xctestplan`](Smoke.xctestplan)
- [`TipsAppTests/`](TipsAppTests/) — [`AssistantFlowTests.swift`](TipsAppTests/AssistantFlowTests.swift), [`AppPrototypeTests.swift`](TipsAppTests/AppPrototypeTests.swift), [`SavedItemsStoreTests.swift`](TipsAppTests/SavedItemsStoreTests.swift), [`SettingsStandardTests.swift`](TipsAppTests/SettingsStandardTests.swift), [`TipSearchTests.swift`](TipsAppTests/TipSearchTests.swift)
- [`TipsAppUITests/`](TipsAppUITests/) — [`AssistantFlowUITests.swift`](TipsAppUITests/AssistantFlowUITests.swift), [`SavedItemsStoreUITests.swift`](TipsAppUITests/SavedItemsStoreUITests.swift), [`SavedItemsUITests.swift`](TipsAppUITests/SavedItemsUITests.swift), [`SettingsStandardUITests.swift`](TipsAppUITests/SettingsStandardUITests.swift), [`SmokeTests.swift`](TipsAppUITests/SmokeTests.swift)
- [`scripts/`](scripts/) — [`verify-ranking.swift`](scripts/verify-ranking.swift)
