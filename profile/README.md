<p align="center">
  <a href="https://www.remergentsky.com">
    <img src="https://raw.githubusercontent.com/RemergentSky/.github/main/assets/remergentsky-org-hero.png" alt="Remergent Sky — Craft Model Distillery™" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.remergentsky.com"><img src="https://img.shields.io/badge/Remergent_Sky-Craft_Model_Distillery%E2%84%A2-E05A3A?style=flat-square&labelColor=15100B" alt="Remergent Sky — Craft Model Distillery™" /></a>
  <a href="https://huggingface.co/RemergentSky/Ergotamine-Coder-26B-A3B-GGUF"><img src="https://img.shields.io/badge/Batch_01-Ergotamine--Coder--26B--A3B-7C3AED?style=flat-square&labelColor=15100B" alt="Batch 01: Ergotamine-Coder-26B-A3B" /></a>
  <img src="https://img.shields.io/badge/Uplift-+73.3%25_SWE_vs_Inkling-D97706?style=flat-square&labelColor=15100B" alt="+73.3% SWE Uplift vs Inkling-2-Mini" />
  <a href="https://huggingface.co/RemergentSky"><img src="https://img.shields.io/badge/Hugging_Face-RemergentSky-3B2416?style=flat-square&labelColor=15100B" alt="Hugging Face RemergentSky" /></a>
  <img src="https://img.shields.io/badge/License-Apache_2.0-3B2416?style=flat-square&labelColor=15100B" alt="Apache 2.0" />
</p>

<p align="center">
  <a href="https://www.remergentsky.com"><strong>remergentsky.com</strong></a> &middot;
  <a href="https://huggingface.co/RemergentSky/Ergotamine-Coder-26B-A3B-GGUF"><strong>Hugging Face Weights</strong></a> &middot;
  <a href="https://github.com/RemergentSky/ergotamine"><strong>ergotamine Pipeline</strong></a> &middot;
  <a href="https://github.com/RemergentSky/ergotamine/blob/master/docs/RESEARCH_LAB_NOTEBOOK.md"><strong>Research Lab Notebook</strong></a> &middot;
  <a href="https://github.com/RemergentSky/ergotamine/blob/master/docs/MACBOOK_SPLASH_SETUP.md"><strong>MacBook Splash Setup</strong></a>
</p>

---

### Remergent Sky — Craft Model Distillery™

We distill **frontier coding intelligence** into **small-batch, execution-verified open-weights models** engineered for **Apple Silicon unified memory**.

No synthetic benchmark fluff, no hidden evaluation splits — every release ships with **frozen held-out Docker verifiers**, **paired McNemar significance tests**, **exact `tok/s` and memory envelopes**, and **full reproducible training recipes**.

---

### Batch 01 — Flagship Release

| Model | Base Architecture | Headline Uplift vs. Base | Apple Silicon Footprint | License |
| :--- | :--- | :--- | :--- | :---: |
| [**`Ergotamine-Coder-26B-A3B`**](https://github.com/RemergentSky/ergotamine) ([HF Weights](https://huggingface.co/RemergentSky/Ergotamine-Coder-26B-A3B-GGUF)) | `Inkling-2-Mini` (`26.4B / 3.4B` looped MoE) | **`+73.3%`** single-pass SWE (`34.7%` vs `20.0%`, `p = 0.0074`) · **`62.7%`** agentic SWE (**`4.0×` Hard**, `p = 0.0169`) · **`0/72`** hard safety violations · **`100%`** D1 | `25.91 GiB` `Q8_0` GGUF via **Splash** · **`~146 tok/s`** (`M5 Pro 64 GB`) · `Q6_K` & `Q4_K_M` included | Apache 2.0 |

---

### Distillery Principles

1. **Execution-verified data & evals:** Every coding trajectory and benchmark pass is verified inside deterministic sandbox containers across **Python, Rust, and Swift**.
2. **Surgical distillation:** Preserve native reasoning structure (`<|content_thinking|>`), balance domain token budgets, use looped-transformer zone-LR scaling, and align with minimal-edit on-policy DPO.
3. **Local-first economics:** Built to run at `$0.00/token` on developer Macs — `Ergotamine-Coder-26B-A3B` was distilled end-to-end for **`$171.55`** in total cloud compute.
4. **Radical reproducibility:** Open weights, open verifiers, open configs, and full empirical lab notebooks (including negative results).

<p align="center">
  <sub><strong>Remergent Sky — Craft Model Distillery™</strong> &middot; <a href="https://www.remergentsky.com">remergentsky.com</a></sub>
</p>
