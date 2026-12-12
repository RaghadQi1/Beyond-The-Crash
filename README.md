<div align="center">

# ✈️ Beyond the Crash

### Six investigations into what really separates an aviation accident from a fatal one

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

</div>

---

## The idea

The most common accident circumstances are not always the deadliest. This project digs into recorded aviation accidents from the **NTSB CAROL** database and asks six questions — each written as a "case file" — about flight phases, weather, investigation findings, aircraft type, damage and survival.

It is an end-to-end exploratory data analysis: cleaning a messy real-world dataset, building careful comparisons, and presenting the story in a report and an interactive dashboard.

> **Scope:** the analysis is descriptive. It compares outcomes **among recorded accidents** — it does not estimate the risk of flying or prove causation.

## The six cases

| Case | Question | Headline finding |
|---|---|---|
| **01 · The Deadliest Moment** | Is the most common flight phase also the deadliest? | Landing appears in the most accidents (**3,139**) but only **2.20%** were fatal. Uncontrolled descent: **59.82%** fatal. |
| **02 · The Weather Paradox** | Are clear-weather (VMC) accidents less severe than instrument-weather (IMC) ones? | **11.98%** of VMC accidents were fatal vs. **59.66%** under IMC. |
| **03 · Human Error or Mechanical Failure?** | Which factors appear most in investigation findings? | Aircraft-related factors (**5,361** accidents) and human factors (**5,248**) are almost tied. |
| **04 · Does the Aircraft Matter?** | Do fatal outcomes differ by aircraft category and engine? | Airplanes: **13.53%** fatal; weight-shift aircraft: **38.46%** (small group of 39). |
| **05 · The Survival Paradox** | Can an aircraft be destroyed with no one killed? | **92.23%** of substantial-damage and **22.99%** of destroyed-aircraft accidents had zero fatalities. |
| **06 · The Hidden Pattern** | Do findings differ between fatal and nonfatal accidents? | Human factors in **85.68%** of fatal vs. **77.14%** of nonfatal accidents. |

**Bottom line:** how often something happens and how deadly it is are two different stories — and they have to be analyzed separately.

## Workflow

```mermaid
flowchart LR
    A[NTSB CAROL data<br/>9,995 cleaned records] --> B[Cleaning &<br/>preprocessing]
    B --> C[Analysis subset<br/>6,701 records with findings]
    C --> D[EDA & six case studies]
    D --> E[📄 PDF report]
    D --> F[📊 Streamlit dashboard]
```

**Data cleaning highlights**
- Investigated suspicious records and converted data types.
- Treated missing weather values as **"Not Reported"** after finding they were linked to missing investigation reports.
- Split multi-value fields (flight phases, damage, engine types) without double-counting accidents.
- Reviewed outliers in context instead of deleting real high-fatality accidents.

**Analysis techniques:** distribution plots on log scales, IQR outlier review, Spearman correlations for skewed counts, jittered scatter plots, and proportion comparisons with clear denominators.

## Interactive dashboard

The Streamlit dashboard reproduces the six cases and lets you filter by **weather condition, aircraft category, flight phase and fatal-outcome status**, with every chart recalculating live.

```bash
cd Beyond_the_Crash_Dashboard
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Repository contents

```text
Beyond-The-Crash/
├── Beyond_the_Crash__Final.ipynb      # Full analysis notebook
├── Beyond_the_Crash_Report.pdf        # Written report
└── Beyond_the_Crash_Dashboard/
    ├── app.py                         # Streamlit + Plotly dashboard
    ├── CAROL_Aviation_EDA.csv         # 6,701-record analysis dataset
    └── requirements.txt
```

## Limitations

- Covers recorded accidents only; there is no flight-exposure data, so these are not accident rates.
- Some fields are missing or inconsistently classified in the source records.
- Small groups (e.g. rare aircraft types) produce less stable percentages.
- Findings show associations, not causes.

---

<div align="center">
By <a href="https://github.com/RaghadQi1">Raghad Alqahtani</a> · Data: NTSB CAROL
</div>
