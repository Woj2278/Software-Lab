# CMP 센서 기록으로 웨이퍼 평균 제거율 예측

CMP에서는 같은 시간 동안 연마하더라도 패드 상태나 공정 조건에 따라 제거량이 달라질 수 있다. 그래서 연마가 끝난 뒤 장비에 남은 센서 기록으로, 실측 결과가 나오기 전에 웨이퍼·Stage별 평균 재료 제거율(MRR)을 얼마나 맞힐 수 있는지 살펴봤다. [PHM Society 공식 안내 2~3쪽](https://phmsociety.org/wp-content/uploads/2016/05/PHM16DataChallengeCFP.pdf#page=2)

Stage별 학습 중앙값을 기준으로 두고, 학습 중앙값보다 검증 MAE가 낮은 Stage에 센서 회귀를 적용한다. 같은 내부 시험 403건에서 전체 MAE는 **30.40 → 22.30**으로 약 **26.6% 감소**했다.

## 주요 자료

GitHub의 `src/`에서 실험 노트북 다섯 개를, `results/`에서 단계별 지표와 그래프를 볼 수 있다. e-Campus 제출 ZIP에는 재실행용 입력 데이터, 계획서, 발표 PDF, 상세 결과 CSV와 발표 대본을 함께 넣었다.

- 계획서 PDF는 제출 ZIP의 최상위에 있고 구현 기능과 성공 기준을 담았다.
- 발표 PDF는 제출 ZIP의 `slides/발표자료.pdf`에서 볼 수 있다. MRR을 추정하려는 이유부터 학습법 비교, Stage별 적용 근거와 한계까지 설명한다.

## Colab에서 실행

[전체 실행 노트북 CMP_최종본.ipynb](src/CMP_최종본.ipynb)를 열면 데이터 정리부터 최종 시험까지 한 번에 실행할 수 있다. 저장된 셀 출력에는 마지막 로컬 CPU 실행의 표와 그래프가 들어 있다.

로컬 검증은 Windows 11 CPU에서 Python 3.12.16, NumPy 2.3.5, pandas 3.0.1을 사용했다. 동일 로컬 환경에서 Matplotlib 3.11.2를 확인했다. Colab 환경은 런타임에 따라 달라질 수 있다. 실행할 때 런타임에 다음 셀을 추가하면 버전을 확인할 수 있다.

```python
import platform, sys
import matplotlib, numpy, pandas
print(platform.platform(), sys.version.split()[0])
print(numpy.__version__, pandas.__version__, matplotlib.__version__)
```

1. e-Campus 제출 ZIP을 PC에서 푼 뒤 Colab의 파일 메뉴에서 `src/`의 노트북을 업로드한다. 전체 과정을 재현하려면 CMP_최종본.ipynb를 연다.
2. 하드웨어 가속기는 CPU로 선택한다. 왼쪽 파일 패널에서 기본 작업 폴더에 `data/cmp_course_inputs.zip`과 `data/week1_19ch_results.zip`을 ZIP 그대로 올린다. 분할표 `split_ids.csv`는 첫 입력 ZIP에 들어 있다.
3. **런타임 → 모두 실행**을 선택한다. 단계별 노트북이 공통 데이터를 직접 전처리하므로 이전 노트북의 출력 파일이 필요 없다. 최종본은 다섯 단계의 그림·학습 기록·지표·건별 예측을 담은 `CMP_ML_results.zip`을 생성한다.
4. 셀을 실행한 뒤 `CMP_ML_results/run.json`, `CMP_ML_results/step5/metrics.csv`, `CMP_ML_results.zip`을 확인한다. 왼쪽 파일 패널에서 ZIP을 다운로드할 수 있다.
5. 촬영도 같은 `src/CMP_최종본.ipynb`에서 한다. 두 입력 ZIP을 올리고 미리 모두 실행한 뒤 런타임을 유지한다. 발표 7장에서 **「시험 전에 적용 규칙 정하기」** 바로 아래 코드 셀을 다시 실행해 A·B 규칙을 확인한다. 이어 **「5. 내부 시험 → 고정한 규칙을 시험에 적용하기」** 바로 아래 코드 셀을 실행한다. 첫 표의 `all / Stage median`과 `all / Stage policy`를 비교하고, 표 아래에서 첫 웨이퍼의 실측값·예측값·절대오차를 확인한다.

## 단계별 코드와 증거

| 계획서의 기능 | 무엇을 계산했나 | 왜 다음 실험을 했나 |
|---|---|---|
| F1 [01 데이터와 기준선](src/01_데이터와_기준선.ipynb) | 웨이퍼·Stage별 센서 시간행을 정답 한 건과 연결하고 학습에서 Stage 평균·중앙값을 구했다. `prepare`, `step1-archive` | 저장된 Week 1 결과에서 입력과 학습 방법이 함께 달랐다. 입력별 기여를 확인할 작은 기준 모델부터 만들었다. |
| F2 [02 NumPy 선형회귀](src/02_NumPy_선형회귀.ipynb) | 4강의 행렬 곱, 7강의 MSE와 경사하강을 코드로 옮겼다. 입력별 기여와 절편을 더해 첫 검증 예측을 확인했다. `linear-model`, `step2-fit` | 평균으로 요약하면서 빠진 센서값의 변동이 예측에 도움이 되는지 궁금했다. |
| F3 [03 센서 정보 비교](src/03_센서정보_비교.ipynb) | 같은 학습법에서 Stage만, Stage와 센서 하나, 센서 평균 세 개, 평균과 표준편차를 비교했다. `step3-features` | 표준편차를 더했을 때 검증 MAE가 커졌다. Stage별 학습과 큰 오차의 영향도 살폈다. |
| F4 [04 학습 방법과 모델 선택](src/04_학습방법과_모델선택.ipynb) | 8강의 학습 흐름을 MLP에 적용했다. MSE·Huber·MLP는 입력 네 개가 같고, 별도로 Stage를 나눈 평균·표준편차 회귀도 비교했다. `mlp-model`, `step4-fit` | 검증에서 센서 후보와 A/B 적용 규칙을 골랐다. 이 규칙을 그대로 새 표본에 적용했다. |
| F5 [CMP 최종본](src/CMP_최종본.ipynb) | 검증에서 정한 규칙을 고정하고 같은 내부 시험 403건에서 센서 모델과 기준선의 MAE·RMSE를 비교했다. `step4-select`, `step5-test` | 학습 규모와 큰 잔차가 결과에 얼마나 영향을 주었는지 추가로 확인했다. |
| S1 추가 진단 | 검증에서 Stage 안의 센서 기록을 50번 섞고, 학습 웨이퍼 수를 바꿔 검증 오차를 비교했다. `step5-sensor_check`, `step5-sample_size`, `grouped_gap` | A에서 센서와 웨이퍼의 대응이 얼마나 중요한지 보고, 같은 웨이퍼의 기록을 묶어 재표집했다. |

### 강의에서 적용한 계산과 프로젝트에서 추가한 부분

- **4·7강.** `train_x @ weights + bias`로 예측하고 `weights -= LR * weight_gradient`로 평균제곱오차가 줄도록 갱신한다. 세 센서의 평균과 Stage 표시로 입력을 만들고, 학습 자료의 통계로 입력을 표준화했다. 첫 검증 건의 입력별 기여 (`results/step2/one_prediction.csv`) 네 개의 합에 절편을 더하면 예측값은 202.65다.
- **8강.** `neural_output`의 `tanh`로 은닉층 값을 계산하고, `fit_mlp`에서 `d_hidden`으로 오차의 영향을 거꾸로 전달해 `w1`을 갱신한다. 같은 네 입력을 사용한 소형 회귀 신경망을 MSE·Huber 회귀와 비교했다.
- **과제에서 추가한 비교.** 같은 웨이퍼를 한 분할에 묶고, 회귀식을 고정한 입력 비교와 입력을 고정한 학습법 비교를 따로 했다. Huber의 `np.clip`은 갱신에 쓰는 큰 오차를 제한한다. `best_on`으로 검증에서 전체 센서 후보를 고른 뒤, A·B 각각에서 학습 중앙값과 비교했다. A·B 규칙 (`results/step4/validation_decision.csv`) · [시험 결과](results/step5/metrics.csv)

1주차 19채널 모델은 저장된 검증 예측에서 MAE를 다시 계산하고, 당시 학습 곡선은 저장된 SmoothL1 로그를 읽어 그린다. 이 파일은 1주차 비교를 재현하는 데 쓰며, Huber 가중치는 원시 센서 데이터로 학습한다. 1주차 프로그램은 PyTorch로 학습했으며, 이번 노트북은 `week1_19ch_results.zip`의 기록을 읽어 비교한다. Step 2~4에서 학습·검증을 기록하고 Step 5는 선택 모델을 시험에 적용한다. Week 1의 다른 목적함수는 비교 그림의 별도 축에 표시한다. 다섯 단계의 데이터 처리부터 내부 시험까지를 핵심 기능으로 두고, Stage 내 센서 순서 섞기와 학습 웨이퍼 수 비교를 추가 진단으로 담았다.

## 최종 결과

검증 388건에서 표준편차를 추가하니 MAE가 30.42에서 35.24로 늘었다. RMSE는 학습에서 164.71에서 162.98로 줄었고, 검증에서 211.18에서 212.41로 늘었다. 그래서 기존 네 입력으로 돌아가 손실을 MSE에서 Huber로 바꿨고, 검증 MAE는 22.79로 낮아졌다. 같은 입력의 MLP는 MAE 29.03이었다. 검증 전체 MAE로 센서 후보 다섯 개 중 Huber를 선택했다. 검증에서 각 Stage의 Huber와 중앙값을 비교하고 A에는 Huber, B에는 Stage 중앙값을 쓰는 규칙을 고정했다.

| 내부 시험 403건 | 전체 MAE | 전체 RMSE | A MAE | B MAE |
|---|---:|---:|---:|---:|
| Stage 중앙값 | 30.40 | 214.30 | 46.24 | 7.78 |
| Week 2 MSE 선형 | 28.72 | **207.93** | 40.00 | 12.61 |
| Huber 선형 | 23.00 | 209.65 | **32.48** | 9.47 |
| A는 Huber, B는 중앙값 | **22.30** | 209.61 | **32.48** | **7.78** |

Huber의 중앙값 대비 시험 MAE 이득은 A에서 13.77, B에서 −1.69였다. 가장 큰 오차 한 건은 Huber의 제곱오차 합의 99.07%를 차지했다. Huber의 평균 절대오차는 MSE 선형보다 작았고, 최대 오차는 더 컸다.

시험은 같은 PHM 데이터에서 나눈 내부 분할이고, 이전 초안에서 Week 2를 평가한 이력이 있다. Step 4의 선택과 Stage 규칙은 개발 검증에서 정했다. 이 프로젝트의 범위는 한 데이터에서 재현 가능한 ML 비교와 결과 해석이다. 장비나 시간 구간이 바뀌었을 때도 같은 규칙이 통하는지는 별도 자료로 확인해야 한다.

## 결과 그림과 제출 자료

- [단계 진행 그래프](results/step5/five_step_scorecard.png) | [학습·검증 MAE 곡선](results/step5/learning_all_stages_mae.png) | [RMSE 곡선](results/step5/learning_all_stages_rmse.png) | [학습 웨이퍼 수별 검증 MAE](results/step5/learning_by_data_size.png)
- [시험 Stage별 MAE](results/step5/test_stage_mae.png) | [웨이퍼를 묶어 계산한 이득과 구간](results/step5/paired_wafer_gain.png) | [같은 Stage에서 센서 벡터를 섞은 진단](results/step5/validation_sensor_shuffle.png)
- [최종 시험 지표](results/step5/metrics.csv) | 시험 건별 예측 (`results/step5/predictions.csv`) | 발표 대본 초안 (`video/script.txt`)

발표는 4분을 목표로 한다. 2장에서 계획서의 기준을 설명하고 3~6장에서 데이터 정리, 회귀 코드, 입력·학습법 비교와 모델 선택을 설명한다. 7장에서는 Colab에서 한 웨이퍼의 센서 입력으로 먼저 예측한 뒤 시험 403건의 오차를 계산한다. 8~9장에서 결과와 한계를 설명한다.

GitHub 저장소 URL [https://github.com/Woj2278/Software-Lab.git](https://github.com/Woj2278/Software-Lab.git)

## 데이터 확보와 입력 구성

| 확인한 자료 | 이 과제에서의 역할 |
|---|---|
| PHM Society, *PHM Data Challenge 2016* | 데이터의 원출처다. 안내 2~3쪽에서 패드·드레서와 제거율 문제를, 4쪽 표 1·2에서 입력 열과 `AVG_REMOVAL_RATE`를, 5쪽에서 배포 파일명을 확인했다. 표 1의 입력은 비공개 인자로 스케일되며 표 2에는 정답의 물리 단위가 따로 명시되지 않는다. 2026-11-04~05 공식 파일 확보 시도에서 옛 PHM 주소는 404였고 Dropbox 요청에는 403 또는 HTML이 돌아왔다. [공식 대회 페이지](https://phmsociety.org/conference/annual-conference-of-the-phm-society/annual-conference-of-the-prognostics-and-health-management-society-2016/phm-data-challenge-4/) · [공식 안내 PDF](https://phmsociety.org/wp-content/uploads/2016/05/PHM16DataChallengeCFP.pdf) |
| `akangel0307/PHM-Data-Challenge` 고정 커밋 | 2026-11-05 커밋 `00d443e3f57379e3ad3d12c15a0738282b8210e5`에서 원시 센서 CSV 185개와 `CMP-training-removalrate.csv`를 확보했다. 동봉 입력 ZIP (`data/cmp_course_inputs.zip`)의 `phm2016/provenance/download_manifest.json`에 CSV 186개와 보존 저장소 README·LICENSE 2개의 원 URL, 원래 경로, 바이트 수, Git blob SHA-1, SHA-256이 있다. 이 해시는 보존본을 확인하는 데 쓰였고 원 공식 ZIP과의 바이트 동일성 및 원자료 공개 재배포 권한은 미확인이다. [보존본 고정 커밋](https://github.com/akangel0307/PHM-Data-Challenge/tree/00d443e3f57379e3ad3d12c15a0738282b8210e5) |
| Zhixiong Li, Dazhong Wu, Tianyu Yu (2019), *Prediction of Material Removal Rate for Chemical Mechanical Planarization Using Decision Tree-Based Ensemble Learning* | CMP 제거율을 공정 모니터링에 활용하는 배경과 표 4를 참고했다. 표 4의 시간행과 웨이퍼·Stage 건수는 학습 672,744행·1,981건, 대회 검증 144,148행·424건, 대회 시험 156,262행·424건으로 로컬 집계와 일치했다. 이번 프로젝트의 오차 수치는 동봉한 노트북에서 다시 계산했다. [저자 소속기관 PDF](https://mae.ucf.edu/dazhongwu/wp-content/uploads/2019/06/Prediction-of-Material-Removal-Rate-for-Chemical-Mechanical-Planarization-Using-Decision-Tree-Based-Ensemble-Learning.pdf#page=5) · [DOI 10.1115/1.4042051](https://doi.org/10.1115/1.4042051) |
| 대회 validation·test와 정답 | 2026-11-08 같은 고정 커밋에서 추가로 확보한 372개 파일이다. 정답과 센서의 키, 보존본 파일 해시를 확인했다. 대회 training과 같은 웨이퍼 ID가 validation에 115개, test에 113개 있었다. 이번에 평가한 388건·403건은 대회 `training`을 웨이퍼 기준으로 자체 분할한 결과다. [추가 파티션의 보존본](https://github.com/akangel0307/PHM-Data-Challenge/tree/00d443e3f57379e3ad3d12c15a0738282b8210e5) |

**입력과 프로젝트 결과를 만드는 과정.** 보존 저장소에서 가져온 것은 CSV와 출처 문서다. 동봉한 노트북이 완전히 같은 행을 제거하고, 웨이퍼·Stage·시각·챔버·장비 정보가 같은 반복 센서 행을 평균으로 합친다. `WAFER_ID + STAGE` 기준으로 MRR 정답을 연결한 뒤, 과제에서 작성한 분할표 `split_ids.csv`를 적용해 1,981건을 학습 1,190건, 검증 388건, 내부 시험 403건으로 나눈다. 1주차 19채널 모델의 검증 결과 ZIP (`data/week1_19ch_results.zip`)의 검증 예측과 학습 로그는 이 프로젝트 초기 기록이며, 실행 설정은 내부의 `run_manifest.json`에 있다. PPT에 사용한 그림과 표의 수치는 [검증 비교](results/step4/metrics.csv), [내부 시험](results/step5/metrics.csv), 가장 큰 오차 (`results/step5/largest_error.csv`) 등 동봉 결과를 바탕으로 만들었다.

### 후보 자료와 선행연구

- **BOSCH 플라스마 식각.** Sayyed 외 (2025), *A Multi-Model Dataset for BOSCH Plasma-Etching*, v1. CMP 자료를 구하는 동안 검토한 대안이다. `Si_Oxide_etch_9_points.csv`, `Wafer_layout.pdf`, `Lot_status.xlsx`를 확보해 배포 MD5를 확인했다. 해당 자료의 식각 계측도 센서와 함께 볼 수 있지만 이번 목표값은 CMP MRR이다. [Zenodo 17122442](https://zenodo.org/records/17122442) · [데이터 DOI 10.5281/zenodo.17122442](https://doi.org/10.5281/zenodo.17122442)
- **PVD AlCu v2.** Amina Mević, Andreas Laber, Senka Krivić (2026), *Advanced Process Control and Statistical Process Control Data for Thickness Prediction of AlCu and WTi Metal Layer in Semiconductor Manufacturing*, v2. `apc_spc_AlCu_inputs_outputs.csv`의 5,208행·178열과 배포 MD5를 확인했다. 증착 후 두께·전기 특성·품질 판정이 있는 별도 가상계측 후보였다. [Zenodo 23442538](https://zenodo.org/records/23442538) · [데이터 DOI 10.5281/zenodo.23442538](https://doi.org/10.5281/zenodo.23442538) · [관련 연구](https://doi.org/10.3233/FAIA251482)
- **UCI SECOM (2008).** 초기 반도체 품질 데이터 조사에서 1,567개 표본의 공정 측정치와 합격·불합격 분류 데이터 설명을 참고했다. [UCI 데이터 설명](https://archive.ics.uci.edu/dataset/179/secom) · [DOI 10.24432/C54305](https://doi.org/10.24432/C54305)
- **제공된 CMP 선행 원고**는 김재혁의 「상대 시간구간 특징과 그룹 독립 평가 기반 CMP 제거율 가상계측」(과제 참고용으로 제공된 원고, 출판 상태 미확인)이다. 초기 개발 단계에서 웨이퍼 그룹 평가와 시간 특징 비교를 참고했다. 원고의 1,581건과 이번 실행의 1,981건은 표본 범위가 다르다.
- **Choi·Son·Kang (2024).** *Group-Exclusive Feature Group Lasso and Applications to Automatic Sensor Selection for Virtual Metrology in Semiconductor Manufacturing*. IEEE Transactions on Semiconductor Manufacturing, 37(4), 505–517. 센서 선택이 가상계측에서 어떻게 다뤄졌는지 기관 서지와 초록을 검토했다. [저자 소속기관 기록](https://scholarworks.dongguk.edu/item/c93745a2-fa6e-4ff5-9daf-9f3039009a31) · [DOI 10.1109/TSM.2024.3444720](https://doi.org/10.1109/TSM.2024.3444720)
- **Lim·Dutta (2025).** *Prognostics and Health Management of Wafer Chemical-Mechanical Polishing System using Autoencoder*. 동일 PHM 자료의 특징 표현 사례로 초록을 확인했다. [arXiv:2503.01176](https://arxiv.org/abs/2503.01176)
- **Rico·Raghavan·Jayavelu (2025).** *TS-HINT: Enhancing Semiconductor Time Series Regression Using Attention Hints From Large Language Model Reasoning*. 센서 시계열을 직접 다루는 회귀 사례로 초록을 확인했다. [arXiv:2512.05419](https://arxiv.org/abs/2512.05419)

## 강의·방법·발표 출처

이 프로젝트의 분석 코드는 강의 수식과 아래 방법을 참고해 구현했다. 데이터 보존 저장소에서는 센서·실측 CSV와 README·LICENSE를 가져왔다. 입력 ZIP의 phm2016/provenance/download_manifest.json에서 파일별 URL, 커밋, Git 객체 해시와 SHA-256을 확인할 수 있다.

- 최기호, 경희대학교 전자공학과 2026학년도 2학기 소프트웨어랩 강의노트. 과제 제출·평가 기준은 `00_TermProject_안내자료_통합본.pdf` 1–2쪽 및 4–5쪽이다.
- 4-1강 `4-1_2026_02_EE370_Matrix_Eigen_libarary.pdf` 13–14쪽의 행렬·벡터와 4-2강 `4-2_2026_02_EE370_Least_Square_Method.pdf` 5–7·14–16쪽의 최소제곱을 회귀식의 배경으로 사용했다.
- 7강 `7_2026_02_Machine_learning (1).pdf` 16쪽의 MSE, 24–25쪽의 경사하강법, 28–34쪽의 다중회귀를 `fit_linear_trace`로 구현했다.
- 8강 `8_2026_02_Deep_learning_CNN.pdf` 50–51쪽 학습 예제의 순전파·손실·역전파·갱신과 53쪽의 평가 예제를 참고했다. `fit_mlp`는 이를 입력 4개, 완전연결 은닉 노드 8개, 출력 1개인 NumPy 회귀로 구현했다. `8_2026_02_Deep_learning_environment.pdf` 10·12쪽은 Colab 셀 실행과 런타임 설정을 참고했다. [Google Colab 공식 안내](https://colab.research.google.com/notebooks/intro.ipynb)
- 9강 `9_2026_02_Deep_learning_RNN_v1.0.pdf` 3–4·8–9쪽은 시간 순서를 활용하는 모델의 개념 참고용이다. 이번 실행은 평균·표준편차 요약으로 진행했다.
- **Peter J. Huber (1964)**, *Robust Estimation of a Location Parameter*. The Annals of Mathematical Statistics, 35(1), 73–101. 작은 잔차에서는 제곱, 큰 잔차에서는 선형으로 커지는 강건 손실의 근거다. `fit_linear_trace`는 큰 잔차가 학습 기울기에 주는 영향을 ±25에서 제한한다. [Huber 원 논문](https://doi.org/10.1214/aoms/1177703732)
- **Bradley Efron (1979)**, *Bootstrap Methods: Another Look at the Jackknife*. The Annals of Statistics, 7(1), 1–26. `grouped_gap`의 복원추출을 설명하는 근거다. 같은 웨이퍼의 기록을 묶어 1,200회 뽑는 설정은 이 프로젝트에서 정했다. [Efron 원 논문](https://doi.org/10.1214/aos/1176344552)
- **사용 도구.** NumPy는 표준화·행렬곱·경사하강, pandas는 CSV·그룹화·키 연결, Matplotlib는 그림을 만드는 데 썼다. 초기 1주차 학습에서 PyTorch의 선형층과 SmoothL1을 사용했다. [NumPy 행렬 곱](https://numpy.org/doc/stable/reference/generated/numpy.matmul.html) · [NumPy `clip`](https://numpy.org/doc/stable/reference/generated/numpy.clip.html) · [pandas `groupby`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html) · [pandas `merge`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html) · [Matplotlib](https://matplotlib.org/stable/) · [PyTorch `SmoothL1Loss`](https://pytorch.org/docs/stable/generated/torch.nn.SmoothL1Loss.html)
- 발표는 SlidesCarnival의 흰 배경 템플릿에서 마스터, 선과 색상을 사용하고, 과제의 표와 그래프에 맞게 레이아웃을 편집했다. 그림과 표는 동봉한 실험 결과에서 재현할 수 있다. [Market Research Report Slides](https://www.slidescarnival.com/template/market-research-report-slides/222742) · [SlidesCarnival 사용·출처 표시 안내](https://www.slidescarnival.com/faqs)

## AI 활용 내역

제가 제시한 주제는 CMP의 평균 제거율 예측이고, Stage A와 B에서 센서를 추가하면 오차가 얼마나 달라지는지 비교하고자 했습니다. 이 질문을 가지고 **OpenAI Codex**에 할 일과 확인할 결과를 다섯 단계로 나눠 달라고 요청했습니다. PHM 데이터의 원출처와 실제로 받을 수 있는 보존본을 찾는 데도 사용했습니다.

코드는 전처리의 뼈대를 잡고, 선형회귀와 모델 비교 초안을 만들고, 실행 오류를 고치는 데 도움을 받았습니다. 제가 수업에서 설명하고 싶은 흐름에 맞춰 셀을 나누고 변수명과 주석을 풀어 써 달라고 여러 번 요청했습니다. 예측 한 건을 계산하는 예시와 단계별 비교 그림도 그 과정에서 보완했습니다.

계획서에는 제가 정한 주제·목표·실험 범위를 담았습니다. 발표에서 다룰 순서와 강조할 결과도 제가 제시했습니다. 계획서와 발표 대본은 이 내용을 바탕으로 Codex를 사용해 초안과 문장을 정리했고, 발표 PPT는 대본 흐름에 맞춰 Codex로 슬라이드와 그림을 구성했습니다. README 작성에도 Codex를 사용했습니다.

촬영을 준비하면서 Codex로 최종 노트북의 시연 순서와 대본을 정리했다. 검증에서 선택한 A·B 규칙, 시험 403건의 오차와 첫 웨이퍼의 예측값을 코드 출력과 비교했다.

12월 11일 제출 자료를 준비할 때 Codex를 사용해 계획서의 발표 방식, PPT와 대본, README의 코드 설명을 실제 데모와 맞췄다. 동봉 ZIP으로 최종 노트북을 다시 실행해 결과 파일 45개를 비교했고, 건별 예측에서 MAE·RMSE 156개를 검산했다.

### 실행 확인

제가 공유한 2주차 실행 결과 ZIP의 검증 예측과 오차를 같은 실험의 로컬 결과와 대조했다. 제출본은 입력 ZIP 두 개를 사용해 로컬 CPU에서 단계별 노트북과 최종본을 실행했다. 실제 셀 출력과 최종 결과 파일을 다시 확인했다. Colab 실행 순서는 위에 있다.
