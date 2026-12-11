# History of Present Illness (HPI) — design

Date: 2026-12-10
Status: draft for approval

## Why

ED Scribe Assistant's note is normally pasted into Heidi, which writes the history from the ambient
transcript. When Heidi can't be used (no consent, no device, noisy department, dictation unavailable)
the note has no history at all. This section lets the clinician build a finished HPI paragraph by
tapping, so the note can stand on its own without Heidi.

## Goals

- An HPI section on the Assessment page, tailored to the chief complaint.
- Covers: onset (timing and circumstances), duration and course, severity, exacerbating and relieving
  factors, treatment before arrival, pertinent associated symptoms, previous similar episodes, previous
  investigations, recent GP / ED visits, source of history, plus complaint-specific items.
- Produces readable clinical prose that goes into the note as written, e.g.

  > 54-year-old male presenting with central chest pain of sudden onset 2 hours ago at rest,
  > pressure-like, radiating to the left arm, constant and worsening, 7/10 (9/10 at worst). Worse with
  > exertion; better with rest. Associated with diaphoresis and nausea; no palpitations, syncope or
  > shortness of breath. No previous similar episodes. No recent GP or ED visits.

- Fast: taps for common answers, a short free-text box where needed.

## Non-goals

- Not a replacement for PMH, medications, allergies or social history sections (only the pieces that
  belong in the HPI for that complaint, e.g. anticoagulants in GI bleed).
- No change to the Heidi workflow when the HPI is left blank.
- No feeding of HPI answers into the decision tools (possible later).

## Anti-goals

- **The note must not change when the HPI is blank.** Output is then byte-for-byte what it is today:
  patient details → ROS → physical examination → …
- **No double entry.** Associated symptoms are not asked twice (see Associated symptoms).
- **No invented facts.** Nothing prints for a question that wasn't answered. No defaults that print.

## Constraints

- Single file `index.html`, plain HTML/CSS/JS, CRLF line endings, British spelling, SI units, dark
  theme for all inputs. Must work on a phone.
- Data-driven, in the same style as `COMPLAINT_ROS` and `DECISION_TOOLS`, so items are easy to change.
- Tests: headless Chrome suites in the scratchpad, as for earlier features; the full existing regression
  suite must stay green.

## Approaches considered

1. **Data tables + one renderer + one sentence builder (chosen, my call; user handed over the how).**
   `HPI_SHARED` describes the shared block, `COMPLAINT_HPI` the per-complaint items and options. One
   function draws the section for the current complaint; one function writes the paragraph.
   Consistent wording everywhere, and adding or changing an item is a one-line edit.
2. Hand-built HTML per complaint, like the older exam modules. Rejected: 22 hand-built forms would
   drift in wording and be hard to change.
3. Free-text template per complaint ("Onset: ___ Duration: ___"). Rejected: slow to fill in on a
   phone and the output isn't prose.

## Decisions made with the user

- Placed on the Assessment page, between **Chief Complaint** and **Review of Systems**.
- Shared block + complaint-specific items (layout sketch approved).
- Blank HPI → omitted entirely; note reverts to the current format.
- **Associated symptoms: option A.** The HPI has no symptom list of its own; it writes its
  associated-symptom sentence from the pertinent ROS answers. When the HPI is in use, those pertinent
  items are left out of the REVIEW OF SYSTEMS section so nothing prints twice. When the HPI is blank the
  ROS prints exactly as now.

## The section

### Layout

A collapsible section titled "History of Present Illness", open by default, directly below Chief
Complaint. Rows are label + chips / small inputs, as in the approved sketch:

```
HPI
 Presenting with [chest pain              ]
 Source    [Patient] [Family] [Paramedics] [Carer] [Interpreter used] [____]
 Onset     [Sudden] [Gradual]   [ 2 ] [hours ▾] ago
 Doing     [At rest] [Exertion] [Sleep] [Emotional stress] [____]
 Location  [Central] [Left] [Right] [Epigastric]
 Character [Pressure] [Sharp] [Burning] [Tearing] [____]
 Radiates  [L arm] [Jaw] [Back] [None]
 Course    [Constant] [Intermittent]  episode length [____]  [Worsening] [Improving] [Unchanged]
 Severity  now [ 7 ]/10   worst [ 9 ]/10
 Worse     [Exertion] [Breathing] [Lying flat] [Palpation] [____]
 Better    [Rest] [GTN] [Sitting forward] [Antacid] [____]
 Pre-ED Rx [Aspirin] [GTN] [Paracetamol] [____]   effect [Helped] [Partial] [No effect]
 Previous similar  [No] [Yes] [____ details]
 Investigations    [ECG] [Bloods] [Echo] [Stress test] [CTCA] [____ results]
 Recent visits     [None] [GP] [ED] [Urgent care] [Specialist]  when [____]  outcome [____]
 …complaint-specific items…
 Associated symptoms: from the pertinent ROS below (hint text, no inputs)
 Additional history [________________________]
```

Chip behaviour: **single-choice** rows (Onset, Course, Previous similar, effect) select one and tap
again to clear; **multi-choice** rows (Doing, Character, Worse, Better, …) toggle each chip. Every chip
row that can have an "other" answer has a short free-text box whose text is added to the chosen chips.

### Shared block (every complaint, including "Basic scaffold only")

| Key | Label | Input | Notes |
|---|---|---|---|
| `complaint` | Presenting with | text | Pre-filled from the chief complaint's `noun` (see table). Stays editable so it can be refined ("right knee pain"). Re-filled on complaint change only if the user hasn't edited it. Empty for Basic scaffold. Pre-fill alone does not count as "in use". |
| `source` | History from | multi chips + text | Patient, Family, Paramedics, Carer, Interpreter used. |
| `onset_type` | Onset | single | Sudden, Gradual. Headache adds "Thunderclap (peak < 1 min)". |
| `onset_ago` | … ago | number + unit select | minutes / hours / days / weeks / months. |
| `onset_doing` | Doing at onset | multi chips + text | Options per complaint (default: At rest, Exertion, Sleep, Woke with it). |
| `course` | Course | single + text + single | Constant / Intermittent; episode length (text); Worsening / Improving / Unchanged / Resolved. |
| `severity` | Severity | two 0–10 selects | Now, worst. Only for complaints with `severity: true`. |
| `worse` / `better` | Worse with / Better with | multi chips + text | Options per complaint; rows hidden if the complaint has none. |
| `pre_rx` | Treatment before arrival | multi chips + text + single effect | Options per complaint; effect Helped / Partial relief / No effect. |
| `prev_similar` | Previous similar episodes | single + text | No / Yes + details. |
| `prev_inv` | Previous investigations | multi chips + text (results) | Common list (ECG, Bloods, X-ray, Ultrasound, CT, MRI) + per-complaint additions. |
| `recent_visit` | Recent visits for this | multi chips + when + outcome | None, GP, ED, Urgent care, Specialist; free-text when and outcome. |
| `extra` | Additional history | textarea | Printed as its own sentence(s) at the end. |

### Complaint-specific items (draft for review)

`noun` is the pre-fill for "Presenting with". "Pain trio" = Location, Character, Radiation chip rows.
"Sev" = severity row shown. W/B = Worse / Better options. Rx = pre-arrival treatment options.
Inv+ = extra investigation chips.

