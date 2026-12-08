# Quarantine, Prune, and Heal
### Mortal Self-Healing Analog Reasoning Across Scale via Bioelectricity-Inspired Energy Networks

[![Project Page](https://img.shields.io/badge/Project-Website-0284c7)](https://aashtonnz.github.io/quarantine-prune-heal/)
[![Preprint PDF](https://img.shields.io/badge/Preprint-PDF-0f172a)](paper/quarantine_prune_heal.pdf)
[![Hardware Sim](https://img.shields.io/badge/IBM-aihwkit%20PCM-0d9488)](https://github.com/IBM/aihwkit)
[![Backprop](https://img.shields.io/badge/Backpropagation-Zero%20(Local%20EqProp)-7c3aed)]()

Official code, verified results, and preprint for **"Quarantine, Prune, and Heal: Mortal Self-Healing Analog Reasoning Across Scale via Bioelectricity-Inspired Energy Networks"** (December 2026).

![Master 3x3 Figure](paper/quarantine_and_heal_3x3_master.png)

---

## Overview

Analog In-Memory Computing (AIMC) using Phase-Change Memory (PCM) promises order-of-magnitude energy reductions, yet physical crossbars suffer from programming mismatch, power-law temporal drift ($G(t) \propto t^{-\nu_i}$), 4-bit ADC/DAC quantization, and permanent stuck-at faults.

Inspired by **developmental bioelectricity** (somatic resting-voltage attractors, gap-junctional quarantine of oncogenic faults, synaptic pruning, and multi-bouton redundancy), we propose a **Quarantine, Prune, and Heal** hardware–algorithm co-design trained and healed **100% locally via nonlinear stochastic Equilibrium Propagation (zero backpropagation)**.

All primary benchmarks were verified on an **NVIDIA L4 GPU** using IBM’s official **`aihwkit` `PCMLikeNoiseModel(g_max=25.0)`** calibrated on 1,000,000 PCM devices.

---

## Key Verified Results

### 1. 4×4 Unseen Sudoku (88 Held-Out Boards, 3 Seeds × 10 PCM Chips = 30 Runs/Cell)
Our `4,656`-parameter zero-backprop **Wake–Sleep `LAF`** vs. a **`16.1×` larger** (`74,829` total params) 3-Layer Cross-Entropy **HWA-Transformer + All-Layer Rank-8 Digital AdamW `AHWA-LoRA`**:

| Official IBM PCM Condition | HWA-TF Zero (58k) | HWA-TF + LoRA (75k, BP) | LAF Zero (4.6k) | **LAF + Pulse Heal (4.6k, 0 BP)** |
| :--- | :---: | :---: | :---: | :---: |
| 1-Month, 15% Faults (No Fuses) | `0.0 ± 0.0%` | `0.01 ± 0.02%` | `5.4 ± 0.8%` | **`27.0 ± 2.0%`** |
| 1-Month, 15% Faults (**Fuses ON**) | `23.5 ± 2.4%` | `56.5 ± 2.7%` | `59.1 ± 2.2%` | **`76.7 ± 1.8%`** |
| 1-Month, **30% Dead Silicon** (Fuses ON) | `2.6 ± 1.8%` | `51.6 ± 4.3%` | `28.5 ± 3.5%` | **`68.3 ± 3.7%`** |
| **1 Full Year** Drift, 15% Faults (Fuses ON) | `23.2 ± 4.2%` | `55.6 ± 3.6%` | `57.7 ± 4.0%` | **`77.1 ± 1.4%`** |
| Energy per Valid Board (nJ) | — | `103.0 nJ` | — | **`9.1 nJ` (Kirchhoff) / `10.4 nJ` (ADC)** |

### 2. Real 9×9 Unseen Sudoku (`729` Physical Nodes, 0 Hardcoded Rules, 0 Backprop)
* **Scaling Law 1 (L1 Inhibitory Synaptic Pruning):** Automatically discovers **exact `7,290 / 7,290` (`100%`)** 9×9 row/col/box peer rules from raw boards—lifting digital 45-clue valid boards from `6.0%` → **`98.5%`** (`100.0%` at 50 clues, `64.0%` at 35 clues, `30.5%` at diabolical 28 clues).
* **Scaling Law 2 ($K=4$ Multi-Bouton Redundancy):** Using only **`29,160` active memristors** (`4.7×` smaller than a `137k` 9×9 HWA-Transformer), sustains **`93.3% ± 1.3%`** valid 9×9 boards at 1-Month / 15% faults and **`90.3% ± 0.5%`** at **30% permanent dead silicon** (`+20.6` pts pure 1-pass local pulse healing lift; `75.0 nJ` / valid board).

### 3. Fashion-MNIST Vision (10,000 Test Images, Exact `234,762`-Weight Parity)
* **Quarantine Fuses Universal:** Rescues both zero-shot models from `12.1–19.4%` → `68.1–76.6%`.
* **Extreme Fault Survival:** At **40% dead silicon**, pure on-chip local EqProp pulse healing beats frozen analog HWA-MLP by **`+12.2` pts** (`72.0% ± 1.2%` vs. `59.8% ± 6.2%`).
* **Honest Domain Boundary:** External FP32 Digital LoRA (`83.0%`) beats 4-bit quantized EqProp (`72.0%`) on low-rank vision because an 8D digital bypass can classify 10-class vision around the analog chip and 4-bit ADC rounding (step `0.857`) truncates small EqProp nudges (`β = 0.20`)—motivating pre-ADC analog difference sensing in future vision crossbars.

---

## Repository Structure

```text
quarantine-prune-heal/
├── index.html                           # GitHub Pages project website
├── README.md
├── paper/
│   ├── quarantine_prune_heal.pdf        # Compiled 6-page preprint
│   ├── main.tex                         # LaTeX source
│   ├── refs.bib                         # BibTeX references
│   ├── quarantine_and_heal_3x3_master.pdf
│   └── quarantine_and_heal_3x3_master.png
└── experiments/
    ├── 01_sudoku4x4_pcm.py              # 4x4 Unseen Sudoku (IBM aihwkit PCM)
    ├── 02_sudoku9x9_pruned_pcm.py       # 9x9 Unseen Sudoku (L1 Pruning + K=4 PCM)
    ├── 03_fmnist_eqprop_pcm.py          # Fashion-MNIST Vision (EqProp vs HWA-MLP + LoRA)
    └── make_master_figure.py            # Reproduces Figure 1 (3x3 PDF + 300-DPI PNG)
```

---

## Reproducing the Experiments

All scripts are self-contained and tested on a single GPU (Google Colab Pro NVIDIA L4, PyTorch 2.14.1, official IBM `aihwkit`):

```bash
pip install aihwkit torch torchvision matplotlib scipy

python experiments/01_sudoku4x4_pcm.py
python experiments/02_sudoku9x9_pruned_pcm.py
python experiments/03_fmnist_eqprop_pcm.py
python experiments/make_master_figure.py
```

---

## Citation

```bibtex
@misc{slowjazzf4n2026quarantine,
  title  = {Quarantine, Prune, and Heal: Mortal Self-Healing Analog Reasoning Across Scale via Bioelectricity-Inspired Energy Networks},
  author = {@slowjazzf4n},
  year   = {2026},
  month  = {December},
  note   = {Independent Research Preprint}
}
```
