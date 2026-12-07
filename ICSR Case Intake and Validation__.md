# Task 02: ICSR Case Intake and Validation

**Objective:** Recognize the minimum valid case elements and document missing information accurately.
**Deliverable:** De-identified ICSR form, chronology, and completeness checklist.
**Level:** Beginner-friendly | **Time:** 45-60 minutes

> ⚠️ All data below is **fictional and de-identified**. The product "Zentrabex" does not exist. No real patient, reporter, or company information is used.

---

## 1. Source Narrative (fictional, de-identified)

> On 10-MAR-2025, a physician reported that a 58-year-old female patient started **Zentrabex 50 mg tablets, once daily by mouth**, on 01-MAR-2025 for hypertension. On 05-MAR-2025 the patient developed an itchy rash on the trunk and arms. On 06-MAR-2025 she developed swelling of the lips and visited the emergency room. She was given cetirizine 10 mg and prednisolone 30 mg. Zentrabex was stopped on 06-MAR-2025. By 09-MAR-2025 the rash was improving and the lip swelling had resolved. The patient also takes metformin 500 mg twice daily for type 2 diabetes. Batch number was not reported. The physician considers the event possibly related to Zentrabex. No re-exposure has occurred.

---

## 2. Step 1: Identify the Four Minimum Valid Case Criteria

An ICSR is **valid** only if all four elements are present.

| # | Criterion | Present? | Evidence from narrative |
|---|-----------|----------|-------------------------|
| 1 | **Identifiable patient** | ✅ Yes | 58-year-old female (age + sex are enough) |
| 2 | **Identifiable reporter** | ✅ Yes | Physician (healthcare professional) |
| 3 | **Suspect product** | ✅ Yes | Zentrabex 50 mg tablets |
| 4 | **Adverse event** | ✅ Yes | Pruritic rash; lip swelling (angioedema) |

**Validity decision:** ✅ **VALID ICSR**. All four minimum criteria are met.
**Case type:** Spontaneous report from a healthcare professional.
**Day 0 (date received):** 10-MAR-2025.

---

## 3. De-identified ICSR Form (CIOMS-style)

### A. Administrative Information

| Field | Entry |
|-------|-------|
| Case ID | FICT-2025-0002 |
| Report type | Initial |
| Source | Spontaneous |
| Date first received (Day 0) | 10-MAR-2025 |
| Country of occurrence | Not reported |
| Report seriousness | Serious (medically significant) |

### B. Patient Information

| Field | Entry |
|-------|-------|
| Patient identifier | PT-002 (initials withheld) |
| Age at onset | 58 years |
| Sex | Female |
| Weight / Height | Not reported |
| Pregnancy | Not reported |
| Medical history | Type 2 diabetes mellitus (start date unknown) |
| Known allergies | Not reported |

### C. Reporter Information

| Field | Entry |
|-------|-------|
| Reporter type | Physician (HCP) |
| Name / contact | Withheld (de-identified) |
| Primary source qualification | Healthcare professional |
| Reporter's causality | Possibly related |

### D. Suspect Product

| Field | Entry |
|-------|-------|
| Product | Zentrabex (fictional) |
| Strength / form | 50 mg tablet |
| Dose / route / frequency | 50 mg, oral, once daily |
| Indication | Hypertension |
| Start date | 01-MAR-2025 |
| Stop date | 06-MAR-2025 |
| Duration of therapy | 6 days |
| Batch / lot number | Not reported |
| Action taken | Drug withdrawn |
| Dechallenge | Positive (events improved after stopping; note treatment was also given) |
| Rechallenge | Not done |

### E. Concomitant Products

| Product | Dose | Indication | Dates |
|---------|------|------------|-------|
| Metformin | 500 mg BID oral | Type 2 diabetes | Start unknown, ongoing |

### F. Adverse Events

