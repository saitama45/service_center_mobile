# CLAUDE.md — Project Map

Concise knowledge map for this repository. **Read this file first in every session.**
Details live in `docs/knowledge/*.md` — open only the note relevant to the task.

## Session rules (permanent)

1. At the start of every new session, read this file and Claude auto memory **first**.
2. Do **not** start a task by broadly or recursively scanning the whole repository.
3. Use this map to locate the relevant subsystem, then read only the files that task needs.
4. Explore more broadly **only** when docs are missing, stale, or contradicted by source.
5. **Source code is authoritative** when it conflicts with documentation.
6. After a verified architectural or workflow change, update this file and the affected
   note in `docs/knowledge/`.
7. Save reusable discoveries, conventions, debugging insights, and architectural knowledge
   to auto memory.
8. Do **not** save temporary progress, speculative conclusions, or task status as memory.
9. Keep this file concise to minimise startup tokens; put depth in `docs/knowledge/`.
10. Before ending a significant task, check whether docs or memory went stale and update them.

## Database safety (hard rules)

- `daviddb` is a **protected** local developer database. Never run destructive operations
  against it: no `DROP`, `TRUNCATE`, delete-all, `migrate:fresh|refresh|reset`, `db:wipe`,
  destructive seeders, or restore-with-replace.
- Laravel/Pest/PHPUnit suites must run against an **isolated** database — SQLite `:memory:`
  or a name ending in `_test` / `_testing`. Never infer safety from `APP_ENV=testing`.
- **Verify the active connection** before any migration, seeder, suite run, or DB-modifying
  command. If isolation cannot be proven, stop and report the unsafe connection.
- Restoring, dropping, truncating, or bulk-deleting is executed by the user manually.
- This repo has no Laravel/MySQL component; its store is on-device SQLite (see below).
  One local destructive path still exists and needs explicit approval:
  `SeedRunner._runReset()` (wipes + reseeds). `LoyaltyDao.resetMemberActivity()` and the
  "Reset my stamp activity" row on Profile were **deleted 2026-09-05** — a member's history
  is not disposable, so no in-app path clears it any more.

## What this is

Flutter (Dart) **offline-first mobile app** — a coffee-shop style **stamp-card loyalty
program**. Members collect stamps per campaign, redeem rewards when a card fills, and view a
transaction ledger. The app's earlier life as a DPWH bridge/DTR application left RBAC
tables, DAOs and seeds behind (roles, modules, permissions, matrix, audit log). They are
**data only**: the admin console screens, side drawer, admin routes and the seeded `admin`
login were removed on 2026-09-28 (App Store Guideline 2.3.1, hidden features). Don't add a
staff/admin screen back to this member app.

Features: static signed member QR staff scan on ghelpdesk to award a real stamp; campaign
catalogue + real progress synced down; card redemption + cycle restart; ledger with
earned/redeemed/balance; remote-first login with offline fallback; OTP + biometric post-login
steps; in-app account deletion; Profile → Suggestion Box (`POST /api/loyalty/suggestions`,
online only, staff read it on ghelpdesk `/stamps` → Suggestions). Portrait only; the iOS
build is iPhone-only.

Naming carries history: pubspec `name: cbtl` (imports are `package:cbtl/...`; it was `bms`
until the CBTL rebrand), shared widgets are prefixed `Cbtl*`, the folder is `loyalty_campaign`.
All three refer to this one app, whose display name is "CBTL".

## Brand: Option D, the April 2026 brand book

The UI follows CBTL's April 2026 brand book (`design/docs/`, gitignored), chosen by stakeholders
on 2026-11-06 from four proposals in `design/` ("Option D: Craft"; `design/screens/option-d/`
is the approved reference). Tokens: `AppColors` (book names: roastedBlack, creamyWhite,
californiaCream, goldenCaramel, toastedCaramel, purplePop, purpleStraw; old `espresso`/`amber`/
`latte` names are aliases), `AppTextStyles`, `AppDimensions`; theme in `lib/app_theme.dart`.
Rules the code must keep:
- **CBTL Herb Display has no lowercase.** Anything in `displayLarge/Medium`, `h1`, `h2`,
  `appBarTitle`, `statValue` goes through `AppTextStyles.caps()`, or Android falls back to
  another font mid-word.
