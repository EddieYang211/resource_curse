# Research Plan: The AI Rentier State and the Fiscal Foundations of Democracy
**Working title:** *Taxing Machines: AI Rents, Fiscal Detachment, and Democratic Backsliding*  
**Draft date:** February 2026  

---

## 1) Core Question, Puzzle, and Motivation

**Motivating puzzle:** Why can periods of rapid, high-tech growth coincide with *weaker* democratic accountability and *lower* public goods effort, rather than the classic expectation that economic development broadens the tax base and strengthens representation?

**Core question:** Under what conditions does AI-driven wealth **strengthen** the fiscal foundations of democracy versus **erode** them by allowing incumbents to finance the state without bargaining with citizens?

**Central claim:** AI can create an **AI rentier state** dynamic. When governments can extract large, concentrated, and opaque AI rents (rather than relying on broad-based taxation), they become **fiscally detached** from citizens. Consequently, they optimally reduce responsiveness and political openness—especially when AI also supplies scalable governance technology (surveillance and administrative control) that lowers the cost of repression and increases information manipulation.

**Why political scientists should care:** This is a theory of **taxation–representation breakdown under modern intangible rents**, with significant implications for democratic erosion, state capacity, and technology governance.

---

## 2) Contribution

**One-sentence contribution:**  
I formalize a new mechanism—**AI fiscal detachment**—showing how concentrated AI rents, when combined with scalable governance technology and opacity, can shift states away from mass taxation and toward control-based survival, generating **institutional thresholds** and potentially **hard-to-reverse** democratic backsliding.

**What is genuinely new (vs. "AI is like oil"):**
*   A **tight formalization** of the *tax-mix choice* (mass taxation vs. AI rents) as the state’s strategic variable.
*   A distinctively "AI" comparative statics package:
    1)  **Increasing returns** in rents (durability/path dependence).
    2)  **Dual-use governance tech** (fiscal + coercive complementarity).
    3)  **Opacity** (weak monitoring + slower citizen coordination).
*   Testable implications that are **not** standard resource-curse predictions, especially regarding the **interaction** of rent substitution with surveillance capacity and information institutions.

---

## 3) Scope Conditions

The fiscal-detachment mechanism is not presumed to be universal. It is most likely to occur when:
1)  **Rent capture is feasible:** The state can credibly tax, license, or appropriate AI rents.  
2)  **Rents are sufficiently concentrated:** Frontier AI markets approximate "superstar" structures.  
3)  **Governance tech is deployable:** AI meaningfully reduces the cost of repression/monitoring.  
4)  **Information institutions are weak:** Opacity is high, making public monitoring difficult.

Where these conditions do not hold, the model predicts **no fiscal detachment** and potentially **democratic deepening** through complementary AI.

---

## 4) Theory: Baseline Model

### 4.1 Players
*   **Incumbent government (G)** chooses:
    *   **Tax mix:** Labor income taxation \( \tau \) vs. AI rent extraction \( t \) (taxes/licensing/procurement rents).
    *   **Public goods investment:** \( G \) (education, infrastructure, social insurance) that increases citizen income and the tax base.
    *   **Control investment:** \( S \) (repression/surveillance/administrative automation) that increases survival independent of consent.
    *   **Institutional erosion choice:** \( e \ge 0 \), an action that reduces effective political openness (constraints, electoral fairness, media freedom). Erosion is **costly**, and its marginal cost increases in baseline institutional strength \( I \). *This is a key fix: openness is not a free dial.*

*   **Citizens (C)** supply labor and choose whether to engage in costly political action \( a \in \{0,1\} \) (protest/organization/voting mobilization).

*   **AI sector (A)** generates rents \( \pi \) from compute/data/capital. In the baseline, it is not strategic; in an extension, it chooses the direction of AI development (labor-replacing vs. complementary).

