# ajcc-breast-cancer-staging

## Overview
A rule-based clinical staging system implementing the AJCC 8th Edition breast cancer staging criteria — both the anatomic stage (based on tumor size, lymph node involvement, and metastasis) and the clinical prognostic stage (which further incorporates biomarkers and tumor grade). Built as a deterministic decision engine rather than a trained model, since staging follows fixed clinical criteria rather than patterns learned from data.

## Why Rule-Based, Not Machine Learning
AJCC staging is defined by explicit clinical criteria (lookup tables and thresholds published in the AJCC Cancer Staging Manual), not a pattern to be learned from data. A rule-based engine is the correct tool here — it's fully interpretable, matches the published clinical standard exactly, and doesn't require a training dataset. This project deliberately avoids using ML where it isn't the appropriate solution.

## How It Works

**Input:** a single patient's clinical values — tumor size (mandatory) and a set of optional fields (lymph node status, metastasis, skin/chest wall involvement, ER, PR, HER2, histologic grade). Any omitted field falls back to a conservative clinical default rather than failing.

**Staging pipeline:**
1. **Clinical T stage** — derived from tumor size (cm) against AJCC cutoffs (T0 if no tumor was found{special case},T1 ≤2cm, T2 2–5cm, T3 >5cm), with T4 overriding size entirely if skin/nipple or chest wall involvement is present
2. **Clinical N stage** — lymph node involvement, including N1mi (micrometastasis) as a distinct category
3. **Clinical M stage** — metastasis status, defaulting conservatively to M0 if unknown
4. **Anatomic stage** — derived from the T/N/M combination via the AJCC 8th edition lookup table (Table 48.3)
5. **Molecular subtype** — classified from ER/PR/HER2 status into HR+/HER2-, HR+/HER2+, HR-/HER2+, or Triple Negative
6. **Prognostic stage** — the anatomic stage is shifted up or down based on molecular subtype and histologic grade, following AJCC's prognostic stage adjustment rules, including explicit handling of documented exceptions and gaps in the official staging table

**Missing data handling:** if any biomarker or grade is missing, the function returns the anatomic stage with a clear note on which specific fields were missing, rather than guessing at a prognostic stage — the design assumes it's better to report an incomplete-but-honest result than a confidently wrong one.

## Validation
This is a deterministic rule-based system, not a trained model, so no training dataset was used. The staging logic was validated against a set of manually constructed patient profiles covering a range of scenarios: varying T/N/M combinations, complete vs. missing biomarker data, and known edge cases in the AJCC prognostic table (e.g., documented unassignable combinations). Example outputs:

```python
stage_patient(tumor_size=1, lymphadenopathy=1, er=1)
# → "Anatomic: IIA (prognostic stage incomplete — missing: PR, HER2, grade)"

stage_patient(tumor_size=6.5, skin_nipple=0, lymphadenopathy=1, her2=0, histologic_grade=3)
# → "Anatomic: IIIA (prognostic stage incomplete — missing: ER, PR)"

stage_patient(no_primary_tumour=True, lymphadenopathy=0.5, er=1, pr=1, her2=0, histologic_grade=2)
# → "Prognostic: IA"
```

## What I'd Improve Next
- Extend from single-patient calls to batch processing over a full patient dataset (e.g., the TCIA/Kaggle breast cancer imaging dataset) for population-level analysis
- Add unit tests formalizing the manual validation cases into an automated test suite
- Build a simple web form (Streamlit) for non-technical clinical users to input values and get a staging result

## Tech Stack
Python, NumPy, Pandas

## Project Structure
├── notebook.ipynb # Full staging engine: T/N/M assignment, anatomic + prognostic logic, examples
├── requirements.txt
└── README.md
