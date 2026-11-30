# Wanting What Is Needed: Degeneracy and Mechanistic Underdetermination in Homeostatic and Allostatic Motivation

Official simulation, analysis, and manuscript repository accompanying:

> **Wanting what is needed: degeneracy and mechanistic underdetermination in homeostatic and allostatic motivation**  
> Aslan Satary Dizaji
> *Turan-Cybernetics, NeuroAILab, AutocurriculaLab, LangTechAI, Tehran 1991733163, Iran*  
> Contact: `aslansatary@gmail.com`

---

## Overview

In biological organisms, motivation does not originate from an externally defined scalar reward function; it emerges from the requirement to maintain essential physiological variables inside a bounded viability zone $\mathcal{V} = (0, 1]^2$. Grounding artificial agents in this same pure-viability constraint exposes a foundational inverse problem for adaptive cybernetics: **when viable behaviour evolves rather than being hand-engineered, how can we tell which internal control mechanism an agent actually acquired?**

We investigate this question by evolving small, exhaustively analysable deterministic logic-gate networks (**Markov brains**) on a circular two-resource foraging environment (`HomeoTrack`) under a $2 \times 2$ factorial design crossing:
1. **Regulatory demand:** Stationary homeostatic foraging (**H**) vs. cued periodic closure of one resource requiring anticipatory allostatic overfilling (**A**).
2. **Interoceptive access:** Direct internal deficit sensors present (**I**) vs. experimentally clamped off (**N**).

Across **120 independent evolutionary runs** (30 per condition; 500 generations; population size 80), **84 champions** achieved full viability (surviving all 3 evaluation lives with fitness $f > 0.90$), yielding **900 within-condition pairs** analysed across five complementary levels:
1. **Behaviour & Ultrastability:** Alignment- and chirality-invariant sequence distances (Hamming, Myers bit-parallel Levenshtein, physiological trajectory distance), anticipatory overfilling, and out-of-distribution perturbation assays of Ashby's ultrastability.
2. **Effective Connectome Structure:** Pruned directed wiring inferred directly from each agent's conditioned transition probability matrix (TPM), including largest strongly connected component ($\mathrm{LSCC}$) size.
3. **Endogenous Autonomy ($A_k^S$):** Sensor-conditioned autonomy across sensory history lengths $k \in \{1, \dots, 14\}$ following Bertschinger et al. (2008) and Albantakis (2021).
4. **Exact Actual Causation & Motivational Modulation ($\mathrm{MMI}$):** Full interventional actual-causation accounts following Albantakis et al. (2019), Shapley credit assignment across motor subsets, row-normalised and shared-row $L_1$ causal-profile distances, need-conditioned causal profiles, and the **Motivational Modulation Index ($\mathrm{MMI}$)**—validated link by link against **PyPhi 1.2.0** ($\max \lvert \Delta \rvert = 0.000$).
5. **Out-of-Distribution Perturbations:** Unannounced physiological shock ($\Delta x_1 = -0.30$), spatial displacement ($+7$ cells), and sustained $+80\%$ metabolic depletion challenge.

---

## Experimental Design (`HomeoTrack`)

Agents forage on a deterministic 24-cell circular track containing **Patch A** (cells $0, 1, 2$; replenishes $x_1$) and **Patch B** (cells $12, 13, 14$; replenishes $x_2$). Both variables start at the setpoint $x^* = 0.75$, deplete at $\delta = 0.012$ per step, and replenish by $+0.075$ per ingestive step on an open patch. Evolutionary fitness depends exclusively on cumulative viability over $N_{\mathrm{lives}} = 3$ lives of $T = 180$ steps initialised at cells $(6, 18, 1)$—with no external reward signal supplied to either evolution or the controller.

| Condition | Regulatory Demand | Interoception | Active Sensors | Clamped ($= 0$) | Viable Agents ($f > 0.90$) | Within-Condition Pairs |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **H-I** | Stationary (Patch A always open) | Present ($x_i < 0.70$) | $S_1, S_2, S_3, S_4$ | $S_5$ | $29 / 30$ ($96.7\%$) | $406$ |
| **H-N** | Stationary (Patch A always open) | Absent (open-loop) | $S_1, S_2$ | $S_3, S_4, S_5$ | $17 / 30$ ($56.7\%$) | $136$ |
| **A-I** | Allostatic ($26$-step Patch A closure, $10$-step cue) | Present ($x_i < 0.70$) | $S_1, S_2, S_3, S_4, S_5$ | None | $23 / 30$ ($76.7\%$) | $253$ |
| **A-N** | Allostatic ($26$-step Patch A closure, $10$-step cue) | Absent (open-loop) | $S_1, S_2, S_5$ | $S_3, S_4$ | $15 / 30$ ($50.0\%$) | $105$ |
| **Total** | | | | | **$84 / 120$ ($70.0\%$)** | **$900$** |

---

## Main Findings

