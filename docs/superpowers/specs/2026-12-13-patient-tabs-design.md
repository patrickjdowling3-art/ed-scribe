# Patient tabs — design

## Intent

During a shift the user sees up to about 20 patients and wants several of them open in ED Scribe at once. Each patient gets their own tab, labelled with their last name. Switching tabs brings back everything entered for that patient:

- details, HPI, ROS, exam, decision tools;
- POCUS, labs and the generated note.

Patients must survive a page refresh and the browser being closed. Saved data is deleted automatically 14 hours after it was last changed.

## Goals

- Up to 15 patient tabs open at once. The user will try to stay at or under that.
- Every tab label is the patient's last name.
- Switching tabs restores that patient exactly as it was left: every chip, toggle, typed value, open sub-tab (Assessment / POCUS / Labs / Output) and the last generated note.
- Patients survive a refresh, a browser crash or a closed browser.
- Each patient is deleted 14 hours after their last change.
- **Reset all** and **Copy** act on the current patient only.

## Non-goals

- Syncing between computers or browsers. Nothing leaves the machine.
- Handing a patient over to a colleague's screen.
- An archive of past patients.

## Anti-goals

These would make the feature a failure even if it technically works:

- One patient's entries showing up in another patient's tab or note.
- A chip, toggle or typed value silently missing after switching back to a patient.
- Patient data staying on a shared ED computer beyond the 14-hour window, except as described under Constraints.
- Anything that changes the note for a single patient compared with today.

## Constraints

- **One file.** The app stays a single `index.html` (plain HTML, CSS and JS) hosted from GitHub `main`. No libraries.
- **Look and wording.** Keep the existing dark theme, British spelling and the CRLF line endings.
- **Storage.** Use the browser's IndexedDB, not localStorage. A patient is about 200 KB of screen markup, or about 3 MB for 15, which is too close to localStorage's ~5 MB cap.
- **When deletion happens.** A browser page can't run while it's closed, so the 14-hour deletion happens when the app is next opened on that computer and browser, plus a periodic check while it is open. If the app is never reopened, the data stays in that browser profile until it is. Tell the user this plainly.
- **Tests start clean.** The existing headless-Chrome tests reuse a browser profile, so they must start from empty storage. Otherwise a saved patient would be restored into a test.

## Approaches considered

1. **Save each patient's screen as it stands (chosen).** Store a snapshot of each patient's panels as HTML, plus every input's value and the app's JS state objects. Restore by putting all of it back.
   - Mostly automatic: future features are covered without wiring.
   - Heavy, so it uses IndexedDB.
   - Snapshots taken before an app update need handling; see Restoring after an app update.
2. **Save only the answers.** Small and update-proof, but many chips in the 22 complaint and exam modules keep their on/off state only on screen. Every one would have to be mapped, plus every future feature. Easy to miss one, which would make a chip silently vanish (an anti-goal).
3. **A separate copy of the app per tab, in iframes.** Instant switching and complete isolation. It still needs 1 or 2 underneath to survive closing the browser, so it adds parts without removing any.

The user picked 1.

## Design

### What a patient snapshot holds

- **Screens.** `innerHTML` of each panel: `#panel-exam`, `#panel-pocus`, `#panel-labs` and `#panel-output`. This captures chip, toggle and section classes and the dynamically built modules.
- **Form values.** `innerHTML` doesn't capture what was typed or selected. Store the value, checked state and selected option of every `input`, `select` and `textarea` inside those panels, keyed by a stable position (document order within each panel), so restore can re-apply them.
- **JS state.** Every global holding patient data, serialised:
  - `rosState`, `rosDetailState`, `pertinentKeys`, `rosClosingEnabled`;
  - `examFindings`, `examSectionEnabled`, `examJoints`, `examDirty`;
  - `synthesisEnabled`, `pocusEnabled`;
  - `labState`, `nextGasId`;
  - `toolState`, `abscessState`;
  - `hpiState`, `hpiLastComplaint`, `hpiComplaintEdited`.

  - `window.examData`.

  `rosState`, `rosDetailState`, `examFindings`, `labState`, `examSectionEnabled` and `examJoints` are `const` objects. Restore must refill them in place rather than reassign them.

  The builder must check this list against the code and add anything missed. For example: module-level `let`/`const` objects mutated per patient, and any state on `window`.
- **Which sub-tab was open**, and the panel's scroll position.
- **Metadata:** patient id, label, created time, last-changed time, and the app's layout fingerprint (see below).

