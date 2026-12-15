# Patient Tabs Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let up to 15 patients be open at once in ED Scribe, each in a tab labelled with their last name. Every patient survives a refresh or a closed browser and is deleted 14 hours after their last change.

**Architecture:** One app instance on the page. A patient is a *snapshot*:
- the `innerHTML` of the four panels;
- every form control's value, in document order;
- the app's per-patient JS globals.

Switching patients saves the current snapshot and applies the chosen one. Snapshots are cached in memory and written through to IndexedDB. A layout fingerprint detects snapshots saved by an older version of the app, which are restored by a slower, best-effort path.

**Tech Stack:** Single-file `index.html` (plain HTML, CSS and JS), IndexedDB, BroadcastChannel. Tests run in headless Chrome via the scratchpad runners.

**Spec:** `docs/superpowers/specs/2026-12-13-patient-tabs-design.md`

## Global Constraints

- **One file.** Everything goes in `index.html`. Keep its CRLF line endings, British spelling, and dark theme (reuse `--surface`, `--border`, `--accent`, `--text2`, `.btn`, `.toast`).
- **Nothing changes for a single patient.** With one patient open, every existing suite passes unchanged. The note is byte-for-byte what it is today.
- **Cap:** 15 tabs. At the cap, "+" shows the toast `15 patients open — close one first`.
- **Expiry:** delete a patient when `ptNow() - changedAt > 14 * 3600 * 1000`.
- **Exact copy:**
  - `New patient`
  - `Close {label}? Their entries will be deleted from this computer.`
  - `Clear all patients? Every patient's entries will be deleted from this computer.`
  - `Restored after an app update — check the entries before using this note.`
  - `ED Scribe is open in another browser tab.`
  - The button `Use here instead`.
- **Names.** Every new identifier is prefixed `pt` (functions and variables) or `ptab` (CSS and DOM ids).
  - Patient tabs must **not** use the class `tab`, because `showTab()` toggles every `.tab`.
  - No new element inside a panel may use the class `panel`.
- **Irish names are the norm, not an edge case.** The user works in Ireland: O'Brien, O'Donnell, Ó Súilleabháin, Ní Dhomhnaill, Mac Giolla Phádraig, de Búrca.
  - Names must work everywhere: in the label, the note, saving, reload, the update path and the close confirm. This covers straight `'` and curly `’` apostrophes (phones type the curly one) and fadas.
  - Never build HTML or an inline `onclick` string from a name or any typed text. Use `textContent` and `data-id`, and pass patient ids, never names.
- **Commits.** Commit and push only when the user asks. No commit steps run on their own.
- **Regression.** Run the full suite from the repo root with `SP` = the scratchpad dir and `SRC="$(pwd -W)/index.html"`:

  `bash "$SP/reg.sh" "$SRC" labs-entry labs-output labs-groups labs-repeat labs-ua labs-fixes ros-additions patient sections cite hpi-ui hpi-output hpi-content hpi-fixes hpi-covers` (all 24 suites currently at 0 failures)

  plus the new `pt-*` suites.

## Review Focus

1. **Typing, then switching patients, refreshing or closing within 0.5 s.** The last keystroke must still be saved. Switching and `pagehide` flush any pending save. Test: Task 4 `pending edit flushed on pagehide`.
2. **Irish names and other awkward names**: apostrophes straight or curly, fadas, surname prefixes, hyphens, extra spaces, HTML characters. The label keeps the whole surname as typed and is shown as text, never as HTML. Every path keeps the name intact. Tests:
   - Task 3: `Irish surnames label correctly`, `awkward names label safely`;
   - Task 2: `round-trip Irish name`;
   - Task 4: `Irish names survive reload`;
   - Task 5: `Irish name survives update`.
3. **A note generated for patient A, then Copy pressed on patient B.** B's note (or "Generate note first") is copied, never A's. Test: Task 3 `copy uses the active patient's note`.
4. **After a page reload, tapping an exam finding of a complaint whose builder hasn't run in this page session.** No error: `window.examData` comes back with the snapshot. Test: Task 4 `exam finding taps after reload`.
5. **Checkboxes, multi-selects and decision-tool criteria.** These restore exactly, not just text inputs. Test: Task 2 `checkboxes and multi-select round-trip`.

---

### Task 1: Test harness — clean storage and async start-up

