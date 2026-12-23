# VPN Bar: notes for Claude and other coding agents

A macOS menu bar app and Control Center control for connecting to the VPNs
already configured on the Mac. It ships two ways: a Developer ID build with
Sparkle updates, published as a GitHub Release, and a sandboxed Mac App Store
build through TestFlight. Built with XcodeGen. Read this before changing
anything.

## Layout

- `project.yml`: the XcodeGen spec. Schemes `VPNBar` (the Developer ID app,
  with Sparkle) and `VPNBarAppStore` (sandboxed, no Sparkle, built with the
  `APPSTORE` compilation condition); both embed `VPNBarControls`, the Control
  Center extension. The `.xcodeproj` is generated and not committed.
- `App/`: the app (menu, VPN manager, notifications, hot key, updater).
- `Controls/`: the Control Center control and its App Intents.
- `Shared/`: code and settings shared by the app and the extension through the
  App Group, the Icon Composer app icon and `PrivacyInfo.xcprivacy`.
- `Config/`: Info.plists, entitlements and `Base.xcconfig`. These are committed,
  not generated.
- `Design/make-icon.swift` builds `Shared/AppIcon.icon`.
- `Scripts/sign-app.sh` signs Sparkle's helpers and the app for notarization.
- `AppStore/listing.md`: the App Store Connect listing text.
- `README.md` is user documentation; `CHANGELOG.md` the release history;
  `PRIVACY.md` the privacy policy.

## Identifiers

Bundle ID `com.donavanbecker.VPNBar` (`.Controls` for the extension), App
Group `$(DEVELOPMENT_TEAM).com.donavanbecker.VPNBar`. They keep the prefix
from before the repo moved and never change after the first App Store release.
The Team ID goes in the git-ignored `Config/Local.xcconfig`
(`DEVELOPMENT_TEAM = ...`), never in `project.yml`; CI passes it from the
`APPLE_TEAM_ID` secret.

## Checks

The shared checks below, plus:

```
xcodebuild build -project VPNBar.xcodeproj -scheme VPNBarAppStore \
  -destination 'generic/platform=macOS' CODE_SIGNING_ALLOWED=NO
```

## Conventions

- macOS 26 is the deployment target, not 27: VPN Bar shipped on macOS 26
  before the apps moved to 27. Ask Donavan before raising it.
- VPN Bar stores no VPN settings of its own. It lists and toggles what macOS
  has configured, through `scutil --nc`.
- `developer-id-release.yml` is repo-specific: a version tag builds, signs and
  notarizes the Developer ID app and publishes the zip and Sparkle's
  `appcast.xml` as a GitHub Release. Its version comes from the tag.
- Sparkle stays out of the App Store build: `AppUpdater` has an `#if APPSTORE`
  stand-in with no updater, and `VPNBarAppStore` doesn't link Sparkle.

## Open decisions

- The app tile in Control Center's Edit Controls shows a placeholder icon,
  though the toggle itself shows the right symbol. The cause isn't known.

<!-- BEGIN BisMan-Catholic shared rules -->
<!-- This block is the same in every BisMan-Catholic repo. Edit it in
     BisMan-Catholic/.github (templates/CLAUDE.shared.md) and copy it to
     every repo; the Validate workflow's "standards" job checks it matches. -->

## Shared rules (every BisMan-Catholic repo)

### Releases

- The version lives in `MARKETING_VERSION` in `project.yml`. CI sets the
  build number (`CURRENT_PROJECT_VERSION`) to the workflow run number, so
  never bump it by hand.
