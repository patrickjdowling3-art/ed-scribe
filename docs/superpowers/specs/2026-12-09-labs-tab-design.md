# Labs Tab

Date: 2026-12-09
Status: Draft for review

## Intent

Let the clinician type the lab results they have during an ED visit, and put them in the note as an easy-to-read LABS section. The note is pasted into Heidi, so the section must survive as plain text. The user expects to change the output layout later, so the layout must be easy to alter.

## Goals

- A **Labs** tab between POCUS and Output: **Assessment | POCUS | Labs | Output**.
- Entry for the common ED labs: FBC (with differential and red cell indices), chemistry (basic and complete), CRP, ESR, troponin (I or T), D-dimer, BNP or NT-proBNP, β-hCG, magnesium, phosphate, venous and arterial blood gases, urinalysis, and a free-text box for unusual results.
- A LABS section in the generated note. FBC and Chemistry sit side by side in columns, blood gases sit in columns below them, and everything else follows as one line per test.

## Non-goals

- **No reference ranges or automatic flagging.** The clinician taps L or H only when the lab report flags a value.
- **No link to the decision tools yet.** That's a follow-up: a tool will use a lab value only if it was entered.
- No importing results from a lab system.
- No coagulation panel. It wasn't requested, but the table design makes it a one-entry addition later.

## Anti-goals (failure even if it works)

- **No invented content.** The note must never show a value, flag, "normal" or unit the clinician didn't enter or choose. An untouched test is absent from the note.
- **No scattered layout code.** Changing the output layout must not require edits in several places.

## Constraints

- **Single file:** `index.html`, CRLF line endings, British spelling, SI units, as in the rest of the app.
- **Plain text:** the note stays plain text, and Copy copies text only.
- **Columns:** made of spaces. They line up only in a fixed-width font. The LABS block is shown in a fixed-width font in the Output tab. In Heidi it may drift if Heidi uses a proportional font. That is accepted for now and may be revisited.
- **Phone width:** two columns are about 60 characters, wider than a phone screen. The LABS block must not wrap, because wrapping breaks alignment. It scrolls sideways in the Output tab instead.

## Approaches considered

1. **Table-driven (chosen).** A `LAB_PANELS` table defines every test: name, units, input kind, and whether it repeats. The Labs tab is drawn from it. A separate `LAB_LAYOUT` table sets which blocks sit side by side and the order of the one-line tests. This matches how `DECISION_TOOLS` and `COMPLAINT_ROS` already work, and keeps later changes to one place. Picked by the user for ease of change.
2. **Hand-written markup per panel, like the POCUS tab.** Quickest to start, but every later change touches markup, code and output separately. Rejected because it works against easy change.
3. **Option 1 in a separate `labs.js`.** Smaller main file, but it breaks the single-file setup, and a standalone copy of `index.html` would need `labs.js` beside it. Rejected.

## Decided with the user

- **Entry:** typed values only. An optional **L / H** tap is copied from the lab report, shown in the note as `L` or `H` after the value. Tapping the selected flag again clears it.
- **Repeats:** only troponin (extra rows, each with its own time) and blood gases (extra gas cards, each with its own time). Lactate repeats by being part of each blood gas. Every other test has one value.
- **Output:**
  - **Columns:** FBC | Chemistry side by side, one result per line: name, value with units, flag.
  - **WBC:** shows no units, and neither do platelets or the differential counts.
  - **Blood gases:** one column per gas, two per row.
  - **Other tests:** follow one per line in this order: troponin, CRP, ESR, D-dimer, BNP, β-hCG, Mg, phosphate, urinalysis, free text.
- **Urinalysis:** must include all elements of a typical report:
  - **Appearance:** colour as standard descriptions plus "other", and clarity.
  - **Dipstick:** SG and pH as numbers. Urobilinogen as a number with a µmol/L / mg/dL switch. The other dipstick items as graded chips.
  - **Microscopy, then culture.**
- **Heidi:** the Heidi instruction line gains: "Copy the LABS section into the note unchanged."
- **Easy to change:** the layout must stay easy to change, because the user may revisit the output.

## Contents