- **Caramel is never text or icons on cream** (1.8:1). Purple is an accent, never a page
  background: `purpleStraw` for a band that carries text and for every primary button
  (`CbtlButton.primary` + the `ElevatedButton` theme; marketing asked for more purple on the
  buttons, 2026-12-01), `purplePop` only for the Purple Aura and squiggle.
  **One `PurpleAura` per screen**, key moments only (a full card).
- Flat: no gradients, no card shadows; cards are outlined with `AppColors.line`.
- The logo, bean-and-leaf, squiggle and burst are traces of the book's rasters, generated into
  `lib/core/brand/brand_art.dart` by `design/src/export-brand-art-dart.cjs`. Swap in the
  official vectors when the brand team supplies them. The motif is never rotated.
- **The brand fonts are licensed and kept out of git** (`assets/fonts/brand/`, gitignored;
  this repo is public). Locally they come from `design/docs/Fonts`. Git holds only
  `assets/fonts/brand-fonts.zip.gpg` (AES-256); CI decrypts it with the
  `BRAND_FONTS_PASSPHRASE` secret and the release job fails without it. If the fonts change,
  re-encrypt with the same passphrase (`gpg --symmetric --cipher-algo AES256`).

## Store review (App Store / Play)

Account deletion is initiated **in the app** — App Store Review Guideline 5.1.1(v) — from
Profile → Delete Account. The row opens a **two-stage** confirmation
([delete_account_dialog.dart](lib/presentation/screens/profile/delete_account_dialog.dart),
`DeleteAccountStage.confirm` → `.password`): the first stage explains the cost and can only
advance or cancel, the second re-authenticates. A single tap can never delete anything, and
the row no longer opens the web page immediately. Guarded by
`test/unit/delete_account_dialog_test.dart`. From there: `AuthNotifier.deleteAccount` →
[delete_account_usecase.dart](lib/domain/usecases/auth/delete_account_usecase.dart) →
`DELETE /api/account`. The server files the support ticket that records the closure, archives
the account and revokes every token, then answers with that ticket key — which the dialog pops
and Profile shows in the confirmation, because it is the only handle the member has left if the
deletion was not theirs. Only after the server confirms does the use case wipe local state,
including the **local `users` row** (otherwise `LoginUseCase`'s offline bcrypt fallback would
still let a closed account sign in) and the member's stamp cards and ledger via
`LoyaltyDao.purgeMemberData`. That purge is NOT the deliberately removed "Reset my stamp
activity" — it only ever runs on account closure.

**A closed account's email cannot sign up again** until ghelpdesk's retention purge removes
it (2026-09-28, `RegisterController::closedAccountExists()`; self-deleted, staff-closed, and
archived walk-in customers alike). Only the `APP_REVIEW_EMAIL` demo accounts are exempt, so the
App Store Connect review notes must steer reviewers to them. The register screen shows the
server's 422 message verbatim, so there is no app-side logic for it.

`/account-deletion` on the web is still linked from the dialog as the policy text, and is still
the route for someone who has lost access to the app — but it is a different request: it emails
a code and leaves the account open for the support desk to archive, whereas the app, having just
re-authenticated, closes it there and then.

**Store-review accounts skip the OTP screen entirely** (1.0.6, 2026-11-25). Google Play
rejected the app ("Multi-factor authentication blocks access") because the reviewer stopped at
"We sent a 6-digit code", even though the server gave that account a fixed code: Google wants
the review login to *bypass* OTP, not to need a code. ghelpdesk's `/api/login` and
`/api/register` now return `otp_required: false` for accounts in `APP_REVIEW_EMAIL`
(`AuthController::otpRequiredFor`), and the app goes straight to the biometric offer
(`LoginSuccess.otpRequired` → `beginVerification(otpRequired:)`). Only a JSON `false` skips;
a missing flag keeps the step. Builds before 1.0.6 ignore the flag and still get the fixed
`APP_REVIEW_OTP`. Guarded by `test/unit/review_account_sign_in_test.dart` and ghelpdesk's
`tests/Feature/Api/AuthControllerTest.php`. Never put a real member's address in that list.
`APP_REVIEW_EMAIL` takes a comma-separated list (ghelpdesk `App\Support\AppReviewAccounts`):
the review notes name **two** accounts, one pre-loaded with stamps that must not be deleted and
one for the reviewer's deletion test. A reviewer cannot earn stamps (only counter staff can),
so the kept account is the only way they see cards, redemption and history.