**Files:**
- Create: `$SP/chrome-run.js`, `$SP/run-persist-test.js`, `$SP/pt-harness.body.js`
- Modify:
  - `$SP/run-browser-test.js`;
  - `$SP/abscess.test.js`, `$SP/tools.test.js`, `$SP/gi.test.js`, `$SP/age.test.js` (their launch code only).

**Interfaces:**
- **Produces:**
  - `chrome-run.js` exports `runPage(htmlFile, profileDir) -> string`, the dumped DOM. It launches Chrome or Edge headless with `--user-data-dir=profileDir`, `--virtual-time-budget=10000` and `--dump-dom`.
  - `freshProfile() -> dir` makes a new `fs.mkdtempSync` dir in the scratchpad.
  - Every runner injects the test body so it starts on `load` **after** `window.patientsReady` resolves: `(window.patientsReady || Promise.resolve()).then(browserTests)`. `browserTests` may be `async`.
  - `run-persist-test.js <index.html> <phase1.body.js> <phase2.body.js> [...]` runs each phase as its own page load in **one** fresh profile. It prints each phase's results prefixed `[phaseN]` and exits 1 on any FAIL or NO RESULTS.
  - An optional `--html2 <file>` uses a different `index.html` from phase 2 on (used in Task 5).

- [ ] **Step 1: Write `pt-harness.body.js`.** Run it in two phases against the *current* `index.html`, which has no patient code yet. This checks the platform before any app code depends on it.
  - Phase 1 opens IndexedDB `pt-probe`, puts `{id:1, v:'x'}` and awaits the transaction. It reports `PASS idb write`.
  - Phase 2 reads it back: `PASS idb survives reload` when `v === 'x'`.
  - Phase 2 also posts to a `BroadcastChannel('pt-probe')` from one channel object and listens on a second object in the same page: `PASS broadcast same page`.

- [ ] **Step 2: Run it before the runners exist and see it fail.**
  Run: `node "$SPW/run-persist-test.js" "$SRC" "$SPW/pt-harness.body.js" "$SPW/pt-harness.body.js"`
  Expected: fails (module not found).

- [ ] **Step 3: Write `chrome-run.js` and `run-persist-test.js`, and switch the five existing launchers to `runPage(…, freshProfile())`.** Delete the temp profile after each run.
  - The body decides which phase it is in by a query string: the runner appends `?phase=N`.
  - If phase 2 gets NO RESULTS with a 10 s virtual-time budget, IndexedDB I/O isn't being waited for. Switch that runner to a real-time wait: keep Chrome alive with `--remote-debugging-port`, poll for `#test-results`, then dump. Do not continue to Task 2 until Step 4 passes.

- [ ] **Step 4: Run the probe again and see it pass.**
  Expected: `[phase1] PASS idb write`, `[phase2] PASS idb survives reload`, `[phase2] PASS broadcast same page`.

- [ ] **Step 5: Run the full regression.** Expected: all 24 suites, 0 failures, unchanged by the runner switch.

---

### Task 2: Snapshot core — collect and apply one patient

**Files:**
- Modify: `index.html`. Add a new `// PATIENT TABS` script block directly before the `// INIT` banner, and in the `DOMContentLoaded` handler call `ptCaptureTemplate()` as the last line.
- Test: `$SP/pt-core.body.js`