### 4.2 Key Mechanisms
1)  **Fiscal accountability channel:**  
    Broad-based taxation yields revenue only when citizens are productive and compliant; thus, it creates incentives for \( G \) to invest in public goods and maintain accountability. AI rent extraction relaxes this constraint.
2)  **Control substitution channel:**  
    AI-enabled governance capacity makes regime survival less sensitive to public welfare and mass mobilization. This is modeled as control effectiveness rising alongside AI capability and investment \( S \).
3)  **Opacity channel (information/coordination):**  
    Citizens observe a noisy signal of government performance/type. Higher opacity reduces signal precision and delays or weakens collective action (modeled via a global-games style coordination threshold or probabilistic mobilization).

### 4.3 Formal Structure
*   **Citizen income:** \( Y = Y(G, \text{automation}) \), which is increasing in \( G \) and decreasing in labor displacement.  
*   **AI rents:** \( \pi = A K^{\alpha} D^{\beta} \) with **increasing returns** (\( \alpha+\beta>1 \)). Government policy can affect \( K \) and \( D \) via AI infrastructure and regulatory favor.
*   **Government revenue:**  
    \[ R = \tau \cdot Y(G) + t \cdot \pi - G - S - \text{Cost}(e; I) \]
*   **Survival probability:**  
    \[ P = P\big(w(Y,\tau), \; a, \; S, \; \gamma\big) \]
    where \( \gamma \) captures the degree to which AI boosts control capacity (higher \( \gamma \Rightarrow \) control is cheaper/more effective).  
*   **Citizen political action:** Citizens act if the expected benefit exceeds the cost, given signal precision \( 1/\sigma \). Higher \( \sigma \) (opacity) reduces coordination.

---

## 5) Equilibria (Regimes) and Core Comparative Statics

The model yields three regime families:

1)  **Inclusive AI / Democratic deepening:**  
    When AI rents are moderate, baseline institutions \( I \) are strong, surveillance substitutability is low (\( \gamma \) is low), and opacity is constrained (\( \sigma \) is low), the incumbent maximizes revenue and survival by investing in public goods \( G \), keeping institutional erosion low, and steering AI toward labor complementarity.

2)  **AI rentier state / Fiscal detachment equilibrium:**  
    When AI rents are large and exhibit increasing returns, rent capture is feasible, \( \gamma \) is high, and \( \sigma \) is high, the incumbent shifts the tax mix toward AI rents. They reduce \( G \), invest in \( S \), and erode institutional constraints despite the costs—because survival becomes control-based rather than consent-based.

3)  **Unstable transition:**  
    When AI rents rise faster than control capacity matures (intermediate \( \gamma \)), the model predicts heightened political contention: incumbents attempt fiscal detachment while citizens still retain the capacity to mobilize.

---

## 6) Hypotheses / Propositions

*   **H1 (Fiscal substitution):** Higher AI rent potential and capture are associated with a shift in the state’s revenue base away from broad-based taxation (e.g., personal income tax share) and toward concentrated rents (e.g., corporate/sectoral rents, non-tax revenue, licensing, and procurement rents).
*   **H2 (Public goods contraction):** The fiscal substitution outlined in H1 predicts lower investment in broad-based public goods \( G \) (education/social insurance), *conditional on* weaker baseline institutions \( I \).
*   **H3 (Control complementarity):** The negative association between AI rent capture and democratic accountability is **stronger** in states where AI governance-tech capacity is higher (\( \gamma \): surveillance procurement/adoption).
*   **H4 (Opacity trap):** The negative effect of AI rent capture on accountability is **stronger** where information institutions are weak (high \( \sigma \): low press/internet freedom). Additionally, AI governance-tech adoption predicts a subsequent deterioration in information environment quality.
*   **H5 (Institutional threshold):** There exists an institutional threshold \( I^* \) such that AI rent capture increases accountability for \( I > I^* \) and decreases it for \( I < I^* \). \( I^* \) is higher under AI than under classic resource rents due to the dual-use and opacity channels.
*   **H6 (Durability / Path dependence):** Under increasing returns, once the state shifts substantially toward AI rent dependence, the costs of returning to mass-tax bargaining rise over time (observable as persistence in the tax mix alongside sustained declines in accountability components).

