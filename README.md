# Frame Coding and LLM Reliability Validation of Criminal Justice Public Opinion: The Jishou, Hunan Juvenile Self-Defense Case (SPC Guiding Case No. 225)
### 刑事司法舆论的框架编码与 LLM 信度验证：湖南吉首少年正当防卫案（最高法225号指导案例）

- **Read Full Executed Notebook in Browser (No Setup Needed):** [Open via Jupyter nbviewer ↗](https://nbviewer.org/github/Skye-SU/Chinese-Legal-Discourse-LLM-Validation/blob/main/Jishou_SelfDefense_Discourse_Pilot.ipynb)
- **Notebook & Data:** [`Jishou_SelfDefense_Discourse_Pilot.ipynb`](Jishou_SelfDefense_Discourse_Pilot.ipynb) · [`data/`](data/)

---

## Why This Case?

In 2019, a 14-year-old middle-school student in Jishou, Hunan injured three classmates with a pocketknife while cornered and beaten by 15 peers in a school restroom. He spent **336 days in detention** before a court acquitted him on grounds of justifiable self-defense. Ten days later, however, the local procuratorate appealed the acquittal—arguing the boy was *"not isolated and helpless"* and could have sought a teacher's help during the beating. Although the higher procuratorate later withdrew the appeal and the case became **Supreme People's Court Guiding Case No. 225**, local prosecutors did not visit his home village to post a reputation-restoration notice until **November 2026**—seven years later, after the teenager had already dropped out of school.

When that belated notice put the case back in the national spotlight, it opened a clear window onto two questions:

### Research Questions

1. **Media vs. Public Framing:** How do news reports and online public comments frame the same Chinese self-defense case differently?
2. **Can an LLM Read Chinese Legal Irony?** Online comments on Chinese legal cases rarely state opinions plainly; netizens rely on sarcasm (`「等被打死了，再去求救吧」`), rhetorical questions (`「检查长应该受什么处分？」`), and homophone slang (`「飞法鸡鸭」` for unlawful detention). Can a large language model classify such text reliably enough for research use?

---

## How the Analysis Unfolds

### 1. Gathering & Cleaning Two Voices (`Cells [1]–[2]`)

To compare media reporting with public reactions, a Python workflow collected **173** article paragraphs from **NetEase News (网易新闻, `163.com`)**—led by investigative reporting from **Red Star News (红星新闻)** alongside case commentary—using `BeautifulSoup` HTML parsing, together with **124** reader comments from the **NetEase News comment REST API** (dropping user IDs at download for privacy compliance).

Raw web text is noisy—containing media footers, `<br>` tags, emoji placeholders (`[挨揍]`), and reposted lines. Cleaning and deduplication retained **207** eligible units. From these, the script drew a fixed **`N = 100` sample** (`30` news paragraphs + `70` comments **stratified across four upvote tiers**), ensuring the evaluation covers both high-upvote comments and quiet remarks rather than only top hits.

![Figure 1](figures/fig1_corpus_overview.png)

---

### 2. Teaching an LLM to Read Chinese Sarcasm—and Checking Its Work (`Cells [3]–[5]`)

Before running any model, all 100 units were coded by hand into **six frames** (stored as an editable Python dictionary so a Principal Investigator can revise definitions anytime):

- **`Factual_and_Procedural`** — Objective narration of case events, detention length, court rulings, state compensation, or SPC precedent value.
- **`Mechanical_Justice_Critique`** — Direct or sarcastic criticism of rigid policing, the *"seek teacher help"* counter-appeal, or calls for official accountability.
- **`Delayed_Justice_and_Harm`** — Reflection or irony on the 336-day detention, the multi-year delay in restoring reputation, school dropout, or low compensation.
- **`Bullying_and_Defense_Stance`** — Support for the student's self-defense courage and calls to punish the 15 aggressors.
- **`Victim_Skepticism_and_Blaming`** — Doubts questioning why the student carried a pocketknife beforehand or whether he was truly innocent.
- **`Off_Topic_or_Noise`** — Platform deletion notices, generic praise templates, or comments about unrelated cases.

Next, **`gemini-3.1-pro-preview`** (`temperature = 0.0`, constrained by a `Pydantic` JSON schema and cached locally for reproducibility) coded the same 100 units **twice** without seeing the manual labels:

- **Try 1 — Bare category names (`Baseline v1`):** Agreement with manual coding reached only **`79%` (`Cohen's κ = 0.719`)**, below the `0.80` reliability threshold commonly expected in social-science journals. Without legal context, the model read pointed Chinese rhetorical questions literally—coding *`「纳税人钱赔付20万元，检查长应该受什么处分？」`* and *`「那霸凌者可有受到刑拘？」`* as neutral questions about legal procedure (`Factual_and_Procedural`), while mistaking quoted court verdicts in news reports for personal advocacy.
- **Try 2 — Adding socio-legal context rules (`Calibrated v2`):** Once given plain rules separating news quotes from netizen commentary and explaining Chinese sarcasm and homophone slang, agreement rose to **`96%` (`Macro-F1 = 0.967`, `Cohen's κ = 0.944`)**—fixing 17 errors (`scikit-learn`) and demonstrating why human validation is needed before scaling automated coding to large corpora.

![Figure 2](figures/fig2_reliability_validation.png)

---

### 3. Flagging Mixed Comments for the PI & Comparing Media vs. Public Focus (`Cell [6]`)

Where did manual coding and the calibrated model still differ? Inspection showed the **4 remaining items** were not random mistakes: each comment combined **two themes in a single sentence**—such as *`「赔偿太低，导致检察院没有压力」`* (low compensation harm + lack of institutional pressure) and *`「白坐一年牢，赔钱！！！」`*. Rather than guessing, the script exports these mixed cases into [`data/pi_edge_case_calibration_log.csv`](data/pi_edge_case_calibration_log.csv) so the **Principal Investigator** can set a priority rule.

Comparing the two streams highlights a clear divide in attention: **76.7%** of news paragraphs focus on neutral factual and procedural timelines, whereas **58.6%** of netizen comments critique mechanical policing and prosecutorial overreach. Those institutional critiques also draw the strongest public resonance (**49.7** mean upvotes; **16** median upvotes), while comments questioning the defender (`Victim Skepticism`) draw minimal support (**3.0** mean upvotes).

![Figure 3](figures/fig3_media_public_divergence.png)

---

## Reproducibility & Scope

- **Offline reproduction:** All de-identified CSV files and cached `temperature = 0.0` JSON outputs are stored in [`data/`](data/), so every table and figure in [`Jishou_SelfDefense_Discourse_Pilot.ipynb`](Jishou_SelfDefense_Discourse_Pilot.ipynb) runs offline without API keys.
- **Scope:** Descriptive methodological pilot on 100 units; makes no causal claims about online opinion influencing judicial decisions.
