---
layout: page
title: JASPER
description: Joint Audio and Speech Pre-trained Encoder Representations — one self-supervised waveform encoder for speech, sound and music (IEEE SLT 2026).
img: assets/img/projects/jasper-architecture.png
importance: 3
category: work
---

[JASPER](https://github.com/ameen-cet/jasper) (Joint Audio and Speech Pre-trained Encoder Representations) is a single self-supervised encoder for speech, sound and music that runs on the raw waveform. It was accepted at the **IEEE Spoken Language Technology Workshop (SLT) 2026** ([arXiv:2609.27260](https://arxiv.org/abs/2609.27260)).

Self-supervised learning for audio has grown along two separate tracks. Speech models such as wav2vec 2.0 and HuBERT predict targets in the time domain and are strong on content and speaker tasks, while audio models such as SSAST, BEATs and ATST learn time–frequency patterns from spectrogram patches and are strong on sound events and music. Each transfers poorly to the other domain. JASPER closes this gap inside one waveform encoder.

<div class="row justify-content-sm-center">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/jasper-architecture.png" title="JASPER architecture" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  JASPER architecture: HuBERT-style temporal targets plus a spectral prediction objective on time-aligned log-Mel patches.
</div>

**Key ideas**

- **Unified objective.** JASPER keeps HuBERT-style masked prediction of temporal units (K-means labels for every 20 ms frame) and adds a **spectral prediction objective**: from the same masked waveform latents, the encoder also predicts discrete units of time-aligned 16 × 16 log-Mel spectrogram patches. The total loss is _L_ = λ _L_<sub>t</sub> + (1 − λ) _L_<sub>s</sub>, with a strong spectral weight (λ = 0.01) working best.
- **Long-context masking.** Whole 160 ms segments of the waveform latents are masked, so the encoder must infer the missing content from broad context.
- **Waveform-only inference.** The spectrogram is used only to build training targets; at inference JASPER takes the waveform alone.
- **Model.** A convolutional feature extractor followed by a 12-layer Transformer (768-d, 12 heads), 94.4M parameters, pre-trained on 200 h and 2000 h regimes that are half LibriSpeech and half AudioSet.

**Results (frozen encoder)**

- With the same data and training steps, JASPER outperforms both HuBERT and SSAST+MLM on most speech, sound and music tasks — e.g. at 2000 h, 88.1% on ESC-50, 92.0% on GTZAN and 91.2% on VoxCeleb1.
- Against released public encoders (HuBERT, SSAST, BEATs, EnCodecMAE, USAD, ATST, ULTRAS), JASPER has the best average accuracy (81.7%) across seven speech, sound and music tasks while using only 2k hours of pre-training data.
- It matches the official HuBERT on phoneme recognition (11.9% PER on TIMIT), achieves the best MLP score (0.702) on the X-ARES benchmark, and the best average (0.66) on the XARES-LLM audio-LLM classification track.

**Authors:** Geeth George\*, Ameenudeen P E\*, Hrishikesh H Pillai, Sriram Ganapathy — LEAP Laboratory, Department of Electrical Engineering, Indian Institute of Science, Bangalore (\*equal contribution).

Code: [github.com/ameen-cet/jasper](https://github.com/ameen-cet/jasper)

Checkpoints: [JASPER and SPARK model weights (OneDrive)](https://indianinstituteofscience-my.sharepoint.com/:f:/g/personal/ameenudeenp_iisc_ac_in/IgBfUGJAghkPRZkYTeLLC2yLARJEn9jAF5c2mdodnD1xjY0?e=sJtxPo)
