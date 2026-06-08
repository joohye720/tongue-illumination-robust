# Illumination-Robust Tongue Diagnosis

## Overview
Illumination and Pose Robust Tongue Diagnosis via Supervised Contrastive Learning

**Goal:** Outperform SignNet (Chen et al., AAAI 2025) on TongueDx dataset by explicitly addressing illumination variance through Retinex decomposition and Supervised Contrastive Learning.

## Key Contributions
- Retinex-based illumination decomposition
- Supervised Contrastive Learning for illumination-invariant representations
- Pose augmentation (pitch, scale) beyond SignNet's roll-only correction
- Lightweight single-pipeline (EfficientNet-B3) vs SignNet's 3-stage pipeline

## Target Performance (vs SignNet)
| Attribute  | SignNet F1 | Our Target |
|------------|-----------|------------|
| Pale       | 46.00     | 52+        |
| Ecchymosis | 38.02     | 44+        |
| Avg F1     | 72.87     | 75+        |
| Jaccard    | 75.83     | 77+        |

## Dataset
TongueDx (Chen et al., AAAI 2025) — CC-BY-NC-SA 4.0
- 5,109 images / 4,650 subjects
- 8 tongue attributes
- 5-fold cross validation

## Citation
- Chen et al., "Dr. Tongue: Sign-Oriented Multi-label Detection for Remote Tongue Diagnosis", AAAI 2025

## Project Structure
- notebooks/ : 학습 노트북
- src/       : 핵심 코드
- results/   : 실험 결과
- data/      : 데이터 정보