Login asks for **Email**, not "Username" — `/api/login` accepts nothing else.

## Entry points

- `lib/main.dart` — binding, orientation/status bar, constructs `AppDatabase`, overrides
  `appDatabaseProvider`, runs `ProviderScope(child: BmsApp())`.
- `lib/app.dart` — `MaterialApp.router`; the theme is `buildAppTheme()` in `lib/app_theme.dart`.
- `lib/routing/app_router.dart` — GoRouter, redirect guards, `StatefulShellRoute` (4 tabs).
- `lib/presentation/screens/splash/splash_screen.dart` — runs seeds, checks session, routes.

## Directory responsibilities

| Path | Responsibility |
|---|---|
| `lib/core/constants/` | Colors, dimensions, text styles, strings, `ModuleCodes`, `PermissionCodes` |
| `lib/core/brand/` | Brand book art + motion: `BrandLogo`, `BrandMark`, `PurpleAura`, transitions |
| `lib/core/widgets/` | Shared UI (`Cbtl*`, `PermissionGate` (currently unused), dialogs) |
| `lib/core/utils/` | `TokenUtil` (SHA-256), `BcryptUtil`, date/device/watermark helpers |
| `lib/core/sync/` | `SyncManager` — offline push queue |
| `lib/data/datasources/remote/` | `ApiClient` (HTTP), `SupabaseSyncDatasource` (stub) |
| `lib/database/tables/` | Drift table definitions (rbac / sync / loyalty) |
| `lib/database/daos/` | All SQL access, one DAO per concern |
| `lib/database/seeds/` | First-run seed data + `SeedRunner` |
| `lib/domain/entities/` | `UserEntity`, `RoleEntity`, `PermissionCache`, `AuditLogEntity` |
| `lib/domain/usecases/` | Auth (login/logout/session/password) + permission resolution |
| `lib/presentation/providers/` | Riverpod state — auth, auth-flow, permissions, loyalty |
| `lib/presentation/screens/` | One folder per screen |
| `supabase/migrations/` | Postgres mirror of the RBAC schema (**not wired up**) |
| `test/unit/` | Drift in-memory DAO checks + util checks |

## Key components (exact paths)

- Local DB: [lib/database/app_database.dart](lib/database/app_database.dart) — `schemaVersion 10`
- Loyalty engine: [lib/database/daos/loyalty_dao.dart](lib/database/daos/loyalty_dao.dart)
  (`earnStamp`, `redeemReward`, `getCampaignProgress`, `getLedgerTotals`)
