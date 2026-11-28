# Chinese Legal Discourse Pipeline: Collection, Frame Coding & Human–AI Validation
### 刑事司法舆论的框架编码与 LLM 信度验证：吉首少年正当防卫案（最高法225号指导案例）

- **Read Executed Notebook in Browser (No Setup Needed):** [Open via Jupyter nbviewer ↗](https://nbviewer.org/github/Skye-SU/Chinese-Legal-Discourse-LLM-Validation/blob/main/Jishou_SelfDefense_Discourse_Pilot.ipynb)
- **Notebook Source:** [`Jishou_SelfDefense_Discourse_Pilot.ipynb`](Jishou_SelfDefense_Discourse_Pilot.ipynb)

---

## Project Brief

- **Research Question:** How do news reports and online public comments frame the same Chinese self-defense case differently—and can an LLM reliably code Chinese legal comments filled with irony, rhetorical questions, and homophone slang?
- **Method:** Collected `297` news paragraphs and de-identified portal comments via web scraping (`BeautifulSoup`) and a read-only REST API on China's Supreme People's Court Guiding Case No. 225 (school-bullying self-defense, 2019–2026), drew an upvote-stratified sample (`N = 100`: `30` news + `70` comments), coded all `100` units by hand across six frames, and tested `gemini-3.1-pro-preview` (`temperature = 0.0`) before and after adding legal-context rules.
- **Findings:**
  1. **Methodological:** Zero-shot prompting fell below reliability standards (`79%` accuracy, `Cohen's κ = 0.719`), whereas legal-context rules raised agreement with manual coding to **`96%` (`κ = 0.944`)**, leaving `4` mixed-theme comments flagged for Principal Investigator (PI) review.
  2. **Substantive:** News paragraphs focused on factual/procedural narration (**`76.7%`**), while netizen comments centred on critiquing mechanical policing and prosecution (**`58.6%`**, drawing the highest engagement at `49.7` mean / `16` median upvotes).

---

## Six-Step Notebook Structure

1. **Multi-Source Ingestion (`Cell [1]`):** Extracts public Chinese news report paragraphs and paginated portal comment JSON streams, stripping user identifiers at download (`297` raw units cached).
2. **Cleaning & Upvote-Stratified Sampling (`Cell [2]`):** Removes HTML markup, platform boilerplate, and duplicates (`207` eligible units), then draws a fixed `N = 100` sample across four upvote tiers.
3. **Configurable Six-Frame Codebook & Manual Coding (`Cell [3]`):** Stores six frame definitions in an editable Python dictionary for PI control and loads `100` manual human coding labels.
4. **Controlled LLM-Assisted Coding (`Cell [4]`):** Compares `gemini-3.1-pro-preview` (`temperature = 0.0`, Pydantic JSON schema, cached locally) under zero-shot **Baseline v1** versus context-calibrated **Prompt v2**.
5. **Inter-Coder Reliability Audit (`Cell [5]`):** Evaluates both runs against manual coding in `scikit-learn` (`Accuracy`, `Macro-F1`, `Cohen's κ`).
6. **PI Boundary Log & Stream Comparison (`Cell [6]`):** Exports `4` mixed-theme items to [`data/pi_edge_case_calibration_log.csv`](data/pi_edge_case_calibration_log.csv) for PI ruling and plots media–public divergence.

---

## Visual Summary

### 1. Corpus Cleaning Funnel & Upvote-Stratified Sample
![Figure 1](figures/fig1_corpus_overview.png)

### 2. Inter-Coder Reliability Uplift & Calibrated Confusion Matrix
![Figure 2](figures/fig2_reliability_validation.png)

### 3. Media–Public Frame Divergence & Comment Upvote Resonance
![Figure 3](figures/fig3_media_public_divergence.png)

---

## Reproducibility & Scope Note

- **Offline Reproducibility:** All de-identified raw records, manual labels, and `temperature = 0.0` LLM JSON outputs are cached in [`data/`](data/), allowing full offline reproduction without API keys. To run fresh API calls, add `GEMINI_API_KEY=<your_key>` to a local `.env` file.
- **Scope:** Descriptive pilot on a 100-unit sample; does not test causal media effects on judicial outcomes.