**Interfaces:**
- **Produces (all in `index.html`):**
  - `const PT_PANELS = ['exam','pocus','labs','output']`. The ids are `'panel-' + key`.
  - `PT_STATE` lists every per-patient global, each read and written through a getter and setter pair:
    - `rosState`, `rosDetailState`, `pertinentKeys`, `rosClosingEnabled`;
    - `examFindings`, `examSectionEnabled`, `examJoints`, `examDirty`;
    - `synthesisEnabled`, `pocusEnabled`;
    - `labState`, `nextGasId`;
    - `toolState`, `abscessState`;
    - `hpiState`, `hpiLastComplaint`, `hpiComplaintEdited`;
    - `window.examData`.

    `const` objects (`rosState`, `rosDetailState`, `examFindings`, `labState`, `examSectionEnabled`, `examJoints`) are refilled **in place**: delete their keys, then `Object.assign` a deep copy.
    Before finishing, grep for `^let `, `^const [a-z]` and `window\.` assignments and add any per-patient global this list missed.
  - `ptStateGet() -> object` (a JSON-safe deep copy) and `ptStateSet(obj)`.
  - `ptCollect() -> {panels:{exam,pocus,labs,output}, values:{exam:[…],…}, state, subTab, scrollY}`.
    - Each `values[key]` holds one entry per `input, select, textarea` inside the panel, in document order: `{v}` for text and values, `{c}` for checkbox or radio `checked`, `{s:[indices]}` for multi-select.
    - `subTab` is the active panel key; `scrollY` is `window.scrollY`.
  - `ptApply(snap)`, in this order:
    1. `ptStateSet(snap.state)`;
    2. set each panel's `innerHTML`;
    3. re-apply `values` in order;
    4. `showTab(snap.subTab)`;
    5. `window.scrollTo(0, snap.scrollY)`.

    Then refresh anything not held in markup (section dots, `updateHpiDot()` and similar, wherever the code shows they are derived).
  - `ptHash(str) -> string`: FNV-1a 32-bit, as 8 hex characters.
  - `ptFingerprint(snap) -> string`: `ptHash` of the four panels' HTML, with the `#pt-dob-year` element's `innerHTML` emptied first.
  - `ptContentHash(snap) -> string`: `ptHash(JSON.stringify([snap.panels, snap.values, snap.state]))`. It excludes `subTab` and `scrollY`.
  - `ptCaptureTemplate()` stores `ptTemplate = ptCollect()` and `ptLayout = ptFingerprint(ptTemplate)` once, at start-up.

- [ ] **Step 1: Write `pt-core.body.js`.** Each test fills patient A through the real UI (clicks, `.value` plus `input`/`change` events), takes `a = ptCollect()`, applies `ptTemplate`, then `ptApply(a)`. It then asserts the note equals the one generated before the round-trip.
  - `round-trip chest pain`: name `Jo Bloggs`, age 54, chest pain, HPI chips `Sudden` and `Left arm`, a ROS item flipped to POS, two exam findings abnormal, one exam section toggled, a decision tool on with two criteria, synthesis on. Assert `generateOutput()` text is identical, and that `examFindings`, `toolState` and `hpiState` deep-equal their pre-round-trip copies.
  - `round-trip labs and POCUS`: Hb 92 with L flag, a troponin row, a gas, POCUS cardiac set and comments typed. Assert identical note.
  - `checkboxes and multi-select round-trip`: decision-tool criterion checkboxes and any `select[multiple]` in a module. Assert the same `checked` and `selectedOptions` after.
  - `template is blank`: after `ptApply(ptTemplate)`, assert the note equals a note from a freshly loaded page, recorded at the top of the test before anything is touched.
  - `const globals refilled in place`: hold `const r = rosState`, round-trip, and assert `r === rosState` and that it holds A's values.
  - `fingerprint ignores DOB years`: change `#pt-dob-year`'s first option text and assert `ptFingerprint(ptCollect())` is unchanged after clearing other edits.
  - `content hash ignores sub-tab and scroll`: same content, with `subTab` `'labs'` vs `'exam'` → same `ptContentHash`.
  - `sub-tab restored`: collect on `labs`, apply the template, apply A → `#panel-labs` is `.active`.
  - `round-trip Irish name`: name `Pat O’Donnell`, HPI free text `patient's wife's account`, an abscess or other module free-text field containing `O'Brien's`. Round-trip → identical note, and the `Name:` line is exactly `Name: Pat O’Donnell`.

- [ ] **Step 2: Run it and see it fail.** Run: `bash "$SP/t.sh" pt-core`. Expected: FAIL (`ptCollect is not defined`).
- [ ] **Step 3: Implement the interfaces above.**
- [ ] **Step 4: Run it and see it pass.** Expected: all PASS.
- [ ] **Step 5: Run the full regression.** Expected: 24 suites, 0 failures.

---

### Task 3: Patient bar — several patients in memory

**Files:**
- Modify: `index.html`:
  - markup: a `<div class="ptab-bar" id="ptab-bar">` between `</header>` and `<div class="tab-bar">`;
  - CSS: `.ptab-bar` matches `.tab-bar` (horizontal scroll, hidden scrollbar); `.ptab`, `.ptab.active` (accent underline), `.ptab-close`, `.ptab-add`, `.ptab-clear`;
  - JS: in the `PATIENT TABS` block.
- Test: `$SP/pt-bar.body.js`

