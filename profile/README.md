<p align="center">
  <a href="https://remergentsky.com">
    <img src="https://raw.githubusercontent.com/RemergentSky/.github/main/assets/remergentsky-org-hero.png" alt="Remergent Sky — Craft Model Distillery™" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://remergentsky.com"><img src="https://img.shields.io/badge/Remergent_Sky-Craft_Model_Distillery%E2%84%A2-E05A3A?style=flat-square&labelColor=120B07" alt="Remergent Sky — Craft Model Distillery™" /></a>
  <a href="https://huggingface.co/RemergentSky/Ergotamine-Coder-26B-A3B-GGUF"><img src="https://img.shields.io/badge/Batch_01-Ergotamine--Coder--26B--A3B-7C3AED?style=flat-square&labelColor=120B07" alt="Batch 01: Ergotamine-Coder-26B-A3B" /></a>
  <img src="https://img.shields.io/badge/Immutable_SWE-+66.7%25_vs_Inkling-D97706?style=flat-square&labelColor=120B07" alt="+66.7% Immutable SWE Uplift vs Inkling-2-Mini" />
  <img src="https://img.shields.io/badge/Frontier_Offload-3.6x_Lower_Spend-7C3AED?style=flat-square&labelColor=120B07" alt="3.6x Lower Frontier API Spend" />
  <a href="https://huggingface.co/RemergentSky"><img src="https://img.shields.io/badge/Hugging_Face-RemergentSky-3B2416?style=flat-square&labelColor=120B07" alt="Hugging Face RemergentSky" /></a>
  <img src="https://img.shields.io/badge/License-Apache_2.0-3B2416?style=flat-square&labelColor=120B07" alt="Apache 2.0" />
</p>

<p align="center">
  <a href="https://remergentsky.com"><strong>remergentsky.com</strong></a> &middot;
  <a href="https://huggingface.co/RemergentSky/Ergotamine-Coder-26B-A3B-GGUF"><strong>Hugging Face Weights</strong></a> &middot;
  <a href="https://github.com/RemergentSky/ergotamine"><strong>Ergotamine Pipeline</strong></a> &middot;
  <a href="https://github.com/RemergentSky/ergotamine/blob/master/docs/MODEL_CARD.md"><strong>Model Card</strong></a> &middot;
  <a href="https://github.com/RemergentSky/ergotamine/blob/master/docs/MACBOOK_SPLASH_SETUP.md"><strong>MacBook Splash Setup</strong></a> &middot;
  <a href="https://x.com/RemergentSky"><strong>@RemergentSky</strong></a>
</p>

---

### Remergent Sky — Craft Model Distillery™

We distill **frontier coding intelligence** into **small-batch, execution-verified open-weight models** engineered for **Apple Silicon unified memory**.

No synthetic benchmark fluff, no hidden evaluation splits — every release is graded strictly against **immutable regression tests** (`test.patch` stripped) inside offline containers, with **paired McNemar significance tests**, **exact Apple Silicon `tok/s` and memory envelopes**, and **open weights**.

> *"For you, it's free — if your pony can handle it."*

---

### Batch 01 — Flagship Release

| Model | Base Architecture | Audited Uplift & Proof | Apple Silicon Footprint | License |
| :--- | :--- | :--- | :--- | :---: |
| [**`Ergotamine-Coder-26B-A3B`**](https://github.com/RemergentSky/ergotamine) ([HF Weights](https://huggingface.co/RemergentSky/Ergotamine-Coder-26B-A3B-GGUF)) | `Inkling-2-Mini` (`26.4B / 3.4B` active looped MoE) | **`+66.7%`** immutable SWE (`33.3%` vs `20.0%`, `25/75`, `p = 0.0129`) · **`41.7%`** of 1.1T teacher gap closed · **`3.6×` lower** paired frontier API spend (`100% @ $4.08` vs `$14.66`) · **`0/72`** hard safety violations · **`9/54`** (`16.7%`) zero-overlap `SWE-bench_Verified` across 7 unseen repos · **`100%`** D1 | `25.91 GiB` `Q8_0` GGUF via **Splash** · **`146.2 tok/s`** (`M5 Pro 64 GB`, `0.14–0.78 GB` RSS, `$0/token`) · `Q6_K` & `Q4_K_M` included | Apache 2.0 |

---

### Distillery Principles

1. **Immutable execution verification:** Every coding trajectory and benchmark pass is verified inside network-disabled containers across **Python, Rust, and Swift** with regression tests stripped before grading.
2. **Surgical distillation:** Gap-targeted SFT with looped-transformer zone-LR scaling plus minimal-edit on-policy DPO (`5.31%` Frobenius drift) that preserves native reasoning (`<|content_thinking|>`) and holds `0/72` hard safety violations.
3. **Zero-meter local economics:** Built to run 100% offline at `$0.00/token` on developer Macs — standalone or paired as a local subagent that cuts frontier API bills by up to `3.6×` (`12.28M` local input tokens offloaded with `0` errors).
4. **Honest science & reproducibility:** Open weights, open verifiers, open configs, and candid reporting of immutable-test audits and async latency trade-offs.

---

<p align="center">
  <sub>&copy; 2026 Remergent Sky LLC &middot; Remergent Sky and CRAFT MODEL DISTILLERY™ are trademarks of Remergent Sky LLC. &middot; <a href="https://remergentsky.com">remergentsky.com</a><br />
  Apple Silicon is a trademark of Apple Inc. Base model Inkling-2-Mini (Apache 2.0) by Thinking Machines. Apache 2.0 weights do not grant trademark rights.</sub>
</p>
