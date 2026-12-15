# 포켓몬 배틀 승패 예측

두 포켓몬의 능력치와 타입으로 **먼저 공격하는 포켓몬(선공)이 이길지** 예측하는 이진 분류 프로젝트입니다.

## 실행 방법 (Google Colab 기준)

1. 아래 링크로 노트북을 엽니다.
   https://colab.research.google.com/github/vovin0310-ui/pokemon_task/blob/main/pokemon_battle_prediction.ipynb
2. 상단 메뉴에서 `런타임 → 모두 실행`을 누릅니다.
3. 데이터는 따로 업로드하지 않아도 됩니다. 첫 부분의 코드가 이 저장소를 자동으로 내려받습니다.

GPU는 필요하지 않습니다.

## 폴더 구성

```
pokemon_task/
├── README.md
├── pokemon_battle_prediction.ipynb
└── data/
    ├── pokemon.csv   # 포켓몬 800마리의 능력치와 타입
    └── combats.csv   # 배틀 기록 50,000건
```

## 데이터

Kaggle의 Pokemon - Weedle's Cave 데이터셋을 사용했습니다.

## 방법

- 입력 데이터 3종류: 기본 능력치 / 능력치 차이 / 차이 + 타입
- 모델 3개: 로지스틱 회귀, 랜덤 포레스트, 그래디언트 부스팅
- 평가: 학습 80% / 테스트 20% 분할, 정확도, F1 점수, 5-fold 교차검증

## 결과

| 항목 | 값 |
|---|---|
| 최고 조합 | 차이 + 타입, 그래디언트 부스팅 |
| 테스트 정확도 | 95.75% |
| F1 점수 | 0.9553 |
| 5-fold 교차검증 평균 | 95.90% |
