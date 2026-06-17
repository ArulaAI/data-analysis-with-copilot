# Sub-Lab A: Treasury Anomaly Detection
## Scenario Walkthrough (65 min)

**Your Role:** Treasury Data Analyst — Operations Risk Team
**Dataset:** `data/treasury_payments.xlsx` — 500 payment records, Q4 2024
**PII-Adjacent Field:** `counterparty_masked` — never include in any output, chart, or print statement

Follow these steps using GitHub Copilot for ALL work. Complete phases in order.

---

## The Situation

You are a Treasury Data Analyst on the Operations Risk team at **Meridian Asset Management**, a fictional institutional asset manager. The Treasury Operations team monitors large-value payment flows across five regions and four client segments — Pension Funds, Sovereign Wealth funds, Family Offices, and Endowments. When a payment deviates from established patterns in amount, timing, or counterparty behavior, it is flagged for analyst review.

At the end of Q4 2024, the team completed its quarterly review cycle. The results have not yet been briefed to the Head of Treasury Operations. Before that briefing can happen, someone needs to make sense of the raw flagged-payment data: confirm what was actually anomalous, identify where the risk is concentrated, and determine whether the team's risk scoring model is doing its job.

That task has landed with you. You have been handed `data/treasury_payments.xlsx` — 500 flagged payment records from Q4 2024. The data has not been cleaned. It contains known quality issues that will affect your analysis if left unaddressed. Your job is to profile the data, clean it, run four analytical questions that build toward a briefing, and produce a visualization dashboard the Head of Operations can review.

By the end of this scenario you will have answered: which payment types and client segments carry the highest confirmed anomaly rate, whether the anomaly volume is trending up or is a one-week spike, which region represents the greatest dollar exposure, and whether the risk scoring model is reliably separating confirmed anomalies from non-anomalies. Those four answers are the briefing.

---

## Timing Overview

| Phase | Time | Agent | Prompt | What You Do |
|---|---|---|---|---|
| **Phase 0** | 5 min | — | — | Setup and orientation |
| **Phase 1** | 10 min | Data Profiling Analyst | `/data-profiling` | Profile the dataset: find all quality issues |
| **Phase 2A** | 10 min | Data Cleaning Engineer | `/data-cleaning` | Clean the data |
| **Phase 2B** | 25 min | Exploratory Data Analyst | `/eda-analysis` | Run exploratory analysis |
| **Phase 3** | 15 min | Visualization Architect | `/data-visualization` | Build the visualization dashboard |
| **Phase 4 (Optional)** | 8 min | Report Writer | — | Write the final analysis report |

---

## Phase 0 — Setup (5 min)

### Objective
Confirm your environment is ready before touching any data. Every agent and prompt must be accessible, and the PII governance checklist must be open before you begin Phase 1.

> **Setup prerequisite:** If you have not yet installed the required libraries, run this now in your terminal before anything else:
> ```
> py -m ensurepip --upgrade
> python -m pip install --upgrade pip
> python -m pip install pandas numpy plotly openpyxl --index-url https://artifactory.fmr.com/api/pypi/pypi-releases/simple
> ```

1. Complete the setup checklist:
   - [ ] Repository open in VS Code
   - [ ] Copilot Chat active (`Ctrl+Shift+I` / `Cmd+Shift+I`)
   - [ ] Agent Selector Dropdown visible and populated in Copilot Chat
   - [ ] Type `/` in Copilot Chat — confirm prompt files appear
   - [ ] Read `VERIFY_BEFORE_SEND.md` before opening any data

2. **Quick directory check:**
```
data/
  treasury_payments.xlsx    ← your dataset
  treasury_schema.md        ← read this before Phase 1
outputs/                    ← all deliverables go here
scripts/                    ← your generated scripts go here
scenarios/sub-lab-A-treasury/
  exercises/
    flawed_treasury_analysis.md  ← bonus exercise (see Completion Checklist)
templates/                  ← copy these to outputs/ for each phase
reference/                  ← RIFCC-DA framework, policy, glossary
```

---

## Phase 1 — Data Ingestion & Quality Assessment (10 min)

### Objective
Profile `data/treasury_payments.xlsx` to discover all 11 embedded data quality issues. Confirm the row count, flag every sentinel value and invalid entry, and produce `outputs/A_profile.md` as your handoff to Phase 2.

**Agent:** Data Profiling Analyst
**Prompt file:** `/data-profiling`

> **Before prompting:** Read `data/treasury_schema.md` — specifically the Known Issues section. Sentinel values (`999` in `prior_alerts_90d`, `-1` in `analyst_confidence`), invalid flag values (`anomaly_confirmed = 2`), out-of-range `risk_score` values (valid range: 0.0 to 1.0), and `counterparty_masked` are all documented there.

1. Open Copilot Chat → select **Data Profiling Analyst** from Agent dropdown

2. **Recommended prompt:**
   Select **Data Profiling Analyst** from the Agent dropdown, then type `/data-profiling` and attach `#data/treasury_payments.xlsx` and `#data/treasury_schema.md`

   **Or use this custom prompt:**
   ```
   Role: Treasury Data Analyst profiling a payment dataset for quality issues before analysis.
   Input: data/treasury_payments.xlsx (pd.read_excel with openpyxl)
   Task: Generate and run scripts/profile_treasury.py to profile data/treasury_payments.xlsx.

   Requirements:
   1) Do not modify the dataframe; profiling only.
   2) Print row count, null count per column (count and %), value_counts for payment_type/region/client_segment/review_status, and numeric describe().
   3) Explicitly check and flag:
      - sentinel 999 in prior_alerts_90d
      - sentinel -1 in analyst_confidence (mark as "not rated", not a true score)
      - anomaly_confirmed = 2 as invalid for a binary flag
      - risk_score values > 1.0 (valid range is 0.0 to 1.0 per schema; report count of violating rows)
      - payment_type values not in ["Wire Transfer", "ACH Batch", "SWIFT", "Internal Transfer", "FX Settlement"] — flag any non-standard codes
      - mixed payment_date formats / parse issues
      - duplicate payment_id count
      - blank review_status
      - negative payment_amount values
      - PII-adjacent awareness for counterparty_masked (never print values)
   4) Save quality summary to outputs/A_profile.md.
   5) Print a quality gate table with PASS/FAIL per requirement above.
   6) End with exactly:
   ✅ Phase 1 profiling complete — handoff ready
   ```