| Event (reported term) | MedDRA PT (suggested) | Onset | Resolution | Outcome | Seriousness |
|-----------------------|-----------------------|-------|------------|---------|-------------|
| Itchy rash on trunk and arms | Rash pruritic | 05-MAR-2025 | Not resolved | Recovering | Non-serious |
| Swelling of the lips | Swelling of lip / Angioedema | 06-MAR-2025 | 09-MAR-2025 | Recovered | Serious: medically significant (ER visit, angioedema is on the Important Medical Event list) |

### G. Treatment of Events

| Treatment | Dose | Date |
|-----------|------|------|
| Cetirizine | 10 mg | 06-MAR-2025 |
| Prednisolone | 30 mg | 06-MAR-2025 |

### H. Seriousness Criteria Check

| Criterion | Yes/No |
|-----------|--------|
| Death | No |
| Life-threatening | No (not reported) |
| Hospitalization | No (ER visit only, no admission reported) |
| Disability | No |
| Congenital anomaly | No |
| Medically important event | **Yes** (angioedema) |

### I. Narrative Summary (case-processor version)

A 58-year-old female with type 2 diabetes started Zentrabex 50 mg once daily on 01-MAR-2025 for hypertension. On Day 5 of therapy (05-MAR-2025) she developed a pruritic rash on the trunk and arms, followed on 06-MAR-2025 by lip swelling for which she attended the emergency room and received cetirizine and prednisolone. Zentrabex was withdrawn on 06-MAR-2025. Lip swelling resolved by 09-MAR-2025 and the rash was improving. The reporting physician assessed the events as possibly related. Concomitant metformin was continued. Batch number, allergy history, and country are unknown.

---

## 4. Chronology

### 4.1 Medication Chronology

| Date | Day of therapy | Medication event |
|------|----------------|------------------|
| Before 01-MAR-2025 | n/a | Metformin 500 mg BID ongoing (start unknown) |
| 01-MAR-2025 | Day 1 | Zentrabex 50 mg once daily started |
| 06-MAR-2025 | Day 6 | Zentrabex stopped (last dose date to be confirmed) |
| 06-MAR-2025 | n/a | Cetirizine 10 mg and prednisolone 30 mg given in ER |

### 4.2 Event Chronology (combined timeline)

```
01-MAR  Zentrabex started ─────────────────────────────┐
05-MAR  Itchy rash on trunk and arms (onset Day 5)      │ on drug
06-MAR  Lip swelling, ER visit, treatment given,        │
        Zentrabex STOPPED ──────────────────────────────┘
09-MAR  Lip swelling resolved; rash improving
10-MAR  Report received by company (Day 0)
```

### 4.3 Time to Onset (TTO)

- Rash: **4 days** after first dose (01 to 05 MAR)
- Lip swelling: **5 days** after first dose (01 to 06 MAR)
- Temporal relationship: plausible for a hypersensitivity reaction.

---

## 5. Facts vs. Assumptions vs. Missing Information

### ✅ Reported Facts (stated in the source)

- Patient is a 58-year-old female.
- Reporter is a physician.
- Zentrabex 50 mg once daily, started 01-MAR-2025, stopped 06-MAR-2025.
- Rash onset 05-MAR-2025; lip swelling onset 06-MAR-2025.
- ER visit; cetirizine and prednisolone given.
- Lip swelling resolved 09-MAR-2025; rash improving.
- Concomitant metformin for type 2 diabetes.
- Reporter's causality: possible.

### ⚠️ Assumptions (NOT stated, must not be entered as fact)

| Assumption | Why it is only an assumption |
|------------|------------------------------|
| The reaction is an allergic reaction | Diagnosis not stated by the reporter |
| The patient was not hospitalized | Only "ER visit" is stated; admission not confirmed |
| Last dose was on 06-MAR-2025 | Stop date given, last dose time not confirmed |
| Metformin is unrelated | Not assessed by reporter |
| Lip swelling is angioedema | MedDRA coding choice; clinical diagnosis not confirmed |
| Prednisolone and cetirizine caused the improvement | Dechallenge is confounded by treatment |

### ❓ Missing Information (to request via follow-up)