**Interfaces:**
- **Consumes:** `ptCollect`, `ptApply`, `ptTemplate` (Task 2).
- **Produces:**
  - `ptPatients`: an array of `{id, createdAt, changedAt, layout, hash, snap}`, ordered by `createdAt`.
  - `ptActiveId`.
  - `ptNow() -> number`, which returns `Date.now()`. Every time comparison uses it, so tests can override it.
  - `ptLastName(name) -> string`:
    - collapse whitespace and trim;
    - if there's a comma, take the text before it;
    - otherwise take the last word, **plus any surname prefixes directly before it**;
    - `''` → `'New patient'`.

    The prefixes are a constant, `PT_SURNAME_PREFIXES = ['o','ó','o\'','o’','ó\'','ó’','mac','mc','mag','nic','ní','ni','uí','ui','mhic','bean','giolla','an','de','du','di','da','van','von','der','den','le','la','st','st.']`, matched case-insensitively. Walk backwards from the last word while the previous word is a prefix. So:
    - `Seán Ó Súilleabháin` → `Ó Súilleabháin`;
    - `Mary O' Brien` → `O' Brien`;
    - `Pádraig Mac Giolla Phádraig` → `Mac Giolla Phádraig`;
    - `Eoin Mac an tSaoi` → `Mac an tSaoi`.


    The apostrophe stays exactly as typed, straight or curly.
  - `ptNameKey(s) -> string`: lower-case, and `’`/`‘` → `'`. It's used only for comparing names, never for display.
  - `ptLabels() -> {id: label}`. When two open patients share a last name (compared with `ptNameKey`, so `O'Brien` and `O’Brien` match), both get ` ` + the first letter of their first word, upper-cased (`Smith J`, `O'Brien S`, `Ó Súilleabháin S`). If a patient has no first word, they keep the plain last name.
  - `renderPatientBar()` builds `.ptab` buttons with `data-id`, each with a `.ptab-close` ×, then `.ptab-add` "+", then `.ptab-clear` ("Clear all"). Set labels with `textContent`.
  - `ptAdd()`: at 15, toast and return. Otherwise save the current patient, push a new patient from a deep copy of `ptTemplate`, make it active and apply it.
  - `ptSwitch(id)`: save the current patient (`ptStoreCurrent()`), then `ptApply` the target.
  - `ptStoreCurrent()` writes `ptCollect()` into the active record. If `ptContentHash` changed, it sets `changedAt = ptNow()` and updates `hash`.
  - `ptClose(id)`: `confirm()` with the exact copy. The active neighbour becomes the right one, else the left one. Closing the last patient leaves one fresh blank patient.
  - `ptClearAll()`: `confirm()` with the exact copy, then leave one fresh blank patient.
  - The label refreshes on every `input` event whose target is `#pt-name`.
  - `resetAll()` and `copyOutput()` are unchanged. They already act only on the live DOM, which is the active patient.