3. **Confirm the script ran** and check terminal output for:
   - [ ] Row count = 500
   - [ ] Duplicate `payment_id` count reported
   - [ ] Sentinel `999` in `prior_alerts_90d` flagged separately from nulls
   - [ ] Sentinel `-1` in `analyst_confidence` flagged as "not rated" — not a real score
   - [ ] `anomaly_confirmed = 2` flagged as invalid for a binary flag
   - [ ] `risk_score` values > 1.0 flagged (expect 11 rows per schema)
   - [ ] Non-standard `payment_type` code flagged (expect "TRF")
   - [ ] Negative `payment_amount` values flagged
   - [ ] Mixed date formats in `payment_date` flagged
   - [ ] Blank `review_status` values flagged
   - [ ] `counterparty_masked` noted as PII-adjacent
   - [ ] Output saved to `outputs/A_profile.md`

### Success Criteria — Phase 1
- [ ] `scripts/profile_treasury.py` ran without error
- [ ] `outputs/A_profile.md` created and shows row count = 500
- [ ] All 11 data quality issues documented and quantified in `outputs/A_profile.md`
- [ ] `counterparty_masked` noted as PII-adjacent — no values printed

> `outputs/A_profile.md` is your handoff to Phase 2 — attach it with `#outputs/A_profile.md` in your next prompt.

---

## Phase 2 — Data Cleaning & Exploratory Analysis (35 min)

### Part A: Data Cleaning (10 min)

**Agent:** Data Cleaning Engineer
**Prompt file:** `/data-cleaning`

1. Select **Data Cleaning Engineer** from Agent dropdown