---

## 7) Empirical Strategy & Data Integration

### 7.1 Data Samples and Time Windows
*   **Core panel (Country-Year, ~1995–2024):** 
    *   *Democracy & Opacity:* V-Dem v15, WGI, Polity5.
    *   *Fiscal Variables:* OECD Global Revenue Statistics.
    *   *AI Exposure:* Stanford AI Index (2010–2024) for broad coverage; Stanford AI Vibrancy Index (66 countries, 2017–2024) for a deeper, robustness panel.
    *   *Public Goods/Controls:* World Bank WDI (education/health spending, GDP) and World Bank Resource Rents.
*   **Cross-sectional moderation (2021–2022):** AI & Big Data Global Surveillance Index (2022) to proxy for control-tech capacity ($\gamma$).

### 7.2 Operationalization of Key Variables
*   **AI Exposure Index ($AI_{it}$):** First principal component (PCA) and a simple average of AI patents, publications, and private AI investment per capita (standardized within year).
*   **Fiscal Detachment (H1):** Share of total tax revenue from mass taxation (personal income taxes + social security contributions + broad consumption taxes) vs. corporate/capital reliance. 
*   **Democracy/Accountability Outcomes (H3–H5):** V-Dem Liberal Democracy Index, Polyarchy, Executive constraints, and Media freedom.
*   **Control-Tech Capacity ($\gamma$):** Overall score from the Global Surveillance Index (used as a time-invariant moderator of changes or panel slopes).
*   **Opacity ($\sigma$):** V-Dem media freedom index.
*   **Institutional Strength ($I$):** Baseline average (2000–2009) of V-Dem Liberal Democracy or Polity executive constraints.

---

## 8) Main Empirical Tests & Econometric Models

*   **Test 1 (H1: Fiscal Substitution):** 
    Panel fixed-effects model predicting mass-tax reliance using lagged AI exposure, controlling for country/year FEs and resource rents. Expect $\beta < 0$.
*   **Test 2 (H2: Public Goods Contraction):**
    Panel FE model predicting WB WDI education/social spending as a % of GDP using lagged AI exposure, interacted with baseline institutions.
*   **Test 3 (H3: Control Complementarity):**
    Change-score cross-sectional model ($\Delta Democracy_{2010\to 2022}$) regressed on $\Delta AI_{2010\to 2022}$ interacted with the Surveillance Index. Expect the interaction term to be negative (surveillance amplifies the democratic penalty of AI).
*   **Test 4 (H4: Opacity Trap):**
    Panel FE model predicting V-Dem Media Freedom using lagged AI exposure to establish opacity as an outcome; and using baseline media freedom as a moderator of the AI-Democracy relationship.
*   **Test 5 (H5: Institutional Threshold):**
    Panel FE model interacting lagged AI exposure with baseline institutional quality ($I^{baseline}_i$). Expect positive interaction, implying a calculable cutoff threshold $I^*$ where the marginal effect of AI flips from negative to positive.
*   **Test 6 (H6: Durability):**
    Autoregressive models (controlling for lagged tax mix) and discrete-time hazard models predicting entry into V-Dem "autocratization episodes" based on accumulated AI fiscal detachment.

---

## 9) Threats to Inference & Robustness Checks

1)  **Reverse Causality:** Autocrats might adopt AI preemptively. *Mitigation:* Strict use of lags; reliance on baseline (pre-2010) institutional interactions; hazard models for *future* democratic declines.
2)  **Omitted Variable Bias:** General wealth/digitization could confound results. *Mitigation:* Control for GDP per capita and World Bank Resource Rents to distinguish "AI rents" from standard "oil rents." Country and year FEs absorb time-invariant and global macro shocks.
3)  **Measurement Error:** *Mitigation:* Run horse-race models using two separate AI indices (Stanford broad vs. Vibrancy deep panel); use V-Dem uncertainty bounds for sensitivity checks.