| # | Missing item | Why it matters |
|---|--------------|----------------|
| 1 | Batch / lot number and expiry | Quality investigation |
| 2 | Country of occurrence | Regulatory reporting timelines |
| 3 | Known drug or food allergies | Alternative causes |
| 4 | Breathing difficulty, throat tightness, blood pressure at ER | Severity / anaphylaxis assessment |
| 5 | Was the patient admitted? Duration of ER stay | Seriousness criteria |
| 6 | Date and time of last Zentrabex dose | Accurate dechallenge |
| 7 | Rash outcome and date resolved | Outcome completeness |
| 8 | Prior exposure to similar drugs (e.g., ACE inhibitors) | Angioedema risk factor |
| 9 | Metformin start date | Concomitant history |
| 10 | Any new foods, supplements, or OTC drugs in the last 2 weeks | Alternative causes |
| 11 | Patient weight and height | Dose context |
| 12 | Lab tests or allergy tests done | Supporting evidence |

---

## 6. Follow-up Questions (ready to send to the reporter)

1. Could you please confirm the country where this event occurred?
2. Did the patient have any difficulty breathing, throat tightness, or low blood pressure?
3. Was the patient admitted to hospital, and if so, for how long?
4. What was the date and time of the last Zentrabex dose?
5. Does the patient have any known allergies (drugs, food, other)?
6. Has the rash fully resolved? If yes, on what date?
7. Could you provide the batch number and expiry date of the Zentrabex pack?
8. Has the patient ever taken ACE inhibitors or similar medicines?
9. Were any investigations performed (blood tests, allergy tests)?
10. Were any other new medicines, supplements, or foods taken in the 2 weeks before onset?

---

## 7. Completeness Checklist

### Minimum Criteria

- [x] Identifiable patient
- [x] Identifiable reporter
- [x] Suspect product
- [x] Adverse event

### Quality and Completeness

- [x] Day 0 documented
- [x] Reporter qualification recorded
- [x] Dose, route, frequency recorded
- [x] Indication recorded
- [x] Start and stop dates recorded
- [x] Event onset dates recorded
- [x] Event outcome recorded
- [x] Treatment recorded
- [x] Concomitant medication recorded
- [x] Medical history recorded
- [x] Seriousness assessed
- [x] Reporter causality recorded
- [x] Dechallenge / rechallenge recorded
- [x] Facts separated from assumptions
- [ ] Batch number (missing, follow-up requested)
- [ ] Country (missing, follow-up requested)
- [ ] Allergy history (missing, follow-up requested)
- [ ] Hospitalization status confirmed (missing, follow-up requested)
- [ ] Rash resolution date (missing, follow-up requested)

**Completeness score:** 14 / 19 items complete (about 74%).
**Status:** Valid initial case. **Follow-up required.**

---

## 8. Optional Portfolio Upgrade: Company Causality Assessment

| Factor | Assessment |
|--------|------------|
| Temporal relationship | Plausible (onset Day 5-6) |
| Dechallenge | Positive but confounded by treatment |
| Rechallenge | Not done |
| Alternative causes | Metformin (unlikely), unknown allergy history |
| Biological plausibility | Hypersensitivity reactions are plausible with new drug exposure |
| **Company causality** | **Possible** (agrees with reporter) |

---

## 9. How I Did This (Method Used)

1. Read the narrative twice and highlighted patient, reporter, product, event.
2. Checked the four minimum criteria and declared the case valid.
3. Filled each ICSR form section only with information stated in the narrative.
4. Built medication and event timelines and calculated time to onset.
5. Sorted every detail into **fact**, **assumption**, or **missing**.
6. Wrote follow-up questions for each missing item.
7. Completed the checklist and scored completeness.

---

## 10. Repository Structure (for submission)

```
icsr-case-intake-validation/
├── README.md                  ← this file (one link is enough)
├── icsr_form.md               (optional: split sections)
├── chronology.md              (optional)
└── completeness_checklist.md  (optional)
```

---

*Disclaimer: Training exercise only. Fictional product and fictional case. Not for clinical or regulatory use.*