2. **Recommended prompt:**
   Select **Data Cleaning Engineer** from the Agent dropdown, then type `/data-cleaning` and attach `#data/treasury_payments.xlsx` and `#outputs/A_profile.md`

   **Or run these steps manually:**

   **Step 1 — Generate and run the cleaning script:**
   ```
   Role: Treasury Data Analyst cleaning a payment dataset prior to anomaly analysis.
   Input: data/treasury_payments.xlsx (pd.read_excel, pandas only); issues in #outputs/A_profile.md
   Task: Generate scripts/clean_treasury.py to clean the dataset. Every transformation must have
   an inline comment explaining the business justification. Print row count before cleaning,
   after each major step, and at the end. Save cleaned data to outputs/treasury_payments_clean.csv.

   Include these specific transformations:
   - Standardize payment_type: recode "TRF" to "Wire Transfer" (encoding inconsistency, 23 rows)
   - Handle risk_score > 1.0: recode to NaN (values above 1.0 are data entry errors per schema)
   - Handle negative payment_amount: remove rows (negative values are invalid for payment records)
   - Handle null payment_amount: remove rows (amount is required for anomaly analysis)
   - Handle duplicate payment_id: drop duplicates, keep first occurrence
   - Handle prior_alerts_90d = 999: recode to NaN (sentinel for system error per schema)
   - Handle analyst_confidence = -1: recode to NaN (legacy code for "not rated" per schema)

   Constraints: Never overwrite the source xlsx. Never print or expose counterparty_masked.
   Write the script to scripts/clean_treasury.py and run it.
   ```

   **Step 2 — Add the Cleaning Decision Log for `anomaly_confirmed = 2`:**
   ```
   For the anomaly_confirmed = 2 rows in the treasury payments dataset:
   1. List the business-valid options for handling them, one sentence each:
      (1) Drop rows — removes them from df_clean entirely
      (2) Recode to 0 — treats uncertain classifications as non-anomalies
      (3) Recode to NaN — marks classification as unknown; pandas excludes NaN from calculations automatically
   2. Apply option (3) Recode to NaN. Justification: NaN correctly marks these rows as
      "classification unknown" rather than forcing a determination. pandas excludes NaN from
      boolean and arithmetic operations automatically, so no downstream filter is needed.
   3. Add a comment block at the TOP of scripts/clean_treasury.py (before any imports):
      # == CLEANING DECISION LOG =============================================
      # Issue: anomaly_confirmed = 2 (n=[count] rows)
      # Options: (1) Drop rows  (2) Recode to 0  (3) Recode to NaN
      # Decision: Recode to NaN
      # Justification: Classification uncertain; NaN excluded from calculations automatically
      # Impact: analysis denominator = [n] (not 500)
      # ======================================================================
   4. Apply the recoding:
      df['anomaly_confirmed'] = df['anomaly_confirmed'].replace(2, pd.NA)
      Show the updated top of the file.
   ```

   **Step 3 — Add assertion block:**
   ```
   Add an assertion block at the end of scripts/clean_treasury.py:
     assert (df['anomaly_confirmed'].isin([0, 1]) | df['anomaly_confirmed'].isna()).all(), "Invalid anomaly_confirmed values remain"
     assert (df['payment_amount'] >= 0).all(), "Negative payment amounts remain"
     assert 999 not in df['prior_alerts_90d'].values, "Sentinel 999 still present in prior_alerts_90d"
     assert -1 not in df['analyst_confidence'].values, "Sentinel -1 still present in analyst_confidence"
     assert 'counterparty_masked' not in df.columns or df['counterparty_masked'].isna().all(), "PII column present"
     assert (df['risk_score'].isna() | (df['risk_score'] <= 1.0)).all(), "risk_score values above 1.0 remain"
     assert not df['payment_type'].isin(['TRF']).any(), "Non-standard payment_type code TRF remains"
   Print: "✅ All assertions passed — cleaned dataset is valid" if all pass. Run the script.
   ```

   **Step 4 — Add reconciliation report:**
   ```
   Add a function print_reconciliation_report(df_raw, df_clean) at the bottom of scripts/clean_treasury.py that prints:

   === RECONCILIATION REPORT ===
   Starting rows:                          500
   Duplicate payment_id removed:           [count]   -> Running total: [n]
   Negative payment_amount removed:        [count]   -> Running total: [n]
   Null payment_amount removed:            [count]   -> Running total: [n]
   anomaly_confirmed = 2 -> NaN:           [count]   -> Rows kept, value replaced; excluded from calculations
   prior_alerts_90d = 999 -> NaN:          [count]   -> Rows kept, value replaced
   analyst_confidence = -1 -> NaN:         [count]   -> Rows kept, value replaced
   payment_type "TRF" -> "Wire Transfer":  [count]   -> Rows kept, value standardized
   risk_score > 1.0 -> NaN:               [count]   -> Rows kept, value replaced
   -----------------------------------------------
   Final analysis-valid row count:         [n]
   Analysis denominator for all Phase 2B calculations: [n]
   =============================

   Call the function at end of script. Also save this report to outputs/A_reconciliation.txt.
   Run the updated script and confirm outputs/A_reconciliation.txt is created.
   ```

   **Step 5 — Self-review:**
   ```
   Review scripts/clean_treasury.py. Confirm:
   1. Every transformation has an inline business justification comment
   2. anomaly_confirmed = 2 rows recoded to NaN (not dropped, not recoded to 0)
   3. prior_alerts_90d = 999 is replaced with NaN (not used in calculations)
   4. analyst_confidence = -1 is replaced with NaN (not averaged)
   5. Negative and null payment_amount values are removed with a stated business reason
   6. payment_type "TRF" recoded to "Wire Transfer" with a stated business reason
   7. risk_score > 1.0 recoded to NaN with a stated business reason
   8. counterparty_masked is never printed or included in any output
   9. All 7 assertions are present and correct
   If any item is missing or wrong, fix it and show the corrected code.
   ```

   **Step 6 — Quality gate:**
   ```
   Verify scripts/clean_treasury.py against this quality gate. For each item, print PASS or FAIL:
   [ ] Row count printed before AND after each major cleaning step
   [ ] anomaly_confirmed contains only 0, 1, or NaN after cleaning
   [ ] prior_alerts_90d: 999 replaced with NaN
   [ ] analyst_confidence: -1 replaced with NaN
   [ ] payment_amount: negative and null values removed with a stated business reason
   [ ] payment_type "TRF" recoded to "Wire Transfer"
   [ ] risk_score > 1.0 recoded to NaN
   [ ] All 7 assertion statements present
   [ ] Cleaning Decision Log comment block at top of file
   [ ] Output saved to outputs/treasury_payments_clean.csv
   [ ] counterparty_masked never printed or included in CSV output
   [ ] outputs/A_reconciliation.txt written by reconciliation function
   If any item is FAIL, fix it and show the corrected code.
   Print: "✅ Quality gate passed — ready for Phase 2B" only if all 12 items pass.
   ```

   **Step 7 — Confirm artifacts:**
   - [ ] `scripts/clean_treasury.py` created and runs without error
   - [ ] `outputs/treasury_payments_clean.csv` created in outputs/ folder
   - [ ] `outputs/A_reconciliation.txt` created and contains the reconciliation report
   - [ ] Final analysis-valid row count confirmed from `outputs/A_reconciliation.txt` — this is the denominator for all Phase 2B and Phase 3 calculations

3. Do not proceed to Phase 2B until you see `✅ Quality gate passed — ready for Phase 2B` and the final denominator is confirmed.

   > The **"Final analysis-valid row count"** from `outputs/A_reconciliation.txt` is your anchor — it must match the denominator in all Phase 2B and Phase 3 calculations.

   **Step 8 — Generate cleaning decisions document:**
   ```
   Read the CLEANING DECISION LOG comment block at the top of scripts/clean_treasury.py
   and the reconciliation report in outputs/A_reconciliation.txt.
   Generate outputs/A_cleaning_decisions.md with this structure:

   # Cleaning Decisions: Treasury Anomaly Analysis
   **Scenario:** A | **Agent:** Data Cleaning Engineer | **Phase:** 2A

   ## Row Counts
   | Checkpoint | Row Count |
   |---|---|
   | Pre-cleaning (raw) | [from reconciliation report] |
   | After removing duplicates | |
   | After removing invalid amounts | |
   | After recoding sentinels and invalids | |
   | Post-cleaning (final) | [from reconciliation report] |
   | Rows removed total | [pre minus post] |

   ## Transformations Applied
   | Column | Issue Found | Action Taken | Business Justification | Rows Affected |
   |---|---|---|---|---|
   [One row per issue — use actual counts from outputs/A_reconciliation.txt]

   ## Decisions NOT Taken
   [List any issues identified in profiling that were not fixed and explain why]

   Save to outputs/A_cleaning_decisions.md.
   ```

> **SQL Reference (Optional — Module 3):** See `scenarios/sub-lab-A-treasury/exercises/sql_cleaning_reference.sql` for equivalent SQL cleaning logic. SQL is not required — Python is the deliverable.

---

### Part B: Exploratory Analysis (25 min)

