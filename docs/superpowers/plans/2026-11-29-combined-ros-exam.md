# Combined ROS and Exam Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Merge the ROS tab into the exam page and preload a pertinent ROS list for each chief complaint.

**Architecture:** Everything stays in `index.html`. `rosState` remains the only store of ROS answers. A finding can be drawn twice (the pertinent list and Other systems), and both rows read and write the same entry. Rows are found through `data-sys` / `data-finding` attributes instead of IDs. A central `COMPLAINT_ROS` table defines each complaint's pertinent list.

**Tech Stack:** Plain HTML/CSS/JS in one file. Tests run real clicks in headless Microsoft Edge through a small Node runner.

**Spec:** `docs/superpowers/specs/2026-11-29-combined-ros-exam-design.md`

## Global Constraints

- Single file: `index.html`. No new runtime files and no libraries.
- File uses CRLF line endings. Keep them.
- British spelling in all user-facing text (oedema, haemoptysis, paraesthesia).
- Pertinent items start as "does not complain of" (state 1). Tap cycle: 1 → 2 → 0 → 1.
- Other systems items start blank (state 0). Tap cycle: 0 → 1 → 2 → 0.
- Closing sentence, exactly: `All other systems reviewed and negative except as noted in the HPI.` It is behind a switch, off by default.
- If nothing is answered and the switch is off, the REVIEW OF SYSTEMS section is left out of the note.
- Note format for answered findings is unchanged: `Review of systems is notable for: <System>: patient complains of X. Patient does not complain of Y. <System>: ...`
- Clarification of the spec: when the complaint changes, items in both the old and new lists keep their answers. Only items that drop out of the list are cleared.
- Commits: only when the user asks. Each task ends at a checkpoint instead.

## Test setup

Tests live in the session scratchpad, not the repo, like the existing suites:

```
SP="C:/Users/PAT'SL~1/AppData/Local/Temp/claude/a2a0cf3cb954911b/02ad89fb-c0ce-49a3-ba5a-e3bf08317610/scratchpad"
SRC="c:/Users/Pat's Laptop/OneDrive/Documents/ed-scribe/index.html"
```

The existing suites `abscess.test.js`, `tools.test.js`, `gi.test.js` and `age.test.js` in `$SP` must keep passing. Run each as `node "$SP/<name>.test.js" "$SRC"`.

---

### Task 1: Shared test runner, new ROS findings and the COMPLAINT_ROS table

**Files:**
- Create: `$SP/run-browser-test.js`, `$SP/ros-data.body.js`
- Modify: `index.html`. The `ROS_SYSTEMS` constant gets new findings, and `COMPLAINT_ROS` is added directly after `ROS_SYSTEMS`.

**Interfaces:**
- Produces: `COMPLAINT_ROS: { [complaintKey]: Array<[sysKey, finding, ('F'|'M')?]> }` and the helper `rosGroup(groups)`.
- Produces: `run-browser-test.js <body.js> <index.html>`. It injects a `browserTests()` function, runs the page in headless Edge, prints PASS/FAIL lines and exits non-zero on any FAIL.

- [ ] **Step 1: Create the shared runner** `$SP/run-browser-test.js`

```js
// Usage: node run-browser-test.js <test-body.js> <index.html>
// The body file defines browserTests(), which appends <pre id="test-results"> with PASS/FAIL lines.
const fs = require('fs');
const path = require('path');
const { execFileSync } = require('child_process');
const { pathToFileURL } = require('url');

const body = fs.readFileSync(process.argv[2], 'utf8');
const html = fs.readFileSync(process.argv[3], 'utf8');
const page = path.join(__dirname, 'harness-' + path.basename(process.argv[2], '.js') + '.html');
fs.writeFileSync(page, html.replace('</body>', () =>
  `<script>${body}\nwindow.addEventListener('load', browserTests);</script></body>`));
const edge = ['C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe',
  'C:/Program Files/Microsoft/Edge/Application/msedge.exe'].find(fs.existsSync);
const dom = execFileSync(edge, ['--headless', '--disable-gpu', '--user-data-dir=' + path.join(__dirname, 'edge-profile'),
  '--virtual-time-budget=3000', '--dump-dom', pathToFileURL(page).href],
  { encoding: 'utf8', maxBuffer: 32e6, stdio: ['ignore', 'pipe', 'ignore'] });
const m = dom.match(/<pre id="test-results">([\s\S]*?)<\/pre>/);
console.log(m ? m[1] : 'NO RESULTS');
process.exit(m && !m[1].includes('FAIL') ? 0 : 1);
```

- [ ] **Step 2: Write the failing data test** `$SP/ros-data.body.js`

```js
function browserTests() {
  const results = [];
  const check = (name, ok, got) => results.push((ok ? 'PASS ' : 'FAIL ') + name + (ok ? '' : ' :: ' + got));
  try {
    const NEW = {
      cardiovascular: ['pain radiating to arm, jaw or back'],
      constitutional: ['diaphoresis'],
      neuro: ['saddle anaesthesia', 'tongue biting', 'loss of consciousness'],
      gi: ['faecal incontinence', 'unable to tolerate oral fluids', 'haematemesis or coffee-ground vomiting', 'melaena or black stools'],
      msk: ['neck stiffness'],
      ent: ['throat tightness'],
      eyes: ['foreign body sensation'],
      skin: ['skin pain or tenderness', 'blistering or skin peeling', 'spreading redness', 'discharge or drainage from the area'],
      gu: ['reduced urine output']
    };
    Object.entries(NEW).forEach(([sys, list]) => list.forEach(f =>
      check(`new finding ${sys}: ${f}`, ROS_SYSTEMS[sys].findings.includes(f), 'missing')));
    const exists = (sys, f) => ROS_SYSTEMS[sys] && (ROS_SYSTEMS[sys].findings.includes(f) || f in (ROS_SYSTEMS[sys].detailedFindings || {}));
    const complaints = [...document.querySelectorAll('#complaint-select option')].map(o => o.value).filter(v => v !== 'none');
    check('22 complaints', complaints.length === 22, complaints.length);
    complaints.forEach(c => {
      const list = COMPLAINT_ROS[c];
      check('list for ' + c, Array.isArray(list) && list.length >= 8 && list.length <= 18, list && list.length);
      (list || []).forEach(([sys, f, sex]) => check(`${c}: ${sys}/${f}`, exists(sys, f) && (!sex || sex === 'F' || sex === 'M'), 'unknown finding or sex flag'));
      const keys = (list || []).map(([s, f]) => s + '|' + f);
      check(c + ' has no duplicates', new Set(keys).size === keys.length, 'duplicate');
    });
    check('chest pain list omits chest pain', !COMPLAINT_ROS.chest_pain.some(([, f]) => f === 'chest pain'), 'present');
    check('chest pain list has 15 items', COMPLAINT_ROS.chest_pain.length === 15, COMPLAINT_ROS.chest_pain.length);
    const flags = COMPLAINT_ROS.abdo_pain.filter(e => e[2]).map(e => e[1] + ':' + e[2]).join();
    check('abdominal pain sex flags', flags === 'vaginal bleeding (abnormal):F,vaginal discharge:F,testicular pain:M', flags);
  } catch (e) { results.push('FAIL exception :: ' + e.message); }
  const pre = document.createElement('pre');
  pre.id = 'test-results';
  pre.textContent = results.join('\n');
  document.body.appendChild(pre);
}
```