- [ ] **Step 1: Write `pt-bar.body.js`.** Use `window.confirm = () => true` unless a test says otherwise. Tests:
  - `starts with one New patient`: one `.ptab`, labelled `New patient`.
  - `label follows name`: type `Jo Bloggs` → `Bloggs`; `Bloggs, Jo` → `Bloggs`.
  - `Irish surnames label correctly`:
    - `Mary O'Brien` → `O'Brien`;
    - `Pat O’Donnell` → `O’Donnell` (curly kept);
    - `Seán Ó Súilleabháin` → `Ó Súilleabháin`;
    - `Aoife Ní Dhomhnaill` → `Ní Dhomhnaill`;
    - `Mary O' Brien` → `O' Brien`;
    - `O'Brien, Mary` → `O'Brien`;
    - `Liam de Búrca` → `de Búrca`;
    - `Seán Mac Giolla Phádraig` → `Mac Giolla Phádraig`;
    - `Eoin Mac an tSaoi` → `Mac an tSaoi`.
  - `O'Brien and O’Brien count as duplicates`: `Mary O'Brien` and `Seán O’Brien` → `O'Brien M` and `O’Brien S`.
  - `apostrophe names close and switch cleanly`: with patients `Mary O'Brien` and `Pat O'Donnell`:
    - the close confirm text is exactly `Close O'Brien? Their entries will be deleted from this computer.`;
    - switching between them throws nothing;
    - each note's `Name:` line is exact.
  - `awkward names label safely`:
    - `  jo   O'Brien ` → `O'Brien`;
    - `Ann Smith-Jones` → `Smith-Jones`;
    - `<b>X` → the label's `textContent` is `<b>X` and the bar has no `<b>` element.
  - `duplicate last names get initials`: `Jo Smith` and `Al Smith` → `Smith J`, `Smith A`. After closing one, the other is back to `Smith`.
  - `switching keeps patients apart`:
    1. Patient A: chest pain, a POS ROS item, name `Jo Bloggs`.
    2. `ptAdd()`, then patient B: headache, name `Al Smith`.
    3. Switch to A: the note contains A's complaint and not B's, and the complaint select is `chest_pain`.
    4. Switch to B: the reverse.
  - `copy uses the active patient's note`: generate a note on A, switch to B (never generated), then call `copyOutput()` with `navigator.clipboard.writeText` stubbed. The stub isn't called and the toast reads `Generate note first`.
  - `reset all affects only the active patient`: `resetAll()` on B, then switch to A → A's note unchanged.
  - `cap at 15`: 14 calls to `ptAdd()` → 15 tabs; the 15th call leaves 15 tabs and the toast text is the exact cap copy.
  - `close confirms and picks neighbour`:
    - with `confirm` returning false, nothing closes;
    - with true, closing the active middle tab activates its right neighbour;
    - closing the last remaining tab leaves one `New patient`.
  - `clear all leaves one blank patient`.
  - `viewing does not restart the clock`: override `ptNow` to return 1000, make an edit, store, then set `ptNow` to 5000. Switch away and back without editing → `changedAt === 1000`. Edit → `changedAt === 5000`.

- [ ] **Step 2: Run it and see it fail.** Run: `bash "$SP/t.sh" pt-bar`. Expected: FAIL (no `.ptab`).
- [ ] **Step 3: Implement the interfaces above.**
- [ ] **Step 4: Run it and see it pass.** Expected: all PASS.
- [ ] **Step 5: Run the full regression.** Expected: 24 suites, 0 failures.
- [ ] **Step 6: Check the layout.** Screenshot at 500 px wide with 6 patients open (use the existing `shot*.js` pattern). The bar scrolls sideways with no page overflow, and the Assessment / POCUS / Labs / Output row still sits directly under it.

---

### Task 4: Saving, start-up restore and 14-hour expiry

**Files:**
- Modify: `index.html` (`PATIENT TABS` block, and the `DOMContentLoaded` handler).
- Test: `$SP/pt-persist.body.js`, run with `run-persist-test.js` in two or three phases.

**Interfaces:**
- **Consumes:** Task 3's records and functions.
- **Produces:**
  - IndexedDB database `ed-scribe-patients`, version 1, with two stores:
    - `patients`: `keyPath: 'id'`, holding the records from Task 3;
    - `meta`: key → value, holding `activeId` and `owner` (`owner` is used in Task 6).
  - `ptDbOpen() -> Promise<IDBDatabase>`, `ptDbGetAll() -> Promise<record[]>`, `ptDbPut(rec)`, `ptDbDelete(id)`, `ptDbClear()`, `ptMetaGet(key)`, `ptMetaSet(key, value)`. All return promises.
  - `ptScheduleSave()`: debounce 500 ms, then `ptSaveNow()`. It's wired as document-level capture listeners for `input`, `change` and `click`, ignoring events inside `#ptab-bar`.
  - `ptSaveNow() -> Promise`: `ptStoreCurrent()`, then put the active record and `meta.activeId`. It also runs immediately (cancelling any pending debounce):
    - in `ptSwitch`, `ptAdd`, `ptClose` and `ptClearAll`;
    - on `pagehide`;
    - on `visibilitychange` to hidden.
  - `ptExpire() -> Promise`: delete every record with `ptNow() - changedAt > 14*3600*1000` from memory and IndexedDB. If the active patient goes, activate a neighbour or a fresh blank patient. Runs at start-up and every 5 minutes (`setInterval`).
  - `ptInit() -> Promise`, assigned to `window.patientsReady` at the end of the `DOMContentLoaded` handler, after `ptCaptureTemplate()`. Steps:
    1. load all records;
    2. `ptExpire()`;
    3. if none are left, create one blank patient;
    4. activate `meta.activeId` if it still exists, else the first patient;
    5. `ptApply` it (Task 5 replaces this call when `layout !== ptLayout`);
    6. `renderPatientBar()`.