**Agent:** Exploratory Data Analyst
**Prompt file:** `/eda-analysis`

> **TIP: Analytical mindset for this phase.** You are not generating output — you are building a case. Each prompt answers one question. Read the output critically before moving on. Your job is to find the ONE finding that would change what the Head of Treasury Operations does tomorrow morning.

> **This phase has 4 required analytical questions.** Run them in order — each builds on the previous. Each combined prompt below runs the analysis and captures the finding in a single Copilot interaction.

4. Select **Exploratory Data Analyst** from Agent dropdown

5. **Recommended prompt:**
   Select **Exploratory Data Analyst** from the Agent dropdown, then type `/eda-analysis` and attach `#outputs/treasury_payments_clean.csv` and `#outputs/A_reconciliation.txt`

   **Or run these four focused prompts individually — one at a time, read the output before proceeding to the next:**

---

   **Prompt 1 — "Where is the anomaly rate highest, and is it concentrated?"**

   > Start broad: which payment types and client segments lead? Then narrow: is the top combination a true concentration risk or just noise from a large segment?

   ```
   Role: Treasury Data Analyst preparing a briefing for the Head of Operations.
   Input: #outputs/treasury_payments_clean.csv
   Task: Using pandas, calculate and print:
     1. Overall confirmed anomaly rate: count where anomaly_confirmed = 1 / total rows where
        anomaly_confirmed is in {0, 1}
        — show as fraction AND percentage (e.g. "122/462 = 26.4%")
     2. Confirmed anomaly rate by payment_type:
        — count confirmed / total per type, ordered rate descending
        — show: payment_type | confirmed_count | total_count | rate_pct
     3. Confirmed anomaly rate by client_segment: same structure
     4. Cross-tab: anomaly rate for each payment_type x client_segment combination
        — show only combinations where confirmed_count >= 5
        — order by rate descending
        — label the single highest-rate cell with *** (three asterisks)
   Constraints: Use only rows where anomaly_confirmed is in {0, 1}. Do not print counterparty_masked.
   Format: Four labeled tables. No charts. Then a Narrative section: write 3 to 4 sentences in plain English
     explaining which combination carries the headline risk, how concentrated it is relative to the
     portfolio average, whether the sample sizes are large enough to brief leadership, and what action
     a Treasury Operations manager should consider based on this finding.
   Checks: Confirm per-category rates are consistent with the overall rate.

   After printing the analysis, write Finding 1 to outputs/A_eda_findings.md:
   ### Finding 1 — Concentration Risk
   Denominator: [n] confirmed-valid rows (anomaly_confirmed NaN excluded, n=[count])
   Overall rate: [n_confirmed]/[n_total] = [rate]%
   Highest payment_type: [type] — [rate]% (n=[count])
   Highest client_segment: [segment] — [rate]% (n=[count])
   Highest cross-tab cell: [type] x [segment] = [rate]% (n=[count]) <- headline risk
   Sample size flag: [note "(small sample — interpret with caution)" if n < 30, else "sample size adequate"]
   Copilot confidence: [does the cross-tab result have enough data to be actionable? one sentence]
   Briefing summary: [2 to 3 sentences in plain English — what is the concentration story, how much higher
     is the top combination versus the portfolio average, and what does this mean for where to focus
     investigation resources?]
   ```

   ---

   **Prompt 2 — "Is this getting worse or is it noise?"**

   > You know WHERE the anomaly rate is highest. Now find out if it is a trend or a spike — these require completely different operational responses.

   ```
   Role: Treasury Data Analyst investigating temporal patterns in Q4 2024.
   Input: #outputs/treasury_payments_clean.csv
   Task: Using pandas:
     1. Parse payment_date (pd.to_datetime, errors='coerce') and group confirmed anomalies
        (anomaly_confirmed = 1) by ISO week
     2. Print a table: iso_week | week_start_date | confirmed_count | total_payments | weekly_rate_pct
        for all weeks in the dataset
     3. Calculate: 3-week rolling average of confirmed_count
     4. State in plain English:
        a. Direction: is confirmed_count increasing, decreasing, or stable across Q4?
           Use the 3-week rolling average to support the claim, not just first vs last week.
        b. Spread: report the weekly spread as max week count minus min week count
           (report as "weekly spread", not as "volatility")
        c. Pattern type: classify using these thresholds:
           Smooth trend: rolling average shows consistent directional movement
                         (3 or more consecutive weeks moving in one direction)
           Spike: one week is 2x or more the rolling average; surrounding weeks are near the mean
           Noise: neither condition met; no consistent pattern
   Constraints: Use only rows where anomaly_confirmed is in {0, 1}. Do not print counterparty_masked.
   Format: Table + three-point plain English interpretation (direction, spread, pattern type). Then a
     Narrative section: write 3 to 4 sentences explaining what the trend or pattern means operationally.
     Describe whether the pattern requires immediate attention, routine monitoring, or investigation of
     a specific week. Explain what a smooth trend versus a spike implies for resourcing decisions.
     Conclude with the single most important operational implication for Q4.

   After printing the analysis, append Finding 2 to outputs/A_eda_findings.md:
   ### Finding 2 — Temporal Pattern
   Trend direction: [increasing / decreasing / stable]
   Weekly spread: min=[n] (week [ISO week]) to max=[n] (week [ISO week])
   3-week rolling avg at end of Q4: [value]
   Pattern type: [smooth trend / spike / noise] — [one sentence justifying the classification]
   Operational implication: [one sentence — what should ops do differently based on this pattern?]
   Briefing summary: [2 to 3 sentences in plain English — what is the temporal story, is the Q4 period
     ending better or worse than it started, and what does the Head of Operations need to act on
     before Q1?]
   ```

   ---

   **Prompt 3 — "Where should we focus resources?"**

   > Geography tells you WHERE to deploy investigation resources. You need BOTH frequency AND dollar value — a region with few high-value anomalies is a different risk than one with many low-value ones.

   ```
   Role: Treasury Data Analyst preparing regional findings for an operations briefing.
   Input: #outputs/treasury_payments_clean.csv
   Task: For confirmed anomalies (anomaly_confirmed = 1) only, using pandas:
     1. By region: confirmed_count | avg_payment_amount | total_exposure (confirmed_count x avg_payment_amount)
        — Sort by total_exposure descending
        — Print: region | confirmed_count | avg_payment_amount | total_exposure
     2. Rank regions two ways: by confirmed_count (frequency rank) and by total_exposure (dollar rank)
        — If a region is top-2 in BOTH: flag it as "PRIORITY"
     3. Calculate: what % of total confirmed anomaly dollar exposure does the top region account for?
   Constraints: Use only rows where anomaly_confirmed is in {0, 1}. Do not print counterparty_masked.
   Format: One combined table + concentration statement (e.g. "Top region = X% of total exposure").
     Then a Narrative section: write 3 to 4 sentences explaining what the regional distribution means
     for how Treasury Operations should allocate investigation resources. Address whether the top region
     dominates by volume, by dollar value, or both, and whether any region presents a disproportionate
     risk relative to its share of total payments.
   Checks: Sum of regional confirmed_counts must equal overall confirmed_count from Prompt 1.

   After printing the analysis, append Finding 3 to outputs/A_eda_findings.md:
   ### Finding 3 — Regional Exposure
   Top region by total exposure: [region] — [count] anomalies, $[total_exposure] ([pct]% of all confirmed anomaly exposure)
   PRIORITY region (top-2 in both count AND exposure): [region name, or "none identified"]
   Verification: sum of regional counts = [n] (must match overall confirmed count from Finding 1)
   Resource recommendation: [one sentence — where to deploy investigation resources first]
   Briefing summary: [2 to 3 sentences in plain English — what is the geographic risk story, does one
     region account for a disproportionate share of confirmed exposure, and what does this mean for
     how the Operations team should prioritize its caseload?]
   ```

   ---

   **Prompt 4 — "Does our risk score actually work?"**

   > This is model validation — the most important analytical question in the dataset. If `risk_score` does not differentiate confirmed anomalies from non-confirmed, the scoring model is unreliable and every risk-based decision made from it is suspect.

   ```
   Role: Treasury Data Analyst validating the risk scoring model.
   Input: #outputs/treasury_payments_clean.csv
   Task: Using pandas:
     1. Compare average risk_score for:
        a. anomaly_confirmed = 1 (confirmed anomalies)
        b. anomaly_confirmed = 0 (non-anomalies)
        — Exclude NaN from both groups (NaN risk_score and NaN anomaly_confirmed)
        — Show: group | count | mean_risk_score | std_risk_score | min | max
     2. Calculate the separation ratio: mean(confirmed) / mean(non-confirmed)
        — If ratio > 1.2: model shows strong signal
        — If ratio 1.0 to 1.2: model signal is weak — flag for review
        — If ratio < 1.0: model is INVERTED — confirmed anomalies score LOWER than non-anomalies — critical issue
     3. Check: does risk_score predict the HIGH-rate cross-tab cell from Prompt 1?
        — Filter for [highest payment_type x client_segment] and print mean risk_score
        — Compare to overall mean risk_score
   Constraints: Exclude NaN from anomaly_confirmed and from risk_score columns. Do not print counterparty_masked.
   Format: Summary table + separation ratio statement + model verdict (STRONG SIGNAL / WEAK SIGNAL / INVERTED).
     Then a Narrative section: write 3 to 4 sentences explaining what the separation ratio means for how
     much the risk model can be trusted. Explain what a STRONG SIGNAL, WEAK SIGNAL, or INVERTED verdict
     means in practical terms for a Treasury analyst relying on risk_score to prioritize their caseload.
     If the verdict is INVERTED, explain the specific risk: analysts may be spending time on low-risk
     payments while high-risk ones are ranked lower.

   After printing the analysis, append Finding 4 to outputs/A_eda_findings.md:
   ### Finding 4 — Risk Score Model Validation
   Mean risk_score (confirmed anomalies, n=[n]): [value]
   Mean risk_score (non-anomalies, n=[n]): [value]
   Separation ratio: [value] ([formula: confirmed mean / non-confirmed mean])
   Model verdict: [STRONG SIGNAL (>1.2) / WEAK SIGNAL (1.0 to 1.2) / INVERTED (<1.0)]
   Top cross-tab cell risk_score vs portfolio mean: [top cell mean] vs [overall mean] — [higher/lower/similar]
   Recommendation: [one sentence — is this risk model reliable for prioritizing investigations?]
   Briefing summary: [2 to 3 sentences in plain English — what does the model verdict mean for how much
     the Head of Operations can rely on risk_score, what is the practical consequence of this verdict
     for the analyst team's daily workflow, and what follow-up action is warranted?]
   ```
   If model verdict is INVERTED: add a warning flag to the finding and flag it explicitly in the Phase 3 dashboard summary header.

   ---