- [ ] **Step 3: Run it and confirm it fails**

Run: `node "$SP/run-browser-test.js" "$SP/ros-data.body.js" "$SRC"`
Expected: FAIL lines for every new finding, then `FAIL exception :: COMPLAINT_ROS is not defined`.

- [ ] **Step 4: Add the new findings to `ROS_SYSTEMS`**

Append these strings to the end of each system's `findings` array (not to `detailedFindings`):

| System key | Append to `findings` |
|---|---|
| `constitutional` | `'diaphoresis'` |
| `eyes` | `'foreign body sensation'` |
| `ent` | `'throat tightness'` |
| `cardiovascular` | `'pain radiating to arm, jaw or back'` |
| `gi` | `'faecal incontinence','unable to tolerate oral fluids','haematemesis or coffee-ground vomiting','melaena or black stools'` |
| `gu` | `'reduced urine output'` |
| `msk` | `'neck stiffness'` |
| `skin` | `'skin pain or tenderness','blistering or skin peeling','spreading redness','discharge or drainage from the area'` |
| `neuro` | `'saddle anaesthesia','tongue biting','loss of consciousness'` |

For example, `constitutional`'s line becomes:

```js
    findings: ['fever','chills','night sweats','fatigue','unintentional weight loss','unintentional weight gain','malaise','loss of appetite','rigors','heat or cold intolerance','diaphoresis']
```

- [ ] **Step 5: Add `COMPLAINT_ROS` directly after the closing `};` of `ROS_SYSTEMS`**