- [ ] **Step 1: Write `pt-persist.body.js`** (phase from `?phase=N`).
  - **Phase 1:**
    1. Patient A (`Mary O'Brien`, chest pain, one exam finding abnormal, Hb 92) and patient B (`Al Smith`, headache).
    2. Leave B active.
    3. Type `Al Smithers` into the name with **no** wait, then dispatch `pagehide`.
    4. Await `ptSaveNow()`, then add `PASS saved`.
  - **Phase 2:**
    - `restores both patients`: two tabs, `O'Brien` and `Smithers`, with Smithers active.
    - `Irish names survive reload`: switch to A → the name field is exactly `Mary O'Brien`, and the note's `Name:` line matches.
    - `pending edit flushed on pagehide`: the name field reads `Al Smithers`.
    - `exam finding taps after reload`: switch to A, tap a chest-pain exam finding through its real `onclick` element → no exception, and `examFindings` changes.
    - `notes survive reload`: A's note contains the abnormal finding and `92`.
    - Expiry setup for phase 3: set A's `changedAt` in IndexedDB to `Date.now() - 15*3600*1000`, then `await ptDbPut`.
  - **Phase 3:**
    - `expired patient deleted at start-up`: only `Smithers` remains, and `ptDbGetAll()` returns one record.
    - `expiry while open`: override `ptNow` to return `Date.now() + 15*3600*1000`, then `await ptExpire()` → one tab, labelled `New patient`.
  - **Separate one-phase test** `clear all empties storage`: two patients, `ptClearAll()`, await → `ptDbGetAll()` has one record (the fresh blank).

- [ ] **Step 2: Run it and see it fail.**
  Run: `node "$SPW/run-persist-test.js" "$SRC" "$SPW/pt-persist.body.js" "$SPW/pt-persist.body.js" "$SPW/pt-persist.body.js"`
  Expected: phase 2 FAILs (`restores both patients`).
- [ ] **Step 3: Implement the interfaces above.**
- [ ] **Step 4: Run it and see it pass.** Expected: every phase PASS.
- [ ] **Step 5: Run the full regression, plus `pt-core` and `pt-bar`.** Expected: 0 failures. Every suite starts from a fresh profile, so no saved patient leaks into it.

---

### Task 5: Restoring after an app update

**Files:**
- Modify: `index.html` (`PATIENT TABS` block, and `ptInit`).
- Test: `$SP/pt-update.body.js`, run with `run-persist-test.js --html2 "$SP/index.updated.html"`.
  - The test step creates `index.updated.html` as a copy of `index.html` with one extra `<div class="info-box">Update test</div>` added at the top of `#panel-exam`, which changes the fingerprint.