6. **Generate the reproducible EDA script (required):**

   After completing all four prompts, ask Copilot:
   ```
   Combine all four analyses above into a single reproducible script: scripts/eda_treasury.py
   The script must:
   - Load outputs/treasury_payments_clean.csv
   - Run all four analyses in sequence with labeled section headers in the output
   - Print each finding with numerator/denominator/rate (not just a percentage)
   - Save a plain-text summary to outputs/A_eda_summary.txt at the end with exactly these 6 lines:
     Line 1: Dataset: [n] total rows | [n] analysis-valid (anomaly_confirmed NaN excluded)
     Line 2: Overall anomaly rate: [n_confirmed]/[n_valid] = [rate]%
     Line 3: Finding 1: [highest payment_type x client_segment — rate% (n=count)]
     Line 4: Finding 2: [pattern type] — [direction], spread [min] to [max] per week
     Line 5: Finding 3: [top region by exposure] — $[total_exposure] ([pct]% of total)
     Line 6: Finding 4: [model verdict] — separation ratio [value]
   - Be runnable standalone: python scripts/eda_treasury.py
   ```

   Save the script to `scripts/eda_treasury.py`. Run it and confirm `outputs/A_eda_summary.txt` is created.

   After saving and running the script, ask Copilot to verify it:
   ```
   Review scripts/eda_treasury.py and confirm:
   1. All 4 analyses run in sequence with labeled section headers
   2. Each finding prints numerator/denominator/rate (not just a percentage)
   3. outputs/A_eda_summary.txt is written at the end with exactly 6 lines
   4. The overall anomaly rate in A_eda_summary.txt matches Finding 1 in outputs/A_eda_findings.md
   5. The script runs standalone with no errors: python scripts/eda_treasury.py
   Print: "✅ EDA script verified — numbers match findings document" if all 5 pass.
   ```
   Do not proceed to Phase 3 until you see "✅ EDA script verified".

   > This script is your **reproducible record**. The numbers in your Phase 3 dashboard must match the numbers in this script's output. If they do not match, your charts are not defensible.

