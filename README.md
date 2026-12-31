<div align="center">

# CAST — Carbon-Aware Spatio-Temporal Scheduling

리전 용량 제약을 고려한 탄소 인지 시공간 워크로드 스케줄링

[![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-LSTM-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![SciPy](https://img.shields.io/badge/Optimization-LP%20%2F%20MILP%20(SciPy%20HiGHS)-1f6feb)](https://docs.scipy.org/doc/scipy/reference/optimize.html)
[![Dash](https://img.shields.io/badge/Dashboard-Dash-3F4F75?logo=plotly&logoColor=white)](https://dash.plotly.com/)
[![Carbon](https://img.shields.io/badge/탄소%20절감-−71.93%25-2ea043)](#impact)

2026.07 ~ 진행 중 · 4인 팀 개발 · 정보과학회논문지 심사 중

</div>

---

## 폴더 순서

데이터가 흐르는 순서대로 읽으면 됩니다. 폴더 이름은 코드가 패키지로 불러 쓰므로 바꾸지 않았습니다.

| 순서 | 폴더 | 하는 일 |
|---|---|---|
| ① | [`lstm_source/`](lstm_source/) | LSTM 학습 노트북과 원자료 (모델을 **만든** 쪽) |
| ② | [`carbon_forecast_lstm/`](carbon_forecast_lstm/) | 학습된 예측 모델과 추론 코드 (모델을 **쓰는** 쪽) |
| ③ | [`interface/`](interface/) | 탄소 자료·예측을 모듈에 넘기는 공용 API, 통합 대시보드 |
| ④ | [`load_balancer/`](load_balancer/) | 작업 생성기와 작업 자료(합성·Azure), v1 로드밸런서 |
| ⑤ | [`scheduler/`](scheduler/) | v1 시간 이동 스케줄러, v2 CAST(`joint.py`, `run_v2.py`)와 실험 결과 `data/v2/` |
| — | [`paper/`](paper/) · [`presentation/`](presentation/) · [`tests/`](tests/) | 논문 · 발표 · 테스트 |

### 폴더 안 (중요한 것만, 펼쳐서 보기)

<details>
<summary>① lstm_source/ — LSTM 학습</summary>

```
lstm_source/
├─ 5[hard_stop]Carbon_Forecast_LSTM.ipynb   학습 노트북 (논문 4.1.1절 학습 조건의 출처)
├─ data/      리전별 탄소집약도·기상 원자료와 train/val/test parquet
├─ models/    리전별 <리전>_lstm.pt, 정규화기 *_scaler.pkl (8개 리전)
└─ logs/      평가 기록 <리전>_eval_records.csv, MAE 그림, training_summary.json
```
</details>

<details>
<summary>② carbon_forecast_lstm/ — 예측 모델 패키지</summary>

```
carbon_forecast_lstm/
├─ carbon_forecast.py   추론 코드 (168시간 입력 → 24시간 예측)
├─ models/              lstm_source/models 와 같은 배포 모델
└─ data/                시연용 탄소집약도 CSV
```
</details>

<details>
<summary>③ interface/ — 공용 API · 대시보드</summary>

```
interface/
├─ carbon_2025.py · carbon_history.py · carbon_forecast_api.py   탄소 실측·예측을 모듈에 넘기는 API
├─ regions.py · lb_assignment.py                                  리전 목록, 로드밸런서 배정 읽기
├─ dash_app.py                                                    대시보드 실행 진입점
└─ dashboard/   pages/(개요·LSTM·로드밸런서·스케줄러) · lb_tabs/ · theme.py · data.py
```
</details>

<details>
<summary>④ load_balancer/ — 작업 자료 · v1 로드밸런서</summary>

```
load_balancer/
├─ data/
│   ├─ jobs.csv · jobs_azure.csv           실험 작업 (합성 · Azure VM 트레이스)
│   ├─ variants/                           워크로드 변형 (시드 1~4, 도착률 2배, 미룰 몫 φ, 정오 정점 …)
│   ├─ generator/                          작업 생성기 gen_jobs*.py (vmtable.csv.gz 437 MB 는 git 밖)
│   ├─ latency_8x8*.csv                    리전 간 왕복 지연 행렬
│   └─ lstm_eval/                          리전별 LSTM 평가 기록 (스케줄러가 읽는 예측)
├─ framework/   v1 로드밸런서 시뮬레이터 (simulator.py, run_experiments.py) · results/
├─ routed/      v1 α 별 라우팅 결과
└─ docs/        읽은 논문 · 분석 · 손글씨 노트
```
</details>

<details>
<summary>⑤ scheduler/ — CAST 와 실험</summary>

```
scheduler/
├─ v2 CAST (현재 논문의 실험 코드)
│   ├─ joint.py            CAST 본체: 매 슬롯 리전×시작 슬롯 LP, 비교 설계(다시 풀지 않는 설계 등)
│   ├─ capacity.py         용량·예약·탄소 창 · forecasters.py 예측기(LSTM·SN-24h·완전예지)
│   ├─ run_v2.py           실행 진입점: python -m scheduler.run_v2 --name <묶음/이름> …
│   ├─ match_alpha.py · analysis_alpha.py    평균 지연이 같은 고정 α 찾기 · 부트스트랩 신뢰구간
│   ├─ offline_bound.py    오프라인 하한 · tabulate_v2.py 표 만들기
│   ├─ *_rescore.py · transfer_*.py          배출 계산 방식을 바꿔 다시 계산 (전과정·한계·화석·전송·코어 수)
│   └─ prior_*.py · run_priors_v2.py         선행 정책 재현 (CICS·CASPER·Sukprasert·Caspian)
├─ v1 (논문 v1)   timeshift.py · simulator.py · run_cli.py · reproduce.py · config.py …
└─ data/
    ├─ v2/                 v2 실험 결과. 실행마다 <묶음>/<이름>/stats.json + jobs.csv.gz
    │   ├─ main/           대표 실행 (이상점 규칙·α=1·상한 없음·분리형·2단계 …)
    │   ├─ alpha/ arrival/ startcheck/ startadmit/ nowonly/   고정 α 짝 · 비교 설계들
    │   ├─ azure/          Azure 워크로드 전부 (논문 기본 설정은 예비 용량 0인 rho_0 · rho0_a1, joint는 예비 용량 3)
    │   ├─ cap/ hetero/ rate/ skew/ arrive/ phi/ horizon/ lag1/ lnet/ forecast/ transfer/ rho/ rho0/ seed/ nolook/ herd/ grid/
    │   │                  민감도·변형 (상한, 리전별 상한, 도착률, 미룰 몫, 지평, 선견, RTT 한도, 예약, 시드 …)
    │   ├─ offline/        오프라인 하한 · priors/ 선행 정책 · analysis/ 짝·신뢰구간 JSON
    │   ├─ queues/         실험 큐(wave*.txt, *.q)와 실행 스크립트(runq.sh 등)
    │   ├─ logs/           실행 로그
    │   └─ _buggy_1018*/   버그로 버린 결과 (쓰지 말 것)
    └─ job/ oracle/ capacity_sweep*/ sensitivity/ scalability/   v1 실험 결과
```
</details>

<details>
<summary>paper/ (논문)</summary>

```
paper/
├─ (CAST_JOK_v2.docx · .pdf) 조립할 때만 잠깐 생기는 작업 자리 (git 밖)
├─ 정리.txt                  작업 기록 · 폴더안내.txt 자세한 안내
├─ v3/   CAST_JOK_심사용(제출본) · CAST_JOK_교수님(교수님 수정본) · CAST_JOK_v3_full · 원고/ · 그림/ · 수정사항.txt
├─ v2/   CAST_JOK_v2_전체판(이전 판) · 스토리 3쪽 · 피드백 대응표 · 원고/(txt 원고·식) · 보관/(회차판·10쪽 판·모의 심사·설계)
├─ v1/   CAST_JOK_v1.docx·pdf · 피드백 · 문서/ · 보관/
├─ tools/     build_v2_docx.py(txt → docx 조립) · build_omml_v2.py(식) · overlap_check.py · word_to_pdf.applescript · v1 도구
├─ diagram/   그림과 생성 스크립트 gen_*.py
└─ 참고/      선행 논문 PDF · JOK 규정
```
</details>

---

## Impact

| | |
|---|---|
| **−71.93 % · −51.35 %** | 8개 리전의 2025년 시간별 평균 배출계수를 이용한 시뮬레이션. 합성 워크로드 143,200건과 Azure VM 기록 기반 워크로드 143,165건에서, 모든 작업을 제출 리전에서 즉시 실행하는 기준 대비 |
| **상한 초과·마감 위반 0건** | 기본 설정에서 두 워크로드 모두. 마감만 하드 제약이고, 리전 동시 실행 상한은 초과량에 가장 큰 페널티를 부과하는 소프트 제약 |
| **+0.96 %p · +2.53 %p** | 고정 가중치로 평균 왕복 지연 시간을 맞춘 도착 시 확정 방식 대비 절감률 차이(합성 · Azure, 95 % 신뢰구간 0.51~1.46 · 1.68~3.42) |
| **필요 용량 17 대 129** | 합성 워크로드에서 탄소만 고려한 CAST(α=1)는 24시간 예측만으로 95.65 %를 절감해, 1년치 실측 탄소집약도를 미리 알고 용량 제약이 없는 Sukprasert 등의 정책(96.63 %)과 0.98 %p 차이 |

---

## Background

**같은 1 kWh라도 언제 어디서 쓰느냐에 따라 배출량이 크게 차이 납니다.** 본 연구의 8개 리전에서 2025년
평균 탄소집약도는 인도 543.2 gCO₂/kWh, 프랑스 13.6 gCO₂/kWh로 약 40배 차이가 나고, 같은 리전 안에서도
발전원 구성에 따라 시각마다 달라집니다.

배출을 줄이는 방법은 두 가지입니다. 탄소집약도가 낮은 **리전**으로 보내는 공간 이동과, 탄소집약도가 낮은
**시각**으로 미루는 시간 이동입니다.

두 축을 함께 쓰면 리전 용량이 새 제약이 됩니다. 많은 작업이 같은 저탄소 리전과 시각을 고르면 그 리전의
동시 실행 상한을 넘기 쉽습니다. Sukprasert 등은 두 축을 결합해 절감의 최대치를 분석했지만 리전 용량은 두지
않았습니다. 이 정책을 본 연구의 합성 워크로드에 그대로 적용하면 **작업 건수의 99.75 %가 프랑스 한 리전에
몰리고**, 위반 없이 실행하려면 한 리전에서 129개를 동시에 실행해야 합니다. 모든 작업을 제출 리전에서 즉시
실행할 때의 최대 동시 실행 수(기준 피크 13)의 9.9배입니다.

용량을 고려한 Caspian은 마감을 목적함수의 페널티로 완화했습니다. 용량과 마감을 함께 보장하는 Zanotto 등의
방식은 작업이 도착할 때 배정을 확정하고, 그 배정을 이후에 다시 조정하지 않습니다.

### 선행 정책과의 비교 (합성 워크로드)

<div align="center">
<img src="paper/diagram/v3r_fig7_capacity.png" width="420"/>
</div>

| 정책 | 절감률 | 평균 RTT (ms) | 필요 용량 | 상한 위반 | 마감 위반 |
|---|---:|---:|---:|---:|---:|
| Sukprasert | 96.63 % | 121.3 | 129 | 61,539 | 0 |
| Caspian | 67.54 % | 84.5 | 34 | 1,538 | 5,582 |
| **CAST** | **71.93 %** | **47.5** | **17** | **0** | **0** |

두 선행 정책은 원 논문의 방식을 같은 자료로 다시 구현했고, 모든 정책을 같은 배출 계산 방식으로 평가했습니다.
필요 용량과 상한 위반은 모든 정책에서 CAST와 같은 동시 실행 작업 수 기준으로 셉니다.

Sukprasert 등의 정책은 1년치 실측 탄소집약도를 미리 안다고 가정하고 절감의 최대치를 구하는 분석입니다.
탄소만 고려한 CAST(α=1)는 24시간 예측만으로 상한 17 이내에서 95.65 %를 절감해 그 차이가 0.98 %p입니다.
Caspian은 마감을 페널티로 다루므로 5,582건(3.90 %)이 마감을 넘깁니다. 또한 한 슬롯에 배정한 작업들의 실행
시간 합만 용량 이내로 제한하므로, 동시 실행 수로 세면 짧은 작업들이 같은 순간에 몰려 상한 17을 넘습니다.

상한 17은 기준 피크 13의 1.25배를 올림한 값이며 모든 리전에 같게 적용합니다(Azure 워크로드는 기준 피크 34,
상한 43). 클라우드 사업자가 리전별 설비 규모를 공개하지 않으므로 상한은 실험 변수로 두었습니다.

절감률은 필요 용량, 상한 위반 건수와 함께 같은 기준으로 보고합니다.

---

## Architecture

<div align="center">
<img src="paper/diagram/v3r_fig1_architecture.png" width="880"/>
</div>

탄소집약도 예측기(LSTM)는 리전별로 과거 168시간의 자료를 입력받아 향후 24시간의 탄소집약도를 예측합니다.
로드밸런서는 작업마다 실행할 리전 후보와 지연 비용을, 스케줄러는 시작 슬롯 후보와 탄소 비용을 만들고, 통합
배정이 두 후보를 결합해 (리전, 시작 시각) 쌍을 하나의 최적화 문제에서 함께 고릅니다.

이 문제는 1시간마다 대기 작업 전체를 대상으로 다시 풉니다. 이번 슬롯에 시작하는 배정(i = 0)만 확정해 리전별
실행 현황 n<sub>r</sub>(κ)에 반영하고, 나중에 시작하도록 정해진 작업(i ≥ 1)은 다음 슬롯에서 새 예측으로 다시
배정합니다. 다음 슬롯은 갱신된 실행 현황으로 리전별 잔여 용량을 계산합니다.

**배정은 예측값으로 결정하고, 배출량은 실측값으로 계산합니다.**

네 모듈은 서로의 내부 구현을 모릅니다. `interface/`가 주고받는 데이터 형식만 정의하는 경계 계층이라,
한쪽 구현이 바뀌어도 계약만 지키면 나머지는 손대지 않습니다.

| 모듈 | 책임 | 산출물 |
|---|---|---|
| [`carbon_forecast_lstm/`](carbon_forecast_lstm/) | 리전별 향후 24시간 탄소강도 예측 | `{region: [24 × gCO₂/kWh]}` |
| [`load_balancer/`](load_balancer/) | 작업 자료(합성·Azure)와 리전 간 왕복 지연 행렬, v1 로드밸런서 | `jobs.csv` · `jobs_azure.csv` · `latency_8x8.csv` |
| [`scheduler/`](scheduler/) | CAST 통합 배정: **어느 리전**에서 **언제** 실행할지 함께 결정 (`joint.py`) | `scheduled_start` · `carbon_emitted` · `slo_satisfied` |
| [`interface/`](interface/) | 모듈 간 데이터 계약 + 통합 대시보드 | `regions.py` · `carbon_forecast_api.py` · `lb_assignment.py` |

ROS 같은 런타임 없이 Python 패키지 네 개로 나누었습니다. 실험을 명령 한 줄씩 실행하고 결과를 파일로 남겨야 해서,
프로세스를 나누는 것보다 **데이터 계약을 고정하는 쪽**을 택했습니다.

---

## Contributions

### 매시간 다시 풀고, 이번 슬롯에 시작하는 배정만 확정한다

CAST는 1시간마다 대기 작업 전체의 실행 리전과 시작 시각을 함께 재최적화하고, 이번 슬롯에 시작하는 배정만
확정합니다. 생산 계획과 모형 예측 제어에서 쓰는 롤링 호라이즌(rolling horizon) 구조입니다.

슬롯마다 가중치 후보 11개(α = 0, 0.1, …, 1)마다 배정 변수를 0~1로 완화한 선형 계획(LP)을 풉니다.
선택된 후보의 해에 비정수 배정 변수가 있으면 그 가중치에서 혼합 정수 계획(MILP)으로 다시 풉니다. 후보의 비용은
정규화한 탄소 비용과 지연 비용을 α로 가중합한 뒤 실행 시간을 곱한 값입니다.

배정의 확정 시점만 작업 도착 시점으로 바꾼 비교 방식과, 고정 가중치로 평균 왕복 지연 시간을 맞추어 비교했습니다.
CAST의 절감률이 합성 워크로드에서 **0.96 %p**(95 % 신뢰구간 0.51~1.46), Azure 워크로드에서 **2.53 %p**(1.68~3.42)
높았고, 두 방식 모두 상한 위반은 없었습니다. 이 차이는 상한이 빠듯할수록 커져 합성 워크로드의 상한이 13이면
1.46 %p이고, 상한이 26이면 신뢰구간이 0을 포함합니다. 프랑스로 이동한 작업을 독일의 탄소집약도로 계산하는 한계
배출 근사에서는 합성 워크로드의 결과가 역전되어 도착 시 확정 방식이 0.89 %p 덜 배출합니다. 신뢰구간은 평가 기간을 7일 단위 블록으로 재표본추출하는
블록 부트스트랩(2,000회)으로 구했습니다.

배출 하한은 한 주 전체의 실측 탄소집약도와 작업을 미리 알고, 상한 17과 CAST와 같은 왕복 지연 시간 조건에서 한 번에 최적화한 배출량이며, 계절이 다른 네 주에서
비교했습니다. 이상점 규칙을 적용한 CAST는 이 하한보다 3.11~6.49 %p, α=1은 0.33~1.47 %p 더 배출했습니다.

풀이 시간은 슬롯 길이 1시간보다 훨씬 짧습니다. SciPy 1.18.0의 HiGHS를 Apple M1 Max(메모리 32 GB)에서 실행했을 때, 11개 후보를 모두 푸는 시간은 합성
워크로드에서 슬롯당 평균 223 ms, 최대 1,223 ms입니다. 한 슬롯 문제의 변수는 최대 7,848개이고, MILP로 다시
푼 슬롯은 전체의 3.9 %입니다.

### 가중치 α는 슬롯마다 이상점 규칙으로 고른다

<img src="paper/diagram/v3r_fig4_ideal_point.png" width="320" align="right"/>

탄소와 왕복 지연 시간 사이의 가중치 α를 운영자가 미리 정하지 않습니다. 슬롯마다 11개 후보의 배정에서 실행 시간
가중 평균 왕복 지연 시간과 예측 배출량을 구하고, 두 값을 후보 간에 0~1로 정규화합니다. 그러면 두 목적값이 모두
최소인 이상점이 원점이 되고, 원점까지 거리가 가장 가까운 후보를 고릅니다. 상한을 넘기는 후보가 있으면 초과가
가장 작은 후보 가운데에서 고릅니다.

한국에서 제출된 작업 하나를 보면, α=0이면 한국에서 즉시 시작하고 α=1이면 예측 탄소집약도가 가장 낮은
프랑스(12 gCO₂/kWh)에서 시작하지만 왕복 지연 시간이 238 ms에 이릅니다. 이상점 규칙을 적용하면 이 작업은
7시간 뒤 일본에서 시작해, 30 ms의 지연으로 예측 탄소집약도를 352에서 204 gCO₂/kWh로 42 % 낮춥니다.

합성 워크로드에서 이상점 규칙은 전체 슬롯의 89 %에서 0.5 또는 0.6을 골랐고, 평균 대기 시간은 1.47시간으로
α=0을 제외한 모든 고정 α보다 짧았습니다. 절감률은 왕복 지연 시간이 같은 고정 α(0.575)보다 1.86 %p, 평가 이전
첫 주 자료로 정한 고정 α(0.569)보다 0.93 %p 낮습니다. 같은 지연의 고정 α보다 낮은 경향은 예측기, 상한, 작업을
바꾼 합성 9개 조건 중 8개에서 같았고, Azure 워크로드에서는 차이가 신뢰구간 이내였습니다. 0.575는 1년을 모두
실행한 뒤에야 알 수 있는 값이고, 이상점 규칙은 사전 조정 없이 첫 슬롯부터 가중치를 고르며 평균 대기 시간도 이
고정 α(1.63시간)보다 짧습니다.

<br clear="right"/>

### 리전 용량은 페널티로, 마감은 하드 제약으로 둔다

<img src="paper/diagram/v3r_fig9_california.png" width="300" align="right"/>

리전 용량은 대기 중인 모든 작업이 공유하는 제약입니다. 동시 실행 수를 이번 슬롯 안에서는 작업이 시작하는
시점마다, 그 이후로는 미래 슬롯마다 계산하고, 이미 시작한 작업 수와 새로 배정할 작업 수의 합이 상한을 넘는 양에
가장 큰 페널티를 부과합니다. 다음 슬롯에 도착할 연기 불가 작업을 위해 예비 용량(합성 3, Azure 0)을 남겨 둡니다.
마감은 하드 제약이므로, 실행 시간을 제출 시 정확히 알고 마감 안에 시작 후보가 있으면 선택된 배정은 마감을
만족합니다.

이상점 규칙을 적용한 CAST에서 용량 제약만 없애면 합성 워크로드에서 한 리전이 동시에 **63개**, 기준 피크 13의 4.8배를
실행합니다(α=1에서는 9.0배). 합성 워크로드에서 CAST는 상한 17 이내에서 용량 제약이 없는 경우보다 절감률이
**1.46 %p** 낮습니다. 실행 시간이 긴
Azure 워크로드에서는 저탄소 리전의 상한이 먼저 소진되어 이 차이가 11.35 %p로 커집니다.

7월 7일 캘리포니아에서는 탄소집약도가 낮은 현지 9~16시(PDT, UTC 16~23시)에 동시 실행 수가 상한 17에 도달하고,
이때 배정되지 못한 작업은 전후 시각에 시작합니다.

합성 워크로드에서는 상한을 기준 피크의 0.5~3배로 바꾼 경우와 리전별 상한 배치 세 가지에서 모두 위반이
없었습니다. Azure 워크로드에서는 상한을 0.5배(17)로 줄였을 때 465건(0.32 %)이 상한을 초과했고, 465건 모두
8개 리전이 전부 상한까지 찬 시점에 시작했습니다.

<br clear="right"/>

### 이상점 규칙에서 작업이 이동한 리전

<div align="center">
<img src="paper/diagram/v3_fig6_routing.png" width="560"/>
</div>

합성 워크로드에서 뉴욕, 독일, 인도의 작업은 주로 프랑스로, 텍사스, 일본, 한국의 작업은 주로 캘리포니아로
이동했습니다. 그림의 선 굵기와 비율은 작업 건수 기준이고, 실행 시간 기준으로는 59.0 %가 제출 리전에서 다른 리전으로 이동했고, 프랑스에서 49.2 %, 캘리포니아에서
31.2 %가 실행되었습니다.

α가 커질수록 작업이 저탄소 리전으로 이동해 절감률과 왕복 지연 시간이 함께 늘어납니다. α가 0.4 이하이면 이동한
비율이 실행 시간의 25 % 이하이고, 0.5~0.7 구간에서 작업이 프랑스와 캘리포니아로 이동하면서 절감률이 크게
오릅니다. α=1에서는 실행 시간의 99.9 %가 프랑스에서 실행되고 왕복 지연 시간은 121.3 ms에 이릅니다.

주 실험은 왕복 지연 시간의 상한을 두지 않으므로 리전 간 이동에 유리한 조건입니다. 합성 워크로드의 모든 작업에 50 ms 또는 100 ms의 상한을 적용하면 이상점 규칙의
절감률은 각각 28.41 %, 32.98 %로 내려가고, 100 ms 상한에서는 한국, 일본, 인도의 작업이 캘리포니아와 프랑스로
이동할 수 없습니다.

### 예측기를 바꾸어도 위반은 0건이다

탄소집약도 예측기는 리전별로 독립적으로 학습한 2층 LSTM(hidden size 64, dropout 0.2)입니다. 과거 168시간의
탄소집약도, 무탄소 및 재생 전력 비율, 시각, 요일, 월, 공휴일 여부로 구성한 10개 특성으로 향후 24시간을 한 번에
예측하고, 캘리포니아, 텍사스, 독일은 풍속, 일사량, 기온을 추가로 입력받습니다. 2025년 평균 절대 오차는 LSTM이
26.10 gCO₂/kWh로 24시간 전 같은 시각 값(SN-24h, 25.27)과 비슷합니다. 2024년 11월부터 일간 변동이 두 배 가까이
커진 인도를 제외하면 LSTM은 25.47, SN-24h는 27.24입니다.

예측기를 SN-24h나 완전예지로 바꾸어도 위반은 0건이고, α=1의 절감률은 세 예측기 사이에서 0.3 %p 이내로
차이 납니다. 이상점 규칙에서는 예측기마다 고르는 α가 달라, 완전예지의 절감률(67.20 %)이 LSTM(71.93 %)보다
낮습니다. 두 실행의 α를 서로 바꾸어 적용하면 절감률 차이 4.73 %p의 약 72 %가 α 차이에서 비롯됩니다.

### 실행마다 결과를 남긴다

현재 논문의 실험은 실행 하나가 프로세스 하나입니다. [`scheduler/run_v2.py`](scheduler/run_v2.py)가 실행마다
`scheduler/data/v2/<묶음>/<이름>/`에 `stats.json`과 `jobs.csv.gz`를 남기고,
[`scheduler/tabulate_v2.py`](scheduler/tabulate_v2.py)가 그 결과를 표로 출력합니다. %포인트 차는 반올림한
절감률끼리 차를 구하지 않고 kg 차를 기준 배출로 나눈 뒤 반올림합니다.

```bash
./.venv/bin/python scheduler/tabulate_v2.py main/joint main/joint_a1 main/ignore   # 저장된 결과로 표 출력
./.venv/bin/python scheduler/tabulate_v2.py --glob 'cap/*'                         # 상한 민감도
./.venv/bin/python -m scheduler.run_v2 --name check/joint --engine joint           # 기본 설정 CAST(합성) 다시 실행
```

초기 원고(v1)의 표와 수치는 [`scheduler/reproduce.py`](scheduler/reproduce.py) 하나로 재생성합니다.
함수마다 대응하는 작업 일지 항목 번호를 docstring에 적어 두어, 숫자가 어긋나면 그 항목을 먼저 열면 됩니다.

```bash
./.venv/bin/python -m scheduler.reproduce              # 표만, 수 초
./.venv/bin/python -m scheduler.reproduce --full       # 용량 스윕까지 전부 재계산
./.venv/bin/python -m scheduler.reproduce --sensitivity # 민감도 실험 3종
```

---

## Troubleshooting

아래 두 건은 초기 원고(v1)의 시간 이동 스케줄러에서 생긴 일이며, 수치는 현재 논문과 다릅니다.

### 한 시간 늦은 예측을 보고 있었다 (v1)

- **문제** 용량 인지 온라인 결과가 설명되지 않는 수준으로 낮게 나옴
- **원인** v1 스케줄러(`timeshift.py`)의 후보 채점이 `pred24[h][0]`을 h시의 예측으로 읽었는데 실제로는 **h+1시의 값**. 오프바이원
- **해결** 인덱스 보정 후 전 과정 재실행
- **결과** 63.03 %로 갱신(이전 62.94 %). **완전예지 오라클 10,627.3 kg이 소수점까지 불변**인 것이 회귀 검증이 됨. 오라클은 예측을 쓰지 않으므로 값이 바뀌면 안 된다

### 같은 "기준 배출"에 값이 둘이었다 (v1)

- **문제** 리전별 배출 비중을 계산했더니 논문의 일본 16.3 %가 16.2 %로 나옴
- **원인** 이 저장소에 **회계가 둘**. `integrate_gco2`는 29,182.6 kg, `mean_carbon`은 29,225.6 kg. 논문 정본은 후자인데 앞의 CSV를 집었다
- **해결** `reproduce.py` 46–48행 주석이 정확히 이 함정을 경고하고 있었다. 정본 회계로 재계산
- **결과** 일본 16.2528 → **16.3 %** 로 논문이 맞음. 상위 4개 리전 raw 합도 69.6868 → 69.7 %로 일치

이 문제는 10,805/29,182 = 62.97 ≠ 63.03으로 기존 값과 어긋나 발견했습니다.

### CI가 14개 커밋째 실패하고 있었다

- **문제** 테스트가 Python 3.12 잡에서만 실패. 3.11과 로컬은 통과
- **원인** **PuLP 4.0.0이 `LpVariable(cat=...)`을 없앴다.** 4.0.0은 `requires-python >=3.12`라 3.12 잡만 그걸 받음. `pyproject.toml`에 상한이 없었다
- **해결** `pulp>=2.9,<4`로 고정. 초기 원고(v1)의 수치와 선행 정책 재현(`prior_caspian.py`)을 PuLP 3.x로 냈기 때문에 코드는 PuLP 3.x 기준으로 유지. CAST 본체는 SciPy HiGHS를 씀
- **결과** 3.11·3.12·로컬이 모두 PuLP 3.3.2를 받아 같은 환경이 됨

> Actions 로그는 admin 권한이라 받지 못했습니다. 대신 runs API로 마지막 성공 커밋을 찾고, 그 경계 diff에서
> **테스트와 대상 모듈에 바뀐 줄이 없음**을 확인해 원인을 환경(PuLP 4.0.0)으로 좁혔습니다.

---

## 실행

```bash
# 설치
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"          # LSTM 실모델까지: pip install -e ".[dev,lstm]"

# 저장된 결과로 주요 표 출력
python scheduler/tabulate_v2.py main/joint main/joint_a1 main/ignore

# 초기 원고(v1) 표 재현
python -m scheduler.reproduce

# 통합 대시보드
cast-dashboard                   # http://127.0.0.1:8050
```

> [!NOTE]
> `torch`가 없으면 LSTM은 **더미(사인파+노이즈)로 자동 폴백**합니다. CI도 이 폴백으로 실행됩니다.
> 1년 실험은 2025년 사전 계산된 예측·실측 기록을 쓰므로 torch 없이도 재현됩니다.

---

## 한계

| 한계 | 왜 남아 있나 | 다음 |
|---|---|---|
| **2025년 한 해 자료의 시뮬레이션** | 실제 클러스터 관리 계층과 연동하지 않아, 배정 변경과 작업 이동에 따른 비용을 확인하지 못했다 | 클러스터 관리 계층과 연동해 검증 |
| **이번 슬롯의 도착과 실측 탄소집약도를 미리 안다고 가정** | 캘리포니아, 텍사스, 독일 예측기에는 향후 24시간의 실측 기상값도 넣었다. 이 가정을 제외하면 합성 워크로드의 절감률은 68.88 %로, 예비 용량 0인 기본 설정(72.06 %)보다 3.18 %p 낮고 용량 위반은 없었다 | — |
| **평균 배출계수로 산정** | 프랑스로 이동한 작업을 독일의 탄소집약도로 계산하는 한계 배출 근사에서는 합성 워크로드의 절감률이 38.99 %(Azure 22.37 %)이고, 도착 시 확정 방식과의 우열이 바뀐다 | 한계 배출계수 자료로 다시 평가 |
| **작업 전력을 모두 1 kW로 가정** | 작업별 전력 자료가 없다 | CPU, GPU처럼 자원과 전력 특성이 다른 작업을 용량 제약에 반영 |
| **실행 시간을 제출 시 정확히 안다고 전제** | 실행 시간 예측 오차가 마감 보장에 미치는 영향은 평가하지 않았다 | 실제 클러스터에서 실행 시간 예측 오차의 영향 검증 |
| **주 실험에 왕복 지연 시간 상한이 없음** | 100 ms 상한을 두면 합성 워크로드의 절감률이 32.98 %로 내려간다 | 작업별 왕복 지연 시간 상한 반영 |
| 선행 정책은 같은 자료로 다시 구현 | 원 논문의 수치를 재현하지는 못했다 | — |

Azure 워크로드는 단일 리전의 2019년 Azure VM 기록을 1년 분량으로 연결하고 제출 리전을 8개 리전에 균등하게
배정해 재구성했으므로, 실제 리전별 도착 패턴과 등급 간 상관관계를 반영하지 않습니다.

---

## 문서

| | |
|---|---|
| 모듈별 README | [LSTM](carbon_forecast_lstm/README.md) · [로드밸런서](load_balancer/README.md) · [스케줄러](scheduler/README.md) · [인터페이스](interface/README.md) |

---

## 대상 리전

`US-CAL-CISO` · `US-TEX-ERCO` · `US-NY-NYIS` · `FR` · `DE` · `KR` · `IN` · `JP`

탄소집약도는 Electricity Maps의 2025년 시간별 소비 기준 평균 배출계수이며, 일본과 인도는 국가 단위 구역입니다.

리전 간 지연은 **Azure inter-region round-trip latency** 공식 통계(8×8 대칭 행렬, 최댓값 244 ms ·
비대각 최솟값 12 ms)를 사용합니다. 뉴욕은 Azure 리전이 없어 가장 가까운 버지니아의 값을 사용합니다.

---

## 라이선스

| 대상 | 조건 |
|---|---|
| 소스 코드 | [MIT License](LICENSE) |
| [`paper/`](paper/) (논문·그림·작업 문서) | **저작권 유보** · All rights reserved ([전문](paper/LICENSE)) |

논문은 정보과학회논문지 심사 중입니다. 열람은 자유이나 저자의 사전 허락 없이
복제·재배포하거나 다른 학술지·프리프린트 서버에 제출할 수 없습니다. 인용은 통상의
학술 관행에 따릅니다.

---

## 팀

세 모듈은 담당자별로 독립 개발되었고, `interface/` 계약 계층을 통해 하나의 파이프라인으로 통합되었습니다.

| 영역 | 담당 | 디렉터리 |
|---|---|---|
| ① 탄소강도 예측 (LSTM) | **강희진** ([@heejin116](https://github.com/heejin116)) | [`carbon_forecast_lstm/`](carbon_forecast_lstm/) |
| ② 공간 이동 (ILP 로드밸런서) | **이종하** ([@bell-ha](https://github.com/bell-ha)) | [`load_balancer/`](load_balancer/) |
| ③ 시간 이동 (Time-Shift 스케줄러) | **강동규** ([@donggyu-kang](https://github.com/donggyu-kang)) | [`scheduler/`](scheduler/) |
| 통합 인터페이스 · 데이터 계약 | **김현정** ([@HyeonJeong-S](https://github.com/HyeonJeong-S)) | [`interface/`](interface/) |