**Interfaces:**
- **Consumes:** `ptLayout`, `ptTemplate`, `ptStateSet` (Task 2); `ptInit` (Task 4).
- **Produces:**
  - `ptApplyAcrossUpdate(snap)`:
    1. `ptApply(ptTemplate)`, then `ptStateSet(snap.state)`.
    2. Set `#complaint-select` to the saved complaint (read from the saved panel HTML's selected option, or from the saved `values`), then run `loadComplaintModule()`, `renderHPI()` and `buildLabsTab()`.
    3. Re-apply `ptStateSet(snap.state)`, because the builders reset some globals.
    4. Re-apply form values by element `id`. Parse the saved panel HTML with `DOMParser` and pair its controls with the saved `values` by document order to recover ids.
    5. Re-apply the classes `selected`, `omit`, `on`, `open` and `active` to elements matched by `id`, else by `data-*` attributes, else by `onclick` plus trimmed `textContent`.
    6. Elements that can't be matched are dropped.
    7. Show `#ptab-banner` (a dismissible `.info-box` styled warning at the top of `#panel-exam`) with the exact update copy.
  - The patient's record gets `updated: true` until the next real change; the banner shows while it's true.
  - In `ptInit`, and whenever a patient is applied: if `record.layout !== ptLayout`, use `ptApplyAcrossUpdate`, then set `record.layout = ptLayout` and save.

- [ ] **Step 1: Write `pt-update.body.js`.**
  - **Phase 1** (current html): patient `Seán Ó Súilleabháin`, chest pain, HPI `Sudden`, an exam finding abnormal, Hb 92. Record the generated note in IndexedDB under `meta.testNote`, then await save.
  - **Phase 2** (updated html):
    - `update banner shown`: the banner text equals the exact copy.
    - `Irish name survives update`: the tab label is `Ó Súilleabháin`, and the name field is exactly `Seán Ó Súilleabháin`.
    - `note survives update`: `generateOutput()` text equals `meta.testNote`.
    - `exact restore when layout matches`: reload with the same html in phase 3 → no banner, note unchanged.
- [ ] **Step 2: Run it and see it fail.** Expected: phase 2 FAIL `update banner shown`.
- [ ] **Step 3: Implement the interfaces above.**
- [ ] **Step 4: Run it and see it pass.** Expected: all PASS.
- [ ] **Step 5: Run the full regression, plus all `pt-*` suites.** Expected: 0 failures.

---

### Task 6: One live copy of the app

**Files:**
- Modify: `index.html`:
  - markup: `<div id="ptab-lock" hidden>`, a full-screen overlay (fixed, `z-index` above the header, `--bg` at 0.92 opacity) with the exact message and a `.btn btn-primary` **Use here instead**;
  - JS: in the `PATIENT TABS` block.
- Test: `$SP/pt-lock.body.js`

**Interfaces:**
- **Consumes:** `ptMetaGet`, `ptMetaSet`, `ptSaveNow`, `ptInit` (Task 4).
- **Produces:**
  - `ptToken`: a random string made at load.
  - In `ptInit`: `ptMetaSet('owner', ptToken)`, then `ptChannel = new BroadcastChannel('ed-scribe-patients')` and post `{type:'claimed', token: ptToken}`.
  - On receiving `claimed` with a different token: `ptLock()`.
  - `ptSaveNow()` first reads `meta.owner` in the same `readwrite` transaction as the put. If it differs from `ptToken`, it aborts the put and calls `ptLock()`.
  - `ptLock()`: `ptLocked = true`, cancel any pending save, show `#ptab-lock`. Every save path returns early while locked.
  - The **Use here instead** button calls `location.reload()`. Reload claims ownership through `ptInit`, which reloads every patient from storage.

- [ ] **Step 1: Write `pt-lock.body.js`.** Single phase; `await window.patientsReady` first.
  - `owner claimed at start-up`: `await ptMetaGet('owner') === ptToken`.
  - `another copy's claim locks this one`:
    1. From a second `new BroadcastChannel('ed-scribe-patients')` in the test, post `{type:'claimed', token:'other'}`.
    2. Await a tick: `#ptab-lock` is visible.
    3. Edit the name, then `await ptSaveNow()`: the stored record is unchanged.
  - `stale owner check blocks a save`:
    1. Reset `ptLocked = false` and hide the overlay.
    2. `ptMetaSet('owner','other')`.
    3. Edit, then `await ptSaveNow()`: the record is unchanged and `#ptab-lock` is visible.
  - `lock copy`: the overlay text includes the exact message, and the button reads `Use here instead`.
- [ ] **Step 2: Run it and see it fail.** Expected: FAIL `owner claimed at start-up`.
- [ ] **Step 3: Implement the interfaces above.**
- [ ] **Step 4: Run it and see it pass.** Expected: all PASS.
- [ ] **Step 5: Run the full regression, plus all `pt-*` suites.** Expected: 0 failures.

---

### Task 7: Finish

- [ ] **Step 1: Read the spec against the build.** Read `docs/superpowers/specs/2026-12-13-patient-tabs-design.md` and tick off each Goal, Constraint and "My calls" line against a passing test or a screenshot.
- [ ] **Step 2: Check it by hand in a real browser** (not headless) via `file://`:
  1. Open three patients and refresh: all three come back.
  2. Close the browser, reopen: all three come back.
  3. Open a second browser tab of the app: the first copy locks. Press **Use here instead**: it takes over with no lost entries.
  4. Confirm the shown labels, including `O'Brien`, `O’Donnell` and `Ó Súilleabháin` typed on a real keyboard.
- [ ] **Step 3: Update the spec.** Append "Implementation notes (2026-12-13)" with anything the build settled differently.
- [ ] **Step 4: Run the final full regression and all `pt-*` suites.** Expected: 0 failures.
- [ ] **Step 5: Stop for the user.** Report, then commit and push to `main` only when asked, with the co-author line.
