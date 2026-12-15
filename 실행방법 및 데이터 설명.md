# 김포공항 시간대별 인구수 예측

## Google Colab에서 실행하기

1. [Colab에서 노트북 열기](https://colab.research.google.com/github/yeon9tak/gimpo_airport_population/blob/main/%EA%B8%B0%EA%B3%84%ED%95%99%EC%8A%B5%EC%8B%A4%EC%8A%B5_%EA%B8%B0%EB%A7%90%EB%8C%80%EC%B2%B4%EA%B3%BC%EC%A0%9C%2823012151_%EA%B3%A0%EC%98%81%ED%83%81%29.ipynb)를 클릭합니다. 로그인 화면이 표시되면 Google 계정으로 로그인합니다.
2. 노트북이 열리면 상단의 모두 실행을 클릭합니다. 실행 확인 창이 표시되면 노트북 주소를 확인한 뒤 실행을 누릅니다.
3. 첫 셀이 GitHub 저장소를 `/content/gimpo-project`에 내려받고 CatBoost 1.2.10과 SHAP을 설치합니다. 다음 셀부터 `data` 폴더의 CSV를 읽으므로 파일을 미리 받거나 직접 올릴 필요가 없습니다.
4. 모든 셀의 실행이 끝날 때까지 기다립니다. GridSearchCV 셀은 18개 조합을 각각 5번 검증하므로 다른 셀보다 오래 걸립니다.(20분정도 소요됩니다.)
5. `Test MAE` 출력과 SHAP 그래프를 확인합니다. 마지막 비교 셀에는 전체 피처 모델과 시정(`visibility`)을 제외한 모델의 Test MAE가 나란히 표시됩니다.

### Colab에서 노트북을 직접 찾기

[Google Colab](https://colab.research.google.com/)에서 **파일 → 노트 열기 → GitHub**를 선택합니다. 검색창에 [저장소 주소](https://github.com/yeon9tak/gimpo_airport_population)(https://github.com/yeon9tak/gimpo_airport_population) 를 입력한 뒤 `main` 브랜치의 `기계학습실습_기말대체과제(23012151_고영탁).ipynb`를 클릭합니다. 노트북이 열리면 상단의 모두 실행을 누릅니다.

### 예측 파일 내려받기

실행이 끝나면 Colab 왼쪽의 파일 아이콘을 클릭합니다. `gimpo-project` 폴더를 열고, 그 안의 `sample_submission.csv` 옆 ⋮ → 다운로드를 누릅니다. 파일이 목록에 보이지 않으면 파일 패널의 새로고침 버튼을 누릅니다.

예측이 채워진 파일은 `/content/gimpo-project/sample_submission.csv`에 생성됩니다. 입력 양식은 그 아래 `data/sample_submission.csv`에 있습니다.


| 파일 | 용도 |
|---|---|
| `data/train.csv` | 피처와 정답이 들어 있는 학습 데이터 12,926행 |
| `data/test.csv` | 최종 예측에 사용하는 테스트 데이터 5,549행 |
| `data/sample_submission.csv` | 테스트 행의 `index`와 예측값을 저장할 열이 있는 양식 |
| `data/test_y.csv` | 테스트 5,549행의 실제 정답. 최종 MAE 계산에 사용 |
