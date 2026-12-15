# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot and others) working in this repository.

This is the public binary-distribution repo for the Tenjin Android SDK. It holds no SDK source: `release/tenjin.aar` and `release/tenjin.jar` are built elsewhere by Tenjin's release process and committed here. Customers get the SDK from Maven Central (`com.tenjin:android-sdk:VERSION`) or download it manually from this repo's GitHub Releases. `README.md` is the customer-facing integration guide. There is no Gradle project and no `.github/workflows/`.

## Commands

There is nothing to build or test here. Inspect the shipped artifact in a scratch directory instead:

- Unpack the AAR: `mkdir -p /tmp/tenjin-aar && unzip -o -q -d /tmp/tenjin-aar release/tenjin.aar`. It contains `classes.jar`, `AndroidManifest.xml`, the consumer rules `proguard.txt` and `assets/`.
- Public API that README samples must match: `javap -cp /tmp/tenjin-aar/classes.jar -public com.tenjin.android.TenjinSDK`. Other public classes are found with `unzip -l /tmp/tenjin-aar/classes.jar`, e.g. `com.tenjin.android.userprofile.UserProfileData`. The classes are R8-obfuscated: single-letter members (`G`, `a`, ...) are internal, so never document them.
- Minimum SDK: `unzip -p release/tenjin.aar AndroidManifest.xml | grep minSdk`.
- Consumer R8/ProGuard rules bundled in the AAR: `unzip -p release/tenjin.aar proguard.txt`.
- The two changelogs must match: `diff RELEASE_NOTES.md CHANGELOG.md` should print nothing.
- Which artifact copy a release touched: `git log --oneline --name-only -- release/tenjin.aar tenjin.aar`.

## Where things live

- `release/tenjin.aar` and `release/tenjin.jar`: the artifacts that release commits update. Never hand-edit or replace them.
- Root `tenjin.aar` and `tenjin.jar`: older copies that recent release commits no longer update (check with the `git log` command above). Don't sync them from `release/` by hand; which copy is published is a release-process decision.
- `msa-oaid/`: the third-party MSA OAID library (`oaid_sdk_*.aar`) and its `supplierconfig.json`, redistributed for customers on non-Google-Play stores. Tenjin does not build them. The README "MSA OAID" section links to them and uses them by exact file name, so renaming either means updating the README links and its `implementation files(...)` sample.
- `RELEASE_NOTES.md` and `CHANGELOG.md`: identical copies of the version history, newest first. Release commits update both together.
- `SUBSCRIPTIONS_TRACKING.md`: customer guide linked from the README "Subscription Tracking" section.

## Architecture

- Distribution channels:
  - **Maven Central:** published by Tenjin's release process, not from this repo. Nothing here affects the published artifact.
  - **GitHub Releases** of this repo: manual download. The README "Android Studio" steps tell customers to put `tenjin.aar` or `tenjin.jar` in `app/libs` and add `implementation files('libs/tenjin.aar')`.
- The AAR is the only artifact that carries the consumer R8 rules (`proguard.txt`, applied automatically) and the bundled `assets/`. The JAR is the AAR's `classes.jar`: no assets, manifest or consumer rules.
- The README "Proguard Settings" section lists manual rules for customers. When editing it, keep it consistent with the rules bundled in the AAR rather than contradicting them.
- Public entry point: `com.tenjin.android.TenjinSDK`, obtained through `TenjinSDK.getInstance(context, "<SDK_KEY>")`. Callbacks and helper classes live under `com.tenjin.android.*`. Confirm exact signatures with `javap` (see Commands) before documenting anything.

## Adding or changing a public API method

API changes are not made here: the SDK is built elsewhere and arrives as new artifacts in a release commit. What is legitimately edited here: `README.md`, `SUBSCRIPTIONS_TRACKING.md`, the two PR templates and `msa-oaid/` (only with matching README updates). To document an API that already shipped:

1. Confirm the exact signature with `javap` against `release/tenjin.aar`'s `classes.jar`. Only document named public members.
2. Add or modify the README section with an explicit `<a id="..."></a>` anchor. Add a Table of contents entry using a numbered reference link, and add the matching `[N]: #anchor` definition at the bottom of the README, using the number after the highest one in use.
3. Write samples in Java, matching the existing ```` ```java ```` blocks, and use `<SDK_KEY>` placeholders, never real keys.
4. If the change touches subscriptions, update `SUBSCRIPTIONS_TRACKING.md` as well.
5. Cross-platform features are documented in `tenjin/tenjin-ios-sdk`'s README in parallel (see the paired "document App-Open Deeplink capture API" commits), so mirror the change there when it applies. The LLM guide linked in the README ("Integrate with an AI assistant") may also need the same change.

## Conventions

- README style: H1/H2 per feature area, HTML anchors, numbered reference-style links, GitHub `> [!NOTE]`/`> [!WARNING]` callouts.
- Dashboard links use `tenjin.com` (`chore: replace tenjin.io with tenjin.com`). Don't reintroduce `tenjin.io`.
- Keep the install coordinate as `com.tenjin:android-sdk:VERSION`; feature notes state a minimum version instead (`Requires Tenjin Android SDK 1.22.0+`).

## Gotchas

- **Nothing runs on merge.** There are no workflows, so tags, GitHub Releases and Maven Central publication all happen outside this repo. A PR here can't release anything, and it can't fix a release either.
- **Changelogs are generated.** Don't hand-edit entries in `RELEASE_NOTES.md` or `CHANGELOG.md` (maintainers may correct an entry on an open release PR before it merges). Each release regenerates both files wholesale, so a fix made here is lost; report changelog errors to Tenjin instead.
- **Obfuscated names in `javap` output are not API.** Customers must not depend on them, so docs and samples must not either.
- **`msa-oaid/supplierconfig.json` is copied verbatim by customers into their `assets/`.** Treat its contents as third-party configuration and don't reformat it. The AAR bundles its own identical `assets/supplierconfig.json`; editing `msa-oaid/` doesn't change it.
- **There are two PR templates.** `.github/pull_request_template.md` and the root `pull_request_template.md` already differ (headings, an extra release checklist item); mirror content changes in both.

## Testing and verification

- There is no CI.
- Docs PRs: check that anchors and reference links resolve in the GitHub preview and that every method in a sample appears in `javap -public` output for `release/tenjin.aar`.
- Real SDK behaviour can only be verified in an Android app on a device or emulator, using the dashboard tools in the README "Testing" section.

## Releases and versioning

- Each release arrives as a PR from `update-artifacts-X.Y.Z` (squash-merged as `chore: update artifacts and changelog for version X.Y.Z (#N)`). The tag and GitHub Release are created on that branch before the merge, so `master` can lag the latest release: check `git ls-remote --tags origin` and inspect the tag's or release's AAR, not `master`'s, for the newest API. It updates `release/tenjin.aar`, `release/tenjin.jar`, `RELEASE_NOTES.md` and `CHANGELOG.md` together.
- Git tags are the bare version (`X.Y.Z`); tags up to `v1.12.13` used a `v` prefix.
- No file in the repo carries the SDK version besides the changelogs. Never hand-edit artifacts, changelog entries or tags.

## Commits and pull requests

- Use Conventional Commits with an imperative, lower-case summary (e.g. `docs: clarify AppSetID requires play-services-appset`, `chore: ...`). Squash merges append `(#N)`.
- Maintainers sometimes append a ticket reference in brackets. It is optional for external contributors.
- No commitlint or git hooks are configured.
- Fill in `.github/pull_request_template.md`: "Proposed Changes" and "Testing Steps".
