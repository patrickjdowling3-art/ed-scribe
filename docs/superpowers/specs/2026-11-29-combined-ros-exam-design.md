# Combined ROS and Exam, Driven by Chief Complaint

Date: 2026-11-29
Status: Draft for review

## Goal

Put the review of systems (ROS) and physical exam on one page. Choosing the chief complaint sets up both. The ROS loads with a short list of pertinent questions for that complaint. Other ROS findings can still be added afterwards, as the exam allows today.

## Decisions made

| Question | Decision |
|---|---|
| Layout | One page with the ROS, then the exam. The ROS tab is removed. |
| Starting state of preloaded questions | Pertinent negatives ("does not complain of"). |
| Source of preloaded questions | A curated list per complaint, mostly existing ROS items plus a few new ones. |
| ROS closing sentence | Optional switch, off by default. |
| Implementation | Approach A: rework the page and reuse the existing ROS engine. Keep the single `index.html` file. |

## Page layout

Tabs become **Assessment | POCUS | Output**. The Assessment page, top to bottom:

1. **Chief complaint**: the existing Complaint Module selector, moved to the top. It sets up both the ROS and the exam.
2. **Review of Systems**
   - **Pertinent ROS for [complaint]**: highlighted, grouped by system, preloaded as "does not complain of". Each tap cycles does not complain of → complains of → omitted → does not complain of. Items that have detail fields today (e.g. chest pain: location, nature, radiation) open those fields when marked "complains of".
   - **Other systems**: the existing 14-system list, collapsed. Items start blank and only go in the note if you tap them (blank → does not complain of → complains of → blank).
   - **"All other systems reviewed and negative except as noted in the HPI"**: a switch, off by default.
3. **Physical exam**: patient description, vitals, complaint exam findings and exam sections performed, unchanged.
4. **Clinical decision tools**, then **red flag synthesis**, unchanged.

With **Basic scaffold only**, there is no pertinent list. Only Other systems and the closing switch are shown.

## Behaviour

- **One answer per finding.** Pertinent items point at the same stored finding (system + finding name) as the full list, so a finding is never charted twice. Answering it in either place updates both.
- **Changing complaint** clears the answers to the old complaint's pertinent items and preloads the new ones. Answers made only under Other systems are kept.
- **Sex-specific items** (marked [F] or [M] below) are preloaded only when Sex matches. With Sex set to "Person", both are preloaded. If Sex changes after preloading, the affected items are added or removed.
- **Reset** clears all ROS answers and the closing switch.

## The note

The REVIEW OF SYSTEMS section keeps today's format: answered findings only, grouped by system. "Complains of" items come first, then "does not complain of". The closing sentence follows if it's switched on.

If nothing is answered and the switch is off, the REVIEW OF SYSTEMS section is left out of the note. The old Focused and Full modes, and the fixed sentence "A focused review of systems was performed…", are removed.

## Code changes (index.html)

- **Markup:** remove the ROS tab and panel. Move the complaint selector to the top of the Assessment (exam) panel. Add the ROS block under it, with a pertinent list container, the existing system sections (collapsed) and the closing switch.
- **Data:** add a `COMPLAINT_ROS` table mapping each complaint to `[system, finding, sex?]` entries. Add the new findings listed below to their systems in `ROS_SYSTEMS`.
- **State:** `rosState` stays the single store. Preloading sets pertinent findings to 1 (does not complain of). Track which findings are pertinent, so changing complaint can clear only those.
- **Rendering:** pertinent rows reuse the existing row and detail-panel markup. Both copies of a finding update together.
- **Output:** drop `rosMode`. Generate only from answered findings, then add the closing sentence if switched on.
- **Tabs:** update `showTab` and the tab bar for the three remaining tabs.
- **Tests:** Edge headless suites as before: preload per complaint, tap cycles, shared state between the two copies, complaint change, sex filtering, the closing switch, empty ROS omitted, reset. Re-run the existing abscess, decision tool, GI bleed and age suites.