Units are shown in the entry screen and in the note. "Flag" means the optional L/H tap.

### FBC (column 1)

| Test | Units | Notes |
|---|---|---|
| WBC | none | flag |
| Hb | g/L | flag |
| Hct | L/L | flag |
| Platelets | none | flag |
| Differential | none | **"Normal differential"** switch, or a switch per component (neutrophils, lymphocytes, monocytes, eosinophils, basophils). Each opens a value box with a flag. Switching on "normal" hides and ignores the components, and the reverse. |
| Red cell indices | MCV fL, MCH pg, MCHC g/L, RDW % | **"Normal red cell indices"** switch, or a switch per index with value and flag. Same exclusivity as the differential. |

### Chemistry (column 2)

Basic: Na, K, Cl, HCO₃, urea, glucose (mmol/L); creatinine (µmol/L); eGFR (mL/min/1.73m²).
Complete adds: corrected calcium (mmol/L), albumin (g/L), total protein (g/L), bilirubin (µmol/L), ALT, AST, ALP, GGT (U/L).
Every item has a value and a flag. There is no basic/complete switch: whatever is entered is shown, basic items first.

### Blood gas (columns, row 2)

- **Cards:** an "Add blood gas" button adds a card. Each card has:
  - **Type:** VBG or ABG, required before the gas reaches the note.
  - **Time:** text, e.g. 10:40.
  - **FiO₂:** text, e.g. "room air" or "28%".
- **Components:** an **"All normal"** switch, or a switch per component: pH, pCO₂ (kPa), pO₂ (kPa), HCO₃ (mmol/L), base excess (mmol/L), lactate (mmol/L), glucose (mmol/L), Na, K, Cl, iCa (mmol/L), Hb (g/L). Each switch opens a value box with a flag. "All normal" and the components are exclusive.
- **Removing:** a card can be removed.
- **Column heading:** e.g. `VBG 10:40, room air`.

### One-line tests (below the columns)

| Test | Entry | Note line |
|---|---|---|
| Troponin | I or T (required to show), then rows of value (ng/L) + flag + time, with "add repeat" | `Troponin I: 14 ng/L (0 h), 52 ng/L H (3 h)` |
| CRP | value mg/L + flag | `CRP: 48 mg/L H` |
| ESR | value mm/h + flag | `ESR: 30 mm/h H` |
| D-dimer | value + units choice (ng/mL FEU, µg/mL FEU, mg/L FEU) + flag | `D-dimer: 0.62 mg/L FEU H` |
| BNP | BNP or NT-proBNP, value ng/L + flag | `NT-proBNP: 1450 ng/L H` |
| β-hCG | serum value IU/L, **or** urine positive/negative | `β-hCG (serum): <5 IU/L` / `β-hCG (urine): negative` |
| Magnesium | value mmol/L + flag | `Mg: 0.62 mmol/L L` |
| Phosphate | value mmol/L + flag | `Phosphate: 1.1 mmol/L` |
| Urinalysis | see below | one line, see below |
| Other results | free text, multi-line | `Other: <text as typed>` |

Values are text boxes, so entries like `<5` or `>50000` are kept as typed.

### Urinalysis

- **Appearance:**
  - Colour as tap choices: colourless, pale yellow, straw, yellow, dark yellow, amber, orange, red, brown, green, plus an "other" text box.
  - Clarity: clear, slightly cloudy, cloudy, turbid.
- **Dipstick:**
  - **Numbers:** SG and pH.
  - **Graded chips:**
    - Leukocytes and blood: negative / trace / 1+ / 2+ / 3+.
    - Protein, glucose and ketones: negative / trace / 1+ / 2+ / 3+ / 4+.
    - Nitrite: negative / positive.
    - Bilirubin: negative / 1+ / 2+ / 3+.
  - **Urobilinogen:** a number with a µmol/L | mg/dL switch, default µmol/L.
  - **"Normal dipstick" switch:** writes "dipstick normal" and hides the dipstick chips. SG, pH and urobilinogen numbers stay available and still print if entered.
