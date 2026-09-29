# 🔥 산불 발생 요인 데이터 분석

> 2020~2024년 국내 산불 발생 이력에 **기상 데이터 · 임상도(숲 지도) · 임도망** 데이터를 결합해
> "어떤 조건에서 산불이 더 자주, 더 크게 나는가"를 가설로 세우고 검증한 Python 데이터 분석 팀 프로젝트입니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-11557C?style=for-the-badge)
![seaborn](https://img.shields.io/badge/seaborn-4C72B0?style=for-the-badge)

<br>

## 분석 질문과 담당 파일

| 파일 | 분석 내용 |
|:---|:---|
| `weather.py` | **가설 1** 기온이 높고 강수량이 낮을수록 산불이 많이 난다 · **가설 2** 봄철(3~5월)이 다른 계절보다 위험하다 |
| `forest.py` | 숲의 **수종 · 수령 · 밀도**에 따라 산불 피해 면적이 달라지는가 |
| `imdo.py` | 산불 당시 지역의 **임도(산림 도로) 보유량**이 피해 규모와 진화 시간에 영향을 주는가 |
| `fire.py` | 산불 위치와 가장 가까운 기상 관측소를 매칭해 기상 요소별 상관관계 확인 |

<br>

## 분석 결과 예시

| 가설 1 · 기상 조건별 발생 건수 | 가설 2 · 봄철 비교 |
|:---:|:---:|
| <img src="가설1_전체.png" width="400" /> | <img src="가설2_봄철비교.png" width="400" /> |

<img src="월별_추가분석.png" width="600" />

<br>

## 내가 맡은 부분 — `forest.py` (임상도 분석)

**1. 전국 임상도 데이터 병합**
- 16개 시·도로 나뉜 임상도 CSV(갱신연도, 수종·영급·밀도 코드, 위경도)를 하나로 합치고 결측치를 제거했습니다.
- 산불 이력과 기간을 맞추기 위해 2020~2024년 데이터만 남겼습니다.

**2. 산불 위치 ↔ 숲 정보 매칭**
- 두 데이터에 공통 키가 없어서, 산불 좌표(x, y)와 임상도 좌표(위도, 경도)를 **소수점 3자리(약 100m)로 반올림**해 같은 위치끼리 `merge`했습니다.

**3. 숲의 특성별 피해 분석**
- 수종(침엽수 / 활엽수 / 혼효림), 수령(영급), 밀도별로 `groupby`하여 피해 면적 합계와 발생 빈도, 건당 피해 비율을 계산했습니다.
- 기온·풍속·강수량을 `pd.cut`으로 구간화해 "유사 기상 조건"을 만든 뒤, 같은 기상 조건 안에서 **숲 밀도에 따라 피해 면적이 어떻게 다른지** 비교했습니다.

<br>

## 사용 데이터

| 데이터 | 출처 |
|:---|:---|
| 산불 발생 이력 (2020~2024) | 산림청 |
| 일별 기상 관측 (기온, 강수량, 풍속, 습도) | 기상청 |
| 임상도 (수종 · 영급 · 밀도) | 산림청 |
| 전국 임도망 | 산림청 |

<br>

## 실행 방법

```bash
pip install pandas numpy matplotlib seaborn geopy scipy
python weather.py   # 가설 1, 2 그래프
python forest.py    # 임상도 분석
python imdo.py      # 임도 분석
```

그래프 한글 표시는 `koreanfont.py`에서 Windows의 맑은 고딕 폰트를 사용합니다.
