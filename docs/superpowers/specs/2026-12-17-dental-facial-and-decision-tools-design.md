# Dental Pain, Facial Swelling, bilious vomiting and nine decision tools — design

Approved 2026-12-17.

## Why

The user wants:
- two new complaints, Dental Pain (with or without facial swelling) and Facial Swelling (not clearly dental);
- a "bilious" option for vomiting in the ROS;
- MDCalc decision tools added to the complaints they fit.

The user works only with adults, so paediatric rules are left out.

## Approaches

There is one sensible way to do this. The app is built from data tables, so the work adds rows to them:
- `COMPLAINT_HPI` and `COMPLAINT_ROS` for HPI questions and pertinent ROS;
- `examData` modules for the exams;
- the red-flag text in `getSynthesisText`;
- `DECISION_TOOLS` and `MODULE_TOOLS` for the tools.

Building a separate dental or tools screen would break with how every other complaint works. It would also miss the patient-tab saving and the `exam-cover` test, which covers every module automatically.

## 1. Dental Pain (with or without facial swelling)

**Affected tooth.** It is described in words, not by FDI number. There are three dropdowns:
- side: right / left;
- jaw: upper / lower;
- tooth: central incisor, lateral incisor, canine, 1st premolar, 2nd premolar, 1st molar, 2nd molar, 3rd molar (wisdom tooth).

The note prints, for example, "Affected tooth: right upper lateral incisor".

**HPI:**
- duration;
- pain worse with hot, cold or biting;
- recent dental work or extraction;
- facial swelling;
- difficulty opening the mouth;
- difficulty swallowing;
- difficulty breathing;
- fever;
- antibiotics already started;
- analgesia taken;
- whether they have a regular dentist.

**Exam sections:**
- **General / airway.** Able to swallow own saliva, voice normal (no "hot potato" voice), no stridor. Trismus is recorded as mouth opening in finger-breadths.
- **Tooth.** Caries or fracture, tender to percussion, mobility, dry socket after extraction.
- **Gums and oral cavity.** Gum swelling, fluctuance, pericoronitis, discharge, floor of mouth not raised, tongue not displaced.
- **Bimanual palpation** of the floor of the mouth and submandibular region:
  - normal: "Bimanual palpation of the floor of the mouth and submandibular region: soft, non-tender, no induration";
  - abnormal: firm, tender or indurated.
- **Face and neck.**
  - Swelling and where it is: cheek, jaw, submandibular, periorbital.
  - Overlying cellulitis.
  - Swelling crossing the midline.
  - Cervical lymph nodes.

**Red flags:** Ludwig's angina, deep neck space infection, airway compromise, spread to the orbit, sepsis.

## 2. Facial Swelling (not clearly dental)

**HPI:**
- onset and time course;
- where it is, and whether it is one-sided or both;
- itchy or painful;
- trigger: bite, food, new medicine, ACE inhibitor;
- previous episodes, family history of angioedema;
- swelling when eating;
- eye symptoms;
- fever;
- dental pain.

**Exam sections:**
- **Airway.** Tongue, lip and uvula swelling, drooling, stridor, voice.
- **Skin.**
  - Cellulitis or erysipelas.
  - Bite or puncture.
  - A dermatomal vesicular rash (shingles).
  - Urticaria.
- **Eye.** Periorbital versus orbital involvement: proptosis, painful or restricted eye movements, visual acuity, and whether the eyelids can be opened.
- **Salivary glands.**
  - Parotid or submandibular swelling.
  - Pus from Stensen's or Wharton's duct.
  - A palpable stone.
- **Other.**
  - Sinus tenderness.
  - Teeth tender to percussion.
  - Cervical lymph nodes.
  - Facial nerve function.

**Red flags:**
- angioedema with airway involvement, or anaphylaxis;
- orbital cellulitis;
- necrotising soft tissue infection;
- deep neck space infection;
- sepsis.

## 3. Bilious vomiting

"bilious" is added to the vomiting ROS "character of vomitus" chips, after "yellow" (plain, so the note does not read "vomiting (bilious (green))").

## 4. Decision tools (approved list)

Each tool is switched on per patient, like the current ones. Only switched-on tools reach the note. Age, systolic BP and respiratory rate fill in from Patient Details and the vitals, as the existing tools already do.