7. **Finalize `outputs/A_eda_findings.md` with a header and summary:**

   Your `outputs/A_eda_findings.md` should now contain all 4 findings from the prompts above. Ask Copilot to add a header at the top:
   ```
   Read outputs/A_eda_findings.md which contains Finding 1 through Finding 4.
   Add the following at the very top of the file:

   ## EDA Findings — Treasury Anomaly Q4 2024

   **Analysis denominator:** [n] confirmed-valid rows (500 raw; anomaly_confirmed NaN excluded, n=[count])
   **Overall confirmed anomaly rate:** [n_confirmed]/[n_total] = [rate]%
   **Key risk:** [one sentence citing the highest cross-tab cell from Finding 1]
   **Model status:** [STRONG SIGNAL / WEAK SIGNAL / INVERTED — from Finding 4]

   Then preserve all 4 findings below this header unchanged.
   Save the updated file.
   ```

   > **This is your handoff to Phase 3.** Attach `#outputs/treasury_payments_clean.csv` AND `#outputs/A_eda_findings.md` in the visualization prompt.

> **Gate:** Do not proceed to Phase 3 until `scripts/eda_treasury.py` runs clean AND `outputs/A_eda_summary.txt` exists.

### Success Criteria — Phase 2
- [ ] `scripts/clean_treasury.py` runs without error; all 7 assertions pass
- [ ] `outputs/treasury_payments_clean.csv` created
- [ ] `outputs/A_reconciliation.txt` exists with final analysis-valid row count
- [ ] `outputs/A_cleaning_decisions.md` created with all transformations documented
- [ ] `outputs/A_eda_findings.md` has 4 structured findings with explicit denominators
- [ ] `outputs/A_eda_summary.txt` has exactly 6 lines
- [ ] `scripts/eda_treasury.py` runs standalone without error

---

## Phase 3 — Insight Visualization & Reporting (15 min)

### Objective
Build a self-contained HTML dashboard that visualizes the three core findings from Phase 2B and cross-validates all headline numbers against `outputs/A_eda_summary.txt`. The dashboard must open in any browser without a server.

**Agent:** Visualization Architect
**Prompt file:** `/data-visualization`

1. Select **Visualization Architect** from Agent dropdown

2. **Recommended prompt:**
   Select **Visualization Architect** from the Agent dropdown, then type `/data-visualization` and attach `#outputs/treasury_payments_clean.csv` and `#outputs/A_eda_findings.md`

   **Or use this custom prompt:**
   ```
   Role: Treasury Data Analyst building a presentation-ready visualization dashboard.
   Input: outputs/treasury_payments_clean.csv (pd.read_csv)
   Task: Generate scripts/visualize_treasury.py with 3 interactive Plotly charts.
   Drop counterparty_masked immediately on load. Use only rows where anomaly_confirmed is in {0, 1}.

   Chart 1 — Bar: Confirmed anomaly rate by payment_type
     - Rate = confirmed count / total count per type, ordered rate descending
     - Label each bar: rate (%) and base-n (e.g. "34.0%  n=36/106")
     - Add a horizontal reference line at the portfolio average rate
     - Y-axis from 0. Title axes. No legend.

   Chart 2 — Line: Weekly confirmed anomaly count with rolling average
     - Group confirmed anomalies (anomaly_confirmed = 1) by ISO week
     - Plot weekly count as main line (red markers)
     - Add a 3-week rolling average as a dotted overlay line
     - Add a horizontal reference line at the Q4 weekly average
     - Annotate the highest-count week and the lowest-count week
     - Y-axis from 0. X-axis: week start date, 45 degree angle.

   Chart 3 — Dual Y-axis bar chart: Regional confirmed count vs avg payment amount
     - For confirmed anomalies only: group by region, calculate confirmed count and avg payment_amount
     - Use make_subplots(specs=[[{"secondary_y": True}]]) — NOT barmode="group"
     - Left Y-axis (red bars, primary): confirmed count per region; sort by confirmed count descending
     - Right Y-axis (blue bars, secondary): avg payment amount per region (format: $,.0f)
     - Set opacity=0.7 on both bar series so both are visible at each region
     - Label each bar with its value. Both Y-axes from 0.

   Combine all 3 into outputs/A_dashboard.html (single self-contained file).
   Use include_plotlyjs=True on Chart 1 only (include_plotlyjs=False on Charts 2 and 3) to
   keep the HTML file under 5MB. Concatenate the three fig.to_html() outputs manually.

   Add a summary header with:
     - Row count (total and analysis-valid, e.g. "500 raw | 462 analysis-valid")
     - Date range (first and last payment_date)
     - Overall confirmed anomaly rate (fraction and %, e.g. "122/462 = 26.4%")
     - One-sentence key finding citing the top cross-tab cell
     - Data lineage: "Source: outputs/treasury_payments_clean.csv | EDA: scripts/eda_treasury.py"
   Include a comment block per chart evaluating the business insight.
   Write the script to scripts/visualize_treasury.py and run it.
   ```

   > **Note on Chart 3:** Using `make_subplots(specs=[[{"secondary_y": True}]])` produces two bar series at the same X positions with independent Y scales. The bars overlap at each region — opacity=0.7 keeps both visible. If Copilot generates `barmode="group"` with a single Y-axis instead, ask it to regenerate: "Regenerate Chart 3 using make_subplots with secondary_y=True. Do not use barmode='group'."