- **Microscopy:**
  - WBC and RBC as numbers (/hpf).
  - Epithelial cells and bacteria: none / few / moderate / many.
  - Casts: none / hyaline / granular / red cell / white cell.
  - Crystals: none / present.
  - Yeast: absent / present.
- **Culture:** sent / not sent.
- **Note:** one line, in report order, only what was entered:
  `Urinalysis: pale yellow, clear; SG 1.015, pH 6.5, leukocytes 2+, nitrite positive, ..., urobilinogen 16 µmol/L; microscopy WBC 40/hpf, RBC 5/hpf, epithelial cells few, bacteria many, casts none, crystals none; culture sent.`

## Note output

The LABS section sits after POCUS and before the red flag synthesis. It is left out entirely if nothing is entered.

```
LABS
----------------------------------------
FBC                          Chemistry
  WBC      14.2       H        Na       134 mmol/L   L
  Hb       98 g/L     L        K        4.1 mmol/L
  Hct      0.30 L/L            Creat    96 µmol/L
  Plt      250                 ALT      88 U/L       H
  Normal differential
  MCV      72 fL      L

VBG 10:40, room air          VBG 12:15, room air
  pH       7.31       L        pH       7.36
  pCO2     6.8 kPa    H        Lactate  1.8 mmol/L
  Lactate  3.1 mmol/L H

Troponin I: 14 ng/L (0 h), 52 ng/L H (3 h)
CRP: 48 mg/L H
Urinalysis: ...
Other: ...
```

- **Blocks:** each group becomes a block: a title line plus rows of `[name, value-with-units, flag]`. An empty block is dropped. If only one of FBC or Chemistry has entries, it prints as a single column.
- **Column padding:** a renderer pads each block's columns to the widest entry and joins blocks side by side with a fixed gap.
- **`LAB_LAYOUT`:** a short list holds the arrangement:
  - which blocks share a row (`['fbc','chem']`)
  - that gases flow in rows of two
  - the order of the one-line tests
  - the gap width

  Changing the layout later means editing this list, not the renderer.
- **Output tab display:** the LABS block is shown in a fixed-width font. It doesn't wrap, and it scrolls sideways on narrow screens. The rest of the note is unchanged. Copy still copies plain text.
- **Heidi line:** it becomes: `[Heidi: please amend the review of systems and physical examination in the formal note so that the findings listed above correspond to the transcript. Copy the LABS section into the note unchanged.]`

## Behaviour

- Reset All clears every lab entry, removes extra troponin rows and all gas cards, and resets switches.
- Changing the chief complaint does **not** clear labs.
- Entering anything marks the exam dirty, as other inputs do.

## Left to the builder

- **Entry screen:** visual layout of the Labs tab, within the app's existing section, chip and toggle styles. Panels are grouped as FBC, Chemistry, Cardiac and inflammatory (troponin, BNP, CRP, ESR, D-dimer), Other bloods (β-hCG, Mg, phosphate), Blood gas, Urinalysis and Other results.
- **Data model:** exact shapes of `LAB_PANELS`, `LAB_LAYOUT` and the lab state.
- **Abbreviations:** short names in columns (Creat, HCO3, pCO2), as long as they are standard.
- **Tests:** headless Edge suites, as used for the earlier features. All existing suites must keep passing.

## Calls made by Claude (not discussed)

- WBC, platelets and differential counts show no units (extending the user's WBC rule).
- Lactate repeats through blood gases. There is no standalone lab lactate.
- Values are free text, so entries like `<5` are kept.
- "All normal" switches and their component switches are mutually exclusive.
- An empty FBC or Chemistry block collapses to a single column.
- Blood gases flow two per row.
- Labs survive a chief complaint change.
- The VBG/ABG type must be chosen for a gas to reach the note. Troponin I/T must be chosen for troponin to reach the note. Both avoid writing a label the clinician didn't pick.
- An L/H flag with no value is ignored.
- A gas card prints only if it has "All normal" or at least one component value. Its heading alone never prints.
- A troponin row with no time prints the value without brackets.
- A troponin or gas entry that is incomplete under the rules above is left out silently. The entry screen shows a short "not in note: choose VBG or ABG" hint, so the clinician can see why.