---

## 10) Publication Strategy: Main Text vs. Appendix

*   **Main text:** Broad sample AI exposure index; Mass-tax reliance metric; Main regression tables for H1, H2, H3, and H5; Marginal effects plot for the institutional threshold (H5); Horse-race plot showing AI rents vs. Oil rents.
*   **Appendix:** Alternative Vibrancy index models; WGI/Polity robustness tables; Alternative fiscal definitions (Herfindahl concentration); Ex-China/Ex-US influential case drop tests.

---

## 11) AI Agent Execution Plan

This section provides a step-by-step execution plan for an AI agent to produce a complete, submission-ready manuscript. The plan is organized into sequential phases, with the formal model and theory developed first to anchor the argument before any empirical work begins. Each phase has concrete inputs, outputs, and decision points. Steps within a phase may be parallelized where noted.

---

### Phase 0: Setup and Skill Loading

**Steps:**
1. Read the `polisci-paper-writer` skill (`agent/polisci-paper-writer.md`) and the `empirical-analysis` skill (`agent/empirical-analysis.md`) to internalize writing conventions and empirical best practices.
2. Read the three exemplar papers in `AJPS:APSR papers/` (Gehlbach et al. 2025, Yang 2025, Ziblatt et al. 2024) to absorb structure, style, and argumentation patterns.
3. Read `literature_review.md` to internalize the positioning of the paper.
4. Read this research plan in its entirety to internalize the theoretical framework, hypotheses, and empirical strategy.

**Output:** Agent is calibrated to journal standards, data availability, and the paper's argument.

---

### Phase 1: Formal Model

**Goal:** Develop the formal model with precise mathematical notation, derive equilibria and propositions, and produce a complete draft of the theory section. This phase must be completed and approved before any empirical work begins, because the propositions determine what needs to be tested and how.

**Step 1.1 — Write the model setup**
- Formalize the three players (Government, Citizens, AI Sector) with action spaces and payoff functions as specified in Section 4 of the research plan.
- Define the government's optimization problem: choose $(\tau, t, G, S, e)$ to maximize expected discounted payoff $P \cdot R + (1-P) \cdot \underline{u}$.
- Specify functional forms for citizen income $Y(G, \text{automation})$, AI rents $\pi(K, D)$, revenue $R$, and survival probability $P$.

**Step 1.2 — Derive equilibria**
- Solve the model for the three regime families described in Section 5 (Inclusive AI, AI Rentier State, Unstable Transition).
- Derive comparative statics for how changes in AI rent magnitude, $\gamma$ (control-tech), $\sigma$ (opacity), and $I$ (institutional strength) shift the equilibrium.
- Identify the institutional threshold $I^*$ analytically.

**Step 1.3 — Map propositions to hypotheses**
- State formal propositions corresponding to H1–H6.
- Ensure each proposition has a clear empirical counterpart.
- Verify that the propositions generate predictions that are *not* standard resource-curse predictions—specifically, the interaction of rent substitution with surveillance capacity and information institutions.

**Step 1.4 — Create theory figures**
- Figure illustrating the government's tax-mix choice as a function of AI rent magnitude.
- Figure showing the institutional threshold $I^*$ and how it shifts under AI vs. classic resource rents.
- Figure depicting the three equilibrium regions in $(AI\_rents, \gamma)$ space.

**Step 1.5 — Draft the theory section text**
- Write the full theory section following the `polisci-paper-writer` skill conventions: definitions first, then causal logic, scope conditions, and numbered hypotheses.
- Provide substantive interpretation after each formal result (do not let the math speak for itself).
- Place proofs in a separate appendix file.