Restore puts the JS state back first, then the panel HTML, then the form values, then calls whatever refresh functions the code needs, such as section dots. Inline `onclick` handlers survive an `innerHTML` restore. The builder should confirm that no handler is attached with `addEventListener` to elements inside the panels; any that are must be re-attached after restore.

### The patient bar

A new row directly under the header and above the existing Assessment / POCUS / Labs / Output tabs:

```
 ED Scribe Assistant                                   Connolly ED
 [ Bloggs × ][ Smith J × ][ Smith A × ][ New patient × ]   [ + ]
 [ Assessment ][ POCUS ][ Labs ][ Output ]
```

- **Label.** Taken from the Name field:
  - if the name has a comma, use the part before it (`Bloggs, Jo` → `Bloggs`);
  - otherwise use the last word (`Jo Bloggs` → `Bloggs`);
  - blank → `New patient`;
  - if two open tabs share a last name, add the first initial to both (`Smith J`, `Smith A`).

  The label updates as the name is typed.
- **Active tab.** Highlighted. The bar scrolls sideways when it doesn't fit, as on a phone.
- **"+" adds a blank patient** and switches to it. At 15 tabs it does nothing except show a toast: "15 patients open — close one first".
- **× closes a tab** after a confirm: "Close Bloggs? Their entries will be deleted from this computer." Closing the active tab switches to the neighbour. Closing the last tab leaves one blank patient.
- **Clear all patients**, behind a confirm, deletes every patient: the end-of-shift tidy-up. It sits at the end of the bar or by the existing Reset all, wherever it fits the layout.
- **First open.** With nothing saved, the app opens with one blank patient and looks exactly as it does today, plus the bar.

### Saving

- Save the current patient a short moment (~0.5 s) after any input, change or click inside the app. Also save immediately on switching patients and on `pagehide` / `visibilitychange` to hidden.
- Switching patients: save the current one, then restore the chosen one.
- A blank new patient is restored from a "blank template" snapshot taken once at start-up, before any saved patient is loaded. This avoids depending on `resetAll()` covering everything.

### 14-hour deletion

- On start-up, delete every patient whose last-changed time is more than 14 hours ago, before showing anything.
- While the app is open, check every few minutes and delete expired patients the same way.
- If the active patient expires, switch to a neighbour or to a blank patient. A patient being worked on won't expire, because every change resets their clock.
- **What counts as a change.** Only a change to what was entered for the patient resets the clock: the screens, form values and JS state, compared with the last save.
  - Opening a patient, switching sub-tabs and scrolling don't count. Neither does regenerating or copying a note that comes out the same.
  - A save that changes only the sub-tab or the scroll position is still written, but it keeps the old last-changed time.

  This stops simply looking at a patient from keeping their data on the computer indefinitely.

### Restoring after an app update

At start-up, compute a fingerprint of the freshly built, untouched panel markup, e.g. a simple hash of the blank-template HTML. Store it with each snapshot.

The fingerprint must leave out anything that varies by date, such as the DOB year list, which is built from the current year. Otherwise every patient saved on 31 December would get the update banner on 1 January.

- **Fingerprints match:** restore exactly as above.
- **Fingerprints differ** (the app was updated while patients were open):
  1. Start from the new blank template.
  2. Restore the JS state.
  3. Re-run the builders that depend on it: the complaint select value plus `loadComplaintModule()`, `renderHPI()`, `buildLabsTab()` and similar.
  4. Re-apply form values by element `id` where the element has one.
  5. Re-apply chip and toggle classes by matching elements on a stable key: `id`, otherwise `data-*` attributes, otherwise the `onclick` attribute plus text.

  Show a banner on that patient: "Restored after an app update — check the entries before using this note." Whatever can't be matched is dropped. The banner covers that.

### Two copies of the app open at once

If the app is open in two browser tabs on the same computer, both would write the same storage. Rule: **only one copy is live at a time, and the most recently opened or reclaimed copy wins.**

- **Ownership.** Storage holds an owner token. A copy that opens, or reclaims ownership, writes its own token and announces itself over `BroadcastChannel`.
- **A copy that loses ownership** stops saving immediately. It covers the app with an overlay that blocks editing: "ED Scribe is open in another browser tab." The overlay has one button, **Use here instead**. The button reloads every patient from storage, so nothing saved by the other copy is lost, and then takes ownership. The other copy then locks the same way.
- **Before every save**, a copy checks that the stored token is still its own. If it isn't, it locks instead of saving. This covers a frozen background tab (common on phones) that wakes up without having heard the broadcast.

