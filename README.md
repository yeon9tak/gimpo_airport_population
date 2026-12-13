# 김포공항 시간대별 인구수 예측

## 문제 정의

2023년 1월 1일부터 2025년 12월 31일까지의 김포공항 항공편 수, 승객 수, 기상 관측값과 달력 정보를 사용해 **해당 날짜와 시간대의 김포공항 청사 주변 생활인구를 예측하는 회귀 문제**입니다. 각 행은 김포공항의 한 날짜와 한 시간대(06~23시)를 나타냅니다.

예측 정답 `terminal_area_population`은 국내선 청사 주변 두 칸과 국제선 청사 주변 두 칸, 총 네 개의 250m 격자에 대해 동일 날짜·시간대의 내국인, 장기체류 외국인, 단기체류 외국인 생활인구를 더한 값입니다. 생활인구는 통신 데이터와 공공데이터를 활용한 추정치이며, 격자에 포함되는 도로와 주차장 등 청사 주변 공간도 반영합니다. [서울 생활인구 산정 안내](https://data.seoul.go.kr/dataVisual/seoul/seoulLivingPopulation.do)

## 입력 피처 19개

| 피처 | 자료형 · 단위 | 설명 |
|---|---|---|
| `date` | 문자열 · YYYY-MM-DD | 관측 날짜. 전처리에서 연·월·일로 분리 |
| `hour` | 정수 · 시 | 관측 시간대. 예를 들어 `15`는 15시 |
| `weekday` | 범주형 | 요일. `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, `SUN` |
| `is_holiday` | 정수 · 0/1 | 공휴일 여부. 공휴일은 `1`, 그 외는 `0` |
| `holiday_position` | 범주형 | 공휴일이 포함된 연휴에서의 위치. `eve` 전날, `first` 첫날, `middle` 중간날, `last` 마지막 날, `none` 해당 없음 |
| `domestic_arrivals` | 정수 · 편 | 국내선 도착 편수 |
| `domestic_arrival_passenger_count` | 수치형 · 명 | 국내선 도착 승객 수 |
| `domestic_departures` | 정수 · 편 | 국내선 출발 편수 |
| `domestic_departure_passenger_count` | 수치형 · 명 | 국내선 출발 승객 수 |
| `international_arrivals` | 정수 · 편 | 국제선 도착 편수 |
| `international_arrival_passenger_count` | 수치형 · 명 | 국제선 도착 승객 수 |
| `international_departures` | 정수 · 편 | 국제선 출발 편수 |
| `international_departure_passenger_count` | 수치형 · 명 | 국제선 출발 승객 수 |
| `delayed_flight_count` | 정수 · 편 | 국내선과 국제선의 출발·도착 편 중 운항 상태가 `지연`인 편수 |
| `weather_condition` | 범주형 | 시간대별 날씨 상태. Visual Crossing의 `icon` 값 사용. 예시 `clear-day`, `cloudy`, `rain`, `snow`, `fog` |
| `temperature` | 실수 · ℃ | 기온 관측값 |
| `precipitation` | 실수 · mm | 시간대별 강수량 관측값 |
| `wind_speed` | 수치형 · kt | 풍속 관측값 |
| `visibility` | 수치형 · m | 시정 관측값. 원본의 10m 단위 값을 m로 환산 |

항공편 수와 지연 편수는 운항 기록의 계획 시각을 기준으로 시간대별로 집계했습니다. 승객 수는 한국공항공사의 시간대별 집계에서 국내선·국제선과 도착·출발을 구분해 사용했습니다. 승객 수와 강수량에는 값이 비어 있는 행이 있습니다. [한국공항공사 시간대별 승객 수 자료](https://www.data.go.kr/data/15166730/fileData.do)

원본 CSV는 수치형 15개와 문자열 4개로 구성됩니다. `date`를 `year`, `month`, `day`로 분리한 뒤 모델에는 수치형 18개와 범주형 3개, 총 21개 피처를 입력합니다.

## Google Colab에서 실행하기

1. **[Colab에서 노트북 열기](https://colab.research.google.com/github/yeon9tak/gimpo_airport_population/blob/main/%EA%B8%B0%EA%B3%84%ED%95%99%EC%8A%B5%EC%8B%A4%EC%8A%B5_%EA%B8%B0%EB%A7%90%EB%8C%80%EC%B2%B4%EA%B3%BC%EC%A0%9C%2823012151_%EA%B3%A0%EC%98%81%ED%83%81%29.ipynb)**를 클릭합니다. 로그인 화면이 표시되면 Google 계정으로 로그인합니다.
2. 노트북이 열리면 상단의 **모두 실행**을 클릭합니다. 실행 확인 창이 표시되면 노트북 주소를 확인한 뒤 **실행**을 누릅니다. 기본 CPU 런타임으로 실행할 수 있습니다.
3. 첫 셀이 GitHub 저장소를 `/content/gimpo-project`에 내려받고 CatBoost 1.2.10과 SHAP을 설치합니다. 다음 셀부터 `data` 폴더의 CSV를 읽으므로 파일을 미리 받거나 직접 올릴 필요가 없습니다.
4. 모든 셀의 실행이 끝날 때까지 기다립니다. GridSearchCV 셀은 18개 조합을 각각 5번 검증하므로 다른 셀보다 오래 걸립니다.(20분정도 소요)
5. `Test MAE` 출력과 SHAP 그래프를 확인합니다. 마지막 비교 셀에는 전체 피처 모델과 시정(`visibility`)을 제외한 모델의 Test MAE가 나란히 표시됩니다.

### Colab에서 노트북을 직접 찾기

[Google Colab](https://colab.research.google.com/)에서 **파일 → 노트 열기 → GitHub**를 선택합니다. 검색창에 [저장소 주소](https://github.com/yeon9tak/gimpo_airport_population)(https://github.com/yeon9tak/gimpo_airport_population) 를 입력한 뒤 `main` 브랜치의 `기계학습실습_기말대체과제(23012151_고영탁).ipynb`를 클릭합니다. 노트북이 열리면 상단의 **모두 실행**을 누릅니다.

### 예측 파일 내려받기

실행이 끝나면 Colab 왼쪽의 **파일** 아이콘을 클릭합니다. `gimpo-project` 폴더를 열고, 그 안의 `sample_submission.csv` 옆 **⋮ → 다운로드**를 누릅니다. 파일이 목록에 보이지 않으면 파일 패널의 새로고침 버튼을 누릅니다.

예측이 채워진 파일은 `/content/gimpo-project/sample_submission.csv`에 생성됩니다. 입력 양식은 그 아래 `data/sample_submission.csv`에 있습니다.

## 저장소 파일 구성

```text
gimpo_airport_population/
├── 기계학습실습_기말대체과제(23012151_고영탁).ipynb
├── README.md
└── data/
    ├── train.csv
    ├── test.csv
    ├── sample_submission.csv
    └── test_y.csv
```

| 파일 | 용도 |
|---|---|
| `data/train.csv` | 피처와 정답이 들어 있는 학습 데이터 12,926행 |
| `data/test.csv` | 최종 예측에 사용하는 테스트 데이터 5,549행 |
| `data/sample_submission.csv` | 테스트 행의 `index`와 예측값을 저장할 열이 있는 양식 |
| `data/test_y.csv` | 테스트 5,549행의 실제 정답. 최종 MAE 계산에 사용 |

## 학습과 평가

- 날짜에서 연·월·일을 추출합니다. 범주형 결측은 `Missing`으로 표시하고 수치형 결측은 `NaN`으로 전달합니다.
- `GroupKFold`로 같은 날짜의 관측치를 함께 묶어 5개 검증 폴드를 만듭니다. 평균 검증 MAE가 가장 작은 설정을 선택한 뒤 전체 학습 데이터로 다시 학습합니다.
- Test MAE는 예측 인구수와 실제 인구수의 차이에 절댓값을 취해 평균한 값입니다. 값이 작을수록 예측 오차가 작습니다.

| 비교 모델 | Test MAE |
|---|---:|
| 전체 21개 피처 | 628.99명 |
| 시정을 제외한 20개 피처 | 628.61명 |

시정을 제외했을 때 Test MAE는 0.38명 낮아졌습니다. 차이가 작아 전체 21개 피처 모델의 예측을 저장합니다.