```js
// Pertinent ROS per chief complaint. Each entry: [system key, finding, optional 'F' or 'M' for sex-specific items].
// Written as {system: ['finding', 'finding|F', ...]}; system order is the display order.
function rosGroup(groups) {
  return Object.entries(groups).flatMap(([sys, items]) => items.map(item => {
    const [finding, sex] = item.split('|');
    return sex ? [sys, finding, sex] : [sys, finding];
  }));
}

const COMPLAINT_ROS = {
  chest_pain: rosGroup({
    cardiovascular: ['exertional chest pain','pain radiating to arm, jaw or back','palpitations','syncope or near-syncope','orthopnoea','paroxysmal nocturnal dyspnoea','leg swelling or oedema'],
    respiratory: ['shortness of breath','cough','haemoptysis','pleuritic chest pain'],
    constitutional: ['fever','diaphoresis'],
    gi: ['nausea','heartburn or reflux']
  }),
  sob: rosGroup({
    respiratory: ['cough','productive cough','haemoptysis','wheezing','stridor','pleuritic chest pain'],
    cardiovascular: ['chest pain','palpitations','orthopnoea','paroxysmal nocturnal dyspnoea','leg swelling or oedema'],
    constitutional: ['fever','chills']
  }),
  abdo_pain: rosGroup({
    gi: ['nausea','vomiting','diarrhoea','constipation','rectal bleeding','abdominal bloating','loss of appetite'],
    gu: ['dysuria','haematuria','vaginal bleeding (abnormal)|F','vaginal discharge|F','testicular pain|M'],
    constitutional: ['fever','chills'],
    cardiovascular: ['chest pain']
  }),
  back_pain: rosGroup({
    neuro: ['limb weakness','numbness or paraesthesia','saddle anaesthesia'],
    gu: ['urinary incontinence','difficulty voiding','dysuria','haematuria','flank pain'],
    gi: ['faecal incontinence','abdominal pain'],
    constitutional: ['fever','unintentional weight loss','night sweats'],
    msk: ['gait difficulty']
  }),
  syncope: rosGroup({
    cardiovascular: ['palpitations','chest pain'],
    respiratory: ['shortness of breath'],
    neuro: ['headache','dizziness or vertigo','seizures','tongue biting','confusion or cognitive change','limb weakness','speech difficulty'],
    gu: ['urinary incontinence','vaginal bleeding (abnormal)|F'],
    gi: ['rectal bleeding']
  }),
  headache: rosGroup({
    neuro: ['limb weakness','numbness or paraesthesia','speech difficulty','confusion or cognitive change','seizures','balance problems'],
    eyes: ['visual changes','double vision','photophobia'],
    constitutional: ['fever'],
    msk: ['neck stiffness'],
    gi: ['nausea','vomiting']
  }),
  ams: rosGroup({
    constitutional: ['fever'],
    neuro: ['headache','seizures','limb weakness','speech difficulty','facial droop'],
    respiratory: ['cough','shortness of breath'],
    gu: ['dysuria'],
    gi: ['vomiting','diarrhoea'],
    psych: ['auditory hallucinations','visual hallucinations','substance use concerns']
  }),
  trauma: rosGroup({
    neuro: ['loss of consciousness','headache','confusion or cognitive change','numbness or paraesthesia','limb weakness'],
    eyes: ['visual changes'],
    msk: ['neck pain','back pain'],
    cardiovascular: ['chest pain'],
    respiratory: ['shortness of breath'],
    gi: ['abdominal pain','vomiting'],
    gu: ['haematuria']
  }),
  stroke: rosGroup({
    neuro: ['facial droop','speech difficulty','limb weakness','numbness or paraesthesia','balance problems','dizziness or vertigo','headache','confusion or cognitive change','seizures'],
    eyes: ['vision loss','double vision'],
    ent: ['dysphagia'],
    cardiovascular: ['palpitations','chest pain']
  }),
  uro: rosGroup({
    gu: ['dysuria','urinary frequency','urinary urgency','haematuria','suprapubic pain','flank pain','difficulty voiding','urethral discharge|M','vaginal discharge|F','testicular pain|M'],
    constitutional: ['fever','chills'],
    gi: ['nausea','vomiting']
  }),
  palp: rosGroup({
    cardiovascular: ['chest pain','syncope or near-syncope','exertional dyspnea'],
    respiratory: ['shortness of breath'],
    neuro: ['dizziness or vertigo','presyncope'],
    endo: ['heat or cold intolerance','excessive sweating'],
    constitutional: ['unintentional weight loss'],
    psych: ['anxiety','substance use concerns']
  }),
  anaphylaxis: rosGroup({
    skin: ['rash','urticaria or hives','pruritus or itching'],
    allergy: ['angioedema'],
    ent: ['throat tightness','hoarseness','dysphagia'],
    respiratory: ['shortness of breath','wheezing','stridor'],
    gi: ['nausea','vomiting','abdominal pain'],
    neuro: ['presyncope']
  }),
  eye: rosGroup({
    eyes: ['eye pain','eye redness','eye discharge','photophobia','blurred vision','vision loss','double vision','floaters or flashes','foreign body sensation'],
    neuro: ['headache'],
    gi: ['nausea']
  }),
  neck_pain: rosGroup({
    msk: ['neck stiffness','limited range of motion'],
    neuro: ['numbness or paraesthesia','limb weakness','headache','gait instability','dizziness or vertigo'],
    constitutional: ['fever','unintentional weight loss','night sweats'],
    ent: ['sore throat','dysphagia'],
    gu: ['urinary incontinence']
  }),
  dvt: rosGroup({
    respiratory: ['shortness of breath','pleuritic chest pain','haemoptysis'],
    cardiovascular: ['chest pain','palpitations','syncope or near-syncope'],
    heme: ['blood clot history'],
    skin: ['skin colour change'],
    constitutional: ['fever','unintentional weight loss']
  }),
  rash: rosGroup({
    skin: ['pruritus or itching','skin pain or tenderness','blistering or skin peeling','urticaria or hives'],
    ent: ['mouth sores'],
    eyes: ['eye redness'],
    allergy: ['angioedema'],
    constitutional: ['fever','malaise'],
    msk: ['joint pain'],
    respiratory: ['shortness of breath'],
    heme: ['petechiae or purpura']
  }),
  urti: rosGroup({
    ent: ['sore throat','nasal congestion','rhinorrhoea','ear pain','odynophagia','hoarseness','facial pain or pressure'],
    respiratory: ['cough','shortness of breath','wheezing'],
    constitutional: ['fever','chills'],
    msk: ['muscle aches or myalgia'],
    neuro: ['headache']
  }),
  nvd: rosGroup({
    gi: ['nausea','vomiting','diarrhoea','abdominal pain','rectal bleeding','unable to tolerate oral fluids'],
    gu: ['reduced urine output'],
    constitutional: ['fever','chills'],
    neuro: ['presyncope','headache']
  }),
  joint_pain: rosGroup({
    msk: ['joint swelling','joint stiffness','muscle aches or myalgia','limited range of motion'],
    constitutional: ['fever','chills'],
    skin: ['rash'],
    eyes: ['eye redness'],
    gu: ['dysuria','urethral discharge|M','vaginal discharge|F'],
    gi: ['diarrhoea']
  }),
  substance: rosGroup({
    psych: ['suicidal ideation','homicidal ideation','self-harm','depression or low mood','anxiety','agitation','auditory hallucinations','visual hallucinations'],
    neuro: ['seizures','tremor'],
    cardiovascular: ['chest pain','palpitations'],
    gi: ['nausea','vomiting']
  }),
  abscess: rosGroup({
    constitutional: ['fever','chills','rigors'],
    skin: ['spreading redness','discharge or drainage from the area'],
    heme: ['lymph node swelling'],
    endo: ['polydipsia (excess thirst)','polyuria (excess urination)'],
    psych: ['substance use concerns']
  }),
  gi_bleed: rosGroup({
    gi: ['haematemesis or coffee-ground vomiting','melaena or black stools','rectal bleeding','abdominal pain','heartburn or reflux','change in bowel habit'],
    cardiovascular: ['syncope or near-syncope','palpitations','chest pain'],
    respiratory: ['shortness of breath'],
    constitutional: ['unintentional weight loss','fatigue'],
    heme: ['easy bruising']
  })
};
```

- [ ] **Step 6: Run the data test again**

Run: `node "$SP/run-browser-test.js" "$SP/ros-data.body.js" "$SRC"`
Expected: every line PASS, exit 0. Then run the four existing suites. All must pass.

- [ ] **Step 7: Checkpoint.** Do not commit unless the user asks.

---

### Task 2: One Assessment page, Other systems list, new ROS output and closing switch

**Files:**
- Modify: `index.html`. This covers the tab bar, the ROS panel (removed), the exam panel markup, the CSS, the ROS state variables, the ROS functions from `initROS` through `updateSystemDot`, `showTab`, the ROS part of `generateOutput`, and the ROS part of `resetAll`.
- Create: `$SP/ros-layout.body.js`

**Interfaces:**
- Consumes: `ROS_SYSTEMS`, `rosState`, `rosDetailState`, `joinAnd`, `capitalizeFirst`, `updateDot`, `markExamDirty`, `toggleSection`.
- Produces:
  - `rosRowHTML(sysKey, finding, ctx)`, where `ctx` is `'pertinent'` or `'other'`. Returns the row markup with `data-sys`, `data-finding` and `data-ctx`.
  - `tapRosFinding(row)`
  - `paintRosFinding(sysKey, finding)`, which redraws every copy of a finding and its detail inputs from state.
  - `clearRosFinding(sysKey, finding)`
  - `setRosDetail(el, value)` and `toggleRosDetailChip(chipEl)`
  - `sysFindings(sysKey)`, which returns the plain findings followed by the detailed ones.
  - `rosElements(sysKey, finding, selector)`
  - `toggleRosClosing()`, `resetROS()`, and `generateROSOutput()`, which returns a string.
  - Globals: `rosClosingEnabled`, `NEXT_ROS_STATE`.

