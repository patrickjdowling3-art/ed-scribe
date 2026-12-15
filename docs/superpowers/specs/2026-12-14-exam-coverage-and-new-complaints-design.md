# Exam coverage fix, GU changes, and two new complaints — design (short)

Approved 2026-12-14.

## Why

The user found that the genitourinary exam doesn't always reach the generated note. They asked for:
- a review of every complaint's exam, so that nothing entered is left out;
- two new complaints: Dizziness, and Haemorrhoids / Rectal Pain.

## What was wrong

A probe ticked every exam entry on every complaint and checked whether the note changed. These entries never reached the note:

- **Eye Complaints:** all sections except Fundoscopy.
- **Neck Pain:** inspection, range of motion, vascular and lymph nodes.
- **URTI:** the systemic section.
- **Sections whose toggle a complaint never switched on:**
  - Respiratory for Syncope, AMS and Palpitations;
  - Abdomen for AMS and Anaphylaxis;
  - Extremities for Anaphylaxis;
  - Skin for Headache and Urinary;
  - Back for Chest Pain.
- **Rash:** the characteristics and lesion size were dropped unless a location, type or colour was picked.
- **N/V/D:** blood and consistency were dropped unless a frequency or colour was picked.
- **Genitourinary:** printed nothing unless the complaint had its own GU findings. Only Urinary did, so Trauma, which switches GU on, printed nothing.

## Approaches

1. **Patch each complaint's lists by hand.** This is quick, but the next complaint can break the same way.
2. **Chosen: one table, one catch-all and one test.**
   - `EXAM_GATES` says which toggle shows each section key, with per-complaint exceptions.
   - Every section a complaint shows switches its toggle on when the complaint is loaded.
   - Marking a finding abnormal, choosing a dropdown value or tapping a chip switches its section back on.
   - The Eye and Neck Pain sections print in the HEENT and Neck positions (`EXAM_SLOTS`).
   - A catch-all prints any complaint section that is still missing from the note, if its toggle allows.
   - The `exam-cover` test ticks every entry on every complaint, including future ones.

## GU (approved)

- **Trauma** gets a Genitourinary / Perineum section:
  - blood at the urethral meatus;
  - perineal or scrotal bruising;
  - rectal exam and vaginal exam, both omitted until tapped.
- **Any other complaint without GU findings** prints this when GU is switched on: "Genitourinary: External genitalia normal in appearance, no swelling, lesions or discharge."

## New complaints (outline approved as proposed)

- **Dizziness / Vertigo**
  - HPI: type, pattern, episode length, triggers, hearing symptoms, recent viral illness, new blood pressure medicines.
  - Exam:
    - ears;
    - cardiovascular;
    - neurological;
    - HINTS: three dropdowns, printed only when chosen;
    - positional tests: Dix-Hallpike left and right, supine roll;
    - cerebellar / gait;
    - lying and standing BP.
  - No decision tool. The red flags say "HINTS examination documented above" once any HINTS dropdown is chosen.
- **Haemorrhoids / Rectal Pain**
  - HPI: bleeding, prolapse, pain on opening bowels, constipation or straining, previous haemorrhoids, blood thinners, family history of bowel cancer, pregnancy or recent birth (women only).
  - Exam:
    - abdomen;
    - perianal inspection, with dropdowns for prolapse type and fissure site;
    - rectal exam, omitted until tapped, including "deferred due to pain".
  - No decision tool. Four red flags.

## Builder's calls

- New ROS items:
  - "ear fullness" (ENT);
  - "painful defecation", "perianal swelling or lump" and "anal itching" (GI).
- Dizziness has no 0–10 severity score. Rectal pain has one.
- HPI answers remove the matching "does not complain of" items:
  - each hearing symptom is removed separately;
  - bleeding, prolapse, pain on opening bowels and straining.
- In the Rectal Pain exam, the dropdown values print before the findings in the Perianal line. This is how every dropdown in the existing exam modules works.
- No separate plan doc was written. The change follows the existing complaint pattern, and the tests (`exam-cover`, `new-complaints`) carry the detail.
