<!-- Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=%EC%95%88%EB%85%95%ED%95%98%EC%84%B8%EC%9A%94%2C%20%EC%B5%9C%EC%84%B1%EC%9A%B1%EC%9E%85%EB%8B%88%EB%8B%A4%20%F0%9F%91%8B&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=38" width="100%"/>

<p align="center">
  <a href="https://github.com/Overlay1010">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=AI+Engineer+%C2%B7+LLM+Application+Developer;Data+%E2%86%92+Model+%E2%86%92+Service;RAG+%7C+AI+Agent+%7C+Machine+Learning;Python+%7C+FastAPI+%7C+React" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="#소개">소개</a> ·
  <a href="#프로젝트">프로젝트</a> ·
  <a href="#기술">기술</a> ·
  <a href="#교육">교육</a> ·
  <a href="#연락처">연락처</a>
</p>

## 소개

<img align="right" src="https://github.com/Overlay1010.png?size=320" width="140" alt="최성욱" />

**최성욱 | AI 서비스 개발자**

**LLM과 머신러닝으로 실제로 쓸 수 있는 서비스를 만드는 개발자입니다.**

모델 개발부터 서버, 화면, 배포까지 직접 해 왔고, 평가 결과를 근거로 성능을 개선합니다.<br>
복잡한 문제를 단계별로 구조화하고, AI의 판단이 필요한 영역과 코드로 처리할 영역을 구분하여 설계합니다.

### 일하는 방식

🔹 **LLM의 답을 그대로 믿지 않습니다**<br>
LLM이 제시한 근거가 원문에 있는지 코드로 대조하고, 없는 근거는 제외합니다.

🔹 **통과 기준부터 정하고 잽니다**<br>
수정하기 전에 같은 코드를 반복 실행해 점수 편차를 확인하고, 이를 근거로 통과 기준을 정합니다. 기준에 미치지 못한 모델은 서비스에 적용하지 않습니다.

🔹 **무엇을 만들지는 직접 정합니다**<br>
설계와 결과 검증도 제가 맡고, AI 코딩 도구는 구현 속도를 높이는 데 활용합니다.

---

## 프로젝트

> 성능 숫자는 서비스 운영 중이 아니라 개발하면서 평가용 데이터로 잰 값입니다.

| 프로젝트 | 한 줄 소개 | 내가 맡은 일 | 대표 결과 |
|---|---|---|---|
| 사고뭉치 | 초등 서술형 사고력 학습 서비스 | AI 콘텐츠 생성, 답변 판정, 기록 검색 개선 | 기록 검색에 다른 주 기록이 섞이던 비율 **10.8% → 0%** |
| FOvia LXP | 부트캠프 LMS를 학습·취업 지원 서비스로 확장 | 채용공고 추천·검색 AI | 추천 후보의 경력·학력 조건 통과율 **41% → 95%** |
| CardOps | 신용카드 고객 이탈 조기경보 | 활동성 갭 모델, 분석 화면 | 활동성 갭 AUC **0.63 → 0.73** |
| CoWrite | 말로 곡을 만들고 고치는 작곡 에이전트 | 혼자 (기획~평가) | 정답이 있는 명령·대화 평가 **167/169** |
| JeGap | 서울 아파트 적정가 예측·AI 상담 서비스 | 혼자 (데이터~배포) | 오차율 **5.19%** (직전 실거래가를 그대로 쓰면 6.67%) |

### 1. [초등 서술형 사고력 학습 서비스 사고뭉치](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-3TEAM)

`팀 6명` `2026.10 ~ 12` `SK네트웍스 AI 캠프 최종 프로젝트` · [발표 자료](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-3TEAM/blob/develop/docs/presentation/presentation_%EC%B5%9C%EC%A2%85%EC%95%88.pdf)

초등 3~6학년이 이야기 속 미션에 답하면 AI 캐릭터가 이유를 되묻고, 학부모는 그 기록을 AI 상담과 주간 리포트로 봅니다.

🔹 **내가 한 일**<br>
매주 새 이야기와 문제를 만드는 AI 파이프라인(LangGraph)을 혼자 설계하고 구현했습니다.<br>
학생 답에서 LLM이 근거를 찾고 코드가 원문과 대조하는 판정 기능, 이유를 되묻는 API, 학습 서버(Kotlin)를 만들었고 학생 화면(React)은 팀원과 나눠 만들었습니다.

🔹 **해결한 문제**<br>
"10월 첫째 주에 쓴 글"을 찾으면 다른 주 기록이 섞여 나왔습니다. LLM이 하던 날짜 계산을 코드로 옮기고 기간만 묻는 질문은 따로 찾게 해, 섞인 비율을 <b>10.8% → 0%</b>로 낮추고 재현율(Recall@3)을 0.63 → 0.98로 올렸습니다.

🔹 **검증** 팀에서 만든 평가 세트(가상 학생 6명, 질문 120개)로 고치기 전과 후를 같은 절차로 측정

🔹 **기술** Kotlin·Spring Boot, Python·FastAPI·LangGraph, OpenAI·Google Veo, PostgreSQL·pgvector·RabbitMQ, React·TypeScript, AWS EKS