- [ ] **Step 1: Write the failing layout test** `$SP/ros-layout.body.js`

```js
function browserTests() {
  const results = [];
  const check = (name, ok, got) => results.push((ok ? 'PASS ' : 'FAIL ') + name + (ok ? '' : ' :: ' + got));
  const $ = s => document.querySelector(s);
  const rows = (sys, f, ctx) => [...document.querySelectorAll('.finding-row')]
    .filter(r => r.dataset.sys === sys && r.dataset.finding === f && (!ctx || r.dataset.ctx === ctx));
  const tap = (sys, f, ctx) => rows(sys, f, ctx)[0].click();
  const status = (sys, f, ctx) => rows(sys, f, ctx)[0].querySelector('.finding-status').textContent;
  const note = () => { generateOutput(); return $('#output-area').textContent; };
  const has = (name, text) => { const n = note(); check(name, n.includes(text), n.replace(/\n/g, ' | ')); };
  const lacks = (name, re) => { const n = note(); check(name, !re.test(n), n.replace(/\n/g, ' | ')); };
  const HEADER = 'REVIEW OF SYSTEMS\n' + '-'.repeat(40) + '\n';
  try {
    check('three tabs', [...document.querySelectorAll('.tab')].map(t => t.textContent).join() === 'Assessment,POCUS,Output',
      [...document.querySelectorAll('.tab')].map(t => t.textContent).join());
    check('ROS panel removed', !$('#panel-ros'), 'present');
    check('Assessment active on load', $('#panel-exam').classList.contains('active') && $('.tab.active').textContent === 'Assessment', $('.tab.active') && $('.tab.active').textContent);
    const order = ['#complaint-select', '#ros-other-systems', '#toggle-ros-closing', '#pt-age-num', '#complaint-module-container'].map(s => $(s));
    check('page order', order.every((el, i) => el && (i === 0 || (order[i - 1].compareDocumentPosition(el) & Node.DOCUMENT_POSITION_FOLLOWING))), 'wrong order or missing');
    check('14 systems listed', document.querySelectorAll('#ros-other-systems > .section').length === 14, document.querySelectorAll('#ros-other-systems > .section').length);
    check('no per-system toggles', !$('#ros-other-systems .toggle'), 'toggle present');
    check('new finding shown', rows('neuro', 'tongue biting', 'other').length === 1, 'missing');
    check('items start blank', status('ent', 'sore throat', 'other') === '–', status('ent', 'sore throat', 'other'));
    lacks('empty ROS left out of note', /REVIEW OF SYSTEMS/);

    tap('ent', 'sore throat', 'other');
    check('first tap: NEG', status('ent', 'sore throat', 'other') === 'NEG', status('ent', 'sore throat', 'other'));
    has('NEG in note', HEADER + 'Review of systems is notable for: ENT: Patient does not complain of sore throat.');
    tap('ent', 'sore throat', 'other');
    check('second tap: POS', status('ent', 'sore throat', 'other') === 'POS', status('ent', 'sore throat', 'other'));
    has('POS in note', 'ENT: patient complains of sore throat.');
    tap('ent', 'sore throat', 'other');
    check('third tap: blank', status('ent', 'sore throat', 'other') === '–', status('ent', 'sore throat', 'other'));
    lacks('blank leaves note', /sore throat/);

    tap('cardiovascular', 'leg swelling or oedema', 'other');
    tap('cardiovascular', 'leg swelling or oedema', 'other');
    const row = rows('cardiovascular', 'leg swelling or oedema', 'other')[0];
    check('detail opens on POS', row.querySelector('.ros-detail').style.display === 'block', row.querySelector('.ros-detail').style.display);
    row.querySelector('[data-field="laterality"] .chip[data-value="left"]').click();
    has('detail in note', 'Cardiovascular: patient complains of leg swelling or oedema (left).');
    check('dot shows positive', $('#dot-cardiovascular').classList.contains('partial'), $('#dot-cardiovascular').className);
    tap('ent', 'hoarseness', 'other');
    has('systems in one line, in system order', 'ENT: Patient does not complain of hoarseness. Cardiovascular: patient complains of leg swelling or oedema (left).');

    $('#toggle-ros-closing').click();
    has('closing after findings', 'leg swelling or oedema (left).\nAll other systems reviewed and negative except as noted in the HPI.');

    resetAll();
    check('reset turns closing off', !$('#toggle-ros-closing').classList.contains('on'), 'still on');
    lacks('reset clears ROS', /REVIEW OF SYSTEMS/);
    check('reset clears detail chips', !rows('cardiovascular', 'leg swelling or oedema', 'other')[0].querySelector('.chip.selected'), 'chip still selected');
    $('#toggle-ros-closing').click();
    has('closing alone', HEADER + 'All other systems reviewed and negative except as noted in the HPI.');
    $('#toggle-ros-closing').click();

    showTab('pocus');
    check('tab switch', $('#panel-pocus').classList.contains('active') && $('.tab.active').textContent === 'POCUS', $('.tab.active').textContent);
    showTab('exam');
  } catch (e) { results.push('FAIL exception :: ' + e.message); }
  const pre = document.createElement('pre');
  pre.id = 'test-results';
  pre.textContent = results.join('\n');
  document.body.appendChild(pre);
}
```

- [ ] **Step 2: Run it and confirm it fails**

Run: `node "$SP/run-browser-test.js" "$SP/ros-layout.body.js" "$SRC"`
Expected: `FAIL three tabs :: ROS,Exam,POCUS,Output` and more failures.

- [ ] **Step 3: Tab bar.** Replace the four buttons inside `<div class="tab-bar">` with:

```html
  <button class="tab active" onclick="showTab('exam')">Assessment</button>
  <button class="tab" onclick="showTab('pocus')">POCUS</button>
  <button class="tab" onclick="showTab('output')">Output</button>
```

- [ ] **Step 4: Remove the ROS panel.** Delete everything from `<div id="panel-ros" class="panel active">` to `</div><!-- end ros panel -->` inclusive. Change `<div id="panel-exam" class="panel">` to `<div id="panel-exam" class="panel active">`.

- [ ] **Step 5: Exam panel.** Make three edits:

(a) Replace the info box text inside `#panel-exam` with:

```html
    Choose the chief complaint first: it loads the pertinent review of systems and the focused exam. ROS: pertinent questions start as NEG; tap for POS, again to omit. Exam: tap once to mark ABNORMAL (orange), twice to OMIT (strikethrough), again to restore NORMAL.
```

(b) Cut the whole `<!-- Complaint Module selector -->` section (from that comment through the `</div>` that closes its `.section`) and paste it directly after the info box. Rename its title text `Complaint Module` to `Chief Complaint` and its field label `Select complaint` to `Select chief complaint`.

(c) Directly after that moved section, insert the ROS block:

```html
  <!-- Review of systems -->
  <div class="section">
    <div class="section-header open" onclick="toggleSection(this)">
      <div class="section-title"><div class="section-dot active" id="dot-ros"></div>Review of Systems</div>
      <span class="chevron" style="transform:rotate(180deg)">▼</span>
    </div>
    <div class="section-body open">
      <div style="font-size:15px;color:var(--text3);margin-bottom:10px;">Pertinent questions start as NEG: tap for POS, again to omit, again for NEG. Other systems start blank: tap for NEG, then POS, then blank.</div>
      <div id="ros-pertinent" class="ros-pertinent" style="display:none;"></div>
      <div class="sub-label" style="margin:12px 0 6px;">Other systems</div>
      <div id="ros-other-systems"></div>
      <div style="display:flex;align-items:center;justify-content:space-between;gap:10px;margin-top:12px;background:var(--surface2);padding:8px 10px;border-radius:8px;">
        <span style="font-size:15px;">All other systems reviewed and negative except as noted in the HPI</span>
        <div class="toggle" id="toggle-ros-closing" onclick="toggleRosClosing()"></div>
      </div>
    </div>
  </div>
```

- [ ] **Step 6: CSS.** Add after the `.finding-status.complained` rule:

```css
  .finding-row.omitted .finding-text { text-decoration: line-through; opacity: 0.5; }
  .ros-pertinent { border-left: 3px solid var(--accent); padding-left: 8px; margin-bottom: 8px; }
```

- [ ] **Step 7: State variables.** Delete the line `const rosSystems = {};  // true = included in full ROS` and the line `let rosMode = 'focused';`.

- [ ] **Step 8: Replace the ROS functions.** Delete the old `initROS` function, and everything from `function setRosMode(mode) {` up to (not including) `function updateDot(id, state) {`. That removes `setRosMode`, `toggleSystem`, `buildSystemBody`, `cycleRosFinding`, `updateRosDetail`, `toggleRosChip` and `updateSystemDot`. Put this in the old `initROS` position:

```js
// ============================================================
// REVIEW OF SYSTEMS
// ============================================================
// rosState[sys][finding]: 0 = blank / omitted, 1 = does not complain of, 2 = complains of.
// A finding can be drawn twice (pertinent list and Other systems); both rows share rosState.

let rosClosingEnabled = false;
const NEXT_ROS_STATE = { pertinent: {1:2, 2:0, 0:1}, other: {0:1, 1:2, 2:0} };
const ROS_INPUT_STYLE = 'width:100%;padding:6px;font-size:15px;border-radius:4px;border:1px solid var(--border);background:var(--surface);color:var(--text);';

function escAttr(s) {
  return String(s).replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;');
}

function sysFindings(sysKey) {
  const sys = ROS_SYSTEMS[sysKey];
  return [...sys.findings, ...Object.keys(sys.detailedFindings || {})];
}

function rosElements(sysKey, finding, selector) {
  return [...document.querySelectorAll(selector)].filter(el => el.dataset.sys === sysKey && el.dataset.finding === finding);
}

function initROS() {
  let html = '';
  Object.entries(ROS_SYSTEMS).forEach(([sysKey, sys]) => {
    rosState[sysKey] = {};
    rosDetailState[sysKey] = {};
    sysFindings(sysKey).forEach(f => { rosState[sysKey][f] = 0; });
    html += `<div class="section" id="sys-${sysKey}">
      <div class="section-header" onclick="toggleSection(this)">
        <div class="section-title"><div class="section-dot" id="dot-${sysKey}"></div>${sys.label}</div>
        <span class="chevron">▼</span>
      </div>
      <div class="section-body">${sysFindings(sysKey).map(f => rosRowHTML(sysKey, f, 'other')).join('')}</div>
    </div>`;
  });
  document.getElementById('ros-other-systems').innerHTML = html;
}

function rosRowHTML(sysKey, finding, ctx) {
  const detail = (ROS_SYSTEMS[sysKey].detailedFindings || {})[finding];
  const data = `data-sys="${sysKey}" data-finding="${escAttr(finding)}"`;
  let html = `<div class="finding-row" ${data} data-ctx="${ctx}" onclick="tapRosFinding(this)">
    <div class="finding-status">–</div>
    <div style="flex:1;"><div class="finding-text">${capitalizeFirst(finding)}</div>`;
  if (detail) {
    // 'multi-dropdown' (shortness of breath) had no working UI before; it is shown as chips
    const fields = detail.type === 'select' ? [{name:'select', type:'select', options:detail.options, hideLabel:true}]
      : detail.type === 'multi-dropdown' ? [{name:'details', type:'chips', options:detail.options, hideLabel:true}]
      : detail.type === 'fields' ? detail.fields.map(name => ({name, type:'text'}))
      : detail.fields || [];
    html += `<div class="ros-detail" onclick="event.stopPropagation()" style="display:none;margin-top:6px;padding:8px;background:var(--surface2);border-radius:6px;">`;
    fields.forEach(fd => {
      const fdata = `${data} data-field="${escAttr(fd.name)}"`;
      html += `<div style="margin-bottom:6px;">`;
      if (!fd.hideLabel) html += `<label style="font-size:14px;color:var(--text2);display:block;margin-bottom:2px;">${capitalizeFirst(fd.name)}:</label>`;
      if (fd.type === 'select') {
        html += `<select ${fdata} onchange="setRosDetail(this, this.value)" style="${ROS_INPUT_STYLE}"><option value="">-- Select --</option>`
          + fd.options.map(o => `<option value="${escAttr(o)}">${capitalizeFirst(o)}</option>`).join('') + `</select>`;
      } else if (fd.type === 'text') {
        html += `<input type="text" ${fdata} onchange="setRosDetail(this, this.value)" placeholder="Enter ${escAttr(fd.name)}" style="${ROS_INPUT_STYLE}">`;
      } else if (fd.type === 'chips') {
        html += `<div class="chip-list" ${fdata}>`
          + fd.options.map(o => `<div class="chip" data-value="${escAttr(o)}" onclick="toggleRosDetailChip(this)">${capitalizeFirst(o)}</div>`).join('') + `</div>`;
      }
      html += `</div>`;
    });
    html += `</div>`;
  }
  return html + `</div></div>`;
}

function tapRosFinding(row) {
  const {sys, finding, ctx} = row.dataset;
  rosState[sys][finding] = NEXT_ROS_STATE[ctx][rosState[sys][finding]];
  paintRosFinding(sys, finding);
  markExamDirty();
}

// Redraw every copy of a finding (status, omitted style, detail panel and detail values) from state
function paintRosFinding(sys, finding) {
  const state = rosState[sys][finding];
  rosElements(sys, finding, '.finding-row').forEach(row => {
    const status = row.querySelector('.finding-status');
    status.textContent = state === 2 ? 'POS' : state === 1 ? 'NEG' : '–';
    status.className = 'finding-status' + (state === 2 ? ' complained' : state === 1 ? ' not-complained' : '');
    row.classList.toggle('omitted', state === 0 && row.dataset.ctx === 'pertinent');
    const detail = row.querySelector('.ros-detail');
    if (detail) detail.style.display = state === 2 ? 'block' : 'none';
  });
  const details = rosDetailState[sys][finding] || {};
  rosElements(sys, finding, '[data-field]').forEach(el => {
    const value = details[el.dataset.field] || '';
    if (el.classList.contains('chip-list')) {
      const chosen = value ? value.split(', ') : [];
      el.querySelectorAll('.chip').forEach(c => c.classList.toggle('selected', chosen.includes(c.dataset.value)));
    } else {
      el.value = value;
    }
  });
  updateSystemDot(sys);
}

function clearRosFinding(sys, finding) {
  rosState[sys][finding] = 0;
  delete rosDetailState[sys][finding];
  paintRosFinding(sys, finding);
}

function setRosDetail(el, value) {
  const {sys, finding, field} = el.dataset;
  if (!rosDetailState[sys][finding]) rosDetailState[sys][finding] = {};
  rosDetailState[sys][finding][field] = value;
  paintRosFinding(sys, finding);
  markExamDirty();
}

function toggleRosDetailChip(chip) {
  chip.classList.toggle('selected');
  const list = chip.parentElement;
  setRosDetail(list, [...list.querySelectorAll('.chip.selected')].map(c => c.dataset.value).join(', '));
}

function updateSystemDot(sys) {
  const states = Object.values(rosState[sys]);
  updateDot('dot-' + sys, states.includes(2) ? 'complained' : states.includes(1) ? 'active' : 'off');
}

function toggleRosClosing() {
  rosClosingEnabled = !rosClosingEnabled;
  document.getElementById('toggle-ros-closing').classList.toggle('on', rosClosingEnabled);
  markExamDirty();
}

function resetROS() {
  Object.keys(ROS_SYSTEMS).forEach(sys => {
    Object.keys(rosState[sys]).forEach(f => { rosState[sys][f] = 0; });
    rosDetailState[sys] = {};
  });
  rosClosingEnabled = false;
  document.getElementById('toggle-ros-closing').classList.remove('on');
  Object.keys(ROS_SYSTEMS).forEach(sys => sysFindings(sys).forEach(f => paintRosFinding(sys, f)));
}

function generateROSOutput() {
  const lines = [];
  Object.entries(ROS_SYSTEMS).forEach(([sysKey, sys]) => {
    const complained = [];
    const denied = [];
    Object.entries(rosState[sysKey]).forEach(([finding, state]) => {
      if (state === 2) {
        const details = Object.values(rosDetailState[sysKey][finding] || {}).filter(Boolean);
        complained.push(details.length ? `${finding} (${details.join(', ')})` : finding);
      } else if (state === 1) {
        denied.push(finding);
      }
    });
    if (!complained.length && !denied.length) return;
    const parts = [];
    if (complained.length) parts.push('patient complains of ' + joinAnd(complained) + '.');
    if (denied.length) parts.push('Patient does not complain of ' + joinAnd(denied) + '.');
    lines.push(sys.label + ': ' + parts.join(' '));
  });
  if (!lines.length && !rosClosingEnabled) return '';
  let text = 'REVIEW OF SYSTEMS\n' + '-'.repeat(40) + '\n';
  if (lines.length) text += 'Review of systems is notable for: ' + lines.join(' ') + '\n';
  if (rosClosingEnabled) text += 'All other systems reviewed and negative except as noted in the HPI.\n';
  return text;
}
```

- [ ] **Step 9: `showTab`.** Replace the whole function with:

```js
function showTab(name) {
  document.querySelectorAll('.panel').forEach(p => p.classList.toggle('active', p.id === 'panel-' + name));
  document.querySelectorAll('.tab').forEach(t => t.classList.toggle('active', t.getAttribute('onclick') === `showTab('${name}')`));
}
```

- [ ] **Step 10: `generateOutput`.** Replace everything from the line `  // ----- ROS -----` up to (not including) `  // ----- PHYSICAL EXAM -----` with:

```js
  // ----- ROS -----
  output += generateROSOutput();

```

- [ ] **Step 11: `resetAll`.** Replace everything from `  // Reset ROS` up to (not including) `  // Reset exam` with:

```js
  // Reset ROS
  resetROS();

```

- [ ] **Step 12: Run the layout test**

Run: `node "$SP/run-browser-test.js" "$SP/ros-layout.body.js" "$SRC"`
Expected: all PASS. Then run `ros-data.body.js` and the four existing suites. All must pass.

- [ ] **Step 13: Checkpoint.** Do not commit unless the user asks.

---

### Task 3: Pertinent ROS list per chief complaint

**Files:**
- Modify: `index.html`. This adds the pertinent functions after `generateROSOutput`, hooks into `loadComplaintModule` and the `pt-sex` select, and extends `resetROS`.
- Create: `$SP/ros-pertinent.body.js`

