<!-- TITLE: handled by the website — do not add a # heading here -->
<!-- SUBTITLE shown below is fine; it's italic plain text, not a heading -->

*How we built a text-only ICU outcome predictor that thinks in relationships, not tokens.*

---

**Authors**

| | |
|---|---|
| **Gia-Bach Nguyen** | *Business AI Lab, NEU · HUST, Hanoi* · [ngjabach.com](https://ngjabach.com) |
| **Hoang-Ha Nguyen** | *Business AI Lab, National Economics University* |
| **Tuan-Cuong Vuong** | *A2I Lab, Phenikaa University* |
| **Trang Mai Xuan** | *A2I Lab, Phenikaa University* |
| **Duy Quoc Ngo** | *Vietnam National Cancer Hospital & Hanoi Medical University* |
| **Tien-Cuong Nguyen** | *VNPT AI, VNPT Group* |
| **Huan Vu** | *Business AI Lab, National Economics University* |
| **Thien Van Luong** | *Business AI Lab, National Economics University* |

<!-- DATE · TAGS · READ TIME: handled by the website — do not repeat here -->

---

## Abstract

Clinical outcome prediction — things like in-hospital mortality or 30-day readmission — typically leans on structured EHR data: lab codes, procedure records, time-series vitals. But the richest source of clinical reasoning lives elsewhere: in the *notes* doctors write. HERMES is a graph-based framework that works exclusively from clinical text, using LLM-guided extraction and Contrastive Logic Modeling to build personalized Knowledge Graphs per patient. A Graph Attention Network then learns from those graphs to predict outcomes. On both MIMIC-III and MIMIC-IV, HERMES consistently outperforms strong text-only baselines — including surprisingly competitive bag-of-words methods.

---

## Table of Contents

- [Background & Motivation](#background--motivation)
- [The Core Idea](#the-core-idea)
- [Building the Knowledge Graph](#building-the-knowledge-graph)
- [Learning Over the Graph](#learning-over-the-graph)
- [Results](#results)
- [What We Learned](#what-we-learned)
- [Conclusion](#conclusion)
- [References](#references)

---

## Background & Motivation

ICU clinical notes are dense. A single shift note might read:

> *"74yo M with SOB. Pt has known RLL pneumonia. Initial SpO2 was 92% on RA, but has since dropped to 86% despite 2L NC. CXR confirms worsening consolidation in the RLL."*

A lot is packed in there — a diagnosis, a trajectory, a treatment failure. Existing clinical language models like ClinicalBERT [[1]](#references) or Clinical-Longformer [[2]](#references) encode this as a flat token sequence. They can *read* it, but they struggle to *reason* about the relationship between SpO2 dropping *despite* oxygen therapy — a contradiction that's clinically alarming.

> 💡 **The gap** — most text-based clinical models treat notes as bags of tokens. They miss the explicit relational structure: *what caused what*, *what failed*, *what changed over time*.

HERMES addresses this by transforming clinical notes into structured graphs before learning from them.

---

## The Core Idea

HERMES has three stages:

1. **Entity Extraction** — extract clinical concepts from notes using a combination of a lightweight NER model (SciSpaCy) and LLM-guided extraction with chain-of-thought prompting
2. **Relation Extraction** — use an LLM to infer how those entities connect, with special attention to *contrastive* relations (treatment failures, contradictions, temporal changes)
3. **Graph Learning** — encode the resulting Knowledge Graph with a Graph Attention Network (GAT) and classify

The key design choice — and what separates HERMES from prior work like EMERGE [[3]](#references) or GraphCare [[4]](#references) — is that everything is derived from free text alone. No structured codes, no external ontologies.

---

## Building the Knowledge Graph

### Entity Extraction

Entities are extracted from the concatenated clinical notes using two complementary sources:

$$E_{\text{raw}} = E_{\text{NER}} \cup E_{\text{LLM}}$$

The LLM is prompted with a chain-of-thought template that assigns a confidence score $C_E(e) \in [0, 1]$ to each entity. Similar entities are then merged via cosine similarity over SapBERT [[5]](#references) embeddings, keeping the higher-scoring candidate:

$$\text{Merge}(e_i, e_j) = \begin{cases} e_i & \text{if } \text{Score}(e_i) > \text{Score}(e_j) \\ e_j & \text{otherwise} \end{cases}$$

Always keeping the higher-scoring candidate.

One deliberate choice: negations like *"no edema"* or *"denies chest pain"* are explicitly preserved. Clinically, *absence* is as meaningful as *presence*.

### Contrastive Logic Modeling

This is the part I'm most proud of. Relations are split into two tiers:

| Tier | Types | What it captures |
|---|---|---|
| **Dynamics** | `trends_to`, `contrasts_with`, `resolved_by`, `worsened_by` | Temporal change, treatment failures, contradictions |
| **Clinical Logic** | `indicates`, `managed_with`, `reveals`, `located_in` | Static medical relationships |

The dynamics tier is where "contrastive" logic lives. When a treatment *should* help but the patient gets *worse* — that's a `contrasts_with` edge. These are the signals most predictive of adverse outcomes, and most invisible to flat sequence models.

After extraction, a confidence threshold $\tau_r = 0.7$ filters out low-confidence relations, giving the final knowledge graph $\mathcal{G} = (E, R)$.

---

## Learning Over the Graph

Each patient's KG is encoded with a two-layer GAT with residual connections and layer normalization. The attention mechanism lets each entity node selectively weight its neighbors:

$$\alpha^{(\ell)}_{ij} = \frac{\exp(s^{(\ell)}_{ij})}{\sum_{k \in \mathcal{S}(i)} \exp(s^{(\ell)}_{ik})}$$

After two layers, **max pooling** aggregates all node representations into a single patient vector $h_G \in \mathbb{R}^d$, which feeds into a two-layer MLP classifier for binary prediction. The model trains on standard binary cross-entropy.

---

## Results

HERMES was evaluated on **MIMIC-III** and **MIMIC-IV** for two tasks: in-hospital mortality and 30-day readmission prediction.

**Selected results — MIMIC-III, Mortality:**

| Method | AUROC ↑ | AUPRC ↑ | min(+P, Se) ↑ |
|---|---|---|---|
| ClinicalBERT | 70.99±2.44 | 26.95±3.77 | 29.58±3.86 |
| Clinical-Longformer | 70.93±0.96 | 25.84±1.58 | 28.62±1.42 |
| Note-HCR | 81.99±1.35 | 49.63±3.00 | 47.86±2.00 |
| LR + TF-IDF | 83.54±1.02 | 50.67±2.55 | 48.63±2.14 |
| **HERMES (ours)** | **85.92±0.94** | **55.49±2.53** | **51.52±2.12** |

One surprise worth calling out: the TF-IDF + Logistic Regression baseline is *genuinely competitive*. It's likely picking up strong prognostic cues from raw clinical phrasing — care plan language, word choices in early admission notes. HERMES outperforms it not by being smarter about words, but by reasoning about *relationships between clinical events*.

---

## What We Learned

A few honest reflections:

- **Max pooling beats mean pooling** across all GNN variants. This makes intuitive sense — a small number of high-signal nodes (a deteriorating lab trend, a failed intervention) should dominate the patient representation, not get averaged away.
- **GAT > GCN > RGCN** in this setting. Attention-weighted neighborhood aggregation seems well-suited to clinical graphs where not all neighbors matter equally.
- **Documentation density matters.** MIMIC-III yields dramatically denser KGs (mean 133.7 entities, 1,263 relations per patient) vs MIMIC-IV (47.4 entities, 61.7 relations). The culture of how clinicians write shapes what your model can learn.
- **48-hour window is still a constraint.** Temporal modeling across longer horizons is a clear next step.

---

## Conclusion

HERMES shows that with the right structure — personalized knowledge graphs built from free text, with explicit contrastive logic — clinical notes can drive outcome prediction that meaningfully outperforms token-centric approaches. The key isn't more parameters or longer context windows. It's asking the right question: not *what words appear*, but *what happened, in what order, and what failed*.

The framework is text-only, which makes it more broadly applicable to settings where structured EHR data is incomplete or unavailable — a real constraint in many healthcare systems.

---

## References

\[1\] Wang G., Liu X., et al. *A generalist medical language model for disease diagnosis assistance.* Nature Medicine, 2025.

\[2\] Li Y., Wehbe R.M., et al. *A comparative study of pretrained language models for long clinical text.* JAMIA 30(2), 2023.

\[3\] Zhu Y., Ren C., et al. *EMERGE: Enhancing multimodal EHR predictive modeling with retrieval-augmented generation.* CIKM, 2024.

\[4\] Jiang P., Xiao C., et al. *GraphCare: Enhancing healthcare predictions with personalized knowledge graphs.* ICLR, 2024.

\[5\] Liu F., Shareghi E., et al. *Self-alignment pretraining for biomedical entity representations.* NAACL, 2021.

---

> ☕ **Buy me a coffee**
>
> If this post helped you understand the work — or sparked an idea for your own research — I'd genuinely appreciate the support.
> **[buymeacoffee.com/ngjabach](https://buymeacoffee.com/ngjabach)**
>
> *No pressure at all. Sharing the post is just as meaningful. 🤍*

---

*© NgJaBach · All rights reserved · [ngjabach.com](https://ngjabach.com)*