### 1. Equivalent Undisturbed Viability via Opposite Internal Mechanisms
* **In-distribution viability:** Open-loop (**N**) agents preserve undisturbed viability nearly as effectively as interoceptive (**I**) agents ($f = 0.956$ vs. $0.962$, $\Delta f = +0.006$, $95\%$ CI $[-0.002, +0.014]$, $p = 0.044$), though interoception substantially boosts evolutionary evolvability ($86.7\%$ vs. $53.3\%$).
* **Allostatic anticipation:** Agents in **A** conditions spontaneously evolve anticipatory overfilling above $x^* = 0.75$ during the 10-step cue window ($\mathcal{A} = +0.096 \pm 0.089$, one-sided Wilcoxon $p = 1.57 \times 10^{-8}$), with cue sensor $S_5$ acquiring causal motor power exclusively in **A** ($\alpha_c(S_5 \prec \mathcal{M}) = 0.150$ vs. $0.000$, $p = 5.73 \times 10^{-7}$).
* **Endogenous autonomy ($A_k^S$):** Deprived of interoception, **N** agents rely on internal oscillatory timing loops with roughly twice the short-horizon endogenous autonomy ($A_1^S = 1.814$ vs. $0.912$ bits, $r_{\mathrm{rb}} = -0.83$, $p = 2.27 \times 10^{-10}$; $A_{14}^S = 0.080$ vs. $0.018$ bits, $p = 2.75 \times 10^{-4}$) and larger recurrent loops ($\mathrm{LSCC} = 2.88$ in **H-N**, $2.53$ in **A-N** vs. $1.62$ in **H-I**, $1.74$ in **A-I**).
* **Motivational causal modulation ($\mathrm{MMI}$):** Interoceptive agents reconfigure motor causation between satiety and deficit more than twice as strongly as open-loop agents ($\mathrm{MMI} = 0.065$ vs. $0.028$, $p = 3.58 \times 10^{-4}$; active-unit $\mathrm{MMI}_{\mathrm{active}} = 0.069$ vs. $0.038$, $p = 7.45 \times 10^{-3}$).

### 2. Only Need-Gated Agents Exhibit Ashby's Ultrastability
* Under an unannounced sustained **$+80\%$ increase in metabolic depletion rate** on $x_1$ from $t = 60$, interoceptive agents survive **$47.4\%$** of challenged lives ($58.6\%$ **H-I**, $33.3\%$ **A-I**) compared with only **$3.1\%$** for open-loop agents ($5.9\%$ **H-N**, $0.0\%$ **A-N**; $r_{\mathrm{rb}} = +0.56$, $p = 8.04 \times 10^{-7}$).
* By contrast, mild one-off perturbations (single physiological shock $\Delta x_1 = -0.30$ or $+7$-cell spatial shift) do not separate the groups ($p = 0.238$ and $p = 0.666$), confirming that only a parametric metabolic shift demanding dwell-ratio reorganisation cleanly assays ultrastability.

### 3. Universal Degeneracy and Behaviour–Mechanism Underdetermination
* **Universal structural & causal uniqueness:** All $84/84$ viable agents possess distinct effective connectome signatures, and $0/900$ within-condition pairs share an identical causal profile ($L_1^{\mathrm{raw}} = 0$).
* **Genuine allostatic degeneracy expansion:** Even after controlling for active-sensor state-space dimensionality via row-normalised causal-profile distance $L_1^{\mathrm{row}} \in [0, 6]$, allostatic agents diverge significantly more per transition type than stationary agents ($2.168$ vs. $1.652$, $p = 1.04 \times 10^{-27}$; shared-row $L_1^{\mathrm{shared}} = 2.305$ vs. $1.705$, $p = 1.22 \times 10^{-26}$).
* **Behaviour strongly underdetermines mechanism:** Even under the strongest alignment- and chirality-invariant behavioural edit distance ($d_{\mathrm{Lev}}^{\mathrm{chir}}$), behavioural similarity explains less than **$16\%$** of mechanistic variance ($r = +0.398$, $\rho = +0.400$, $R^2 = 0.158$) overall—and virtually none among open-loop controllers ($r = +0.071$ in **H-N**, $r = +0.019$ in **A-N**). Physiological trajectory distance ($d_{\mathrm{phys}}$) correlates with $L_1^{\mathrm{row}}$ at only $r = +0.081$ ($p = 0.015$).

| Condition | $d_{\mathrm{Ham}}$ | $d_{\mathrm{Ham}}^{\mathrm{chir}}$ | $d_{\mathrm{Lev}}^{\mathrm{chir}}$ | $d_{\mathrm{phys}}$ | Distinct Connectomes | $L_1^{\mathrm{raw}}$ | $L_1^{\mathrm{row}} \in [0,6]$ | $L_1^{\mathrm{shared}}$ | Jaccard |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **H-I** ($n=29$) | $0.656$ | $0.459$ | $0.250$ | $0.260$ | $29/29$ | $44.0 \pm 18.5$ | $1.65 \pm 0.62$ | $1.73$ | $0.466$ |
| **H-N** ($n=17$) | $0.607$ | $0.482$ | $0.283$ | $0.300$ | $17/17$ | $12.2 \pm 5.7$ | $1.65 \pm 0.64$ | $1.62$ | $0.679$ |
| **A-I** ($n=23$) | $0.665$ | $0.513$ | $0.350$ | $0.298$ | $23/23$ | $85.4 \pm 26.9$ | $2.26 \pm 0.63$ | $2.52$ | $0.362$ |
| **A-N** ($n=15$) | $0.643$ | $0.483$ | $0.323$ | $0.319$ | $15/15$ | $28.9 \pm 11.2$ | $1.94 \pm 0.61$ | $1.80$ | $0.484$ |

