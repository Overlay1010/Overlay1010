<!-- Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=%EC%95%88%EB%85%95%ED%95%98%EC%84%B8%EC%9A%94%2C%20%EC%B5%9C%EC%84%B1%EC%9A%B1%EC%9E%85%EB%8B%88%EB%8B%A4%20%F0%9F%91%8B&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=38" width="100%"/>

<p align="center">
  <img src="https://github.com/Overlay1010.png?size=320" width="160" alt="최성욱" />
</p>

<p align="center">
  <a href="https://github.com/Overlay1010">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=AI+Engineer+%C2%B7+LLM+Application+Developer;Data+%E2%86%92+Model+%E2%86%92+Service;RAG+%7C+AI+Agent+%7C+Machine+Learning;Python+%7C+FastAPI+%7C+React" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="#-소개">소개</a> ·
  <a href="#-프로젝트">프로젝트</a> ·
  <a href="#-기술">기술</a> ·
  <a href="#-교육">교육</a> ·
  <a href="#-연락처">연락처</a>
</p>

## 🙋 소개

**최성욱 | AI 서비스 개발자**

데이터를 모으고 모델을 만든 뒤, 그 모델을 API와 화면까지 이어 실제로 쓰는 서비스로 만듭니다.
다섯 프로젝트에서 LLM 에이전트, 머신러닝·딥러닝 모델, 백엔드 서버, 웹·앱 화면을 직접 만들었습니다.

| 분야 | 직접 한 일 |
|---|---|
| LLM·에이전트 | LangGraph로 주간 학습 콘텐츠를 만드는 15단계 생성 파이프라인, 이력서 기반 공고 추천 RAG, 말을 듣고 편집 도구를 골라 MIDI를 고치는 에이전트 |
| 머신러닝 | 카드 고객 이탈 조기경보 회귀 모델(AUC 0.63 → 0.73), 아파트 적정가 LightGBM 모델(오차율 5.19%), 데이터 누수·시점 검증 |
| 딥러닝 | 오디오 → 음표 변환 모델(Basic Pitch)을 합성 데이터로 이어서 학습해 앱에 적용(조성 맞힘 63 → 69/88곡), RunPod GPU에서 트랜스포머 보정층 모델 학습(채택 기준을 못 넘어 넣지 않음) |
| 백엔드 | FastAPI AI 서버(답변 판정·되묻기, 공고 추천), Kotlin·Spring Boot 학습 서버, 분석 API |
| 프론트엔드·앱 | React 학생 화면 13개, Flutter 앱을 React 웹으로 전환, 지도 화면(Leaflet), Expo로 iOS·Android 앱 빌드 |

일하는 방식

- LLM에는 판단이 필요한 일만 맡기고, 결과는 코드가 원문과 대조합니다. 원문에 없는 근거는 서버에서 버립니다.
- 통과 기준을 실측 전에 정하고, 같은 코드를 여러 번 돌려 측정 흔들림부터 잽니다.
- 구현에는 AI 코딩 도구(Claude Code)를 쓰고, 무엇을 만들지와 결과 검증은 직접 정합니다.

---

## 🚀 프로젝트

> 숫자는 모두 개발 단계에서 정해 둔 평가 세트·데이터로 잰 값입니다. 괄호 안은 잰 개수나 비교 기준입니다.

### 1. 사고뭉치: 초등 서술형 사고력 학습 서비스

`팀 6명` `2026.10 ~ 12` `SK네트웍스 AI 캠프 최종 프로젝트` · [저장소](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-3TEAM) · [발표 자료](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-3TEAM/blob/develop/docs/presentation/presentation_%EC%B5%9C%EC%A2%85%EC%95%88.pdf)

초등 3~6학년이 이야기 속 미션에 답하면 AI 캐릭터가 이유를 되묻고, 학부모는 그 기록을 AI 상담과 주간 리포트로 봅니다.

- **내 역할** 주간 테마 생성 파이프라인(LangGraph, 15단계) 혼자 설계·구현, 서술형 답 판정·되묻기 API, 학생 학습 서버(Kotlin)
- **결과** 지난 학습 기록 검색에서 다른 주 기록이 섞이던 비율 **0.108 → 0** (질문 120개), 재현율 Recall@3 **0.63 → 0.98** (기록 있는 질문 82개)
- **결과** 되묻기 최악 응답 약 62초 → 전체 마감 **33초** (호출 쪽 대기 35초 안으로 묶음)
- **기술** Kotlin·Spring Boot, Python·FastAPI·LangGraph, OpenAI·Google Veo, PostgreSQL·pgvector·RabbitMQ, React·TypeScript

### 2. FOvia LXP: 부트캠프 LMS를 학습·취업 지원 서비스로 확장

`팀 5명 → 4명` `2026.09 ~ 10` · [저장소 (React 버전)](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-4th-2Team) · [저장소 (Flutter 버전)](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-3rd-2Team)

학생이 '내 이력서에 맞는 공고'를 찾을 수 있게 학습·취업 지원 기능을 붙이고, Flutter·Firebase 버전을 React·Django·AWS로 다시 만들어 배포했습니다.