🔹 **상태** AWS에 배포해 시연했고 지금은 운영을 종료했습니다.

<details>
<summary>화면 보기</summary>
<br>
<img src="https://raw.githubusercontent.com/SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-3TEAM/develop/docs/assets/readme/student.png" width="760" alt="사고뭉치 학생 홈 화면" />
</details>

### 2. [부트캠프 LMS를 학습·취업 지원 서비스로 확장한 FOvia LXP](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-4th-2Team)

`팀 4명` `2026.09 ~ 10` · [저장소 (React 버전)](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-4th-2Team) · [저장소 (Flutter 버전)](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-3rd-2Team)

학생이 '내 이력서에 맞는 공고'를 찾을 수 있게 학습·취업 지원 기능을 붙이고, Flutter·Firebase 버전을 React·Django·AWS로 다시 만들어 배포했습니다.

🔹 **내가 한 일**<br>
채용공고 수집기, 이력서에 맞는 공고를 추천하는 RAG, 말로 공고를 찾는 에이전트까지 채용 AI를 맡았습니다.<br>
복습 문제와 코드 튜터를 만들고, Flutter 화면을 React로 옮기는 일도 대부분 맡았습니다.

🔹 **해결한 문제**<br>
추천 후보를 뽑아도 경력·학력 조건에 안 맞는 공고가 절반을 넘었습니다. 조건 확인을 검색 단계로 앞당겨 통과율을 <b>41% → 95%</b>로 올렸습니다.<br>
대화형 질문 응답은 39초 → 10.9초, 이력서 첨삭은 393초 → 138초로 줄였습니다 (첨삭 비용은 약 40% 늘어남).

🔹 **검증** 모델이 매긴 등급을 가리고 사람이 추천 공고를 채점 (이력서 5개의 추천 상위 6건씩, 모두 26건 중 오추천 2건)

🔹 **기술** Python·FastAPI·LangGraph·OpenAI, Pinecone·PostgreSQL(RDS), Django Ninja·React·Expo, AWS EC2·S3·GitHub Actions

<details>
<summary>화면 보기</summary>
<br>
<img src="./assets/fovia-job-recommend.png" width="760" alt="FOvia 이력서 맞춤 공고 추천 화면" />
</details>

### 3. [신용카드 고객 이탈 조기경보 CardOps](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-2nd-4Team)