**Output:** Complete theory section draft (saved to `output/theory_section.md`), theory figures (saved to `output/figures/theory/`), and proof appendix (saved to `output/appendix_proofs.md`).

**Decision point:** Review the propositions and their empirical counterparts. Confirm that each hypothesis maps cleanly to a feasible empirical test given the available data. If any proposition generates a prediction that cannot be tested with the data in `data/`, flag it and decide whether to (a) adjust the proposition's scope, (b) identify supplementary data, or (c) relegate the test to future work.

---

### Phase 2: Theory-Section Writing

**Goal:** Draft the literature review and position the theory within existing scholarship, completing the "theory half" of the paper before moving to empirics.

**Step 2.1 — Literature review / background**
- Draw on `literature_review.md` to position the paper.
- Organize thematically: (a) the resource curse and taxation–representation, (b) AI and democratic governance, (c) the unexploited bridge between them.
- Conclude by identifying the gap this paper fills.

**Step 2.2 — Internal consistency check**
- Verify that the literature review sets up the exact theoretical gap that the formal model addresses.
- Confirm that the hypotheses derived in Phase 1 correspond to the "what existing work misses" framing in the literature review.

**Output:** Literature review draft (saved to `output/literature_review_section.md`).

---

### Phase 3: Data Ingestion and Cleaning

**Goal:** Produce a single, merged, analysis-ready country-year panel. This phase begins only after the theory is locked down, so that variable construction is guided by the propositions.

**Step 3.1 — Inventory and inspect raw data**
- For each dataset in `data/`, read codebooks, variable lists, and sample files.
- Log: variable names, country identifiers (ISO codes vs. names), time coverage, missingness patterns, and unit of observation.
- Key datasets to inspect:
  - V-Dem v15 (`V-Dem-CY-Core-v15.csv` + `codebook.pdf`)
  - OECD Global Revenue Statistics (`OECD.CTP.TPS,...csv`)
  - Stanford AI Index (subfolders under `Stanford_AI_Index_PUBLIC DATA_...`)
  - Stanford AI Vibrancy (`full_data_09.24.25.csv` + `codebook_09.24.25.csv`)
  - World Bank Resource Rents (multiple indicator CSVs under `World Bank Resource Rents Data/`)
  - World Bank WGI (`wgidataset_with_sourcedata-2025.xlsx`)
  - AI & Big Data Global Surveillance Index (`AI Global Surveillance Index 09Mar2022.xlsx`)
  - Oxford Government AI Readiness Index (`Oxford-2025-Government-AI-Readiness-Index-data-1.xlsx`)
  - Polity5 (`p5v2018.xls`)

**Step 3.2 — Harmonize country identifiers**
- Standardize all datasets to ISO 3166-1 alpha-3 codes.
- Build a crosswalk table for any datasets using non-standard country names. Log unmatched countries for manual review.

**Step 3.3 — Construct key variables (guided by propositions from Phase 1)**
- **AI Exposure Index ($AI_{it}$):** Extract AI patents, publications, and private investment per capita from the Stanford AI Index. Standardize within year. Compute (a) first principal component via PCA and (b) simple average. Store both.
- **AI Vibrancy measures:** Extract composite and sub-indices from Stanford Vibrancy for the 66-country deep panel (2017–2024).
- **Fiscal variables:** From OECD data, compute mass-tax reliance = (personal income tax + social security contributions + broad consumption taxes) / total tax revenue. Also compute corporate/capital tax share and Herfindahl concentration of revenue sources.
- **Democracy / accountability:** Extract from V-Dem: Liberal Democracy Index (`v2x_libdem`), Polyarchy (`v2x_polyarchy`), executive constraints (`v2x_execonstr` or similar), media freedom (`v2xme_altinf`).
- **Control-tech capacity ($\gamma$):** Extract overall surveillance score from the AI Global Surveillance Index (cross-sectional, 2022).
- **Opacity ($\sigma$):** V-Dem media freedom index.
- **Institutional strength ($I$):** Compute baseline average (2000–2009) of V-Dem Liberal Democracy and Polity executive constraints.
- **Resource rents:** Merge World Bank resource rent indicators (oil, gas, coal, minerals, forest); compute total natural resource rents as % of GDP.
- **Controls:** GDP per capita, population, education spending, health spending from World Bank WDI (supplement with available data or note if WDI must be downloaded separately).