---

## Validation Against PyPhi 1.2.0

The self-contained actual-causation engine was validated link by link against **PyPhi 1.2.0** (`pyphi.actual.Transition.find_mip` and `find_causal_link` at `config.PRECISION = 6`):
* **8 random Markov brains** ($2$ per condition, $3$ transitions each, $3$ non-empty motor subsets): **$2{,}538 / 2{,}538$** individual links and **$72 / 72$** maximal causal links matched identically ($\max \lvert \Delta \rvert = 0.000$).
* **Top 12 evolved champions** ($3$ per condition, $3$ transitions each): **$6{,}405 / 6{,}405$** individual cause/effect links ($1{,}320$ in **H-I**, $1{,}224$ in **H-N**, $2{,}589$ in **A-I**, $1{,}272$ in **A-N**) and **$108 / 108$** maximal causal links matched identically ($\max \lvert \Delta \rvert = 0.000$).

---

## Repository Structure

```text
Homeostasis-Allostasis-Degeneracy/
├── Homeostasis_Allostasis_Degeneracy_v2_2.ipynb   # Complete self-contained simulation, analysis, & plotting notebook
├── outputs_v2/                                    # Generated vector figures, checkpoints, and summary tables
│   ├── fig1_schematic.pdf                         # Fig. 1: HomeoTrack task & 11-node Markov brain schematic
│   ├── fig2_evolution_allostasis.pdf              # Fig. 2: Fitness trajectories & population-averaged anticipation
│   ├── fig3_mechanisms.pdf                        # Fig. 3: Autonomy A_k^S, MMI, metabolic survival, L1^row
│   ├── fig4_causal_decoupling.pdf                 # Fig. 4: Need-conditioned profile, A-I heatmap, decoupling scatter
│   └── evolved_records_paper_v2_n30_g500.pkl      # Saved checkpoint of all 120 evolved genomes & metrics
├── manuscript/                                    # LaTeX manuscript sources
│   ├── manuscript.tex                             # Self-contained XeLaTeX/LuaLaTeX/pdfLaTeX version
│   ├── sn-article.tex                             # Springer Nature (sn-jnl) submission version
│   └── sn-bibliography.bib                        # BibTeX references
└── README.md
```

---

## Reproduction Instructions

### Requirements
The full simulation, statistical analysis, and figure-generation pipeline relies solely on standard scientific Python packages:
* Python $\ge 3.10$
* `numpy`, `scipy`, `pandas`, `matplotlib`, `networkx`
* *(Optional, validation cell only)* `pyphi==1.2.0`

Install core dependencies:
```bash
pip install numpy scipy pandas matplotlib networkx jupyter
```

### Running the Notebook
1. Launch Jupyter:
   ```bash
   jupyter notebook Homeostasis_Allostasis_Degeneracy_v2_2.ipynb
   ```
2. **Fast reproduction from checkpoint:** If `outputs_v2/evolved_records_paper_v2_n30_g500.pkl` is present, the analysis and plotting cells load the 120 evolved genomes directly and regenerate all tables, statistics, and publication PDFs (`fig1`–`fig4`) in seconds.
3. **Full de novo evolution:** Run all cells from scratch (or delete/rename the checkpoint file) to re-evolve all 120 runs across the 4 conditions using the fixed deterministic seeds recorded in the notebook.

### Compiling the Manuscript
* **Standalone compilation** (works with `xelatex`, `lualatex`, or `pdflatex` without external `.cls` or `.bib` files; automatically embeds PDFs from `./` or `outputs_v2/`):
  ```bash
  xelatex manuscript.tex
  xelatex manuscript.tex
  ```
* **Springer Nature (`sn-jnl`) compilation:** Place `sn-article.tex`, `sn-bibliography.bib`, `sn-jnl.cls`, `sn-basic.bst`, and the `outputs_v2/` figures together and run:
  ```bash
  pdflatex sn-article
  bibtex sn-article
  pdflatex sn-article
  pdflatex sn-article
  ```

---

## Citation

If you use this code, dataset, or analytical framework in your work, please cite:

```bibtex
@article{SataryDizaji2026Wanting,
  author  = {Satary Dizaji, Aslan},
  title   = {Wanting what is needed: degeneracy and mechanistic underdetermination in homeostatic and allostatic motivation},
  journal = {Biological Cybernetics},
  year    = {2026},
  note    = {Submitted manuscript; code and data available at https://github.com/aslansd/Homeostasis-Allostasis-Degeneracy}
}
```

---

## License

This repository is released under the MIT License unless otherwise noted. See `LICENSE` for details.