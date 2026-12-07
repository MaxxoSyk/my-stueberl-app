# Releasing MyStueberlApp

How to build, test and publish a new version. Releases are sideloaded from GitHub; the app is not on the Play Store.

> **The data in the installed release app is real.** Every rule below exists to keep it safe across updates.

## Golden rules

1. **Never uninstall the release app and never clear its storage.** Both delete all data.
2. **Same signing key for every release.** Without it, updates can't be installed over the existing app.
3. **`versionCode` must be higher than the previous release**, or Android refuses the update.
4. **Every schema change needs a migration** (see below). `19.json` and all later schema files never change once released.
5. **Always test an update on the emulator** over the previous release APK with data before installing it on the phone.
6. **Archive every published APK.**

## One-time setup

### Signing key
- Keystore: `my-stueberl-release.jks`, stored **outside** the project.
- Password and alias are in the password manager; a second copy of the `.jks` is stored separately.
- `keystore.properties` in the project root (ignored by Git):

  ```properties
  storeFile=C:/path/to/keys/my-stueberl-release.jks
  storePassword=…
  keyAlias=stueberl
  keyPassword=…
  ```

  Use an absolute path with the drive letter and forward slashes. Without this file, release builds are unsigned (`app-release-unsigned.apk`).

### adb in PowerShell
```
$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
```
Use `& $adb -e …` for the emulator and `& $adb -d …` for the phone.

### APK archive
`C:\Users\mwi\Privat\MeinStueberl\App\releases\` — one file per release, e.g. `my-stueberl-1.0.0-beta.2.apk`.

### GitHub secrets
`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` under Settings → Secrets and variables → Actions. Recreate them from the `.jks` if needed.

## Branches

- `main` = what's installed on the phone. Protected: changes only via pull request.
- `develop` = ongoing work. Feature and fix branches start here.
- Release flow: feature → `develop` → PR `develop` → `main` → build from `main` → tag.

## Versioning

| Release | `versionName` | `versionCode` | Tag | GitHub |
|---|---|---|---|---|
| Betas | `1.0.0-beta.N` | +1 each | `v1.0.0-beta.N` | Pre-release |
| Final | `1.0.0` | +1 | `v1.0.0` | Release |
| Later | `1.0.1`, `1.1.0`, … | +1 each | `v1.0.1`, … | Release |

Set both in `app/build.gradle.kts` (`defaultConfig`). Debug builds add `-debug` and the `.debug` package suffix automatically, so they install next to the release app with their own data.

## Schema changes (migrations)

Schema 19 is the baseline (first release with real data).

1. Change the entity.
2. Bump `version` in `@Database` (e.g. 19 → 20).
3. Add `AutoMigration(from = 19, to = 20)` to `autoMigrations` in `@Database`; keep all older entries.
   For renamed or deleted columns/tables, add a spec class (`@RenameColumn`, `@DeleteColumn`, …).
4. Build: Room generates `app/schemas/…/20.json`. Commit it; never edit older files.
5. Run `MigrationTest` (`./gradlew connectedDebugAndroidTest` with an emulator running). It must pass.

A missing migration doesn't delete data, but the release app crashes on start until a fixed version is installed.

## Release checklist

### 1. Prepare
- [ ] All changes merged into `develop`, unit tests and `MigrationTest` pass
- [ ] `versionCode` increased, `versionName` set
- [ ] Schema changes have migrations and a committed schema JSON
- [ ] PR `develop` → `main` merged
- [ ] `git checkout main` and `git pull`

### 2. Tag (GitHub builds the release)
```
git checkout main
git pull
git tag -a v<versionName> -m "Release <versionName>"
git push origin v<versionName>
```
The `Release` workflow checks the version, runs the unit tests, builds the signed APK and creates a **draft release**. Follow it under **Actions**.

### 3. Update test and phone test
Download the APK from the draft release and run the update test on the emulator (previous release APK from the previous GitHub release) and the phone test, as before.

### 4. Publish
- All good: open the draft, edit the notes if needed, click **Publish release**.
- Bug found: delete the draft and the tag (`git push --delete origin v<versionName>`, `git tag -d v<versionName>`), fix via `develop` → PR → `main`, tag again.

### After publishing
Bring `develop` up to date with the merge commit from `main` (fast-forward, no new commit):

```
git checkout develop
git pull
git merge origin/main
git push
```

## Installing on the phone

1. Get the APK onto the phone: download it from the GitHub release, or copy it via USB (Dateiübertragung → `Download`).
2. Open it from the Files app, Drive or the browser.
3. First time only: allow **"Dieser Quelle vertrauen"** for that app.
4. Play Protect warning: **Weitere Details → Trotzdem installieren**.
5. The dialog must say **"Update"**. If it says "Installieren" or reports a conflict, **stop** — that means a different key or package; do not uninstall.

Alternative with USB debugging: `& $adb -d install -r <apk>`.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `app-release-unsigned.apk` | `keystore.properties` missing or not found | Check file name and location (project root) |
| `Keystore file … not found` | Relative or backslash path | Absolute path with drive letter and `/` |
| `INSTALL_FAILED_VERSION_DOWNGRADE` | `versionCode` not increased | Increase and rebuild |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` / package conflict | Different signing key | Rebuild with the release key. **Never uninstall on the phone** |
| App crashes on start after update | Missing migration | Check Logcat for the Room error, add the migration, run `MigrationTest`, release a fix |
| Push to `main` rejected (GH013) | `main` is protected | Merge via PR `develop` → `main` |

## Backup

- Auto Backup (Google account) includes the database, `files/images/` and shared preferences; cache is never backed up.
- Requires **Settings → Google → Backup** on the phone. Runs about daily while charging, idle and on Wi-Fi.
- Cloud backup stops completely above **25 MB** per app (≈ 50–100 photos). A manual export / import is planned.
- Test on an emulator with Google Play:
  ```
  & $adb -e shell bmgr enable true
  & $adb -e shell bmgr backupnow de.landstueberl.mystueberlapp
  ```
  Then uninstall and reinstall **on the emulator only**; data and photos should be restored.