- **내 역할** 채용공고 수집기(23,627건), 이력서 기반 공고 추천 RAG, 대화형 공고 검색(LangGraph 에이전트), 이력서 첨삭 속도 개선
- **결과** 추천 후보의 경력·학력 조건 통과율 **41% → 95%** (조건 판정을 검색 단계로 앞당김)
- **결과** 같은 대화형 질문 응답 **39초 → 10.9초**, 이력서 첨삭 **393초 → 138초** (결과 유지, 비용 약 +40%)
- **기술** Python·FastAPI·LangGraph·OpenAI, Pinecone·PostgreSQL(RDS), Django Ninja·React·Expo, AWS EC2·S3·GitHub Actions

### 3. CardOps: 신용카드 고객 이탈 조기경보

`팀 5명, 공동 팀장` `2026.07 ~ 08` · [저장소](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-2nd-4Team) · [배포 사이트](https://cardops-frontend.onrender.com/)

이탈 확률(분류), 예상 대비 실제 거래 차이인 '활동성 갭'(회귀), 고객군(군집)으로 위험 고객을 나눠 부서별 대시보드로 보여 줍니다.

- **내 역할** 활동성 갭 회귀 모델, 분석 API·대시보드, 위험 고객 판정 규칙 보완, 팀원 코드 리뷰·병합
- **결과** R²가 높은 모델 대신 이탈 판별력으로 모델을 골라 활동성 갭 AUC **0.63 → 0.73**, 갭 하위 20%가 잡은 이탈자 **30.9% → 43.7%** (Test 2,026명)
- **기술** Python·scikit-learn·LightGBM·XGBoost, FastAPI·MySQL, React·TypeScript

### 4. CoWrite: 말로 MIDI를 고치는 작곡 에이전트

`개인` `2026.10 ~ 진행 중` · [저장소](https://github.com/Overlay1010/cowrite)

"하이햇 약하게, 살짝 스윙 넣어줘"라고 말하면 에이전트가 편집 도구를 고르고, 코드가 계산한 결과를 원래 소리와 번갈아 들은 뒤 적용합니다.

- **설계** LLM에는 도구 선택과 설명만 맡기고, 음 계산·조성 분석·화음 점검은 직접 만든 엔진이 합니다.
- **결과** 정답이 있는 명령·대화 에이전트 평가 **157/157**
- **결과** 조성 분석 37곡에서 LLM 단독 평균 17곡, 직접 만든 엔진 **25곡** (버그 수정 후 28곡)이라 분석은 엔진에 맡김
- **딥러닝** 오디오를 MIDI로 바꾸는 Basic Pitch 모델의 뒤쪽 6층을 합성 루프로 이어서 학습해, 학습에 안 쓴 평가 묶음에서 모든 지표가 오르고 조성 맞힘 **63 → 69/88곡**. RunPod RTX 4090에서 Slakh2100 600곡으로 큰 모델(합성곱 + 트랜스포머)도 학습했지만, 음 F1은 0.46 → 0.52로 올라도 조성·노래 인식이 떨어지고 3배 느려 넣지 않음
- **기술** Python·FastAPI·Anthropic Claude API(도구 호출), PyTorch·ONNX Runtime·RunPod, React·TypeScript, pytest·자체 LLM 평가 하네스

### 5. JeGap: 서울 아파트 적정가 예측

`개인` `2026.08 ~ 진행 중` · [저장소](https://github.com/Overlay1010/jegap)

공공데이터만으로 거래 시점의 적정가와 80% 범위를 계산해, 호가가 범위의 어느 쪽인지 지도 화면으로 보여 줍니다.

- **내 역할** 데이터 수집부터 Feature·모델·서빙 패키지·API·지도 화면까지 혼자 진행
- **결과** 오차율 **5.19%**, 같은 단지·면적 직전 실거래가를 그대로 쓸 때(6.67%)보다 낮음
- **검증** 모든 Feature에 거래 시점 공표 규칙을 걸고(201개), 서빙 값이 학습 값과 같은지 234,302행으로 테스트
- **기술** Python·LightGBM·Optuna, FastAPI·PostgreSQL, React·Leaflet
- **상태** LLM 상담과 배포는 설계 단계입니다.

### 그 밖의 프로젝트

- [서울시 공영주차장 통합 정보 서비스](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-1st-6Team) `팀 4명` `2026.06 ~ 07`: 공공데이터·리뷰 기반 주차장 비교, DB 설계·Streamlit 화면 담당

---

## 🛠 기술

**언어**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white"/>
</p>

**AI / ML**

<p>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge&logo=xgboost&logoColor=white"/>
  <img src="https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
</p>

**LLM·에이전트**

<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white"/>
</p>

**백엔드**

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
</p>

**프론트엔드**

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white"/>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
</p>

**데이터베이스**

<p>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
</p>

**도구·인프라**

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
</p>

---

## 🎓 교육

- **SK네트웍스 Family AI 캠프 34기** 수료 (2026.06 ~ 2026.12)
- **한양사이버대학교** 응용소프트웨어학과 졸업 (2024.03 ~ 2026.02)
- **수원과학대학교** 실용음악학과 졸업 (2015.03 ~ 2017.02): CoWrite의 화성 분석 엔진에 음악 전공 경험을 살렸습니다.

---

## 📫 연락처

- Email: overlay1010@gmail.com
- GitHub: [github.com/Overlay1010](https://github.com/Overlay1010)

<!-- 🐍 잔디 먹는 뱀 (.github/workflows/snake.yml → output 브랜치) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Overlay1010/Overlay1010/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/Overlay1010/Overlay1010/output/github-snake.svg" />
  </picture>
</p>

<!-- Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%"/>