**Step 3.4 — Merge into master panel**
- Merge all datasets on (country ISO3, year).
- Produce a Pandera-validated schema documenting every variable, its source, type, and valid range.
- Save: `data/master_panel.parquet` and `data/master_panel.csv`.
- Generate and save a summary report: coverage matrix (countries × years × variable availability), descriptive statistics, missingness heatmap.

**Decision point:** Review the coverage matrix. If key variable combinations (AI exposure × fiscal data × V-Dem) have fewer than ~50 country-year observations, flag and assess whether the empirical strategy needs adjustment.

---

### Phase 4: Exploratory Data Analysis

**Goal:** Understand distributions, identify outliers, and assess feasibility of each empirical test derived from the propositions.

**Step 4.1 — Descriptive statistics and distributions**
- Summary statistics table (mean, SD, min, max, N) for all key variables, split by decade or period.
- Histograms / density plots for AI exposure, mass-tax reliance, V-Dem indices.
- Time-series plots of key variables for illustrative countries (e.g., China, US, UAE, Singapore, Norway, Hungary).

**Step 4.2 — Bivariate relationships**
- Scatter plots: AI exposure vs. mass-tax reliance, AI exposure vs. V-Dem Liberal Democracy.
- Correlation matrix heatmap for all key variables.
- Binned scatter plots with country-year fixed effects residualized (to preview within-country relationships).

**Step 4.3 — Panel structure diagnostics**
- Assess within- vs. between-country variation for AI exposure and fiscal variables.
- Check for stationarity concerns in key time-series variables.
- Identify potential influential observations (high-leverage countries).

**Output:** A set of EDA figures saved to `output/figures/eda/` and a written EDA summary noting any concerns for the empirical strategy.

---

### Phase 5: Main Empirical Analysis

**Goal:** Estimate all six hypothesis tests specified in Section 8 of the research plan. Each test maps directly to a proposition from Phase 1.

All models should use Polars for data manipulation, `pyfixest` for panel fixed-effects estimation, and `plotnine` for visualization, per the empirical-analysis skill.

**Step 5.1 — Test 1 (H1/Proposition on Fiscal Substitution)**
- Estimate: $\text{MassTaxShare}_{it} = \beta_1 \cdot AI_{i,t-1} + \beta_2 \cdot \text{ResourceRents}_{i,t-1} + \alpha_i + \lambda_t + X'_{it}\gamma + \varepsilon_{it}$
- Country and year fixed effects; cluster standard errors by country.
- Controls: GDP per capita (log), population (log), trade openness.
- Expected: $\hat{\beta}_1 < 0$.
- **Robustness:** (a) Replace AI Index with Vibrancy sub-panel; (b) use corporate tax share as alternative DV; (c) use 2-year and 3-year lags.

**Step 5.2 — Test 2 (H2/Proposition on Public Goods Contraction)**
- DV: Education spending / GDP, social spending / GDP.
- Estimate panel FE with lagged AI exposure interacted with baseline institutional quality $I^{\text{baseline}}_i$.
- Expected: negative coefficient on $AI_{t-1}$ when $I^{\text{baseline}}$ is low; attenuated or positive when $I^{\text{baseline}}$ is high.

