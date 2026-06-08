# 연구 컨텍스트 정리본

## 연구 제목
Illumination and Pose Robust Tongue Diagnosis via Supervised Contrastive Learning

## 핵심 목표
SignNet (Chen et al., AAAI 2025) 성능 이기기
- SignNet Avg F1: 72.87 / Jaccard: 75.83
- SignNet 약점: Pale F1=46.00, Ecchymosis F1=38.02
- 우리 목표: Avg F1 75+, Pale 52+, Ecchymosis 44+

## 우리 방법론
1. Retinex 조도 분리 (전처리)
2. 조도 Augmentation (색온도/밝기/화이트밸런스)
3. Pose Augmentation (Perspective/Scale/Rotation)
4. Supervised Contrastive Learning (SupCon)
5. EfficientNet-B3 단일 경량 파이프라인
6. Frequency-weighted BCE (SignNet 동일 Loss)

## SignNet과 차별점
- 조도를 전처리가 아닌 표현 학습에서 명시적 해결
- Pitch/Scale 각도 변동 추가 처리 (SignNet은 Roll만)
- 3단계 파이프라인(YOLO+SAM+SignNet) vs 단일 EfficientNet
- SupCon으로 같은 혀 다른 조도 = 같은 표현 학습

## 데이터셋
- TongueDx (Dr. Tongue 논문 데이터, SignNet과 동일)
- 5,109장 / 4,650명 / 8개 속성
- 5-fold cross validation
- 라이선스: CC-BY-NC-SA 4.0

## 관련 논문
1. SignNet (AAAI 2025) - 이길 대상 SOTA
2. DKG-TSGR (KBS 2026) - LLM+Graph, 조도 미해결
3. CTIA Review (Chinese Medicine 2025) - 조도 표준화 미해결 명시

## 8개 속성 & SignNet 수치
| 속성 | SignNet F1 | 비고 |
|------|-----------|------|
| TonguePale | 46.00 | 조도 취약 |
| TipSideRed | 68.22 | |
| Spot | 81.09 | |
| Ecchymosis | 38.02 | 조도 취약 |
| Crack | 91.90 | |
| Toothmark | 82.82 | |
| FurThick | 98.54 | |
| FurYellow | 76.41 | |
| Average F1 | 72.87 | |
| Jaccard | 75.83 | |

## Ablation 설계
| 모델 | 목적 |
|------|------|
| EfficientNet-B3 vanilla | Baseline |
| + Retinex | Retinex 효과 |
| + Retinex + IllumAug + Pose | Augmentation 효과 |
| + SupCon | 최종 모델 |

## 환경
- Google Colab T4 GPU
- GitHub: github.com/joohye720/tongue-illumination-robust

## 전체 진행 상황
- Phase 1 - Baseline [진행중]
- Phase 2 - Retinex+Aug [ ]
- Phase 3 - SupCon [ ]
- Phase 4 - Abstract 제출 AIiH(6/30) / ICMART(7/6)
- Phase 5 - 저널 논문 [ ]

## 마감일
- AIiH 2026: 6월 30일
- ICMART 2026: 7월 6일