## Pertinent ROS lists (draft for review)

These are drafts. The presenting complaint itself is left out (e.g. no "chest pain" for Chest Pain), so the note never says the patient denies their own complaint. Items marked **(new)** are added to that system's list. [F] means female only and [M] male only.

### Chest Pain
- Cardiovascular: exertional chest pain, pain radiating to arm, jaw or back **(new)**, palpitations, syncope or near-syncope, orthopnoea, paroxysmal nocturnal dyspnoea, leg swelling or oedema
- Respiratory: shortness of breath, cough, haemoptysis, pleuritic chest pain
- Constitutional: fever, diaphoresis **(new)**
- GI: nausea, heartburn or reflux

### Shortness of Breath
- Respiratory: cough, productive cough, haemoptysis, wheezing, stridor, pleuritic chest pain
- Cardiovascular: chest pain, palpitations, orthopnoea, paroxysmal nocturnal dyspnoea, leg swelling or oedema
- Constitutional: fever, chills

### Abdominal Pain
- GI: nausea, vomiting, diarrhoea, constipation, rectal bleeding, abdominal bloating, loss of appetite
- GU: dysuria, haematuria, vaginal bleeding (abnormal) [F], vaginal discharge [F], testicular pain [M]
- Constitutional: fever, chills
- Cardiovascular: chest pain

### Back Pain
- Neurological: limb weakness, numbness or paraesthesia, saddle anaesthesia **(new)**
- GU: urinary incontinence, difficulty voiding, dysuria, haematuria, flank pain
- GI: faecal incontinence **(new)**, abdominal pain
- Constitutional: fever, unintentional weight loss, night sweats
- Musculoskeletal: gait difficulty

### Syncope / Loss of Consciousness
- Cardiovascular: palpitations, chest pain
- Respiratory: shortness of breath
- Neurological: headache, dizziness or vertigo, seizures, tongue biting **(new)**, confusion or cognitive change, limb weakness, speech difficulty
- GU: urinary incontinence, vaginal bleeding (abnormal) [F]
- GI: rectal bleeding

### Headache
- Neurological: limb weakness, numbness or paraesthesia, speech difficulty, confusion or cognitive change, seizures, balance problems
- Eyes: visual changes, double vision, photophobia
- Constitutional: fever
- Musculoskeletal: neck stiffness **(new)**
- GI: nausea, vomiting

### Altered Mental Status
- Constitutional: fever
- Neurological: headache, seizures, limb weakness, speech difficulty, facial droop
- Respiratory: cough, shortness of breath
- GU: dysuria
- GI: vomiting, diarrhoea
- Psychiatric: auditory hallucinations, visual hallucinations, substance use concerns

### Trauma
- Neurological: loss of consciousness **(new)**, headache, confusion or cognitive change, numbness or paraesthesia, limb weakness
- Eyes: visual changes
- Musculoskeletal: neck pain, back pain
- Cardiovascular: chest pain
- Respiratory: shortness of breath
- GI: abdominal pain, vomiting
- GU: haematuria

### Stroke / Focal Neurological Deficit
- Neurological: facial droop, speech difficulty, limb weakness, numbness or paraesthesia, balance problems, dizziness or vertigo, headache, confusion or cognitive change, seizures
- Eyes: vision loss, double vision
- ENT: dysphagia
- Cardiovascular: palpitations, chest pain

### Urinary Symptoms / Flank Pain
- GU: dysuria, urinary frequency, urinary urgency, haematuria, suprapubic pain, flank pain, difficulty voiding, urethral discharge [M], vaginal discharge [F], testicular pain [M]
- Constitutional: fever, chills
- GI: nausea, vomiting

### Palpitations
- Cardiovascular: chest pain, syncope or near-syncope, exertional dyspnea
- Respiratory: shortness of breath
- Neurological: dizziness or vertigo, presyncope
- Endocrine: heat or cold intolerance, excessive sweating
- Constitutional: unintentional weight loss
- Psychiatric: anxiety, substance use concerns

