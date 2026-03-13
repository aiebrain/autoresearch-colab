# 🔬 autoresearch — Google Colab 실험 루프

Karpathy의 autoresearch를 Google Colab (무료 T4 GPU)에서 실행하는 노트북입니다.

## ▶️ 바로 실행하기

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aiebrain/autoresearch-colab/blob/main/autoresearch_loop.ipynb)

## 🔄 실험 루프 흐름

```
Colab T4 GPU 연결
      ↓
레포 클론 + 의존성 설치
      ↓
prepare.py → 데이터/토크나이저 준비
      ↓
train.py 실행 → val_bpb 측정
      ↓
개선? → git commit (keep)
실패? → git checkout (revert)
      ↓
반복
```

## 📊 실험 결과 예시 (Karpathy 원본)

| Commit | val_bpb | 상태 | 변경 내용 |
|--------|---------|------|-----------|
| 383abb4 | 2.667000 | keep | baseline (AdamW) |
| 909dd59 | 2.588904 | keep | batch size 절반 |
| 4161af3 | 2.533728 | keep | matrix LR 0.04 |
| 5efc7aa | 1.807902 | keep | depth 8 → 4 |

## 원본 레포
- Karpathy autoresearch: https://github.com/karpathy/autoresearch
- autoresearch-mlx (Apple Silicon): https://github.com/trevin-creator/autoresearch-mlx
- OpenClaw-RL: https://github.com/Gen-Verse/OpenClaw-RL