- Permission resolution: [permission_matrix_dao.dart:90](lib/database/daos/permission_matrix_dao.dart#L90) → [resolve_permission_usecase.dart](lib/domain/usecases/permission/resolve_permission_usecase.dart) → [permission_cache.dart](lib/domain/entities/permission_cache.dart)
- Login: [lib/domain/usecases/auth/login_usecase.dart](lib/domain/usecases/auth/login_usecase.dart) (remote-first + offline fallback)
- Session check: [lib/domain/usecases/auth/check_session_usecase.dart](lib/domain/usecases/auth/check_session_usecase.dart)
- Auth state: [lib/presentation/providers/auth_provider.dart](lib/presentation/providers/auth_provider.dart)
- OTP / biometric steps: [lib/presentation/providers/auth_flow_provider.dart](lib/presentation/providers/auth_flow_provider.dart)
- TOTP primitives: [lib/core/utils/totp_util.dart](lib/core/utils/totp_util.dart) (RFC 6238, own impl)
- OTP server contract: [lib/data/datasources/remote/otp_remote_datasource.dart](lib/data/datasources/remote/otp_remote_datasource.dart)
- Authenticator secret storage: [lib/data/datasources/local/totp_secret_store.dart](lib/data/datasources/local/totp_secret_store.dart) (secure storage, keyed by user id)
- Loyalty state + member QR (`memberQrProvider`): [lib/presentation/providers/loyalty_provider.dart](lib/presentation/providers/loyalty_provider.dart)
- Singletons (db, secure storage, api, sync, connectivity): [lib/presentation/providers/app_providers.dart](lib/presentation/providers/app_providers.dart)
- Seeding: [lib/database/seeds/seed_runner.dart](lib/database/seeds/seed_runner.dart)
- HTTP: [lib/data/datasources/remote/api_client.dart](lib/data/datasources/remote/api_client.dart)

## Database (summary → `docs/knowledge/Database.md`)

On-device SQLite via **Drift**, file `app_database.sqlite` in the app documents directory.
Tables: `roles`, `permissions`, `modules`, `users`, `role_module_permissions`, `sessions`,
`audit_logs`, `sync_log`, `app_settings`, `products`, `campaigns`, `stamp_cards`,
`loyalty_transactions`. All PKs are client-generated UUID **text**; datetimes stored **as
text** (`build.yaml`). Generated `*.g.dart` is committed — regenerate after schema edits.

## Auth & authorization (summary → `docs/knowledge/Authentication.md`)

Login POSTs `/api/login` to the remote API; on network failure it falls back to a local bcrypt
check (14-day cached-session limit, 5 attempts → 30-min lockout). The raw token lives only in
`flutter_secure_storage`; only `SHA-256(token)` is stored in `sessions`. After the password
step: OTP screen → biometric screen → `PostLoginStep.done`; the router blocks the app until
done. Then `BetaNoticeGate` (wrapping the tab shell, `screens/beta_notice/beta_notice.dart`)
runs the closed-beta confidentiality notice, then "What's new". **The notice is OFF since 1.0.7**
(2026-11-25, the first Play Production release, public in PH): `BetaNotice.enabled` defaults to
false, and only a `--dart-define=BETA_NOTICE=true` build shows it, on Android alone (App Store
Guideline 2.2 rejects apps that call themselves betas). It is off in the code, not per track,
because Play promotes the same bundle between tracks. When on: "I accept" ticked → Continue,
"Sign out" declines, acceptance per device in `app_settings` `beta_notice_v1:<userId>`. The legacy RBAC (`role_module_permissions`, role × module × permission, resolved into a
`PermissionCache`) still exists as data, but no route or member screen reads it since the admin
console was removed (2026-09-28). **No row = denied.**

## Commands

Flutter lives at `D:/flutter/bin/` on this machine.

```
"D:/flutter/bin/flutter.bat" pub get
"D:/flutter/bin/dart.bat" run build_runner build --delete-conflicting-outputs   # after DB edits (~50s); see codegen pitfall
"D:/flutter/bin/flutter.bat" analyze          # lint: flutter_lints + analysis_options.yaml rules
"D:/flutter/bin/flutter.bat" run              # debug on attached device/emulator
"D:/flutter/bin/flutter.bat" build apk        # release build
./start_emulator.ps1                          # launches Pixel_6_API_35
```

The suite in `test/` runs with `flutter.bat` + the `test` subcommand; it uses only
`NativeDatabase.memory()`, never a developer database.

**Play releases are CI** (`.github/workflows/play-release.yml`, added 2026-10-19): bump
`version:` in `pubspec.yaml` (the `+N` is the Play version code and must exceed every code Play
has seen), edit `distribution/whatsnew/whatsnew-en-US` (≤500 chars; it is also the in-app "What's
new" popup, iOS included, so it must never call the app a beta — Guideline 2.2), commit, then
push a tag equal to the version name (`v1.0.3`). The job restores the brand fonts, tests, signs from repository secrets,
and uploads to Closed testing (Alpha); "Run workflow" can target internal/production. It builds
with no `--dart-define`, so it always targets production. **Play rejects the
`changesNotSentForReview` flag either way, depending on the app's state**: with other changes
pending or after a rejection it requires it (v1.0.6 failed without it), and with nothing pending
it forbids it (v1.0.8 failed with it). So the job uploads without the flag (sent for review
automatically) and, only if Play refuses, retries with it; then finish in Play Console →
Publishing overview → "Send changes for review". A refused edit is never committed, so the
retry reuses the same version code. A tagged build only
lands on Alpha, so when Production is pending, swap the new build into that release yourself.

## Known pitfalls (details → `docs/knowledge/Decisions.md`)

- **No on-device login may be seeded.** `SeedRunner` used to create `admin` / a fixed
  password; with the phone offline it signed in through `LoginUseCase`'s bcrypt fallback, the
  OTP step is skipped offline without an authenticator, and it reached the admin console. The
  **v8 migration** deletes that row (`AppDatabase.legacySeededAdminId`) and its sessions;
  `test/unit/seeded_admin_removal_test.dart` guards both the migration and the empty seed.
- **Bumping `arch_reset_v7` in `SeedRunner` wipes the on-device database** on next launch.
  The current expected value is `'13'`.
- **Remote login stores the role *name* in `users.role_id`** (e.g. `"user"`), which matches no
  `roles.id`, so permission resolution returns an empty cache for server-authenticated users.
  Nothing in the member UI reads permissions any more, so this is inert.
- **OTP is now a real two-channel second factor** (email server-issued online, TOTP
  authenticator app offline) — see `docs/knowledge/Authentication.md`. The email channel's
  server routes (`POST /api/otp/send|verify`) **are live on production** (verified
  2026-09-10: both answer 401, not 404), so every online sign-in now emails a 5-minute
  code. `OtpPolicy.allowSkipWhenServerHasNoOtp` (in `auth_flow_provider.dart`) only skips on
  404/501, so it no longer fires in practice; flipping it to `false` is still pending the
  user's go-ahead. Store reviewers cannot receive that email, so review accounts skip the
  step (see "Store review" above).
- **Forgot Password is in-app** (added 2026-09-24, `ForgotPasswordScreen`, public route
  `/forgot-password`) — email → emailed 6-digit code → new password, via ghelpdesk's
  public `POST /api/password/forgot|verify|reset` (`PasswordResetOtpController`). Reset
  codes share `otp_codes` with the login OTP but carry `purpose = password_reset`, so
  neither flow retires the other's code. `/forgot` answers an unknown email exactly like a
  real one (no account enumeration); a reset revokes every Sanctum token. **Needs the
  ghelpdesk migration + routes deployed** — until then production answers 404.
- **`SyncManager` pulls the campaign catalogue AND real stamp progress** (`GET /api/campaigns`,
  `GET /api/loyalty/my-cards` — mirrors ghelpdesk's `stamp_programs`/`stamp_cards`, see
  `docs/knowledge/Integrations.md`), but **upload is still a deliberate no-op**; the
  loyalty-transaction endpoint doesn't exist server-side yet — it only counts pending rows.
  `SupabaseSyncDatasource` is an unused stub.
- **Earning a stamp is now server-authoritative, not an on-device simulation.** The old
  rotating `ScanToken` + "Simulate POS scan" button on the earn screen are gone (deleted
  2026-08-25) — a member's QR is now a static, signed code (`GET /api/loyalty/qr-card`,
  `memberQrProvider`) that ghelpdesk staff actually scan and act on (Stamps module "Scan
  Customer" flow), and `SyncManager._pullProgress` pulls the real count back down. The local
  `earnStamp`/`ScanToken` DAO machinery still exists (and is still unit-tested) but has no UI
  caller left — do not wire a new screen back into it without first checking whether the real
  server flow already covers the need.
- **Redeeming is server-authoritative too, and works the same way** (added 2026-09-04).
  "Redeem Now" no longer redeems on-device; it shows a signed, per-card code
  (`LoyaltyRedeemQrService`, `LRDM1:{stamp_card_id}:{sig}`) that staff scan on the Stamps
  module's **"Scan Redeem QR"** button — `StampController::resolveRedeemScan` verifies it and
  opens the existing Redeem Reward modal for that exact card. It stops at the modal on
  purpose: a redemption deducts specific coded inventory units, which only the person at the
  counter can pick. The code is issued with the ordinary `my-cards` progress pull and cached
  on the local card row, so it displays offline exactly like the member QR. Replay is
  prevented by the card, not the code — a scanned card whose status has left `completed` is
  refused. The sheet closes on a **positive** signal only: it follows the one card row it was
  opened for through `campaignCardsProvider` (which keeps redeemed cards) and waits for
  `redeemed_at`. Never infer it from the card vanishing out of `campaignProgressProvider` — a
  provider being *refreshed* looks identical through `maybeWhen(data:)` while still reporting
  `hasValue`, and the sync fired on open triggers exactly that, which made the sheet
  congratulate the member a second after it opened. `LoyaltyDao.redeemReward` still exists and is still unit-tested, but like
  `earnStamp` it now has **no UI caller**.
- **Pre-v6 devices carried phantom redemptions in the ledger** (repaired 2026-09-04). The
  retired on-device "Redeem Now" wrote a local `redeem` row with no server event behind it, so
  once ghelpdesk's real redemption synced down a member saw the same claim twice (real "OREO
  TUMBLER" `SR-4` **and** local "CBTL Campaign (Free Reward)" `TXN-…`) and History
  double-counted it. The **v6 migration deletes never-synced `redeem` rows** — after v5 no
  legitimate one can exist. Earn rows are deliberately left alone: a pending earn may be the
  only record of a stamp, whereas a phantom redeem always has a server twin. Seeds create no
  ledger rows at all, so any `TXN-` row came from the retired local paths. **v7** finishes the
  job on the card side: it deletes closed cards with no `remote_card_id` that were never
  synced and that no ledger row references — the retired path opened a replacement card too,
  which showed up as a second "claimed" card in Rewards for a campaign ghelpdesk redeemed
  once. Open cards with no `remote_card_id` are left alone (the server just hasn't caught up).
- **A server-side redemption now closes the local card** (fixed 2026-09-04). `_pullProgress`
  used to flatten `redeemed` into `completed`, so a reward staff had already handed over kept
  showing "Redeem Now" in the app. Local cards are now keyed on ghelpdesk's own
  `stamp_cards.id` (`stampCards.remoteCardId`, schema v5) rather than the campaign code —
  after a redemption a member legitimately has two cards for one program, and code-keying let
  them overwrite each other. Rows predating the column are adopted once, by matching the
  still-open local card.
- **Every QR must also show its exact code as text** (`BmsManualCode`,
  `lib/core/widgets/bms_manual_code.dart`). Scanners fail — cracked screens, low
  brightness, backlit displays — and every staff-side scan field in ghelpdesk is an
  ordinary text input, so a cashier can key the same string and hit the identical
  server-side verification. Applies to any new barcode/QR work, on both sides. Two rules
  with it: never truncate a code, and **never name "ghelpdesk" in member-facing copy** —
  to a member it is just "the cashier".
- **The member QR works fully offline once fetched.** It's static (not rotating) specifically so
  a cached copy is exactly as valid as a fresh one — `MemberQrCache` (secure storage, keyed by
  user id) is what makes it survive with zero connectivity. It's proactively fetched right after
  every login/registration and app resume (`prefetchMemberQr`), not only when the member happens
  to open "My Member Code" while online — a member who's never been online even once (e.g.
  account created through someone else's device) still won't have anything to show; that's an
  inherent limit of a server-signed code, not a bug to chase here.
- **Self-registration is real** (`POST /api/register`) — creates a linked ghelpdesk `customers`
  + roleless `users` row, then behaves exactly like a fresh login (same OTP/biometric steps).
  **A 200/201 means the account already exists**: never report anything that fails after that
  as a connection error, or the member retries into "the email has already been taken".
- Stamp replay protection is the **unique index on `loyalty_transactions.scan_token`**, not the
  friendly pre-check inside `earnStamp`.
- `package:cbtl/...` is the import prefix everywhere, including in `test/`.
- **Every new store release is a forced update, on Android and iOS** (2026-11-09, replaced the
  dismissible in-app prompt). `AppUpdateChecker.findUpdate` runs on launch (the splash waits up
  to 4s) and on every resume; while `forceUpdateProvider` holds a store URL the router keeps
  every route on `ForceUpdateScreen`, whose only action opens that store's app. A check that
  fails opens the app (the member QR must work offline). **Android** asks Play, which answers
  per install and per track; the listing URL is the same for closed testing and production, so
  there is nothing to switch at launch, and halting a rollout unblocks members. It works only on
  Play-installed builds — debug and sideloaded runs throw inside Play and are skipped, so test
  it through Internal testing / internal app sharing, never `flutter run`. **iOS** compares the
  installed version with Apple's public lookup (`itunes.apple.com/lookup`, `country=ph`, so the
  app must be sold in the PH storefront). Only a strictly newer store version blocks, so
  TestFlight and App Review builds pass, and the lookup is empty until the app is public. It
  sees only the version name, so **an iOS release must bump `x.y.z`, not just `+N`**.
- **"What's new" popup after an update** (2026-11-09, `screens/whats_new/whats_new.dart`). Once
  per release per device, on first reaching the signed-in shell, after the beta notice
  (`BetaNoticeGate` runs both so they never stack). The text is the bundled
  `distribution/whatsnew/whatsnew-en-US`, so a release's notes are written once. A fresh install
  is recognised before seeding (no `arch_reset_v7` yet) and marked as already told.
- **`flutter build appbundle` ends with "failed to strip debug symbols"** on this machine —
  a false alarm: `cmdline-tools/latest` has no `bin/apkanalyzer`. The AAB is written,
  signed and stripped; confirm with `unzip -l … | grep .sym`.
- **`insertOnConflictUpdate` resolves on the primary key, not a table's business unique key.**
  Every Drift table here has a client-generated UUID `id`, which never collides — an upsert
  meant to key on something else (e.g. `campaigns.code`) needs the explicit form:
  `insert(companion, onConflict: DoUpdate((_) => companion, target: [table.column]))`. Found in
  `SyncManager`; `SeedRunner` has the identical latent bug, dormant only because seeding runs
  once against an empty table. It also bit `users`, whose ids come from the **server**: a
  member whose account was deleted in ghelpdesk and re-registered got a new id, and the insert
  hit `UNIQUE (username)` — fixed in `UserDao.upsertUserForLogin` (re-key the existing row),
  covered by `test/unit/user_dao_test.dart` and `test/unit/register_usecase_test.dart`.
- **A rebuilt debug APK can silently ignore a changed `--dart-define`.** If `API_BASE_URL`
  seems stuck on the production default after a rebuild, `flutter clean && flutter pub get`
  before rebuilding — don't trust a kernel-blob string-presence check to prove which value
  actually resolved (debug/JIT builds keep both branches' literals in the pool regardless).
- **Holiday slots + a per-member card cap** (schema v9, 2026-10-23). A program can reserve its
  first `holiday_stamps` slots as Holiday slots and cap cards per member
  (`max_cards_per_customer`). A Holiday stamp overflows to the member's NEXT card once a
  card's Holiday slots are full, so one member can hold several open cards for one campaign.
  Home stacks all of them for the selected campaign (`homeCampaignCardsProvider` →
  `LoyaltyDao.getOpenCardsForCampaign`), labelled "Card N of M"; `getCampaignProgress` still
  returns ONE entry per campaign (picker, stats, scan). Every new API field is optional — an
  older server reads as a plain card. Contract in `docs/knowledge/Integrations.md`.
- **Stamp corrections** (schema v10, 2026-10-23). A cashier's "Deduct Stamps" (LINK portal)
  lowers the card on the next sync and arrives in History as an `earn` with NEGATIVE points,
  "Stamp correction", with the cashier's reason in `loyalty_transactions.note`. The ledger
  row treats `earn && points < 0` as a correction (−N, red, "Reason: …"); totals stay net.
- **Codegen is pinned on purpose: `drift`/`drift_dev` 2.31.x + `analyzer` <10** (fixed
  2026-10-23 after Flutter 3.47 broke analyzer 7.6). Drift is the only generator in use, so
  riverpod_generator/freezed/json_serializable/mockito were removed. Two traps: drift ≥2.32
  needs sqlite3 3.x (retires `sqlite3_flutter_libs` — a native-packaging change), and drift_dev
  2.31 under analyzer 10 **silently drops every `references(...)` foreign key** (warning: "should
  be a simple class name"). After regenerating, `grep -c REFERENCES lib/database/app_database.g.dart`
  must still say 17. Details in `docs/knowledge/Database.md`.

## Knowledge notes

- [docs/knowledge/Architecture.md](docs/knowledge/Architecture.md) — layers, state, navigation
- [docs/knowledge/Data-Flows.md](docs/knowledge/Data-Flows.md) — startup, login, earn, redeem, sync
- [docs/knowledge/Database.md](docs/knowledge/Database.md) — schema, migrations, seeding, safety
- [docs/knowledge/Authentication.md](docs/knowledge/Authentication.md) — sessions, OTP, biometrics, RBAC
- [docs/knowledge/Integrations.md](docs/knowledge/Integrations.md) — API, Supabase, device plugins
- [docs/knowledge/Decisions.md](docs/knowledge/Decisions.md) — architectural decisions + pitfalls
