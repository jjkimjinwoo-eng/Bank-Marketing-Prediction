# Bank Marketing Deposit Prediction

## 1. 프로젝트 소개

본 프로젝트는 은행 마케팅 데이터를 활용하여 고객이 정기예금(Term Deposit)에 가입할지 예측하는 머신러닝 분류 프로젝트입니다.

고객의 인구통계학적 정보, 금융 관련 정보 및 마케팅 캠페인 정보를 바탕으로 정기예금 가입 여부를 예측하고, 여러 머신러닝 모델의 성능을 비교하여 최적의 모델을 선정하였습니다.

## 2. 데이터셋

- 데이터 파일: `bank.csv`
- 데이터 크기: 11,162개 행, 17개 열
- 예측 대상 변수: `deposit`
- 클래스: `yes` (가입), `no` (미가입)

## 3. 사용 기술

- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- CatBoost
- Google Colab

## 4. 머신러닝 모델

다음 4가지 모델을 비교하였습니다.

1. Logistic Regression
2. Random Forest
3. XGBoost
4. CatBoost

전처리 및 파이프라인을 구성하고 Stratified 5-Fold Cross Validation과 Grid Search를 활용하여 하이퍼파라미터를 최적화하였습니다.

## 5. 모델 성능 비교

| Model | CV F1-score | PR-AUC | ROC-AUC |
|---|---:|---:|---:|
| Logistic Regression | 0.8173 | 0.8651 | 0.9016 |
| Random Forest | 0.8500 | 0.8864 | 0.9198 |
| XGBoost | 0.8595 | 0.8927 | 0.9268 |
| CatBoost | **0.8619** | **0.8946** | **0.9292** |

최종 모델로 CatBoost를 선정하였습니다.

## 6. 최종 모델 평가

CatBoost 모델의 Holdout 데이터 평가 결과입니다.

- Accuracy: 0.8665
- Precision: 0.8381
- Recall: 0.8904
- F1-score: 0.8634
- PR-AUC: 0.9046
- ROC-AUC: 0.9333

## 7. 실행 방법

1. 본 GitHub 저장소를 다운로드하거나 복제합니다.
2. `Bank_Marketing_Prediction_Final.ipynb` 파일을 Google Colab에서 엽니다.
3. 필요한 라이브러리가 설치되어 있는지 확인합니다.
4. 노트북의 셀을 위에서부터 순서대로 실행합니다.
5. 데이터는 GitHub 저장소의 `bank.csv` 파일에서 자동으로 다운로드됩니다.

## 8. 프로젝트 파일

- `Bank_Marketing_Prediction_Final.ipynb`: 데이터 분석, 전처리, 모델 학습 및 평가 코드
- `bank.csv`: 은행 마케팅 데이터셋

## 9. 한계점 및 향후 개선 방향

본 프로젝트에서 사용한 `duration` 변수는 마지막 통화의 지속 시간으로, 통화가 종료된 후에야 알 수 있는 정보입니다. 따라서 실제 고객 접촉 전에 가입 여부를 예측하는 상황에서는 해당 변수를 사용할 수 없다는 한계가 있습니다.

향후에는 `duration` 변수를 제외한 모델을 추가로 평가하여 실제 마케팅 환경에서 활용할 수 있는 예측 모델을 개발할 필요가 있습니다.