3. **Save the generated script** before running: hover over the code block in Copilot Chat → click **Insert into New File** → save as `scripts/visualize_treasury.py`. Alternatively, copy the code → `Ctrl+N` → paste → `Ctrl+S` → name it.

4. **Open the dashboard in your browser:**
   ```
   start outputs\A_dashboard.html        ← Windows
   open outputs/A_dashboard.html         ← Mac
   ```

5. **Ask Copilot to verify the dashboard:**
   ```
   Review scripts/visualize_treasury.py and outputs/A_dashboard.html. Verify each item and print PASS or FAIL:
   [ ] Summary header contains: raw count (500) AND analysis-valid count (from outputs/A_reconciliation.txt)
   [ ] Overall anomaly rate in header matches exactly the rate in outputs/A_eda_summary.txt
   [ ] Chart 1: each bar labelled with rate% AND base-n (e.g. "34.0%  n=36/106")
   [ ] Chart 1: portfolio average reference line value matches overall rate from outputs/A_eda_summary.txt
   [ ] Chart 2: 3-week rolling average overlay present, peak and trough weeks annotated
   [ ] Chart 3: secondary_y=True used — confirmed count on left Y-axis, avg amount on right Y-axis
   [ ] All 3 charts: descriptive titles, labeled axes with units
   [ ] All charts: Y-axes start at 0
   [ ] counterparty_masked: not present in any label, axis value, hover tooltip, or HTML source
   [ ] anomaly_confirmed NaN rows excluded — denominator matches outputs/A_reconciliation.txt final count
   [ ] Data lineage line present in summary header
   If any FAIL: fix the script, re-run, and re-verify until all pass.
   Print: "✅ Dashboard verified — ready to share" only when all 11 pass.
   ```

   Share the dashboard only after seeing "✅ Dashboard verified — ready to share".

### Success Criteria — Phase 3
- [ ] `outputs/A_dashboard.html` opens in browser with 3 labeled interactive charts
- [ ] Dashboard summary header numbers match `outputs/A_eda_summary.txt` exactly
- [ ] All Y-axes start at zero on bar and line charts
- [ ] `counterparty_masked` absent from all labels, axes, hover fields, and HTML source
- [ ] Run `VERIFY_BEFORE_SEND.md` checklist before sharing the dashboard

6. **Sharing the dashboard**

   | Format | How | When to Use |
   |--------|-----|-------------|
   | **Interactive HTML** | Attach `outputs/A_dashboard.html` directly | Teams, email, internal review — opens in any browser, no install needed |
   | **Screenshot** | `Windows + Shift + S` over the open dashboard | Quick Teams/Slack paste |

> `outputs/A_dashboard.html` is your handoff to debrief. Bring one finding, one risk, and one correction you made.

---

## Phase 4 (Optional) — Final Analysis Report (8 min, post-lab extension)

**Goal:** Synthesize findings from all prior phases into a structured written deliverable for the Head of Treasury Operations.

### 4.1 — Generate the Report

Open Copilot Chat (`Ctrl+Shift+I` / `Cmd+Shift+I`). Select the **Report Writer** agent from the dropdown. If the Report Writer agent is not available, paste the prompt below without selecting an agent — the prompt structure is self-contained.

**Attach these files before prompting:**
- `#outputs/A_eda_findings.md`
- `#outputs/A_eda_summary.txt`

> **Note:** Do not attach `outputs/A_dashboard.html`. The self-contained HTML file is too large for reliable Copilot context. The EDA findings and summary contain all the numbers needed for the report.

**Use this prompt:**
```
Role: Senior Data Analyst writing a structured report for the Head of Treasury Operations.
Input: Attached EDA findings (#outputs/A_eda_findings.md) and summary (#outputs/A_eda_summary.txt).
Task: Write a 6-section analysis report and save it to outputs/A_analysis_report.md.

Format:
**Section 1 — Executive Summary**
2 to 3 sentences. State: the primary risk finding, the data quality issue that most threatened
analysis integrity, and the recommended action. No field names or technical jargon.

**Section 2 — Data Quality Issues Found**
| Issue | Rows Affected | Action Taken |
One table row per sentinel value or quality issue identified in profiling.

**Section 3 — EDA Findings**
| Finding | Metric | Evidence |
Three rows:
- Highest-anomaly payment type and client segment (include exact anomaly rate and base-n)
- Q4 weekly trend: direction and full spread (min week count to max week count)
- Highest-priority region by transaction count AND average payment amount

**Section 4 — Visualization Insights**
2 to 3 sentences on what the dashboard makes immediately visible that the raw data did not.

**Section 5 — Recommended Action**
One specific, actionable recommendation for the Head of Treasury Operations.
Must cite: the specific metric that justifies it, the data evidence, and one metric to
monitor going forward.

**Section 6 — Limitations**
Bullet list. Include: row exclusion counts and why, any fields where completeness was
uncertain, and what additional data would increase confidence.

Constraints:
- Use actual numbers from the attached files — do not estimate or round arbitrarily
- counterparty_masked must not appear anywhere in the report
- No Python code blocks
Output as clean Markdown ready to save to outputs/A_analysis_report.md.
```