**Step 5.3 — Test 3 (H3/Proposition on Control Complementarity)**
- Cross-sectional change-score model: $\Delta \text{Democracy}_{2010 \to 2022} = \beta_1 \Delta AI_{2010 \to 2022} + \beta_2 \text{Surveillance}_i + \beta_3 (\Delta AI \times \text{Surveillance}) + X'_i \gamma + \varepsilon_i$.
- Expected: $\hat{\beta}_3 < 0$.
- **Robustness:** Use Oxford AI Readiness Index as alternative AI measure.

**Step 5.4 — Test 4 (H4/Proposition on Opacity Trap)**
- Part A (opacity as outcome): Panel FE predicting V-Dem media freedom with lagged AI exposure.
- Part B (opacity as moderator): Panel FE predicting V-Dem Liberal Democracy with AI × baseline media freedom interaction.
- Expected: AI predicts declining media freedom (Part A); the democratic penalty of AI is stronger where media freedom is low (Part B).

**Step 5.5 — Test 5 (H5/Proposition on Institutional Threshold)**
- Estimate: $\text{Democracy}_{it} = \beta_1 AI_{i,t-1} + \beta_2 (AI_{i,t-1} \times I^{\text{baseline}}_i) + \alpha_i + \lambda_t + \varepsilon_{it}$.
- Compute $I^* = -\hat{\beta}_1 / \hat{\beta}_2$ and its confidence interval (Delta method or bootstrap).
- Create marginal effects plot: marginal effect of AI on democracy across values of $I^{\text{baseline}}$.

**Step 5.6 — Test 6 (H6/Proposition on Durability / Path Dependence)**
- Autoregressive model with lagged tax-mix as both control and mechanism variable.
- Discrete-time hazard model: predict entry into V-Dem autocratization episodes using cumulative AI fiscal detachment.
- Expected: high persistence in AI-shifted tax mix; accumulated fiscal detachment predicts future autocratization onset.

**Output per test:** Regression table (formatted for publication), coefficient plot or marginal effects figure, and a brief interpretive paragraph. Save all to `output/tables/` and `output/figures/`.

---

### Phase 6: Robustness and Supplementary Analyses

**Goal:** Produce the appendix-bound robustness checks specified in Section 9.

**Step 6.1 — Alternative AI measures**
- Re-run Tests 1, 2, and 5 using the Stanford Vibrancy deep panel (66 countries, 2017–2024) instead of the broad AI Index.

**Step 6.2 — Alternative democracy measures**
- Re-run Tests 3–5 using WGI Voice & Accountability and Polity5 scores instead of V-Dem.

**Step 6.3 — Alternative fiscal definitions**
- Re-run Test 1 using Herfindahl concentration of tax revenue as the DV.

**Step 6.4 — Influential case diagnostics**
- Re-run all main tests dropping China, then dropping the US, then dropping both.
- DFBETA analysis to identify other influential country-years.

**Step 6.5 — Reverse causality checks**
- Re-run key models with stricter lags (3-year, 5-year).
- For H5, interact with strictly pre-period institutional quality (average of 2000–2005 only).

**Step 6.6 — Horse-race: AI rents vs. oil rents**
- In Test 1 and Test 5, include both AI exposure and World Bank resource rents simultaneously.
- Create a coefficient comparison plot showing the marginal effect of each.

**Output:** Appendix tables and figures saved to `output/appendix/`.

---

### Phase 7: Empirical-Section Writing

**Goal:** Draft the data, research design, results, discussion, introduction, and abstract sections, completing the manuscript.

The agent should follow the `polisci-paper-writer` skill strictly for structure, tone, and formatting. Target ~10,000 words total (excluding references and appendix).

**Step 7.1 — Data and research design**
- Describe data sources, sample construction, and variable operationalization.
- Present estimating equations for each test.
- Discuss threats to inference and mitigation strategies.

**Step 7.2 — Results**
- Present main findings organized by hypothesis (H1 → H6).
- Lead with figures for the most important results (H1 fiscal substitution, H5 institutional threshold marginal effects plot, horse-race plot).
- Summarize robustness in 1–2 paragraphs pointing to the appendix.