- Versions follow [Semantic Versioning](https://semver.org): patch for fixes,
  translations, docs and CI; minor for new features, screens, widgets or
  intents; major when something users rely on is removed or their data has to
  be migrated in a way they'll notice.
- Check what is released before choosing a version:
  `git ls-remote --tags origin | awk -F/ '{print $3}' | sort -V | tail -1`
  (`sort -V`: plain sorting puts `v1.10.0` before `v1.9.0`). Never add
  changes to a released version. If `MARKETING_VERSION` has no tag yet, add
  to its CHANGELOG section instead of bumping again.
- In the release commit, named `Release X.Y.Z`, bump `MARKETING_VERSION` and
  write the notes directly under a new `## [X.Y.Z] - YYYY-MM-DD` heading in
  `CHANGELOG.md` (Keep a Changelog: Added, Changed, Deprecated, Removed,
  Fixed, Security), with that version's link at the bottom. There is no
  `## [Unreleased]` section. The standards check fails if one is present.
- Ask Donavan before every push. Push fast-forward only: never force-push,
  rebase or amend anything already pushed, or rewrite history in any other
  way.
- Pushing to `main` runs **Draft release**, which creates or refreshes a
  draft `vX.Y.Z` whose notes are just that version's CHANGELOG section and a
  Full Changelog link. **Donavan publishes the draft himself**; publishing
  creates the tag, and the tag runs **TestFlight**. Never create or push
  tags, publish releases, edit published releases, or run **App Store
  Release**.
- TestFlight first checks that the tag matches `project.yml` and the
  CHANGELOG and is on `main`. If it fails, fix it with a new patch release,
  not by moving the tag.

### Commits

- Author commits as `Donavan Becker <donavan.becker@icloud.com>` (set
  `git config user.name` / `user.email` in the clone). Credit an AI
  assistant with a `Co-Authored-By:` trailer if you like, never as the author.
- Subject lines are plain, imperative and say what changed for the user
  ("Show what's left in each category on the widget"). No `fix:`/`feat:`
  prefixes. Release commits are "Release X.Y.Z".
- Commit and push only when asked.

### CI (shared workflows)

- `.github/workflows/` holds thin callers of the reusable workflows in
  [BisMan-Catholic/.github](https://github.com/BisMan-Catholic/.github):
  `build.yml` (each scheme for its platform, package and unit tests),
  `validate.yml` (standards), `draft-release.yml`, `testflight.yml`,
  `app-store-release.yml` and, optionally, `screenshots.yml`. Don't add
  steps or other jobs to the callers. Use the shared workflow's inputs, or
  change the shared workflow so every app gets the improvement.
- The App Store Connect API key and Team ID are organization secrets
  (`ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `APPLE_TEAM_ID`), passed with
  `secrets: inherit`. Never write them, or a `.p8` file, into the repo.
- A workflow only this repo needs (a server deploy, a data sync) starts with
  `# Repo-specific: <why>`. Everything else is a shared caller.
- TestFlight archives are signed ad hoc and signed for the App Store at
  upload, so no Apple Development certificate is made. Don't switch a repo
  to `archive-signing: automatic` without a reason.
- The apps target the newest major OS (27) only, unless this repo's notes
  above say why it supports older ones. Changing the minimum means changing
  `project.yml`, the README's badge and Requirements, and a CHANGELOG entry
  together.

### Before saying work is done

Generate the project and build every target the way CI does:

```
xcodegen
xcodebuild build-for-testing -project <App>.xcodeproj -scheme <App> \
  -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO
```

Also run the unit tests when the repo has them, build each other platform in
`build.yml`, and run the standards check:
`python <path to BisMan-Catholic/.github>/scripts/check_repo.py .`.
Without a Mac, say what couldn't be built.

### Code and docs

- Change `project.yml`, never a generated `.xcodeproj`, `Info.plist` or
  entitlements file. `DEVELOPMENT_TEAM` stays `YOUR_TEAM_ID` in git.
- Bundle IDs, App Group and iCloud container IDs, CloudKit record types and
  fields, App Intent identifiers and widget kinds never change after a
  release. Data model changes are migrations; when the CloudKit schema
  changes, say so in the CHANGELOG and remind Donavan to deploy it to
  Production before the TestFlight build is tested.
- Keep the privacy promise: no analytics, ads, tracking or third-party SDKs,
  and no data leaves the user's devices and iCloud except what they choose to
  share. When what the app accesses changes, update `PRIVACY.md` and
  `PrivacyInfo.xcprivacy` in the same commit.
- Never put personal details in the repo (README, CHANGELOG, code, tests,
  screenshots, demo data): no names, email addresses, Team IDs, account or
  device identifiers, or real health or financial data. Use placeholders.
- `README.md` is user documentation with the standard header (icon, name,
  promise, badges) and sections Features, Getting started, Privacy,
  Requirements, Support, Development, License. Use plain language and the
  names the app's UI uses.
<!-- END BisMan-Catholic shared rules -->