### 4.2 — Review Before Saving

1. Read **Section 3** — verify every number matches your actual EDA outputs; reject any estimates
2. Check **Section 5** — must name a specific action, a specific metric, and a data citation
3. Save the output to `outputs/A_analysis_report.md`

### 4.3 — Phase 4 Optional Review Checklist

- [ ] `outputs/A_analysis_report.md` created
- [ ] Executive Summary is 2 to 3 sentences with no field names
- [ ] Section 2 covers every sentinel value found in profiling
- [ ] Section 3 has actual numbers from EDA, not estimates
- [ ] Section 5 names a specific action with a metric and evidence
- [ ] Section 6 references specific row exclusion counts
- [ ] `counterparty_masked` absent from the entire report

---

## Completion Checklist

| Deliverable | Check | Required |
|---|---|---|
| `scripts/profile_treasury.py` | Runs without error; output matches 500-row count | Yes |
| `outputs/A_profile.md` | Dataset profiled; all 11 known quality issues documented | Yes |
| `scripts/clean_treasury.py` | Runs without error; all 7 assertions pass | Yes |
| `outputs/treasury_payments_clean.csv` | Created in outputs/ folder | Yes |
| `outputs/A_reconciliation.txt` | Reconciliation report created; final row count confirmed | Yes |
| `outputs/A_cleaning_decisions.md` | All transformations documented with business justification | Yes |
| `scripts/eda_treasury.py` | Runs standalone without error; all 4 analyses in sequence | Yes |
| `outputs/A_eda_summary.txt` | Plain-text EDA summary; exactly 6 lines | Yes |
| `outputs/A_eda_findings.md` | 4-finding EDA brief (Concentration Risk, Temporal Pattern, Regional Exposure, Risk Score Validation) with explicit numerator/denominator | Yes |
| `scripts/visualize_treasury.py` | Runs without error and generates the dashboard | Yes |
| `outputs/A_dashboard.html` | Single dashboard file; summary header and 3 labeled interactive charts | Yes |
| `counterparty_masked` absent | Not present in any output, chart, or DataFrame print statement | Yes |
| Sentinel values excluded | All calculations use analysis-valid denominator from reconciliation | Yes |
| `outputs/A_analysis_report.md` | 6-section structured report; Section 3 figures sourced from EDA outputs | Optional |

**Bonus (if time permits):** Open `exercises/flawed_treasury_analysis.md`. Now that you have done the analysis yourself — can you spot what the previous analyst got wrong?

---

## Debrief — Discussion Points

Use your `outputs/A_eda_findings.md` and `outputs/A_dashboard.html` to ground your answers.

1. **The highest anomaly rate finding from your EDA — what would challenge it, and what additional data would strengthen the case?**
2. **The data quality issue that most affected your confidence in the analysis — how would you address it before this goes to the Head of Treasury Operations?**
3. **Finding 4 gave you a model verdict (STRONG SIGNAL, WEAK SIGNAL, or INVERTED). How would you communicate the uncertainty in that verdict to the Head of Treasury Operations — and what is the risk of over-relying on a risk score that has not been independently validated?**

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `ImportError: No module named 'openpyxl'` | Library not installed | Run: `python -m pip install openpyxl --index-url https://artifactory.fmr.com/api/pypi/pypi-releases/simple` |
| Assertion fires: "Invalid anomaly_confirmed values remain" | anomaly_confirmed=2 rows not recoded to NaN | In clean_treasury.py, add: `df['anomaly_confirmed'] = df['anomaly_confirmed'].replace(2, pd.NA)` before the assertion block |
| Assertion fires: "risk_score values above 1.0 remain" | risk_score cleaning step missing or incomplete | In clean_treasury.py, add: `df.loc[df['risk_score'] > 1.0, 'risk_score'] = pd.NA` |
| Chart 1 shows "TRF" as a 6th payment type | payment_type encoding not standardized | In clean_treasury.py, add: `df['payment_type'] = df['payment_type'].replace('TRF', 'Wire Transfer')` before the assertion block |
| Dashboard HTML is very large (over 5MB) | `include_plotlyjs=True` on multiple charts | In visualize_treasury.py, use `include_plotlyjs=True` only on Chart 1; use `include_plotlyjs=False` on Charts 2 and 3 |
| `outputs/A_eda_summary.txt` missing or wrong number of lines | EDA script summary format not matching | Re-run `python scripts/eda_treasury.py`. Check the write block at the end of the script writes exactly 6 lines |
| `counterparty_masked` appears in a chart | Column not dropped on load | In visualize_treasury.py, add: `df = df.drop(columns=['counterparty_masked'], errors='ignore')` immediately after `pd.read_csv()` |
| Chart 3 bars stack or use a single Y-axis | `barmode='group'` used instead of dual Y-axis | Ask Copilot: "Regenerate Chart 3 using make_subplots(specs=[[{'secondary_y': True}]]). Do not use barmode='group'." |
| Phase 4 report Section 5 is vague or uncited | Copilot generalized instead of citing numbers | Ask Copilot: "Rewrite Section 5 using only numbers from #outputs/A_eda_summary.txt. Name the specific metric, its value, and the action." |

---

*Copyright InRhythm / Arula Labs. Internal use only. Do not distribute outside the Fidelity GenAI DevAssist program.*