| Complaint | Tools |
|---|---|
| Trauma | Canadian CT Head Rule; Canadian C-Spine Rule; NEXUS |
| Neck Pain | Canadian C-Spine Rule; NEXUS |
| Joint Pain | Ottawa Ankle Rule; Ottawa Knee Rule |
| Headache | Ottawa SAH Rule |
| Abdominal Pain | Alvarado score |
| URTI | Centor (McIsaac); FeverPAIN; CURB-65 |
| Shortness of Breath | CURB-65 (alongside the existing Wells, PERC) |

Left out by the user's choice: PECARN, the Paediatric Appendicitis Score, Kocher criteria, the STONE score, ABCD2 and LRINEC.

**Criteria and results** (each to be checked against its MDCalc page while building):

- **Canadian CT Head Rule.** Applies to GCS 13–15 with loss of consciousness, amnesia or disorientation.
  - High risk: GCS <15 at 2 h; suspected open or depressed skull fracture; any sign of basal skull fracture; vomiting ≥2 episodes; age ≥65.
  - Medium risk: amnesia before impact ≥30 min; dangerous mechanism.
  - Result: CT indicated (high or medium risk), or not indicated by the rule.
  - A hint lists the exclusions: anticoagulation, seizure, obvious penetrating injury.
- **Canadian C-Spine Rule.**
  1. Any high-risk factor means imaging: age ≥65, dangerous mechanism, paraesthesias in the extremities.
  2. Otherwise, no low-risk factor also means imaging. The low-risk factors are: simple rear-end collision, sitting in the ED, ambulatory at any time, delayed onset of neck pain, no midline tenderness.
  3. Otherwise, a choice: able / unable to actively rotate the neck 45° left and right.
- **NEXUS.** Five criteria. If none is present, no imaging is needed.
- **Ottawa Ankle Rule.** Two parts:
  - ankle X-ray: malleolar pain plus tenderness at the posterior edge or tip of either malleolus, or unable to weight-bear (4 steps);
  - foot X-ray: midfoot pain plus tenderness at the 5th metatarsal base or the navicular, or unable to weight-bear.
- **Ottawa Knee Rule.** An X-ray is indicated if any of these is present:
  - age ≥55;
  - isolated patellar tenderness;
  - fibular head tenderness;
  - unable to flex to 90°;
  - unable to weight-bear (4 steps).
- **Ottawa SAH Rule.** For an alert patient with a new severe atraumatic headache peaking within 1 h. Investigate if any of these is present:
  - age ≥40;
  - neck pain or stiffness;
  - witnessed loss of consciousness;
  - onset during exertion;
  - thunderclap onset;
  - limited neck flexion on exam.
- **Alvarado score (MANTRELS), out of 10.** Bands: 1–4 low, 5–6 possible, 7–8 probable, 9–10 very probable.

  | Criterion | Points |
  |---|---|
  | Migration of pain to the right iliac fossa | 1 |
  | Anorexia | 1 |
  | Nausea or vomiting | 1 |
  | Right iliac fossa tenderness | 2 |
  | Rebound | 1 |
  | Temperature ≥37.3 °C | 1 |
  | White cell count >10 | 2 |
  | Neutrophils >75% | 1 |

- **Centor (McIsaac).**
  - One point each: temperature >38 °C, no cough, tender or swollen anterior cervical nodes, tonsillar swelling or exudate.
  - Age: 15–44 scores 0; ≥45 scores −1.
- **FeverPAIN.** One point each: fever in the last 24 h, purulence, attended within 3 days of onset, severely inflamed tonsils, no cough or coryza. Results use the NICE NG84 bands:
  - 0–1: no antibiotic;
  - 2–3: consider no antibiotic or a back-up prescription;
  - 4–5: consider an immediate or back-up antibiotic.
- **CURB-65.** One point each: confusion, urea >7 mmol/L, respiratory rate ≥30, SBP <90 or DBP ≤60, age ≥65.
  - Bands: 0–1 low, 2 moderate, 3–5 high severity.

**Red flags cite the tools.** Where a red-flag line covers the same ground, it opens with "... documented above" when the tool is switched on. This is the existing pattern used for HEART, EDACS and HINTS. For example:
- the Trauma head and C-spine lines;
- the Neck Pain C-spine line;
- the Headache subarachnoid haemorrhage line.