`팀 5명, 공동 팀장` `2026.07 ~ 08` · [배포 사이트](https://cardops-frontend.onrender.com/)

이탈 확률(분류), 예상 대비 실제 거래 차이인 '활동성 갭'(회귀), 고객군(군집)으로 위험 고객을 나눠 부서별 대시보드로 보여 줍니다.

🔹 **내가 한 일**<br>
고객마다 예상 거래 건수를 예측하고, 실제와의 차이(활동성 갭)로 위험 고객을 찾는 회귀 모델을 만들었습니다.<br>
분석 API와 분석 대시보드를 만들고, 공동 팀장으로 팀원 PR을 병합했습니다.

🔹 **해결한 문제**<br>
처음 모델은 R²가 0.86으로 높았지만 거래 금액이 정답을 거의 알려 주고 있었습니다. 금액을 빼고 이탈 판별력으로 다시 골라 AUC를 <b>0.63 → 0.73</b>으로 올리고, 갭이 가장 낮은 고객 20%만 봐도 찾을 수 있는 이탈자를 전체의 30.9% → 43.7%로 늘렸습니다.

🔹 **검증** 데이터를 학습·검증·Test 60:20:20으로 나누고 Test 2,026명으로 측정

🔹 **기술** Python·scikit-learn·LightGBM·XGBoost, FastAPI·MySQL, React·TypeScript

<details>
<summary>화면 보기</summary>
<br>
<img src="https://raw.githubusercontent.com/SKNETWORKS-FAMILY-AICAMP/SKN34-2nd-4Team/main/docs/design/cardops-dashboard-real-use-theme-v4.png" width="760" alt="CardOps 고객 분석 대시보드 디자인" />
<br>
<sub>대시보드 디자인입니다. 화면 속 이름과 숫자는 예시입니다.</sub>
</details>

### 4. [말로 곡을 만들고 고치는 작곡 에이전트 CoWrite](https://github.com/Overlay1010/cowrite)

`개인` `2026.10 ~ 진행 중`

"멜로디를 바이올린으로 바꿔줘"라고 말하면 에이전트가 편집 도구를 고르고, 코드가 계산한 결과를 원래 소리와 번갈아 들은 뒤 적용합니다. 드럼, 베이스, 반주, 새 멜로디도 말로 만들 수 있습니다.

🔹 **내가 한 일**<br>
기획부터 에이전트, 화성 분석 엔진, 서버, 화면, 평가까지 혼자 만들고 있습니다.<br>
LLM은 편집 도구 선택과 설명만 맡고, 음 계산과 조성 분석은 직접 만든 엔진이 합니다.

🔹 **해결한 문제**<br>
LLM이 37곡의 조성을 모두 맞혔는데, 알고 보니 트랙 이름에 정답이 적혀 있었습니다. 이름을 가리고 다시 재니 LLM은 평균 17곡, 직접 만든 엔진은 25곡이라 분석은 엔진에 맡겼습니다.

🔹 **검증** 정답이 있는 명령·대화 에이전트 평가 **167/169**, 코드는 pytest 707개로 확인

🔹 **딥러닝** 오디오를 MIDI로 바꾸는 Basic Pitch 모델을 추가 학습해, 변환한 곡의 조성을 맞힌 수를 88곡 중 63곡에서 69곡으로 늘렸습니다. GPU로 더 큰 모델도 학습했지만 조성·노래 인식이 떨어지고 3배 느려 넣지 않았습니다.

🔹 **기술** Python·FastAPI·Claude API(도구 호출), PyTorch·ONNX Runtime, React·TypeScript

<details>
<summary>화면 보기</summary>
<br>
<img src="https://raw.githubusercontent.com/Overlay1010/cowrite/develop/docs/demo.gif" width="760" alt="CoWrite에서 말로 곡을 고치고 비교해 듣는 시연" />
</details>

### 5. [서울 아파트 적정가 예측·AI 상담 서비스 JeGap](https://github.com/Overlay1010/jegap)

`개인` `2026.08 ~ 진행 중`

공공데이터만으로 거래 시점의 적정가와 예상 가격 범위(실제 거래의 80%가 들어오도록 잡은 범위)를 계산하고, 호가가 그 범위의 어디쯤인지 지도 화면으로 보여 줍니다.

🔹 **내가 한 일**<br>
공공데이터 수집부터 가격 모델, API, 지도 화면, AI 상담, 배포까지 혼자 만들었습니다.<br>
가격과 정해진 설명은 서버가 계산하고, 자유 질문만 Claude가 답하게 나눴습니다.

🔹 **해결한 문제**<br>
첫 모델은 직전 실거래가를 그대로 쓴 것과 차이가 거의 없었습니다. 같은 집의 직전 거래와 그 뒤 시세 변화를 모델에 넣어 오차율을 <b>5.19%</b>로 낮췄습니다 (직전 실거래가를 그대로 쓰면 6.67%).

🔹 **검증** 거래 시점에 공개된 자료만 쓰도록 Feature 201개에 규칙을 걸고, 서빙 값이 학습 값과 같은지 테스트<br>
AI 자유 질문 30문항을 3회씩 물어 모두 기준 통과 (여섯 번째 평가)

🔹 **기술** Python·LightGBM·Optuna, FastAPI·PostgreSQL·Claude API, React·Leaflet, Docker·k3s·Helm·Terraform·Argo CD

🔹 **상태** AWS에 배포했다가 지금은 닫아 두었습니다. 자동 배포와 집값 자동 갱신은 연습 서버에서 시험했습니다.

<details>
<summary>화면 보기</summary>
<br>
<img src="https://raw.githubusercontent.com/Overlay1010/jegap/develop/docs/images/demo.gif" width="760" alt="JeGap에서 아파트를 찾아 예상 거래가를 보는 화면" />
</details>

### 그 밖의 프로젝트

🔹 [서울시 공영주차장 통합 정보 서비스](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-1st-6Team) `팀 4명` `2026.06 ~ 07`: 공공데이터 수집(824곳), DB 설계, 검색·지도 화면(Streamlit) 담당

---

## 기술

**언어**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/> <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"/>

**AI / ML**<br>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"/> <img src="https://img.shields.io/badge/XGBoost-189FDD?style=flat-square&logo=xgboost&logoColor=white" alt="XGBoost"/> <img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square&logoColor=white" alt="LightGBM"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/> <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>

**LLM·에이전트**<br>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain"/> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph"/> <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI"/> <img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API"/> <img src="https://img.shields.io/badge/Pinecone-000000?style=flat-square&logo=pinecone&logoColor=white" alt="Pinecone"/>

**백엔드**<br>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/> <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" alt="RabbitMQ"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/>

**프론트엔드**<br>
<img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB&style=flat-square" alt="React"/> <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo"/> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"/> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/>

**데이터베이스**<br>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase"/> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"/>

**도구·인프라**<br>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/> <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes"/> <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white" alt="Helm"/> <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" alt="Terraform"/> <img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo CD"/>

---

## 교육

🔹 **SK네트웍스 Family AI 캠프 34기** 수료 (2026.06 ~ 2026.12)<br>
🔹 **한양사이버대학교** 응용소프트웨어학과 졸업 (2024.03 ~ 2026.02)<br>
🔹 **수원과학대학교** 실용음악학과 졸업 (2015.03 ~ 2017.02): CoWrite가 만든 반주를 직접 들어 보고 고칠 점을 정하는 데 전공 경험을 살렸습니다.

---

## 연락처

🔹 Email: overlay1010@gmail.com<br>
🔹 GitHub: [github.com/Overlay1010](https://github.com/Overlay1010)

<!-- 🐍 잔디 먹는 뱀 (.github/workflows/snake.yml → output 브랜치) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Overlay1010/Overlay1010/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/Overlay1010/Overlay1010/output/github-snake.svg" />
  </picture>
</p>

<!-- Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%"/>
