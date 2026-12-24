# Coding Worksheet — Case AR-2026-0417

> **Rule:** All entries below are derived strictly from the supplied case facts for `AR-2026-0417`. Fields not present in the source facts are explicitly marked `Not reported`.

---

## 1. Product Coding & Normalization

| Role | Reported Product Name | Normalized Product Name | Dose & Frequency | Route | Indication | Start Date | Stop Date | Action Taken |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Suspect** | Lomarex | Lomarex *(fictional practice product)* | 400 mg, three times daily (TID) | Not reported *(oral implied by tablet/capsule context, kept as Not reported)* | Knee osteoarthritis pain | 15 Sep 2026 | 29 Sep 2026 | Drug withdrawn (stopped on 29 Sep 2026) |
| **Concomitant / Co-suspect** | Aspirin | Aspirin (acetylsalicylic acid) | 75 mg, once daily | Not reported | Secondary prevention post-myocardial infarction (heart attack in 2019) | Years prior to event (exact date not reported) | Paused (exact stop date not reported); restarted 06 Oct 2026 | Drug interrupted / paused, then restarted on 06 Oct 2026 on cardiology advice |
| **Concomitant (Treatment)** | Pantoprazole | Pantoprazole | 40 mg, once daily | Not reported | Treatment of bleeding stomach ulcer *(started during/after admission)* | Not reported *(during/after 29 Sep 2026 admission)* | Ongoing / Not reported | Not applicable (corrective treatment) |

---

## 2. Adverse Event & Medical History Coding

| Category | Reported Term | Normalized Term | Standard Coding Term (MedDRA-style PT) | System Organ Class (SOC) | Onset Date | Outcome | Seriousness Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Adverse Event 1** | Black tarry stools | Melena | Melaena | Gastrointestinal disorders | 28 Sep 2026 | Recovering / Resolved (no further bleeding as of 14 Oct 2026) | Serious — Hospitalisation (admitted 29 Sep 2026 – 04 Oct 2026) |
| **Adverse Event 2** | Bleeding stomach ulcer | Gastric ulcer haemorrhage | Gastric ulcer haemorrhage | Gastrointestinal disorders | Diagnosed 30 Sep 2026 (endoscopy) | Recovering (treated during endoscopy; no further bleeding as of 14 Oct 2026) | Serious — Hospitalisation |
| **Adverse Event 3 (Lab)** | Haemoglobin on admission 8.9 g/dL (was 12.8 g/dL in August) | Haemoglobin decreased | Haemoglobin decreased | Investigations | 29 Sep 2026 (on admission) | Recovering (10.6 g/dL on 14 Oct 2026) | Associated with bleeding event |
| **Medical History 1** | Heart attack in 2019 | Myocardial infarction (2019) | Myocardial infarction | Cardiac disorders | 2019 | Past / Resolved | — |
| **Medical History 2** | Knee osteoarthritis pain | Knee osteoarthritis | Osteoarthritis | Musculoskeletal and connective tissue disorders | Prior to 15 Sep 2026 | Ongoing (indication for Lomarex) | — |
| **Social / Negative History** | No previous ulcer; does not drink alcohol | No history of peptic ulcer; non-drinker | — | — | — | — | — |

---

## 3. Traceable Coding Decisions & Rationale

- **Route of Administration:** Marked `Not reported` for all three products because the source facts do not explicitly state the route (e.g., oral), even though it is clinically typical.
- **Melaena vs. Gastric ulcer haemorrhage:** Both are coded separately because *black tarry stools* (28 Sep 2026) was the presenting symptom reported initially, and *bleeding stomach ulcer* (30 Sep 2026) was the endoscopic diagnosis.
- **Haemoglobin drop:** Coded as *Haemoglobin decreased* (from 12.8 g/dL in August 2026 to 8.9 g/dL on admission on 29 Sep 2026, improving to 10.6 g/dL on 14 Oct 2026).
- **No invented facts:** Patient weight (`Not reported`), exact aspirin pause date (`Not reported`), and exact pantoprazole start date (`Not reported`) are left unassumed.