## Builder's calls (correct any of these)

- **One affected tooth per patient**, with a free-text box for "also involving ..." if needed.
- **Tool items that need a lab** (Alvarado's white cell count and neutrophils, CURB-65's urea) are ticked by hand, like Glasgow-Blatchford's fields today. They are not filled from the Labs tab.
  - CURB-65's urea is a choice: >7 / ≤7 / not done.
  - "Not done" scores CRB-65 and says so in the note.
- **Pertinent ROS for both new complaints:** fever, sore throat, difficulty swallowing, voice change, shortness of breath, ear pain, headache, visual change, itch or rash. Any of these not yet in the ROS lists are added.
- **No decision tool for Dental Pain or Facial Swelling.** MDCalc has none that fits.
- **No separate plan document.** This follows the Dizziness / Rectal Pain pattern, and the tests carry the detail:
  - `exam-cover` picks up the new modules automatically;
  - a new suite covers the tooth wording, the bimanual line, bilious vomiting and each tool's scoring and bands.

## Changes made while building

- **HPI questions that repeat the pertinent ROS were left out.** This avoids the duplicate that caused the dizziness hearing contradiction. Swelling, mouth opening, swallowing, breathing, fever and eye symptoms are asked once, in the pertinent ROS rows, and still reach the HPI sentence.
  - Dental HPI: character, recent dental work, antibiotics started, regular dentist, and the usual worse/better, treatment and investigations rows.
  - Facial swelling HPI: side, where, itchy or painful, possible trigger (including ACE inhibitor), family history of angioedema, swelling when eating.
  - Previous episodes uses the existing "Previous similar episodes" row.
- **New ENT ROS items:** "facial swelling" and "difficulty opening the mouth".
- **Facial Swelling pertinent ROS has 18 items** (the app's cap); chills was dropped and fever kept.
- **Dry socket** is omitted until tapped: the first tap prints the normal socket line, the second prints dry socket.
- **CURB-65** reads RR and DBP from the vitals as well as age and SBP. The urea answer prints as "Urea: >7 mmol/L" or "Urea: not done", like HEART's "ECG:" answers.
- **Red flags cite:** Canadian CT Head Rule (Trauma brain injury), Canadian C-Spine Rule and NEXUS (Trauma and Neck Pain C-spine lines), Ottawa SAH Rule (Headache), Alvarado (Appendicitis), CURB-65 (URTI pneumonia). Centor, FeverPAIN and the Ottawa ankle and knee rules have no matching red flag line.

## After MDCalc check and independent review

- **Checked against MDCalc:** Canadian CT Head Rule (calc/608), Ottawa SAH Rule (calc/3875), Ottawa Knee Rule (calc/368), FeverPAIN (calc/3316), Alvarado (calc/617). Items match. Changes made to match MDCalc:
  - Alvarado results use MDCalc's Coleman 2018 bands, which need sex: low risk ≤1 (men) / ≤2 (women), high risk ≥9 (men) / ≥10 (women), otherwise intermediate. Sex fills in from Patient Details.
  - FeverPAIN items use MDCalc's wording. MDCalc shows no result bands, so the NICE NG84 bands stay.
  - Ottawa Knee weight-bearing adds "limping is okay"; the CT Head hint adds "within 24 hours".
- **Review fixes:**
  - The Airway section printed twice (once as "Airway / Angioedema", even with HEENT off). The anaphylaxis airway line now skips complaints that place Airway under HEENT.
  - Facial Swelling "Feels" is one choice (Itchy / Painful / Both / Neither); the answer hides the matching "no pruritus" and "no facial pain" ROS negatives. "Eating" left the worse-with list, as "Swelling when eating" asks it.
  - Ottawa Ankle: bone tenderness at a malleolus (or 5th metatarsal base / navicular) counts as pain in that zone, so it can no longer say "no X-ray" while listing positive tenderness.
  - Cited red flags use shorter wording the tool's result cannot contradict (e.g. "NEXUS criteria documented above; no stepoff deformity.").
  - "Also involving" text alone now prints.
- **Deferred (minor):** a blank age (or a BP without a diastolic value for CURB-65) keeps a rule "incomplete" even when a criterion already decides the result. Safe, as nothing blank is scored as normal.
