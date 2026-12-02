# YOON DONGMIN

**Software Engineer | AI Engineering · Data Engineering · GPU Infrastructure**

데이터가 수집되는 환경부터 모델의 평가 결과까지, 신뢰할 수 있는 AI 연구·개발 환경을 만드는 데 관심이 있습니다. 아주대학교 인공지능학과 대학원에서 GPU 연구 인프라 구축, 멀티모달 데이터 품질 검증, 모델 개발 및 평가를 수행했습니다. 이후 공공기관에서 운영 데이터의 품질을 관리하고 분석 결과를 실제 운영 개선으로 연결했습니다.

[![Technical Blog](https://img.shields.io/badge/Technical_Blog-24292F?style=flat-square)](https://jayden-note.tistory.com/)
[![Publication](https://img.shields.io/badge/Publication-Electronics-315C91?style=flat-square)](https://doi.org/10.3390/electronics13193913)
[![Repositories](https://img.shields.io/badge/GitHub-Repositories-24292F?style=flat-square&logo=github&logoColor=white)](https://github.com/YDM-dev?tab=repositories)
<!-- 최종 Notion 공개 URL 확정 후 여기에 Portfolio 링크를 추가하세요. -->

## Core Competencies

| 핵심 역량 | 경험 |
| :--- | :--- |
| **데이터 품질 중심 문제 해결** | 정형·비정형 데이터 수집 및 품질 검증, 오류 복구, AI 모델 개발·평가, 실험 재현성 관리 |
| **서버 인프라 구축 및 운영** | 온프레미스·클라우드 GPU 확보, Linux·Docker 실행환경 구성, 접근 제어 및 공동 자원 관리 |
| **원활한 커뮤니케이션** | 다학제 연구진 협업, 실험 SOP 및 기술 문서 작성, 데이터 기반 운영 개선, 대외 기술 시연 |

## Selected Projects

| Project | Key Results | Repository |
| :--- | :--- | :--- |
| **AI Research Infrastructure** | RTX A5000 12장, 연구원 14명, NIPA 2년 연속 선정 | 아래 기술 소개 |
| **RAPA · AEVDES** | AV 388쌍 → 244개 분석 발화, 생체신호 CSV 183개 QC | [Code](https://github.com/YDM-dev/RAPA_AEVDES) |
| **ITRC · NLP Research** | 리뷰 115,531건, 장르 28 → 7개, SCI(E) 제1저자 | [Code](https://github.com/YDM-dev/itrc) · [Paper](https://doi.org/10.3390/electronics13193913) |
| **Gimpo Youth Center Analytics** | 방문 기록 1.67배, 수강 집계 1.39배, 평가 D → B 기여 | [Code](https://github.com/YDM-dev/gimpo-youth-center-analytics) |

## 01. AI Research Infrastructure

**고성능 GPU 기반 AI 연구 인프라 구축 및 운영**  
아주대학교 DBDC Lab · NIPA 고성능 컴퓨팅 지원사업

CPU 서버 3대만 운영하던 연구실에 GPU 연구 환경을 구축하고, 도입 이후 발생한 실행환경 충돌과 자원 점유 문제를 해결하기 위한 공동 운영 절차를 수립했습니다.

| RTX A5000 | Cloud A100 | Shared users | NIPA |
| :---: | :---: | :---: | :---: |
| **12 GPUs** | **6 GPUs / year** | **14 researchers** | **2년 연속 선정** |

![연구원 14명의 GPU 공동 운영 구조](assets/gpu-shared-operation.png)

**주요 수행 업무**

- 서버 견적 조사, 전력·냉각·설치 환경 검토 및 학교 전기팀과의 설치 협업. RTX A5000 8장 초기 도입 후 4장 증설.
- Ubuntu Linux 및 고정 IP 환경 구성, Docker 기반 연구원별 실행환경 분리.
- GPU 번호 미지정으로 발생한 자원 점유 충돌을 분석하고 GPU 번호 지정, NAS 공유 Excel 및 Slack 기반 점유 현황 관리 절차 수립.
- iptables IP 화이트리스트, SSH 접근 제어 및 공용 서버 변경 관리 규칙 적용.
- NIPA 지원사업을 통해 Kakao·KT Cloud A100 자원을 연도별로 확보하고 계정별 GPU 할당, 학습 세션 및 PyTorch·CUDA 실행환경 운영.

<details>
<summary><b>Engineering Decisions — 왜 이러한 운영 방식을 선택했는가?</b></summary>

### 실행환경 충돌과 자원 점유 충돌을 구분

Docker로 사용자별 라이브러리 및 실행환경을 분리하더라도, GPU 선택이 겹치면 동일 장치의 자원 점유 충돌은 발생할 수 있습니다. 따라서 실행환경 분리와 GPU 번호 지정 절차를 함께 운영했습니다.

![GPU 번호 지정 절차를 통한 충돌 대응](assets/gpu-conflict-resolution.png)

### 운영 규모에 맞는 자원 공유 방식

14명의 연구원이 활용하는 환경에서 별도의 작업 큐 스케줄러를 개발하는 대신, NAS 공유 문서와 Slack을 이용하여 사용 현황과 종료 여부를 공유하고 GPU 사용 규칙을 표준화했습니다. 서버 변경 관리와 네트워크 접근 제어를 별도로 운영하여 공용 환경의 변경 영향을 관리했습니다.

![운영 문제별 기술 선택](assets/gpu-engineering-decisions.png)

**개인 기여도(자체 산정):** 온프레미스 구축·운영 70%, 클라우드 자원 확보·운영 90%.

</details>

`Linux` `Ubuntu` `Docker` `CUDA` `iptables` `GPU Resource Management`

## 02. RAPA · AEVDES

**한국어 멀티모달 공감 표현 데이터셋 구축 및 AI 모델 검증**  
[Repository](https://github.com/YDM-dev/RAPA_AEVDES) · [Data QC](https://github.com/YDM-dev/RAPA_AEVDES/blob/main/docs/quality_control.md) · [Evaluation](https://github.com/YDM-dev/RAPA_AEVDES/blob/main/docs/evaluation.md)

가상인간과의 자유 응답 인터뷰에서 수집한 음성·영상·시선·뇌파·생체신호를 활용하는 연구입니다. 2023년 RAPA 사업에서는 인터뷰 실험 환경을 구축하고 데이터 수집·품질 관리 절차를 정리했습니다. 후속 AEVDES 연구에서는 수집 데이터의 품질을 검증하고 음성·영상 기반 다중라벨 공감유형 분류 모델을 구현·평가했습니다.

| 원본 AV | 고유 음성 발화 | 최종 분석 발화 | 분석 참가자 | 생체신호 QC |
| :---: | :---: | :---: | :---: | :---: |
| **388쌍** | **333개** | **244개** | **29명** | **183 CSV** |

![AEVDES 데이터 정제 과정](assets/aevdes-dataset-refinement.png)

**주요 수행 업무**

- OBS·MATLAB EEG·NeuLog 기록 환경 구성, 매크로 기반 기록 시작 자동화 및 실험 운영 SOP 구축.
- SHA-256 기반 동일 음성 식별, FFprobe 미디어 정보 검사, FFmpeg 기반 무음 확인 및 원본 영상 재절단을 통한 고유 발화 10개 복구.
- EEG·BPM·GSR CSV의 측정 기록 및 이상 신호 검사. 최종 AV 분류 모델의 입력은 음성·영상으로 구성.
- RAVDESS Full·Small 벤치마크 실험 및 eGeMAPS·ADV 음향 특징, YuNet 기반 얼굴 랜드마크·기하 특징 활용.
- Logistic Regression 및 유형별 가중치 기반 Late Fusion 다중라벨 분류 모델 구성.
- 참가자 단위 데이터 분할, GroupKFold 및 OOF 평가, 모델·임계값 고정과 특징 캐싱을 통한 재현성 관리.

<details>
<summary><b>Data Engineering — 멀티모달 수집과 품질 검증</b></summary>

개별 수집 프로그램을 수동으로 실행하는 과정에서 기록 시작 시점 편차와 장비 설정 오류가 발생할 수 있었습니다. 기록 시작 버튼을 매핑하여 반복 조작을 줄이고, 장비별 설정 및 저장 절차를 SOP로 정리했습니다. 기록 시작 자동화는 하드웨어 수준의 완전한 시간 동기화와 구분합니다.

![수집 모달리티와 실제 AV 모델 입력 범위](assets/aevdes-modalities.png)

| 품질 이슈 | 대응 방법 |
| :--- | :--- |
| 동일 음성 중복 | SHA-256 기반 식별 및 고유 발화 ID 관리 |
| 미디어 파일 정합성 | FFprobe 기반 파일 정보 확인 |
| 무음 발화 | FFmpeg 검사, 원본 영상에서 해당 구간 복구 |
| 생체신호 기록 누락·이상 | CSV 측정 행 및 EEG 평탄 신호 확인 |

</details>

<details>
<summary><b>Model Architecture — 음성·영상 특징 추출과 Late Fusion</b></summary>

```mermaid
flowchart LR
    A[Audio] --> B[eGeMAPS]
    A --> C[ADV]
    V[Video] --> D[YuNet landmarks]
    D --> E[Local geometry]
    B --> F[Logistic regression]
    C --> F
    E --> F
    F --> G[Class-wise late fusion]
    G --> H[Multi-label prediction]
```

YuNet은 공감유형 분류기가 아니라 얼굴 검출 및 5개 랜드마크 추출에 사용합니다. 추출한 좌표로 얼굴 기하 특징을 구성하고, 음성·영상 분기별 분류 점수를 유형별로 결합했습니다.

| Label | Audio | Video |
| :---: | :--- | :--- |
| 03 | eGeMAPS · 50% | Local geometry · 50% |
| 04 | ADV · 75% | Local mean geometry · 25% |
| 05 | eGeMAPS · 50% | Local geometry · 50% |

유형별 가중치는 모델 개발 단계에서 선택한 설정입니다. 모달별 점수를 따로 확인하고 유형별 결합을 조정할 수 있도록 점수 수준의 결합 구조를 사용했습니다.

</details>

<details>
<summary><b>Evaluation & Reproducibility — 데이터 누수 방지와 평가 설계</b></summary>

인터뷰 발화 단위의 무작위 분할 대신 동일 인물이 서로 다른 평가 집합에 중복되지 않도록 참가자 단위로 분할했습니다.

| Split | Participants | Utterances | Purpose |
| :--- | ---: | ---: | :--- |
| TRAIN | 20 | 167 | 모델 개발 및 5-Fold GroupKFold |
| VAL | 4 | 36 | 별도 평가 |
| TEST | 5 | 41 | 고정 모델 평가 |

![참가자 단위 분리와 GroupKFold 평가 구조](assets/aevdes-grouped-validation.png)

- TRAIN 내부 교차검증에서 OOF 예측을 생성하고 Macro F1, mAP 및 유형별 성능을 분석했습니다.
- 모델 선택 과정의 OOF 결과와 별도 평가 결과를 구분했습니다.
- 학습 참가자 규모별 평가를 수행하고 04 유형의 표본 수와 분류 성능을 검토하여 추가 데이터 확보 및 주석 품질 개선 방향을 도출했습니다.
- 입력 데이터와 특징 캐시의 무결성 확인, 모델 계수·가중치·임계값 저장 및 고정 모델 추론을 통해 재실행 가능성을 관리했습니다.

![실험 재현성 관리 절차](assets/aevdes-reproducibility.png)

공개 저장소에는 특징 기반 평가 파이프라인, 합성 데이터 예제 및 테스트가 포함되어 있습니다. 합성 예제 실행 검증은 원본 연구 성능의 재현과 구분합니다.

**개인 기여도(자체 산정):** 70%.

</details>

`Python` `FFmpeg` `OpenCV` `Scikit-learn` `Multimodal AI` `GroupKFold` `Model Evaluation`

## 03. ITRC · VR User Experience Analysis

**NLP 기반 VR 사용자 경험 분석 및 UX 인사이트 도출**  
[Repository](https://github.com/YDM-dev/itrc) · [Publication](https://doi.org/10.3390/electronics13193913)

VR 콘텐츠의 평점만으로는 장르별 사용자 경험이나 반복적으로 발생하는 불편 요인을 충분히 설명하기 어렵습니다. Meta Quest Store의 사용자 리뷰를 분석하여 장르별 UX 특성을 구조화하고 개선 방향을 도출했습니다.

| VR 콘텐츠 | 원본 사용자 리뷰 | 장르별 분석 행 | 장르 재분류 |
| :---: | :---: | :---: | :---: |
| **157개** | **115,531건** | **327,320행** | **28 → 7개** |

![NLP 데이터 처리 및 분석 파이프라인](assets/itrc-nlp-pipeline.png)

**주요 수행 업무**

- Selenium·BeautifulSoup 기반 Meta Quest Store 콘텐츠 및 영문 리뷰 수집.
- 콘텐츠별 다중 장르 관계 정규화 및 텍스트 전처리. 327,320행은 장르 관계를 확장한 분석 행으로 원본 리뷰 수와 구분합니다.
- Word2Vec 기반 의미 표현과 K-means 장르 재분류. Silhouette Score로 군집 수를 검토하여 7개 대표 범주 선정.
- LDA 토픽 모델링과 Coherence·Perplexity 및 토픽 해석 가능성을 고려한 평가.
- 장르별 토픽 및 사용자 경험 특성 분석, 논문 초안 작성과 연구 결과 정리.

<details>
<summary><b>Research Decisions — 왜 군집화와 토픽 모델링을 사용했는가?</b></summary>

원본 장르는 콘텐츠별로 복수 선택될 수 있어 단순 장르별 키워드 집계만으로는 비교가 어렵습니다. Word2Vec 기반 의미 표현과 장르 특성을 활용해 장르를 재분류하고, 대표 범주별 LDA 토픽을 분석했습니다.

![Silhouette Score 기반 군집 수 평가 및 장르 재분류](assets/itrc-genre-clustering.png)

| 단계 | 방법 | 목적 |
| :--- | :--- | :--- |
| 텍스트 전처리 | 정규화·불용어·표제어 처리 | 리뷰 분석을 위한 입력 정비 |
| 의미 표현 | Word2Vec | 표현 간 문맥적 유사성 고려 |
| 장르 재분류 | K-means·Silhouette Score | 비교 가능한 대표 범주 구성 |
| 토픽 분석 | LDA·Coherence·Perplexity | 장르별 주요 UX 특성 식별 |

멀미, 이동 방식, 트래킹, 조작 및 몰입 경험 등 장르별로 반복되는 사용자 경험 요인을 분석하고 개선 방향을 제안했습니다. 이러한 제안은 리뷰 기반 분석 결과이며 실제 제품 개선 효과의 측정값은 아닙니다.

공개 분석 코드는 입력 검증, 설정 기반 모델 실행, 평가 지표 저장과 예제 데이터 실행을 지원합니다.

**개인 기여도(자체 산정):** 90%.

</details>

**Research Outcomes:** SCI(E) 학술지 *Electronics* 제1저자 논문 게재(2024) · BK21 우수논문상 수상.

`Python` `NLP` `Word2Vec` `K-means` `LDA` `Text Mining`

## 04. Gimpo Youth Center Analytics

**다중 거점 출결 데이터 표준화 및 프로그램 운영 성과 분석**  
김포시청 일자리정책과 · 2025.11–2026.06  
[Repository](https://github.com/YDM-dev/gimpo-youth-center-analytics) · [Metric Definitions](https://github.com/YDM-dev/gimpo-youth-center-analytics/blob/main/docs/metric_definitions.md)

민간위탁에서 직영으로 전환된 청년지원센터의 분산된 출결·운영 기록을 정비하고, 운영 지표와 기관 평가자료를 산출했습니다. 분석한 지역별 이용 현황과 강좌 이수 패턴을 프로그램·거점 운영 및 홍보 개선에 활용했습니다.

| 2025 방문 기록 | 2025 수강 집계 | 거점 |
| :---: | :---: | :---: |
| **5,403건** | **1,620건** | **본원 + 외곽 6곳** |

![다중 거점 운영 데이터 수집 및 표준화](assets/gimpo-data-flow.png)

**주요 수행 업무**

- 수기 출결 기록 전산화, 거점별 데이터 입력 양식 표준화 및 업무 공유 체계 구축.
- 일일 출결 기록 검수, 마감 기준 퇴실시간 결측 보정, 비정상 체류시간 및 시간 순서 확인.
- 지역별 이용 편중, 강좌 이수 현황, 이용자 수요 및 SNS 유입 경로 분석.
- 단기 완결형 교육과정 개편, 외곽 거점 확대, 이용 환경 및 홍보 개선 지원.
- 월별 운영 통계 및 전년 동월 KPI 비교, 기관 평가자료 작성. Python 처리·분석 코드를 기능별로 정리하고 검증 테스트 구성.

| 주요 지표 | 결과 |
| :--- | :--- |
| 3–6월 방문 기록, 전년 동월 대비 | **1.67배** (1,690 → 2,827건) |
| 3–6월 수강 집계, 전년 동월 대비 | **1.39배** (661 → 920건) |
| 프로그램 보고 이수율 | **92.4%** (2026년 1–5월) |
| SNS 유입 비중 | **26.3% → 47.5%** |
| 기관 중간평가 | **D → B등급** 상향에 기여 |

방문 기록은 방문 건수이며 고유 이용자 수와 구분합니다. 비교 가능한 3–6월을 대표 증감 구간으로 사용했습니다. 운영 지표 변화는 센터 전체의 운영 결과로, 개인 분석 업무의 단독 인과 효과를 의미하지 않습니다.

<details>
<summary><b>Data Quality — 실제 운영 규칙을 코드로 정리</b></summary>

일일 검수는 Excel을 활용하여 수행했으며, 업무에서 사용한 처리·분석 규칙을 Python 모듈과 테스트로 정리했습니다.

| 품질 이슈 | 처리 기준 |
| :--- | :--- |
| 퇴실시간 누락 | 업무 마감 시각을 기준으로 보정 |
| 비정상 체류시간 | 허용 체류시간 및 기록 순서 확인 |
| 형식·컬럼 오류 | 별도 상태 분류 및 표준 컬럼 매핑 |
| KPI 비교 기간 | 집계 기준 및 비교 기간 확인 |

![Python 분석 모듈 및 검증 구조](assets/gimpo-python-validation.png)

운영 집계값과 합성 예제를 사용해 데이터 검증, 기준선 분석, 동월 KPI 산출 기능을 확인할 수 있도록 공개 코드를 구성했습니다.

</details>

<details>
<summary><b>Operational Insights — 분석 결과를 운영 개선으로 연결</b></summary>

![지역별 이용 및 강좌 참여 분석을 운영 개선으로 연결한 사례](assets/gimpo-operation-improvements.png)

지역별 참여 편차와 장기 강좌 이탈을 확인하여 외곽 거점 운영 및 단기 완결형 강좌를 확대했습니다. 상반기 50개 강좌 개설, 이용자 수요를 반영한 환경 개선, SNS 유입 채널 다각화에 참여했습니다.

**개인 기여도(자체 산정):** 출결·운영 데이터 관리 및 운영 분석 담당 업무 각 100%.

</details>

`Python` `Pandas` `Excel` `Data Quality` `EDA` `KPI Analysis` `Unit Testing`

## Technical Stack

**AI & Machine Learning**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**Data Engineering & Analytics**  
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square)

**Infrastructure & Development**  
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Experience & Education

| Period | Organization | Role |
| :--- | :--- | :--- |
| 2025.11 – 2026.06 | 김포시청 일자리정책과 | 계약직 · 출결 데이터 관리 및 운영 분석 |
| 2023.03 – 2025.08 | 아주대학교 DBDC Lab | 대학원 연구원 · AI 연구 인프라 및 국가 R&D 과제 |
| 2024.09 – 2024.10 | (주)넷스트림 | 인턴 · RAPA 연계 멀티모달 데이터 처리 및 모델 검증 지원 |

**Education:** 아주대학교 인공지능학과 대학원 · 2025년 8월 졸업

## Research & Publication

**[Analyzing VR Game User Experience by Genre: A Text-Mining Approach on Meta Quest Store Reviews](https://doi.org/10.3390/electronics13193913)**  
*Electronics*, 2024, 13(19), 3913 · SCI(E) · 제1저자

- 2024년 BK21 우수논문상 수상.
- ITRC·RAPA 국가 R&D 과제 참여, 연구진 업무·일정 조율, COEX·KINTEX 연구성과 전시 및 VR 기술 시연.
- [ITRC 워크숍 2024 관련 언론 보도](https://www.joongang.co.kr/article/25293413)
- [CES 2025·2026 혁신상 연계 연구성과 — 참여 연구과제 관련 기관·제품 보도](https://www.kgnews.co.kr/news/article.html?no=872543)

## Technical Notes

| Channel | Contents |
| :--- | :--- |
| [LLM-BASIC](https://github.com/YDM-dev/LLM-BASIC) | NLP, Transformer, LLM 기초 개념 및 기술 학습 자료 |
| [Jayden Note](https://jayden-note.tistory.com/) | AI·NLP 기술 블로그 및 프로젝트 기록 |

## Contact & Links

[GitHub Repositories](https://github.com/YDM-dev?tab=repositories) · [Technical Blog](https://jayden-note.tistory.com/) · [Publication](https://doi.org/10.3390/electronics13193913)