**Interfaces:**
- Consumes: `COMPLAINT_ROS` (Task 1), plus `rosRowHTML`, `paintRosFinding`, `clearRosFinding`, `sysFindings` and `resetROS` (Task 2). Also uses `getComplaintLabel`.
- Produces: `pertinentFor(complaint)`, which returns the entries filtered by the current sex. Also `applyPertinentROS()`, `renderPertinentROS(complaint, items)`, and the global `pertinentKeys` (an array of `'sys|finding'` strings).

- [ ] **Step 1: Write the failing pertinent test** `$SP/ros-pertinent.body.js`

```js
function browserTests() {
  const results = [];
  const check = (name, ok, got) => results.push((ok ? 'PASS ' : 'FAIL ') + name + (ok ? '' : ' :: ' + got));
  const $ = s => document.querySelector(s);
  const rows = (sys, f, ctx) => [...document.querySelectorAll('.finding-row')]
    .filter(r => r.dataset.sys === sys && r.dataset.finding === f && (!ctx || r.dataset.ctx === ctx));
  const tap = (sys, f, ctx) => rows(sys, f, ctx)[0].click();
  const status = (sys, f, ctx) => rows(sys, f, ctx)[0].querySelector('.finding-status').textContent;
  const pertinentRows = () => [...document.querySelectorAll('#ros-pertinent .finding-row')];
  const select = v => { $('#complaint-select').value = v; loadComplaintModule(); };
  const setSex = v => { $('#pt-sex').value = v; $('#pt-sex').dispatchEvent(new Event('change')); };
  const note = () => { generateOutput(); return $('#output-area').textContent; };
  const has = (name, text) => { const n = note(); check(name, n.includes(text), n.replace(/\n/g, ' | ')); };
  const lacks = (name, re) => { const n = note(); check(name, !re.test(n), n.replace(/\n/g, ' | ')); };
  try {
    check('hidden with no complaint', $('#ros-pertinent').style.display === 'none', $('#ros-pertinent').style.display);

    select('chest_pain');
    check('shown for chest pain', $('#ros-pertinent').style.display === 'block', $('#ros-pertinent').style.display);
    check('heading names complaint', $('#ros-pertinent').textContent.includes('Pertinent ROS for Chest Pain'), 'missing');
    check('15 pertinent rows', pertinentRows().length === 15, pertinentRows().length);
    check('all start NEG', pertinentRows().every(r => r.querySelector('.finding-status').textContent === 'NEG'), 'not all NEG');
    check('presenting complaint left out', rows('cardiovascular', 'chest pain', 'pertinent').length === 0, 'present');
    check('other copy mirrors NEG', status('cardiovascular', 'palpitations', 'other') === 'NEG', status('cardiovascular', 'palpitations', 'other'));
    // Negatives follow the system's own finding order (plain findings, then detailed ones)
    has('negatives in note', 'Cardiovascular: Patient does not complain of palpitations, syncope or near-syncope');

    tap('cardiovascular', 'palpitations', 'pertinent');
    check('tap: POS', status('cardiovascular', 'palpitations', 'pertinent') === 'POS', status('cardiovascular', 'palpitations', 'pertinent'));
    check('other copy follows', status('cardiovascular', 'palpitations', 'other') === 'POS', status('cardiovascular', 'palpitations', 'other'));
    has('POS in note', 'Cardiovascular: patient complains of palpitations.');
    tap('cardiovascular', 'palpitations', 'pertinent');
    check('tap again: omitted', status('cardiovascular', 'palpitations', 'pertinent') === '–'
      && rows('cardiovascular', 'palpitations', 'pertinent')[0].classList.contains('omitted'), 'not omitted');
    lacks('omitted leaves note', /palpitations/);
    tap('cardiovascular', 'palpitations', 'pertinent');
    check('third tap: NEG', status('cardiovascular', 'palpitations', 'pertinent') === 'NEG', status('cardiovascular', 'palpitations', 'pertinent'));

    tap('constitutional', 'fever', 'other');
    check('other copy drives pertinent', status('constitutional', 'fever', 'pertinent') === 'POS', status('constitutional', 'fever', 'pertinent'));

    tap('cardiovascular', 'leg swelling or oedema', 'pertinent');
    const pRow = rows('cardiovascular', 'leg swelling or oedema', 'pertinent')[0];
    check('pertinent detail opens', pRow.querySelector('.ros-detail').style.display === 'block', pRow.querySelector('.ros-detail').style.display);
    pRow.querySelector('[data-field="laterality"] .chip[data-value="left"]').click();
    const oRow = rows('cardiovascular', 'leg swelling or oedema', 'other')[0];
    check('detail synced to other copy', oRow.querySelector('[data-field="laterality"] .chip[data-value="left"]').classList.contains('selected'), 'not synced');
    has('detail in note', 'leg swelling or oedema (left)');

    tap('ent', 'sore throat', 'other');
    tap('cardiovascular', 'palpitations', 'pertinent');
    select('sob');
    check('13 rows for SOB', pertinentRows().length === 13, pertinentRows().length);
    lacks('dropped item cleared', /pain radiating/);
    lacks('second dropped item cleared', /exertional chest pain/);
    has('Other systems answer kept', 'ENT: Patient does not complain of sore throat.');
    has('overlapping item keeps answer', 'patient complains of palpitations');
    check('new item preloaded', status('respiratory', 'wheezing', 'pertinent') === 'NEG', status('respiratory', 'wheezing', 'pertinent'));

    select('none');
    check('hidden again', $('#ros-pertinent').style.display === 'none', $('#ros-pertinent').style.display);
    lacks('items cleared with no complaint', /wheezing|palpitations/);
    tap('gi', 'nausea', 'other');
    tap('gi', 'nausea', 'other');
    select('chest_pain');
    check('preload keeps an existing POS', status('gi', 'nausea', 'pertinent') === 'POS', status('gi', 'nausea', 'pertinent'));

    setSex('male');
    select('abdo_pain');
    check('male: testicular pain', rows('gu', 'testicular pain', 'pertinent').length === 1, 'missing');
    check('male: no vaginal discharge', rows('gu', 'vaginal discharge', 'pertinent').length === 0, 'present');
    setSex('female');
    check('female: vaginal discharge added as NEG', rows('gu', 'vaginal discharge', 'pertinent').length === 1 && status('gu', 'vaginal discharge', 'pertinent') === 'NEG', 'missing');
    check('female: testicular pain removed', rows('gu', 'testicular pain', 'pertinent').length === 0, 'present');
    lacks('removed item leaves note', /testicular pain/);
    setSex('person');
    check('person: both', rows('gu', 'testicular pain', 'pertinent').length === 1 && rows('gu', 'vaginal discharge', 'pertinent').length === 1, 'missing');
    has('grouped by system', 'Genitourinary: Patient does not complain of dysuria');

    resetAll();
    check('reset hides list', $('#ros-pertinent').style.display === 'none', $('#ros-pertinent').style.display);
    lacks('reset clears ROS', /REVIEW OF SYSTEMS/);
  } catch (e) { results.push('FAIL exception :: ' + e.message); }
  const pre = document.createElement('pre');
  pre.id = 'test-results';
  pre.textContent = results.join('\n');
  document.body.appendChild(pre);
}
```

