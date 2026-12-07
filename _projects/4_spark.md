---
layout: page
title: SPARK
description: Small-Parameter Audio Reasoning and Knowledge model — a compact audio language model built on the JASPER encoder and a SmolLM2 decoder.
img:
importance: 4
category: work
---

[SPARK](https://github.com/ameen-cet/spark) (Small-Parameter Audio Reasoning and Knowledge Model) is a compact audio language model that answers questions about sound, music and speech, and transcribes speech. The paper is currently under review.

**Architecture**

SPARK connects a frozen [JASPER](https://github.com/ameen-cet/jasper) speech–audio encoder (97.3M parameters) to a **SmolLM2-360M** language-model decoder through a small projector: four consecutive encoder frames are concatenated and passed through a two-layer MLP. Learnable weights mix the 12 JASPER layers, so the decoder sees a blend of low-level acoustic and high-level semantic features.

**Training**

The released checkpoints cover two recipes:

- **Single-stage** — alignment, transcription and reasoning trained together.
- **Two-stage (S1-deep)** — stage 1 trains transcription on 7.03M examples; stage 2 adds audio understanding and reasoning while replaying 25% transcription data to keep speech-recognition ability.

**Results**

| Model            | MMAU test-mini | MMAR  | MMSU  | LibriSpeech test-clean WER | LJSpeech WER |
| ---------------- | -------------- | ----- | ----- | -------------------------- | ------------ |
| Single-stage     | 59.20          | 32.60 | 41.18 | –                          | –            |
| S1-deep, stage 1 | –              | –     | –     | 2.45                       | 2.33         |
| S1-deep, stage 2 | 59.00          | 34.30 | 41.72 | 2.94                       | 2.37         |

Accuracy in % on the MMAU, MMAR and MMSU audio-reasoning benchmarks (greedy decoding, official scorers); word error rate in % for speech recognition (lower is better). With only about 460M parameters in total, SPARK both reasons about audio and transcribes speech at a low word error rate.

The repository currently provides model code, checkpoints, inference and evaluation scripts, and full evaluation logs; the training code and the SPARK-AQA training data will be released after the paper is accepted.

Code: [github.com/ameen-cet/spark](https://github.com/ameen-cet/spark)

Checkpoints: [SPARK model weights, with the frozen JASPER backbone they use (OneDrive)](https://indianinstituteofscience-my.sharepoint.com/:f:/g/personal/ameenudeenp_iisc_ac_in/IgBfUGJAghkPRZkYTeLLC2yLARJEn9jAF5c2mdodnD1xjY0?e=sJtxPo)
