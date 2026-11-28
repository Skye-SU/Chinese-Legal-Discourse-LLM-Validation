# Chinese Legal Discourse Pipeline: Collection, Frame Coding & Human–AI Validation
### 刑事司法舆论的框架编码与 LLM 信度验证：吉首少年正当防卫案（最高法225号指导案例）

> **Methodological Pilot Workflow (Python & Gemini API)**  
> Empirical testbed: Media reports & public portal comments on China's Supreme People's Court Guiding Case No. 225 (school-bullying self-defense, 2019–2026)

- **Read Executed Notebook in Browser (No Setup Needed):** [Open via Jupyter nbviewer ↗](https://nbviewer.org/github/Skye-SU/Chinese-Legal-Discourse-LLM-Validation/blob/main/Jishou_SelfDefense_Discourse_Pilot.ipynb)
- **Notebook Source:** [`Jishou_SelfDefense_Discourse_Pilot.ipynb`](Jishou_SelfDefense_Discourse_Pilot.ipynb)

---

## Overview

This repository demonstrates an auditable, six-step socio-legal text analysis pipeline designed for research teams studying Chinese criminal justice and online public opinion:

1. **Multi-Source Ingestion (`Cell [1]`):** Extracts public Chinese news report paragraphs (`BeautifulSoup`) and portal comment streams (`read-only REST API`), stripping user identifiers at download for privacy compliance (`297` raw units cached).
2. **Cleaning & Engagement-Stratified Sampling (`Cell [2]`):** Removes HTML markup, platform boilerplate, and duplicate prefixes (`207` eligible units), then draws a deterministic **`N = 100`** calibration sample (`30` news paragraphs + `70` comments stratified across four upvote tiers).
3. **Configurable Six-Frame Codebook & Blind Human Coding (`Cell [3]`):** Defines six mutually exclusive frames in a plug-and-play Python dictionary (keeping theoretical definitions under Principal Investigator control) and loads `100` pre-LLM human blind-coded reference labels.
4. **Controlled LLM-Assisted Coding (`Cell [4]`):** Tests `gemini-3.1-pro-preview` (`temperature = 0.0`, Pydantic JSON schema, cached locally) under a generic zero-shot baseline (**Prompt v1**) versus a socio-legal prompt calibrated for journalistic genre, Chinese sarcasm, and homophone evasion (**Prompt v2**).
5. **Inter-Coder Reliability Validation (`Cell [5]`):** Evaluates both prompts against human reference labels in `scikit-learn`: accuracy rises from **`79%` to `96%`**, Macro-F1 from **`0.796` to `0.967`**, and **Cohen's κ from `0.719` to `0.944`** (clearing the `0.80` publication benchmark).
6. **PI Edge-Case Log & Stream Comparison (`Cell [6]`):** Isolates all `4` residual dual-theme items into [`data/pi_edge_case_calibration_log.csv`](data/pi_edge_case_calibration_log.csv) for PI tie-breaking adjudication, and contrasts media versus public framing and upvote resonance.

---

## Visual Summary

### 1. Corpus Integrity Funnel & Upvote-Stratified Sample
![Figure 1](figures/fig1_corpus_overview.png)

### 2. Inter-Coder Reliability Uplift & Calibrated Confusion Matrix
![Figure 2](figures/fig2_reliability_validation.png)

### 3. Media–Public Frame Divergence & Comment Upvote Resonance
![Figure 3](figures/fig3_media_public_divergence.png)

---

## Reproducibility & Scope Note

- **Offline Reproducibility:** All de-identified raw records, human blind-coded labels, and deterministic `temperature = 0.0` LLM JSON outputs are cached in [`data/`](data/), allowing full offline reproduction without re-querying live endpoints. To run fresh API calls, add `GEMINI_API_KEY=<your_key>` to a local `.env` file (excluded via `.gitignore`).
- **Methodological Scope:** This is a methodological prototype on a 100-unit sample illustrating data hygiene, human–AI validation, and descriptive comparison; it makes no causal claims regarding media influence on judicial decisions.