| Complaint | noun | Extra items | Sev | W / B | Rx | Inv+ |
|---|---|---|---|---|---|---|
| Chest pain | chest pain | Pain trio (Central, Left-sided, Right-sided, Epigastric, Diffuse / Pressure-tightness, Sharp, Burning, Tearing, Aching / Left arm, Right arm, Jaw, Neck, Back, Between shoulder blades, None); Doing: At rest, Exertion, Sleep, Emotional stress, After eating; Cardiac risk factors: Hypertension, Diabetes, High cholesterol, Smoker, Family history of premature CAD, Known CAD | ✓ | W: Exertion, Deep breathing, Lying flat, Movement, Palpation, Eating / B: Rest, GTN, Sitting forward, Antacid, Analgesia | Aspirin, GTN, Antacid, Paracetamol, Ibuprofen | Echo, Stress test, Angiogram, CTCA |
| Shortness of breath | shortness of breath | Doing: At rest, Exertion, Woke from sleep, After allergen exposure; Exercise tolerance (text, e.g. "usually 2 flights, now 10 m"); Known heart/lung disease: Asthma, COPD, Heart failure, ILD, Previous PE; Home oxygen: No / Yes; VTE risk: Recent surgery, Immobility, Long-haul travel, Active cancer, OCP/HRT, Previous VTE | – | W: Exertion, Lying flat, Cold air, Allergens / B: Rest, Sitting upright, Inhaler, Oxygen | Salbutamol, Steroids, Antibiotics, Diuretic | Spirometry, Echo, CTPA |
| Abdominal pain | abdominal pain | Pain trio (RUQ, Epigastric, LUQ, Right flank, Periumbilical, Left flank, RIF, Suprapubic, LIF, Generalised / Colicky, Constant, Sharp, Dull, Cramping, Burning / Back, Shoulder tip, Groin, None); Migration (text); Last bowel motion (text); **F:** LMP (text), Pregnancy: Not possible / Possible / Known pregnant; Previous abdominal surgery (text) | ✓ | W: Eating, Movement, Coughing, Lying flat / B: Lying still, Vomiting, Opening bowels, Eating, Analgesia | Paracetamol, Ibuprofen, Opioid, Antacid, Antiemetic | Endoscopy, Colonoscopy |
| Back pain | back pain | Pain trio (Lumbar, Thoracic, Sacral, Left paraspinal, Right paraspinal / Aching, Sharp, Burning, Shooting, Tearing / Buttock, Left leg, Right leg, Below knee, Abdomen, None); Trigger: Lifting, Twisting, Fall, None; History: Cancer, IV drug use, Immunosuppression, Long-term steroids, Recent spinal procedure, Anticoagulants | ✓ | W: Movement, Sitting, Standing, Coughing/straining, At night / B: Rest, Movement, Lying flat, Heat, Analgesia | Paracetamol, Ibuprofen, Opioid, Muscle relaxant | — |
| Syncope | an episode of loss of consciousness | Doing: Standing, Sitting, Lying, Exertion, Standing up quickly, Prolonged standing, Micturition/defecation, Coughing, After a meal, Emotional trigger; Warning symptoms: Lightheadedness, Nausea, Sweating/warmth, Tunnel vision, Palpitations, Chest pain, None; LOC duration (text); Witnessed: No / Yes + account (text); Injury: None, Head strike, Other (text); Recovery: Immediate, Gradual, Confused afterwards (text); Number of episodes (text); Family history of sudden cardiac death: No / Yes | – | — | — | Holter, Echo, Tilt-table test, EEG |
| Headache | headache | Pain trio (Frontal, Temporal, Occipital, Left-sided, Right-sided, Generalised, Behind the eye / Throbbing, Pressure, Sharp, Band-like / Neck, Face, None); Worst ever: No / Yes; Different from usual headaches: No / Yes; Woke from sleep: No / Yes; Triggers: Exertion, Sex, Coughing/straining, Head injury; Anticoagulants: No / Yes | ✓ | W: Light, Noise, Lying flat, Standing, Coughing, Movement / B: Dark room, Sleep, Lying flat, Analgesia | Paracetamol, Ibuprofen, Triptan, Opioid | Lumbar puncture |
| Altered mental status | altered mental status | Baseline mental state (text); Last seen normal (text); Time course: Sudden, Gradual, Fluctuating; Possible ingestion / medication change (text); Recent fall or head injury: No / Yes; Background: Dementia, Psychiatric illness, Epilepsy, Diabetes, Alcohol use | – | — | — | EEG, Lumbar puncture |
| Trauma | injuries | (Mechanism stays in the exam's existing trauma module — not repeated.) Head strike: No / Yes; Loss of consciousness: No / Yes / Unknown; Amnesia: None, Before the event, After the event; Mobile at scene: Yes / No; Anticoagulant/antiplatelet: None, Warfarin, DOAC, Antiplatelet; Alcohol or drugs: No / Yes; Tetanus: Up to date, Not up to date, Unknown; Painful areas (text) | ✓ | — | Paramedic analgesia (text), Paracetamol, Ibuprofen, Opioid, Methoxyflurane | — |
| Stroke | focal neurological symptoms | Last known well (text); Discovery: Witnessed onset, Woke with symptoms, Found by others; Progression: Improving, Worsening, Fluctuating, Unchanged; Previous stroke/TIA: No / Yes; Known AF: No / Yes; Anticoagulants: None, Warfarin, DOAC | – | — | — | Carotid Doppler |
| Urinary / flank pain | urinary symptoms | Pain trio (Suprapubic, Left flank, Right flank, Both flanks, Groin / Colicky, Constant, Burning / Groin, Testicle|M, Labia|F, Abdomen, None); Previous kidney stones: No / Yes; Previous UTIs (text); Catheter: No / Yes; **F:** Pregnancy: Not possible / Possible / Known pregnant | ✓ | W: Movement, Passing urine / B: Lying still, Analgesia | Antibiotics (text), Paracetamol, Ibuprofen, Opioid | Urine culture, CT KUB |
| Palpitations | palpitations | Character: Fast regular, Fast irregular, Skipped beats, Pounding, Fluttering; Start/stop: Sudden, Gradual; Episode length (course text); Triggers: Exertion, Caffeine, Alcohol, Stress, At rest, Stimulants; Stopped by: Spontaneously, Vagal manoeuvres, Medication; Known arrhythmia: AF, SVT, WPW, Other; Thyroid disease: No / Yes; Family history of sudden cardiac death: No / Yes | – | — | Beta-blocker, Usual antiarrhythmic | Holter, Echo, TFTs |
| Allergic reaction | an allergic reaction | Trigger: Food (text), Medication (text), Insect sting, Latex, Unknown; Time from exposure to symptoms (text); Previous reactions: None, Similar, Anaphylaxis; Carries adrenaline autoinjector: No / Yes; Asthma: No / Yes | – | — | Adrenaline autoinjector (number of doses text), Antihistamine, Steroid, Salbutamol | — |
| Eye | eye symptoms | Eye: Left, Right, Both; Symptoms: Pain, Redness, Reduced vision, Discharge, Foreign body sensation, Flashes/floaters; Injury: None, Blunt, Penetrating, Foreign body, Chemical (text); Contact lens wearer: No / Yes; Glasses / usual vision (text); Previous eye surgery or conditions (text) | ✓ | W: Light, Blinking, Eye movement / B: Closing the eye, Eye drops | Irrigation, Eye drops (text) | — |
| Neck pain | neck pain | Pain trio (Midline, Left-sided, Right-sided, Upper, Lower / Aching, Sharp, Stiff, Shooting / Shoulder, Left arm, Right arm, Head, None); Injury: None, MVC, Fall, Sport, Other (text) | ✓ | W: Movement, Coughing, Looking up / B: Rest, Heat, Analgesia | Paracetamol, Ibuprofen, Opioid | — |
| DVT | leg pain and swelling | Leg: Left, Right, Both; Where: Calf, Thigh, Whole leg; VTE risk: Recent surgery, Immobility, Long-haul travel, Active cancer, OCP/HRT, Pregnancy or postpartum (F), Previous VTE, Family history of VTE | ✓ | W: Walking, Standing / B: Elevation, Rest | Paracetamol, Ibuprofen | Doppler ultrasound, D-dimer |
| Rash | a rash | Where: Face, Trunk, Arms, Legs, Palms/soles, Mouth/mucosa, Generalised; Spread: Spreading, Static, Fading; Feel: Itchy, Painful, Neither; Possible triggers: New medication (text), Food, Soaps/detergents, Plants, Animals, Sick contacts; Recent illness (text) | – | W: Heat, Scratching, Sunlight / B: Antihistamine, Emollient, Steroid cream | Antihistamine, Emollient, Steroid cream | — |
| Abscess | a skin abscess | Discharge: None, Spontaneous drainage; Previous abscesses: No, Yes, Recurrent; Risk factors: Diabetes, Immunosuppression, IV drug use, Previous MRSA | ✓ | W: Pressure, Movement / B: Warm compress, Drainage | Antibiotics (text), Paracetamol, Ibuprofen | Wound swab |
| GI bleeding | GI bleeding | Type: Haematemesis, Coffee-ground vomit, Melaena, Fresh red blood PR, Blood mixed with stool; Amount / number of episodes (text); Medications: Anticoagulant, Antiplatelet, NSAID, Steroid; Alcohol excess: No / Yes; Liver disease or varices: No / Yes; Previous GI bleed: No / Yes | – | — | — | Endoscopy, Colonoscopy |
| Cold / flu / URTI | cold and flu symptoms | Sick contacts: Household, Work/school, None; Recent travel (text); Vaccinated this season: Flu, COVID; Highest temperature (text, °C) | – | — | Paracetamol, Ibuprofen, Decongestant, Antibiotics (text) | Viral swab |
| Nausea / vomiting / diarrhoea | nausea, vomiting and diarrhoea | Vomits per day (text); Stools per day (text); Blood: None, In vomit, In stool; Oral intake: Tolerating fluids, Reduced, Unable; Urine output: Normal, Reduced; Sick contacts: No / Yes; Recent travel (text); Recent antibiotics: No / Yes; Suspect food (text) | – | — | Antiemetic, Loperamide, Oral rehydration | Stool culture |
| Joint pain | joint pain | (Joints are chosen in the ROS joint lists, not repeated.) Character: Aching, Sharp, Burning, Throbbing; Pattern: Single joint, Several joints, Moving joint to joint; Injury: No / Yes (text); Morning stiffness (text, duration); Previous gout or arthritis: No / Gout / Inflammatory arthritis / Osteoarthritis | ✓ | W: Movement, Weight-bearing, Rest / B: Rest, Movement, NSAIDs, Ice | Paracetamol, NSAID, Colchicine, Steroid | Joint aspiration, Uric acid |
| Substance use | substance use | Substances: Alcohol, Opioids, Benzodiazepines, Stimulants, Cannabis, GHB, Other (text); Amount (text); Time of last use (text); Route: Oral, IV, Inhaled, Intranasal; Intent: Recreational, Intentional overdose, Accidental, Unknown; Previous withdrawal: None, Seizures, DTs; Naloxone before arrival: No / Yes | – | — | — | — |
| Basic scaffold | (empty) | none | ✓ | generic W/B: Movement, Rest / Rest, Analgesia | Paracetamol, Ibuprofen | — |

`|F` / `|M` marks an option or item shown only for that sex ('person' sees both), as in `COMPLAINT_ROS`.
Onset "Doing" uses the complaint's list where given, else the default.

## Output

### Where

A new section between the patient details and REVIEW OF SYSTEMS:

```
HISTORY OF PRESENT ILLNESS
----------------------------------------
<paragraph>
```

Separated by blank lines the same way the other sections are. Omitted entirely when the HPI is not in
use.

### "In use"

The HPI is in use when **any** HPI input has a value, except the pre-filled "Presenting with" (an
edited "Presenting with" does count). Pertinent ROS answers alone never make the HPI in use.

### The paragraph

Sentences in this order; each appears only if its inputs are answered.

1. **Opening.** `{age}-year-old {sex} presenting with {complaint}` + onset clause.
   - age: the number from Age (years); if blank, the age descriptor, capitalised ("Adult male …").
   - sex: male / female; 'person' → "patient".
   - complaint: "Presenting with"; if empty, "presenting" is followed by the onset clause or ends.
   - onset clause: `of {sudden|gradual} onset {N unit} ago {doing}` — e.g. "of sudden onset 2 hours ago
     at rest". Pain trio follows as `, {character}-like` / `, located {location}` / `, radiating to
     {radiation}` (wording at builder's discretion as long as it reads naturally; "None" radiation →
     "non-radiating").
   - Course and severity join the opening sentence: ", constant and worsening, 7/10 (9/10 at worst)".
2. **Source.** "History from the patient and paramedics; interpreter used."
3. **Worse / better.** "Worse with exertion and deep breathing; better with rest."
4. **Complaint-specific items.** One short clause or sentence each, in table order, e.g.
   "Woke from sleep with the headache. Described as the worst headache of their life." Yes/No items
   use a natural phrase for each answer (e.g. "No head strike." / "Head strike."). Free text is
   inserted as written, first letter capitalised, full stop added if missing.
5. **Treatment before arrival.** "Took GTN and aspirin before arrival with partial relief."
6. **Associated symptoms (option A).** From the pertinent ROS items for the complaint:
   `Associated with {POS items, with their detail text in brackets}; no {NEG items}.` Either half may be
   absent. Blank (omitted) items are not mentioned.
7. **Previous episodes.** "No previous similar episodes." / "Previous similar episodes: {text}."
8. **Previous investigations.** "Previous investigations: ECG and echo — {results text}."
9. **Recent visits.** "No recent GP or ED visits for this." / "Seen by GP {when}; {outcome}."
10. **Additional history** as written.

### ROS when the HPI is in use

`generateROSOutput()` skips the findings in `pertinentKeys` when the HPI is in use, because they are
already in sentence 6. Everything else in the ROS (other systems, the closing line) prints as now.
If that leaves the ROS with no lines and the closing line is off, the ROS section is omitted as it is
today when empty.

### Heidi instruction line (decided with the user)

The closing Heidi line already says to copy the LABS section unchanged. When the HPI is in use it also
tells Heidi that the transcribed or dictated history takes precedence: wherever it conflicts with the
HISTORY OF PRESENT ILLNESS written here, Heidi overwrites that part of the HPI with the transcribed
history; otherwise it keeps the HPI as written. Suggested wording, appended inside the brackets:
"Where the transcribed or dictated history conflicts with the HISTORY OF PRESENT ILLNESS above,
overwrite the HPI with the transcribed history; otherwise keep the HPI as written." When the HPI is
blank the line is unchanged.

## Behaviour

- **Changing the chief complaint:** shared answers are kept (a complaint change is often a refinement);
  complaint-specific answers that don't exist in the new complaint are cleared; "Presenting with" is
  re-filled unless the user edited it.
- **Changing sex:** sex-only items/options that no longer apply are hidden and their answers cleared
  (same rule as the pertinent ROS).
- **New patient / reset:** all HPI answers cleared.
- Section dot lights when the HPI is in use.
- Inputs mark the exam dirty, as other Assessment inputs do.

## Left to the builder

- Exact sentence joining and punctuation, within the examples above.
- Data structure field names; CSS reuse (existing `.chip`, `.field-group`, dark inputs).
- Whether free-text "other" boxes sit inline or below the chip row on narrow screens.
- Test-suite split.

## Implementation notes (2026-12-11)

Decisions made while building, after this design was approved:

- **No double entry.** HPI items that repeated a pertinent ROS item for the same complaint were removed:
  trauma loss of consciousness; NVD oral intake and urine output; GI bleed type of bleeding; eye symptoms;
  rash itchy/painful; abscess discharge; the palpitations and chest pain chips under syncope warning symptoms.
- **No contradictions (user chose fix A).** `HPI_ROS_COVERS` lists, per complaint, the HPI answers that already
  describe a pertinent ROS item (e.g. chest pain radiating to the left arm → "pain radiating to arm, jaw or
  back"; URTI highest temperature → "fever"). When such an answer is given, that item's "does not complain
  of" is left out of the HPI's "no …" list. A POS answer still prints as associated. The ROS screen is unchanged.
- Typed "other" text always prints with its row; text typed beside "None"/"No" is kept in brackets.
- Changing complaint clears the old complaint's own answers, except questions several complaints ask the same
  way (pregnancy, LMP, VTE risk, family history of sudden cardiac death, travel).
- Chips print in the order tapped. Chip value "None" is exclusive within its row.