This is my call. Letting the last save win can silently overwrite newer entries, which is an anti-goal.

## Decided by the user

- Up to 15 tabs.
- The tab label is the last name.
- Reset all and Copy act on the current patient only.
- Patients persist across refresh and browser close.
- Deleted 14 hours after the last change.
- Built as approach 1.

## My calls, open to correction

- The 14-hour clock runs from the **last change**, not from when the tab was opened.
- Label rules: comma, last word, the `New patient` fallback, and initials for duplicate last names.
- A confirm before closing a tab, and a **Clear all patients** button.
- The 15-tab cap shows a toast rather than a disabled "+".
- The app-update fallback and its banner.
- Two copies open at once: the newest copy wins, the other locks behind an overlay with a **Use here instead** button, and every save checks ownership first.
- Only real changes to a patient's entries restart the 14-hour clock. Opening or viewing a patient doesn't.

## Left to the builder

- The exact snapshot keying for form values, as long as restore is exact when the fingerprint matches.
- Debounce timing and the expiry check interval.
- Placement and styling of **Clear all patients**, within the dark theme.
- How tests get clean storage: a fresh profile per run, or clearing IndexedDB in the harness before load.
  - All suites run from `file://` pages that share one `chrome-profile`, so they share one IndexedDB store.
  - The app's start-up becomes asynchronous, while the harness starts tests on `load`. Tests must wait until start-up has finished.
- Any refresh calls needed after restore.

## Implementation notes (2026-12-13)

- **Surnames.** Surname prefixes stay with the surname in the label:
  - Ó, Ní, Mac, Mc, Nic, Uí, Mhic, de, van, von and similar, plus Giolla and an (`Mac Giolla Phádraig`, `Mac an tSaoi`);
  - straight and curly apostrophes are kept as typed but compared as equal for duplicate initials.

  Labels and every other piece of typed text are shown with `textContent`. Nothing typed is ever built into HTML or an `onclick` string.
- **Saved data keeps JavaScript Sets.** Decision-tool criteria are held in a Set. Plain JSON would have lost them and crashed the tool after a switch or reload.
- **Generating a note is not a change.** The Output panel is left out of change detection, because the note is built from the entries. The 14-hour clock and the update banner therefore move only when an entry changes.
- **The update banner sits outside the panels**, between the sub-tab row and the panels, so it isn't part of a patient's snapshot. It has a **Got it** button and clears itself on the next real change.
- **Every write checks ownership first.** Saves, closes, clear-all and expiry deletes read the owner token in the same transaction and lock the copy if it isn't the owner.
  - Opened over `file://`, Chrome doesn't pass `BroadcastChannel` messages between tabs. There the older copy locks on its next save instead of immediately.
- **Storage that doesn't respond.** If IndexedDB doesn't open within 3 s, the app runs with patients in memory only rather than hanging.
- **Tests.**
  - Headless Chrome never completes IndexedDB under `--virtual-time-budget`, so the test runners drive Chrome in real time over the DevTools protocol.
  - Every suite starts from a fresh, empty profile.
- **After the final review:**
  - **Refresh.** A refresh within half a second of an edit writes the edit straight away. A normal save can't finish while the page is unloading.
  - **App updates.**
    - The fingerprint includes the app's code, so code-only updates also take the update path.
    - That path keeps the new version's exam definitions, and adds any new findings or tools at their defaults.
    - If it fails, the patient opens blank with a "couldn't be restored" banner instead of breaking start-up.
  - **What counts as a change.** Expanding or collapsing a section is not a change.
  - **Save warning.** A red warning shows whenever patients can't be saved.
  - **Scroll.** Switching patients keeps each patient's scroll position.
  - **Two copies opened together** no longer both lock.
  - **Names.**
    - Names are compared after Unicode normalisation (NFC), so fadas pasted in decomposed form still match.
    - `ʼ`, `´` and `` ` `` count as apostrophes.
    - Only Irish prefixes (Ó, O', Ní, Mac, Mc, Nic, Uí, Mhic, Mag) can start a name, so "Di Murphy" is labelled "Murphy".
    - When two patients share a surname and initial (John and James Murphy), their labels use full first names.
    - Each tab shows the full name on hover.
