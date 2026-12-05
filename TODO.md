# MyStueberlApp – TODO

## 🚀 Beta phase → 1.0.0 (GitHub, sideloaded)
Rules: every schema change = version bump + `@AutoMigration` + `MigrationTest`; `19.json` never changes; always install updates over the existing app (never uninstall, never clear storage); higher `versionCode` + same signing key every release; archive every release APK; update test on the emulator before installing on the phone; `main` = installed release (protected, PRs only), `develop` = ongoing work. Full routine in `RELEASING.md`.
- [x] `v1.0.0-beta.1` published as a GitHub pre-release
- [ ] Release signing: confirm key backup (password manager + second copy of the `.jks`)
- [ ] `RELEASING.md` committed
- [ ] Update test practice run on the emulator (before the next release)
- [ ] Backup test: `bmgr backupnow` → uninstall → reinstall on the emulator
  - Note: cloud backup is limited to 25 MB (≈ 50–100 photos); beyond that the whole backup stops
- [ ] Collect findings from real use during the beta
- [ ] After a few weeks: `1.0.0` (next `versionCode`), normal GitHub release

## 🎨 Theming (dark mode)
- [ ] Convert existing screens to `MaterialTheme.colorScheme` + `StueberlDefaults`, one screen at a time
  - Main issue: input fields show white text on `FloralWhite` in dark mode
  - Quick first candidate: cost calculator (`CostCalculatorDialog`, `MaterialPositionRow`, price chips)
  - Home tiles: move `StatisticsTile`, `ProductsTile`, `OrdersTile`, `GalleryTile` onto `HomeTile` / `HomeTileRow` and delete the private `TileRow`
  - `AttachProductDialog`, `FilterBottomSheet`, `ProductPriceField`, `ProductDisplayItem` / `ProductBatchItem`, `OrderProductItem`, `OrderDetailScreen`: remaining fixed colors
- Rule for all new screens and components: only `MaterialTheme.colorScheme` and `StueberlDefaults`, no direct imports from `Color.kt`

## 🗓️ Events feature (part 4+)
- [ ] Statistics: stand sales = `orderId IS NULL AND eventSaleId IS NULL`; event revenue as its own channel next to sales area / orders
- [ ] Detail screen for CANCELLED (decide whether edit stays available)
- [ ] Going back a status (rare): other transitions than DONE → IN_PROGRESS; leaving CANCELLED must clear `cancelledOn`
- [ ] Statistics per event (revenue, stand fee, profit, customers, average basket); `eventResult()` already covers profit
- [ ] Duplicate event for recurring markets
- [ ] Optional: continuous scanning (CameraX + ML Kit)

## 🟡 Cleanup
- [ ] Shared theme-based `StatusBadge` (`EventStatusBadge` / `OrderStatusBadge` share the layout)
- [ ] Shared tappable date field `StueberlDateField` (event form + order due date)
- [ ] Empty-state flash (e.g. home counts start at `0` instead of `–` while loading)
- [ ] Validation: `salesPrice ≥ purchasePrice` (decide: block saving or only warn)
- [ ] Tests: unit tests exist for `ProductLabelCode`, `LabelCode`, `LabelIdentifiers`, `LabelSheetLayout`, `eventTiming()`, `eventResult()`; instrumented `MigrationTest`. Next candidates: `toBasketLines()`, `PriceInput`, `sumMoney()`, `splitEvents()`, `toEventProducts()`, `toTillFigures()`, `groupSales()`, `canReopen()`, `hasLabel()`, `onScanned()`; Room tests for the link, label, start / close / reopen / delete guards and the till
- [ ] Undo on delete
- [ ] Hard-coded `'AVAILABLE'` / `'CANCELLED'` / `'SOLD'` literals in SQL: pass them as parameters
- [ ] `KEY_PRODUCT_UPDATED` / `KEY_PRODUCT_SAVED` set on the event detail screen but never read
- [ ] Split `EventDetailScreen.kt` (shared building blocks and sections into their own files)

## 🟠 Deferred features
- [ ] Data export / import (ZIP of database + photos), since cloud backup stops at 25 MB
- [ ] R8 for a release after 1.0 (check scanner, ZXing, Room, navigation routes in a minified build)
- [ ] Statistics breakdowns
- [ ] Bulk status actions
- [ ] Batches in orders
- [ ] Sales-price calculator
- [ ] Empty orders surviving process death