- [ ] **Step 2: Run it and confirm it fails**

Run: `node "$SP/run-browser-test.js" "$SP/ros-pertinent.body.js" "$SRC"`
Expected: `FAIL shown for chest pain :: none` and more failures.

- [ ] **Step 3: Add the pertinent functions directly after `generateROSOutput`**

```js
let pertinentKeys = [];   // 'sys|finding' for each item currently preloaded for the chief complaint

// The complaint's pertinent entries that apply to the current sex ('person' gets both)
function pertinentFor(complaint) {
  const sex = document.getElementById('pt-sex').value;
  return (COMPLAINT_ROS[complaint] || []).filter(([, , only]) =>
    !only || sex === 'person' || (only === 'F' ? sex === 'female' : sex === 'male'));
}

// Preload the chief complaint's pertinent ROS. Items that drop out are cleared;
// items that stay keep their answers; new items start as "does not complain of" unless already answered.
function applyPertinentROS() {
  const complaint = document.getElementById('complaint-select').value;
  const items = pertinentFor(complaint);
  const next = items.map(([sys, f]) => sys + '|' + f);
  pertinentKeys.filter(k => !next.includes(k)).forEach(k => {
    const [sys, f] = k.split('|');
    clearRosFinding(sys, f);
  });
  items.forEach(([sys, f]) => {
    if (!pertinentKeys.includes(sys + '|' + f) && rosState[sys][f] === 0) rosState[sys][f] = 1;
  });
  pertinentKeys = next;
  renderPertinentROS(complaint, items);
}

function renderPertinentROS(complaint, items) {
  const box = document.getElementById('ros-pertinent');
  if (!items.length) {
    box.style.display = 'none';
    box.innerHTML = '';
  } else {
    const groups = {};
    items.forEach(([sys, f]) => { (groups[sys] = groups[sys] || []).push(f); });
    box.style.display = 'block';
    box.innerHTML = `<div class="sub-label" style="margin-bottom:6px;">Pertinent ROS for ${getComplaintLabel(complaint)}</div>`
      + Object.entries(groups).map(([sys, findings]) => `<div class="exam-findings-sub">
          <div class="sub-label">${ROS_SYSTEMS[sys].label}</div>
          ${findings.map(f => rosRowHTML(sys, f, 'pertinent')).join('')}
        </div>`).join('');
  }
  Object.keys(ROS_SYSTEMS).forEach(sys => sysFindings(sys).forEach(f => paintRosFinding(sys, f)));
}
```

- [ ] **Step 4: Hook up complaint and sex changes, and reset**

(a) In `loadComplaintModule`, directly after the lines

```js
  container.innerHTML = '';
  toolState = {};
```

add:

```js
  applyPertinentROS();
```

(b) Change the `pt-sex` select's handler from `onchange="markExamDirty()"` to `onchange="applyPertinentROS();markExamDirty()"`.

(c) In `resetROS`, replace its last line

```js
  Object.keys(ROS_SYSTEMS).forEach(sys => sysFindings(sys).forEach(f => paintRosFinding(sys, f)));
```

with:

```js
  pertinentKeys = [];
  renderPertinentROS('none', []);
```

(`renderPertinentROS` repaints every finding.)

- [ ] **Step 5: Run the pertinent test**

Run: `node "$SP/run-browser-test.js" "$SP/ros-pertinent.body.js" "$SRC"`
Expected: all PASS. Then run `ros-data.body.js`, `ros-layout.body.js` and the four existing suites. All must pass.

- [ ] **Step 6: Checkpoint.** Do not commit unless the user asks.

---

### Task 4: Full regression and visual check

**Files:** none changed unless a defect is found.

- [ ] **Step 1: Run every suite**

```bash
for b in ros-data ros-layout ros-pertinent; do node "$SP/run-browser-test.js" "$SP/$b.body.js" "$SRC" | grep -c FAIL; done
for t in abscess tools gi age; do node "$SP/$t.test.js" "$SRC" 2>/dev/null | grep -c FAIL; done
```

Expected: every count is `0`.

- [ ] **Step 2: Screenshot the Assessment page with Chest Pain selected** at 500px wide, using a copy of `$SP/shot5.js` whose load script runs `document.getElementById('complaint-select').value='chest_pain';loadComplaintModule();`. Check the tab bar, the highlighted pertinent list, the collapsed Other systems and the closing switch.

- [ ] **Step 3: Generate a note with one POS and one NEG answer and read it.** Check that it has REVIEW OF SYSTEMS, then PHYSICAL EXAMINATION, with no blank or doubled headers.

- [ ] **Step 4: Report to the user.** Say what changed, the test counts and anything to check. Commit and push only if asked.

---

## Self-review notes

- **Spec coverage:** layout (Task 2, steps 3–5), pertinent preload and cycles (Task 3), Other systems behaviour (Task 2), shared answers and details (Task 2 `paintRosFinding`, tested in Task 3), complaint change (Task 3 `applyPertinentROS`), sex filter (Task 3), closing switch and empty omission (Task 2), reset (Tasks 2 and 3), new findings and lists (Task 1).
- **Names used across tasks:** `rosRowHTML`, `paintRosFinding`, `clearRosFinding`, `sysFindings`, `resetROS`, `renderPertinentROS`, `pertinentKeys`, `COMPLAINT_ROS`, `generateROSOutput`, `toggleRosClosing`. Each is defined once, and the signatures match.