**Step 7.3 — Discussion and conclusion**
- Restate the core argument and findings.
- Discuss implications for democratic governance in the AI era.
- Address limitations; frame as future research opportunities.
- Connect to the broader "resource curse" literature and AI governance debates.

**Step 7.4 — Introduction (write last)**
- Open with a motivating puzzle (the paradox of AI-era democratic backsliding).
- State the contribution: the AI fiscal detachment mechanism.
- Preview the theory, empirical strategy, and headline findings.
- Enumerate three contributions to distinct literatures.

**Step 7.5 — Abstract**
- 150–200 words following the 4-sentence formula: puzzle, argument, method+data, findings.

**Output:** Complete manuscript draft saved to `output/manuscript.md` (or `.docx` if requested).

---

### Phase 8: Figures and Tables Package

**Goal:** Finalize all figures and tables for main text and appendix.

**Main text figures (target 4–6):**
1. Theory figure: equilibrium regions or government tax-mix choice.
2. Descriptive figure: AI exposure trends and fiscal composition over time for selected countries.
3. Main result: coefficient plot for H1 (fiscal substitution) with horse-race against oil rents.
4. Main result: marginal effects plot for H5 (institutional threshold).
5. Optional: scatter or binned plot showing the H3 interaction (AI × surveillance → democracy change).

**Main text tables (target 3–4):**
1. Summary statistics.
2. H1 regression table (fiscal substitution, multiple specifications).
3. H3 + H5 regression table (control complementarity and institutional threshold).
4. H6 hazard model table (durability).

**Appendix tables and figures:** All robustness checks from Phase 6.

All figures: 300+ DPI, colorblind-friendly palette, `plotnine` styling. Save to `output/figures/` and `output/tables/`.

---

### Phase 9: Verification and Quality Assurance

**Goal:** Ensure the manuscript is internally consistent, empirically sound, and submission-ready.

**Step 9.1 — Numerical consistency check**
- Verify that every number cited in the text matches the corresponding table or figure.
- Cross-check sample sizes, coefficient estimates, and significance levels.

**Step 9.2 — Replication test**
- Re-run the full analysis pipeline from `master_panel.parquet` end-to-end and confirm all tables and figures reproduce exactly.

**Step 9.3 — Argument coherence audit**
- Read the manuscript start-to-finish and check: Does each hypothesis map to a proposition? Does each proposition map to a test? Does each test appear in the results? Are findings accurately characterized in the introduction, results, and conclusion?

**Step 9.4 — Style and formatting review**
- Check conformance with the `polisci-paper-writer` style guide: active voice, topic sentences, no throat-clearing, appropriate hedging.
- Verify APSR/AJPS formatting: 12pt, double-spaced, author-date references, footnotes not endnotes.
- Ensure the manuscript is anonymized (no self-identifying references).

**Step 9.5 — Final output**
- Compile the manuscript, appendix, and replication code into a submission package.
- Save to `output/submission/`.

---

### Dependency Map (Phase Ordering)

```
Phase 0 (Setup)
    → Phase 1 (Formal Model) ← THEORY FIRST
        → Phase 2 (Theory-Section Writing: lit review + positioning)
        → Phase 3 (Data Ingestion) [variable construction guided by propositions]
            → Phase 4 (EDA)
                → Phase 5 (Main Analysis) → Phase 6 (Robustness)
                    → Phase 7 (Empirical-Section Writing)
                        → Phase 8 (Figures/Tables finalization)
                            → Phase 9 (Verification)
```

The formal model (Phase 1) is the foundation: propositions determine which variables to construct and which tests to run. Phase 2 (literature review) and Phase 3 (data) can proceed in parallel once the model is locked down. All empirical phases (4–6) depend on Phase 3. Final writing (Phase 7) integrates the theory draft from Phase 2 with empirical results from Phases 5–6. Phases 8–9 are finalization passes after all analysis and writing are complete.