### Allergic Reaction / Anaphylaxis
- Skin: rash, urticaria or hives, pruritus or itching
- Allergic / Immunologic: angioedema
- ENT: throat tightness **(new)**, hoarseness, dysphagia
- Respiratory: shortness of breath, wheezing, stridor
- GI: nausea, vomiting, abdominal pain
- Neurological: presyncope

### Eye Complaints
- Eyes: eye pain, eye redness, eye discharge, photophobia, blurred vision, vision loss, double vision, floaters or flashes, foreign body sensation **(new)**
- Neurological: headache
- GI: nausea

### Neck Pain
- Musculoskeletal: neck stiffness **(new)**, limited range of motion
- Neurological: numbness or paraesthesia, limb weakness, headache, gait instability, dizziness or vertigo
- Constitutional: fever, unintentional weight loss, night sweats
- ENT: sore throat, dysphagia
- GU: urinary incontinence

### DVT Rule Out
- Respiratory: shortness of breath, pleuritic chest pain, haemoptysis
- Cardiovascular: chest pain, palpitations, syncope or near-syncope
- Hematologic: blood clot history
- Skin: skin colour change
- Constitutional: fever, unintentional weight loss

### Rash
- Skin: pruritus or itching, skin pain or tenderness **(new)**, blistering or skin peeling **(new)**, urticaria or hives
- ENT: mouth sores
- Eyes: eye redness
- Allergic / Immunologic: angioedema
- Constitutional: fever, malaise
- Musculoskeletal: joint pain
- Respiratory: shortness of breath
- Hematologic: petechiae or purpura

### Cold / Flu / URTI
- ENT: sore throat, nasal congestion, rhinorrhoea, ear pain, odynophagia, hoarseness, facial pain or pressure
- Respiratory: cough, shortness of breath, wheezing
- Constitutional: fever, chills
- Musculoskeletal: muscle aches or myalgia
- Neurological: headache

### Nausea / Vomiting / Diarrhoea
- GI: nausea, vomiting, diarrhoea, abdominal pain, rectal bleeding, unable to tolerate oral fluids **(new)**
- GU: reduced urine output **(new)**
- Constitutional: fever, chills
- Neurological: presyncope, headache

(Nausea, vomiting and diarrhoea are all listed because a patient may have only one of them. Tap the ones present.)

### Joint Pain / Arthritis
- Musculoskeletal: joint swelling, joint stiffness, muscle aches or myalgia, limited range of motion
- Constitutional: fever, chills
- Skin: rash, wound or laceration (covers skin breaks and wounds)
- Eyes: eye redness
- GU: dysuria, urethral discharge [M], vaginal discharge [F]
- GI: diarrhoea

### Substance Use / Intoxication / Withdrawal
- Psychiatric: suicidal ideation, homicidal ideation, self-harm, depression or low mood, anxiety, agitation, auditory hallucinations, visual hallucinations
- Neurological: seizures, tremor
- Cardiovascular: chest pain, palpitations
- GI: nausea, vomiting

### Abscess / Skin Infection
- Constitutional: fever, chills, rigors
- Skin: spreading redness **(new)**, discharge or drainage from the area **(new)**
- Hematologic: lymph node swelling
- Endocrine: polydipsia (excess thirst), polyuria (excess urination)
- Psychiatric: substance use concerns

### GI Bleeding
- GI: haematemesis or coffee-ground vomiting **(new)**, melaena or black stools **(new)**, rectal bleeding, abdominal pain, heartburn or reflux, change in bowel habit
- Cardiovascular: syncope or near-syncope, palpitations, chest pain
- Respiratory: shortness of breath
- Constitutional: unintentional weight loss, fatigue
- Skin: jaundice or icterus
- Hematologic: easy bruising, fatigue or pallor

## Out of scope

- Splitting `index.html` into separate files.
- Changes to the exam modules, decision tools, POCUS or synthesis text.
- Per-finding free text beyond the existing detail fields.
