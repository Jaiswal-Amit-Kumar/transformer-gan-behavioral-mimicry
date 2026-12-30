# 🧬 Transformer-GAN Behavioral Mimicry

**A transformer-based GAN framework for modelling and replicating account-manipulation behaviour — and the adversarial-defence rationale behind it.**

</div>

---

> ### ⚡ TL;DR
> This repository is the **published artefact package** for Jaiswal & Meshcheryakov (2026), *AI-Driven Account Manipulation: Behavioral Mimicry Using Transformer-Based GANs*. It contains the training notebook (exported as PDF), loss and learning-rate curves, feature-importance plots, the Mahalanobis-distance distribution, and the final publication PDF. The method uses a **Transformer encoder** to capture long-range temporal dependencies in user-behaviour sequences and a **multi-scale attention discriminator** to detect manipulative patterns across time scales. Reported results: **FID 18.3**, **precision 0.82**, **recall 0.76**, **+37% training stability**, **+29% behavioural coverage**, and **89% overlap** between real and generated behaviour distributions.

---

## 📋 Table of Contents

| Section | Jump |
|---|---|
| 🎯 [Why this work matters](#-why-this-work-matters) | The security problem |
| 🧠 [Method](#-method) | Architecture in plain language |
| 📊 [Reported Results](#-reported-results) | Headline numbers |
| 🗂️ [What is in this repository](#️-what-is-in-this-repository) | Exact file map |
| ⚠️ [What is not in this repository](#️-what-is-not-in-this-repository) | Honest limitations |
| 🔁 [Reproducing the work](#-reproducing-the-work) | Where the code lives |
| 🐛 [MITRE ATT&CK Context](#-mitre-attck-context) | Why T1098 |
| ⚖️ [Ethics and dual-use](#️-ethics-and-dual-use) | Responsible-use statement |
| 📝 [Citation](#-citation) | Cite the paper |
| 🧹 [Repository Hygiene](#-repository-hygiene) | Naming issues to fix |
| 📬 [Contact](#-contact) | Maintainer |

---

## 🎯 Why this work matters

**Account manipulation (MITRE ATT&CK T1098)** is a persistence and privilege-escalation technique in which an adversary modifies accounts — changing passwords, adding credentials, altering group membership, or assigning roles — to maintain access. Detection today relies largely on rule-based correlation of account-modification events with suspicious process lineage or timing.

The problem this work addresses is **defensive**: to train and evaluate detectors for behavioural mimicry, you need **realistic adversarial behaviour** that does not expose real user data. A GAN that can generate synthetic account-manipulation sequences solves that data-access problem — and simultaneously demonstrates why generative mimicry is a credible dual-use threat that defences must be designed against.

The paper frames the contribution explicitly in these terms: *“generate realistic synthetic user behaviors that emulate malicious activities while ensuring data privacy, thereby providing an ethical and controlled foundation for developing AI-driven defense mechanisms”*.

---

## 🧠 Method

The architecture is a **Transformer-based GAN** with three stabilising components:

| Component | Role |
|---|---|
| **Transformer encoder (generator)** | Captures long-range temporal dependencies in behavioural sequences — replacing recurrent baselines |
| **Multi-scale attention discriminator** | Identifies manipulative patterns across **varying time scales**, not a single granularity |
| **Progressive adversarial training** | Stabilises learning and improves fidelity vs. standard GAN training |
| **Feature matching** | Aligns generator statistics with real-data feature statistics |
| **Hybrid normalisation** | Stabilises the adversarial game |
| **Noise-adaptive pre-processing** | Aligns synthetic sequences with authentic behavioural statistics |

Training configuration reported in the paper: **200 epochs, Adam optimiser, batch size 128**.

The generator and discriminator are implemented with multilayer perceptrons at the output stage, with Transformer and attention modules doing the sequence modelling.

**Evaluation protocol** — a composite authenticity evaluation combining:

- **Fréchet Inception Distance (FID)** — distributional fidelity
- **Precision / recall** — coverage and sample quality
- **t-SNE** — visual distribution comparison
- **Mahalanobis distance** — outlier-aware distributional distance

---

## 📊 Reported Results

All numbers below are from the published paper.

| Metric | Value | What it measures |
|---|---|---|
| **FID** | **18.3** | Distributional fidelity (lower is better) |
| **Precision** | **0.82** | Fraction of generated samples that are plausible |
| **Recall** | **0.76** | Coverage of the real behavioural distribution |
| **Training stability** | **+37%** | vs. baseline GAN training |
| **Behavioural coverage** | **+29%** | vs. baseline |
| **Real vs. generated overlap (t-SNE / Mahalanobis)** | **89%** | Distributional alignment |

**The headline:** the mimicry is accurate and the timing is consistent — **89%** of real and generated behaviours occupy the same region of the representation space.

> **Interpretation for reviewers:** FID 18.3 and precision/recall 0.82/0.76 indicate that the generator is not merely producing valid sequences — it is reproducing the *timing structure* of account-manipulation behaviour closely enough to be a meaningful training signal for detectors.

---

## 🗂️ What is in this repository

This is the **exact** file list from the repository at the time of writing:

```text
transformer-gan-behavioral-mimicry/
│
├── README.md                                          # This file
├── 649-1200-1-SM (2).pdf                              # Published paper PDF
├── Account manipulation GAN Model Training.ipynb - Colab.pdf   # Training notebook (exported)
├── Copy of feature_importance.pdf                     # Feature-importance plot
├── learning_rate_curve (2).pdf                        # Learning-rate schedule plot
├── mahalanobis_distance_distribution (2).pdf          # Mahalanobis-distance distribution
└── training_loss_curve (7).pdf                        # Generator / discriminator loss curves
```

**Artefact map:**

| File | What it contains | Why it matters |
|---|---|---|
| `649-1200-1-SM (2).pdf` | The published article | Citable record of method and results |
| `Account manipulation GAN Model Training.ipynb - Colab.pdf` | Training notebook exported to PDF | Shows the training pipeline, hyperparameters, and evaluation calls |
| `Copy of feature_importance.pdf` | Feature-importance visualisation | Evidence for which behavioural features drive mimicry |
| `learning_rate_curve (2).pdf` | LR schedule | Reproducibility detail for training |
| `mahalanobis_distance_distribution (2).pdf` | Mahalanobis distance distribution | Supports the 89% distributional-overlap claim |
| `training_loss_curve (7).pdf` | Adversarial loss curves | Supports the +37% training-stability claim |

---

## ⚠️ What is not in this repository

This is the section a PI will check first, so it is stated plainly:

| Missing | Where to find it |
|---|---|
| **Runnable source code** | Google Drive link provided in the paper's *Code availability* statement: `https://drive.google.com/drive/folders/1K0l44rVNHxwT9bFV04ST3LqldwhSnIS` |
| **Raw or generated dataset** | The paper states the dataset is available at the same link |
| **`requirements.txt` / `environment.yml`** | Not present — see [Repository Hygiene](#-repository-hygiene) |
| **`LICENSE` file** | Not present — see [Repository Hygiene](#-repository-hygiene) |
| **`CITATION.cff`** | Not present — citation is given below |

**This repository is an artefact archive, not a software library.** If you want to run the method, use the Google Drive code link; if you want to read the method, use the paper PDF in this repo.

---

## 🔁 Reproducing the work

**Step 1 — read the paper.** Open `649-1200-1-SM (2).pdf` for the full method, hyperparameters, and evaluation protocol.

**Step 2 — inspect the training notebook.** `Account manipulation GAN Model Training.ipynb - Colab.pdf` shows the training loop, optimiser settings, and evaluation calls. The paper reports **200 epochs, Adam, batch size 128**.

**Step 3 — retrieve the code and data.** The paper's *Code availability* statement points to the Google Drive folder above. Download it, install the dependencies listed in any `requirements` file in that folder, and run the training notebook.

**Step 4 — verify against the reported metrics.** The paper reports FID **18.3**, precision **0.82**, recall **0.76**, stability **+37%**, coverage **+29%**, and **89%** real/generated overlap. Your reproduction should target those numbers.

> **If the Google Drive link is unavailable,** open an issue on this repository. A code mirror is the highest-value addition you can make to this artefact package.

---

## 🐛 MITRE ATT&CK Context

**T1098 — Account Manipulation** is the technique this work models. MITRE's detection guidance for T1098 focuses on:

- **Account attribute changes** (password set, group membership, servicePrincipalName, logon hours) correlated with unusual process lineage or timing
- **Native tool use** (`usermod`, `passwd`, `groupmod`) correlated with login or process events
- **Subject/target mismatch** — flagging events where the account modifier differs from the modified user, a potential hijack signal

The relevance of behavioural mimicry is direct: if an attacker's account-manipulation sequence is generated to match the **timing and feature distribution** of legitimate behaviour, rule-based detectors that rely on “unusual timing” lose signal. This is precisely why the paper's finding that generated and real behaviours overlap at **89%** is a defensive argument as much as a generative one — it quantifies how much detection headroom remains.

---

## ⚖️ Ethics and dual-use

This is a **dual-use** research artefact. The paper is explicit about the governance requirement: *“ethical governance, responsible AI use, and behavioral biometrics to reduce the dual-use risks that come with generative technologies in modern cyber defense”*.

**Intended use:** training and evaluating detectors for account-manipulation behaviour, especially in settings where real user data cannot be shared.

**Not intended:** generation of synthetic behaviour for deception, evasion, or any operational attack against systems you do not own or have written authorisation to test.

The synthetic-data approach is itself a mitigation: because the generated sequences are **synthetic**, the method can be used for defence development **without exposing real user behavioural data**.

---

## 📝 Citation

If you use this work, please cite the paper:

```bibtex
@article{jaiswal2026behavioral,
  title   = {AI-driven account manipulation: behavioral mimicry using transformer-based GANs},
  author  = {Jaiswal, Amit Kumar and Meshcheryakov, Roman V.},
  journal = {Scientific and Technical Journal of Information Technologies, Mechanics and Optics},
  year    = {2026},
  volume  = {26},
  number  = {4},
  pages   = {816--825},
  doi     = {10.17586/2226-1494-2026-26-4-816-825}
}
```

**Related work from the same line of research:**

- Jaiswal, A.K., Meshcheryakov, R.V. (2026). *Evaluating LLM Fragility for MITRE T1098 Account Manipulation Under Multi-Dimensional Perturbations.* Voprosy Kiberbezopasnosti (Cybersecurity Issues), No. 2, 81–90.
- Jaiswal, A.K., Meshcheryakov, R.V. (2026). *Stealthy Poisoning and Obfuscated Prompts: Evaluating Leakage in RAG Systems across Diverse LLMs.* Intelligent Systems and Microsystem Technology, 130–143.

---

## 🧹 Repository Hygiene

The repository is a functional **artefact archive**, but several naming issues will be visible to reviewers. None is fatal; all are a 10-minute fix.

| Issue | Current | Recommended | Why |
|---|---|---|---|
| **No runnable code** | PDFs only | Add a `code/` mirror or a clear pointer in README (done above) | A reviewer who clicks expecting code should not be surprised |
| **Spaces and parentheses in filenames** | `649-1200-1-SM (2).pdf`, `training_loss_curve (7).pdf` | `paper.pdf`, `training_loss_curve.pdf` | Spaces and `(2)` suffixes break URLs and read as uncurated uploads |
| **Duplicate-looking suffixes** | `(2)`, `(7)` on multiple files | Remove suffixes | `(7)` implies six earlier versions were abandoned |
| **Notebook as PDF only** | `...ipynb - Colab.pdf` | Also commit the `.ipynb` source | PDFs are not diffable or executable; the notebook is the real artefact |
| **No `LICENSE`** | — | Add `LICENSE` (research-use or MIT) | Required before anyone can legally reuse the artefact |
| **No `CITATION.cff`** | — | Add `CITATION.cff` | Enables GitHub's “Cite this repository” button and clean DOI linkage |
| **No `requirements.txt`** | — | Add one listing dependencies from the Drive code | Required for any reproducibility claim |

**If you fix three things:** (1) commit the `.ipynb` notebook alongside the PDF, (2) rename files to remove `(2)`/`(7)` suffixes, (3) add a `CITATION.cff`. Those three changes convert this from “uploaded PDFs” to “citable research artefact”.

---

## 📬 Contact

| | |
|---|---|
| **Author** | Amit Kumar Jaiswal |
| **Email** | dzhaisval.a@phystech.edu |
| **ORCID** | [0000-0003-2036-0989](https://orcid.org/0000-0003-2036-0989) |
| **GitHub** | [Jaiswal-Amit-Kumar](https://github.com/Jaiswal-Amit-Kumar) |
| **Paper** | [DOI 10.17586/2226-1494-2026-26-4-816-825](https://doi.org/10.17586/2226-1494-2026-26-4-816-825) |

---
