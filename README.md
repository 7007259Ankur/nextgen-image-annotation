# NextGen Image Annotation

> Modern implementation inspired by
> "Recurrent Image Annotation with Explicit Inter-label Dependencies"
> (ECCV 2020)

This repository revisits automatic image annotation using modern Vision-Language Models.

Instead of predicting isolated tags, the system predicts:

✅ Multi-label annotations

✅ Scene graphs

✅ Natural language captions

✅ Explainable predictions

✅ Confidence calibration

---

## Motivation

The original paper demonstrated that explicitly modeling label dependencies significantly improves image annotation.

Since then, Vision Transformers and foundation models have dramatically changed computer vision.

This project investigates:

> How would explicit label dependency modeling perform when combined with CLIP, DINOv2, GroundingDINO, and modern LLMs?

---

## Features

- CLIP visual encoder
- Transformer-based label dependency modeling
- Scene graph generation
- Explainable predictions
- Caption generation
- Interactive Gradio demo

---

## Pipeline

Image

↓

Vision Encoder

↓

Object Detection

↓

Relationship Graph

↓

Label Dependency Transformer

↓

Tags + Scene Graph + Caption

---

## Results

| Model | mAP |
|--------|------|
| CNN + LSTM (ECCV 2020) | Baseline |
| CLIP + Transformer | +X% |
| DINOv2 + Transformer | +Y% |

---

## Future Work

- Multilingual annotation
- Video annotation
- 3D scene understanding
- Open-vocabulary tagging

---

## Acknowledgement

This project is inspired by the work of Ayushi Dutta et al.

If you use this repository, please cite the original ECCV 2020 paper.
