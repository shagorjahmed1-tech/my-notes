# My Notes — v1.0

The owner's private notes app: fully offline, local-only storage,
no account, no ads, no premium, no limits. Built with the same
no-Gradle pipeline as his other apps (aapt2 → javac → d8 →
zipalign → apksigner, framework classes only, zero external
dependencies).

- **Package:** `com.shagor.mynotes`
- **Version:** 1.0 (versionCode 1), minSdk 26, targetSdk 34
- **APK:** `my-notes-v1.0.apk` (74,205 bytes)
- **Signing:** this project's own keystore (`debug.keystore`,
  alias `androiddebugkey`) — SHA-256
  `637cc5b08ad2d44fbf466a7cff8b4c48bd48187f440d1ce235e9a6fba6605eb3`

## Features

- **Text notes** — title + body; auto-save on a short debounce
  while typing and again on pause/back, so nothing is lost by
  closing the app mid-note. A brand-new note left completely
  empty is discarded; anything with content is kept.
- **Checklist notes** — checkbox items with add / remove /
  reorder (up–down buttons); ticking an item sinks it below the
  open ones (stable order) with strikethrough; live progress
  count (e.g. 3/7) in the editor and on the home card.
- **Organise** — 8 colour labels (coloured top edge on every
  card + colour dots in the editor), folders (create / rename /
  delete, notes fall back to no-folder), pin to top, favourite
  star, archive, trash with restore and empty-trash (with a
  confirm dialog).
- **Search & sort** — search covers titles, bodies and checklist
  items; sort by last edited / newest / title (pinned always
  first); filters: All, Favourites, per-folder, Archive, Trash;
  grid (2-column) / list toggle.
- **Note lock** — individual notes lock behind the app PIN
  (salted SHA-256, never stored in plain text) with fingerprint /
  device-unlock via the framework BiometricPrompt (API 28+) or
  the Keyguard confirm-credential screen (API 26–27). Locked
  notes show no preview on the home list, and a locked note's
  reminder notification shows no title or body either. The same
  PIN can optionally gate the whole app at launch (Settings →
  App Lock & note lock). Removing the PIN unlocks every note.
- **Reminders** — one per note, date + time pickers; local
  AlarmManager notification (high-importance channel), one-shot
  (clears itself after firing); re-scheduled after reboot and
  after app updates (BOOT_COMPLETED / MY_PACKAGE_REPLACED).
  Exact alarms are used when Android grants them
  (SCHEDULE_EXACT_ALARM); without the grant the app falls back
  to inexact alarms and offers the system settings page once —
  the reminder is still set, it may just arrive a few minutes
  late. POST_NOTIFICATIONS is requested when the first reminder
  is set on Android 13+.
- **Share** — any note as plain text (checklists export as
  ☑/☐ lines).
- **Backup / restore (the backup story)** — Settings → "Back up
  all notes" writes ONE JSON file (`my-notes-backup.json`)
  through the system file picker: every note, checklist, folder,
  colour, lock flag and reminder. "Restore from backup" reads
  such a file back and MERGES it (imported notes/folders get
  fresh ids, folder links are remapped; nothing already here is
  overwritten or deleted). A malformed file is rejected with an
  explanation and imports nothing. Keep the backup file
  somewhere safe (Drive, a second phone, …) — it is the only
  copy if the phone is lost, since nothing is synced anywhere.
- **Bilingual** — full বাংলা + English UI (Lang string table,
  literals side by side at the call site); বাংলা is the default,
  switchable in Settings and remembered.
- **Updater** — the owner's standing pattern: a Refresh button
  in the header, an automatic check at launch and when returning
  to the foreground after 5+ minutes, and an update dialog with
  both paths (Update now = in-app download + install; GitHub =
  the release page). Feed:
  `https://raw.githubusercontent.com/shagorjahmed1-tech/my-notes/main/update.json`
  (prepared in `hosting/update.json`; the repo/release is the
  publishing step, not part of this build).

## Design

Warm dark "notebook" glass identity: deep espresso-charcoal
gradient with warm lamp-light glows, amber `#FFC93C` accent,
paper-like cards with a coloured top edge per label, one
hand-drawn icon family (single stroke token, 24-unit grid), a
crafted empty-state illustration (paper page + amber pencil),
and a floating amber "+" pill. Distinct from Me Scanner (blue),
DUWEARE (red-black), Calculator (charcoal-amber) and PDF Scanner
Pro (teal-emerald).

## Storage layout

Everything lives under the app's private files directory:

- `notesdata/notes/<id>.json` — one file per note (atomic
  write-temp-then-rename saves)
- `notesdata/folders.json`, `notesdata/meta.json` (id counters)
- Preferences: language, UI (grid/sort), App Lock (salted hash)

No database, no Firebase, no network calls except the update
check (a one-way download of a tiny version file; nothing is
ever uploaded).

## Build & test

```sh
./build-apk.sh            # → my-notes-v1.0.apk
tools/test_store.sh       # JVM tests: store + reminder logic
```

The store layer (`Json`, `Note`, `Folder`, `NoteStore`,
`ReminderPlan`) is pure JDK on purpose and is covered by 50 JVM
checks: create/edit/delete round-trips through the files,
persistence across store instances, search (title/body/items),
views + pinned-first + title sort, folders (incl. orphaning on
delete), trash/restore/empty, export→import into a fresh store
(id remapping, merge-not-wipe, malformed-input rejection), and
the reminder plan (future-only, untrashed, earliest first).
All 50 pass.

## Honest limits — not device-verified

This build was compiled and verified on the build machine only;
nothing here has run on a physical phone yet. In particular,
still to confirm on hardware:

- Reminder notifications actually firing (exact vs inexact
  timing per device/Android version), the notification tap
  deep-link, and re-scheduling after a real reboot.
- The fingerprint prompt (BiometricPrompt) and the API 26–27
  Keyguard fallback flow.
- POST_NOTIFICATIONS / exact-alarm permission flows on
  Android 13/14 devices.
- The export/import round-trip through real file-picker apps.
- Visual rendering of the warm theme, card grid and empty
  states at phone sizes (the owner's standing visual check).
- The in-app updater's download + install hand-off (same code
  as the shipped sibling apps, but not yet exercised for this
  package).
