<div align="center">

# 안녕하세요, 박승진입니다

**AI Service Backend Engineer**

실패까지 설계해, 운영에서 멈추지 않는 서비스를 만듭니다

[한국어](#한국어) · [English](#english)

<table>
  <tr><td><img src="https://cdn.simpleicons.org/cloudflarepages/F38020" width="16" height="16" align="absmiddle"> Portfolio</td><td><a href="https://tmdwls2805.pages.dev/#personal">tmdwls2805.pages.dev</a></td></tr>
  <tr><td><img src="https://cdn.simpleicons.org/gmail/EA4335" width="16" height="16" align="absmiddle"> Email</td><td><a href="mailto:qkrtmdwls280@gmail.com">qkrtmdwls280@gmail.com</a></td></tr>
  <tr><td><img src="https://cdn.simpleicons.org/github/181717" width="16" height="16" align="absmiddle"> GitHub</td><td><a href="https://github.com/tmdwls2805">github.com/tmdwls2805</a></td></tr>
  <tr><td><img src="https://cdn.simpleicons.org/tistory/000000" width="16" height="16" align="absmiddle"> Blog</td><td><a href="https://asdfghjkladd.tistory.com/">asdfghjkladd.tistory.com</a></td></tr>
</table>

</div>

---

## 한국어

<br>

### 🪴 소개

- AI 이미지와 영상 생성, RAG, 결제가 함께 도는 서비스의 백엔드와 AWS 인프라를 설계하고 운영합니다.
- 돈을 먼저 받고 결과를 나중에 주는 서비스에서 **실패했을 때 무엇이 남는지**를 먼저 정합니다.
- 좋아졌다는 말은 **숫자로 다시 재서** 확인합니다.
- 한양대학교 대학원에서 한국어 NER과 요약 모델을 연구했고, 지금은 그 경험을 LLM 서비스에 씁니다.

<br>

### 🗂️ 경력

| 기간 | 회사 | 역할 |
|---|---|---|
| 2024.12 ~ 현재 | **㈜실버스랩** 개발연구팀 선임연구원 | 개발 리드. 백엔드, 앱과 웹, AWS 인프라, 결제, AI 기능 |
| 2023.01 ~ 2024.07 | **NGL Transportation** 개발팀 연구원 | 미국 물류 운송 관리 시스템 백엔드와 DB 설계 |

<br>

### 🧩 업무 경험

#### 에버영 · 시니어 커뮤니티 앱
<sub>`2025.09 ~ 운영 중` · **㈜실버스랩** · 개발 리드, 백엔드와 인프라 전담</sub>

> 시니어를 위한 커뮤니티 앱. 채팅, 커뮤니티, AI 이미지와 영상 생성, 운세와 궁합

- 흩어진 환불 경로 **6곳 → 1곳**, 멱등키와 영수증 검증으로 중복 결제 차단
- Redis에서 Amazon MQ로 브로커 무중단 전환, 실패 작업은 DLQ로 보관하고 재처리, 처리량 **5배**
- CS 답변 초안 RAG와 LLM 평가 체계, 정확성 **2.75 → 4.66**, 환각률 **82.2% → 38.2%**
- 블루그린 무중단 배포, 배포 **30분 → 5분**, 주 1회 → 주 3회
- WebSocket 채팅과 증분 동기화, 메시지 전달 **5초 → 0.1초**

<sub>Links: [웹사이트](https://helloeveryoung.com/) · [Google Play](https://play.google.com/store/apps/details?id=com.silverslab.everyoung&hl=ko) · [App Store](https://apps.apple.com/kr/app/%EC%97%90%EB%B2%84%EC%98%81-%EC%83%88%EB%A1%9C%EC%9A%B4-%EC%B9%9C%EA%B5%AC%EC%9D%98-%EC%8B%9C%EC%9E%91/id6752362865)</sub>

<br>

#### 딸내미 · AI 시니어 케어 앱
<sub>`2024.12 ~ 2025.09` · **㈜실버스랩** · 개발 리드</sub>

> 시니어와 자녀를 잇는 케어 앱. 식단과 약초 RAG 챗봇, AI 영상, 일기, 복약 캘린더

- AI 영상 생성 자동화, 대기 **1~2일 → 2~3분**, 영상 용량 **100MB → 40MB**
- 약초와 식단 RAG 챗봇, 약초 검색 정확도 **92%**
- 푸시 대량 발송 개선, 도달률 **70% → 95%**
- 애플과 구글 구독 결제 웹훅 통합

<sub>Links: [웹사이트](https://dalemy.kr/) · [Google Play](https://play.google.com/store/apps/details?id=com.silverslab.ddallaemi&hl=ko)</sub>

<br>

#### TMS와 YMS · 미국 First Mile 물류 시스템
<sub>`2023.01 ~ 2024.07` · **NGL Transportation** · 백엔드와 DB, 프로젝트 초기 멤버</sub>

> 배차, 예약, 야드 관리를 묶은 운송 관리 시스템

- 배차 화면 조회 **9.5초 → 1.3초**, 쿼리 150회 → 15회
- 리포트 조회 **9.4초 → 0.5초**, 집계 즉시 반영
- 선사 서류 EDI 자동화로 하루 **4시간** 수기 입력 제거
- 5개 지사 데이터 격리, 권한 검사 232곳을 데코레이터 한 줄로 통일
- 2024.01 미국 LA 본사와 Savannah, Phoenix 지사 출장, 현장 요구사항 협의와 TMS 시연

<sub>Links: [TMS](https://tms.ngltrans.net/) · [YMS](https://yms.ngltrans.net/) · [NGL GO Google Play](https://play.google.com/store/apps/details?id=net.ngltrans.go&hl=ko) · [NGL GO App Store](https://apps.apple.com/kr/app/ngl-go/id6736602948)</sub>

<br>

#### 개인민감정보 추출 기술 · 딥러닝 NER 기반 비식별화
<sub>`2020.12.01 ~ 2021.12.31` · **한양대학교 일반대학원** · 지란지교(주) 기업과제 · 대학원생 3명 중 데이터 전처리, NER 모델 학습과 튜닝</sub>

> 이름, 주소, 연락처 같은 개인정보를 문서에서 찾아 마스킹하고 원래 서식으로 되돌리는 비식별화 기술

- Bi-LSTM-CRF를 KoBERT-CRF로 교체, 탐지 F1 **0.96**
- 문자 단위 분석과 형태소 태깅을 함께 써 신조어, 오타, 사전에 없는 단어에도 탐지 유지
- Word, Excel, PPT, PDF, HWP 텍스트 추출과 서식 복원, 스캔 문서는 Tesseract OCR 뒤 NER
- 문서 입력부터 탐지, 마스킹, 가명화, 원본 형식 복원까지 이어지는 파이프라인
- 데이터 3법 기반 재식별 위험 평가와 가명화 기법 추천 설계

<br>

#### 민감정보 추출 딥러닝 모델 · NER 기반
<sub>`2020.01.01 ~ 2020.09.15` · **한양대학교 일반대학원** · 롯데정보통신(주) 기업과제 · 대학원생 5명 중 데이터 파싱, 반자동 태깅 도구 개발, 모델 구축</sub>

> 경력증명서, 보안서약서 같은 문서에서 주소, 소속, 학력, 직위, 회사명을 찾아내는 한국어 NER 모델

- 14종 문서에서 **32,124문장** 학습 데이터셋 구축
- GUI 반자동 태깅 도구로 라벨링 속도 **4배**
- 한국어 NER 모델 10종 구현과 비교, KoELECTRA-CRF F1 **0.91**, 목표 0.88 초과
- 전화번호, 이메일 같은 고정 패턴은 정규표현식 하이브리드 마스킹으로 오탐 감소

<br>

### 🔭 연구 프로젝트

한양대학교 대학원에서 참여한 산학과 국가사업 과제

- **골프 스윙 동영상으로부터 skeleton 자동 추출 및 3D 영상 생성 기술 개발**<br><sub>소셜앱스(주), 산업 융합형 웨어러블 스마트 디바이스 전문인력양성사업 · 2021.03.01 ~ 2022.02.28</sub>
- **COVID-19 초기 대응을 위한 인공지능 기반 중증도 분류 및 예측 시스템**<br><sub>고려대학교 안산병원, 인공지능융합센터사업 · 2021.01.01 ~ 2021.12.31</sub>
- **딥러닝 기반 개체명 인식을 활용한 개인민감정보 추출 기술**<br><sub>지란지교(주), SW중심대학사업 · 2020.12.01 ~ 2021.12.31</sub>
- **NER 기반 민감정보 추출 딥러닝 모델 개발**<br><sub>롯데정보통신(주) · 2020.01.01 ~ 2020.09.15</sub>

<br>

### 🏁 대외활동

#### 마중 · 현대자동차그룹 차량용 앱 개발 공모전 2026
<sub>`2026.10 ~ 2026.11` · 팀 ITDA, 4명 · 화면 구성, 차량 내비 연동과 외부 API 연동 및 개발 담당</sub>

> 아이와 유모차를 데리고 온 가족이 어디서 내리고 어디서 다시 만날지, 차량과 가족 휴대폰이 함께 정하는 차량 앱. 정한 장소는 차량 내장 내비로 바로 들어가고, 가족은 앱 설치 없이 QR 링크 하나로 참여

- 모노레포 초기 구성: 차량 앱 Kotlin과 Jetpack Compose, 가족 모바일 웹 React와 TypeScript, 방문 서버 Fastify
- Pleos NaviHelper 연동: 합의한 장소를 내장 내비 목적지로 넣고, 안내 시작 이벤트로 결과 확정. 내비 위 마중 배너와 큰 화면 배율
- 가족 모바일 웹 카카오맵 연동, 지도에서 고른 위치로 장소 제안
- 배포용 APK와 문서 정리

<sub>Links: [GitHub](https://github.com/majung-lab/majung-Monorepo) · [시연 영상](https://www.youtube.com/@ITDA.HYUNDAI)</sub>

<br>

### 🏫 학력

| 기간 | 학교 | 과정 |
|---|---|---|
| 2023.03 ~ 2025.02 | 한양대학교 일반대학원 인공지능융합학과 | 박사 수료 |
| 2020.03 ~ 2022.02 | 한양대학교 일반대학원 컴퓨터공학과, 바이오인공지능융합전공 | 석사 졸업 |
| 2017.03 ~ 2020.02 | 서울호서전문학교 컴퓨터학과, 학점은행제 | 학사 졸업 |

<br>

### 📑 논문과 수상

- **KDBC 2021 우수 논문상**, 한국정보과학회 데이터베이스 소사이어티
- [KoBART와 TextRank를 활용한 효율적인 다중 전환 요약 시스템](https://repository.hanyang.ac.kr/handle/20.500.11754/167527), 2021.11
- [다중 전환 대화를 위한 상황 인지 질의응답 시스템](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE10591778), KDBC 2021.07

<br>

### 🪪 자격증

- 정보처리기사, 한국산업인력공단, 2019.11

---

## English

<br>

### 🪴 About Me

- I design and operate the backend and AWS infrastructure of services where AI image and video generation, RAG, and payments run together.
- In services that charge first and deliver later, I decide **what remains when something fails** before writing the happy path.
- I don't say something got better until I **measure it again**.
- I researched Korean NER and summarization models at Hanyang University, and now apply that experience to LLM services.

<br>

### 🗂️ Experience

| Period | Company | Role |
|---|---|---|
| 2024.12 ~ Present | **Silverslab** Senior Researcher, R&D Team | Dev lead. Backend, app and web, AWS infrastructure, payments, AI features |
| 2023.01 ~ 2024.07 | **NGL Transportation** Researcher, Dev Team | Backend and database design for a US logistics TMS |

<br>

### 🧩 Work Projects

#### Everyoung · Community App for Seniors
<sub>`2025.09 ~ Live` · **Silverslab** · Dev lead, sole backend and infra owner</sub>

> Chat, community, AI image and video generation, fortune and compatibility

- Consolidated refund paths **6 → 1**, blocked duplicate charges with idempotency keys and receipt verification
- Zero-downtime broker migration from Redis to Amazon MQ, DLQ for failed jobs, **5x** throughput
- RAG for CS reply drafts with an LLM evaluation set, accuracy **2.75 → 4.66**, hallucination **82.2% → 38.2%**
- Blue-green zero-downtime deploys, deploy time **30 min → 5 min**
- WebSocket chat with incremental sync, message delivery **5 s → 0.1 s**

<sub>Links: [Website](https://helloeveryoung.com/) · [Google Play](https://play.google.com/store/apps/details?id=com.silverslab.everyoung&hl=ko) · [App Store](https://apps.apple.com/kr/app/%EC%97%90%EB%B2%84%EC%98%81-%EC%83%88%EB%A1%9C%EC%9A%B4-%EC%B9%9C%EA%B5%AC%EC%9D%98-%EC%8B%9C%EC%9E%91/id6752362865)</sub>

<br>

#### Dalemy · AI Care App for Seniors
<sub>`2024.12 ~ 2025.09` · **Silverslab** · Dev lead</sub>

> Connects seniors and their children. Diet and herb RAG chatbot, AI video, diary, medication calendar

- Automated AI video generation, wait time **1-2 days → 2-3 min**, file size **100MB → 40MB**
- Herb and diet RAG chatbot, herb search accuracy **92%**
- Bulk push delivery, delivery rate **70% → 95%**
- Unified Apple and Google subscription webhooks

<sub>Links: [Website](https://dalemy.kr/) · [Google Play](https://play.google.com/store/apps/details?id=com.silverslab.ddallaemi&hl=ko)</sub>

<br>

#### TMS & YMS · US First Mile Logistics
<sub>`2023.01 ~ 2024.07` · **NGL Transportation** · Backend and DB, founding team member</sub>

> Transportation management system covering dispatch, booking, and yard management

- Dispatch screen **9.5 s → 1.3 s**, queries per request 150 → 15
- Reports **9.4 s → 0.5 s** with real-time aggregation
- Automated carrier EDI, removing **4 hours** of manual entry per day
- Data isolation across 5 branches, permission checks in 232 places unified into one decorator
- On-site trip to the LA headquarters and the Savannah and Phoenix branches in 2024.01

<sub>Links: [TMS](https://tms.ngltrans.net/) · [YMS](https://yms.ngltrans.net/) · [NGL GO Google Play](https://play.google.com/store/apps/details?id=net.ngltrans.go&hl=ko) · [NGL GO App Store](https://apps.apple.com/kr/app/ngl-go/id6736602948)</sub>

<br>

#### Personal Information Extraction · Deep Learning NER De-identification
<sub>`2020.12.01 ~ 2021.12.31` · **Hanyang University Graduate School** · Industry project with Jiransoft · Data preprocessing, NER model training and tuning in a team of 3</sub>

> De-identification technology that finds personal information such as names, addresses, and phone numbers in documents, masks it, and restores the original format

- Replaced Bi-LSTM-CRF with KoBERT-CRF, detection F1 **0.96**
- Combined character-level analysis and morphological tagging to handle slang, typos, and out-of-vocabulary words
- Text extraction and format restoration for Word, Excel, PPT, PDF, and HWP, with Tesseract OCR for scanned documents
- Pipeline from document input to detection, masking, pseudonymization, and format restoration
- Designed re-identification risk assessment and pseudonymization recommendations based on Korea's data privacy laws

<br>

#### Sensitive Information Extraction Model · NER-based
<sub>`2020.01.01 ~ 2020.09.15` · **Hanyang University Graduate School** · Industry project with Lotte Data Communication · Data parsing, semi-automatic tagging tool, model building in a team of 5</sub>

> Korean NER model that finds addresses, affiliations, education, positions, and company names in documents such as employment certificates

- Built a training set of **32,124 sentences** from 14 document types
- GUI semi-automatic tagging tool, **4x** labeling speed
- Implemented and compared 10 Korean NER models, KoELECTRA-CRF F1 **0.91**, beating the 0.88 target
- Hybrid masking with regular expressions for fixed patterns such as phone numbers and emails

<br>

### 🔭 Research Projects

Industry and government research projects at Hanyang University graduate school

- **Automatic skeleton extraction and 3D video generation from golf swing videos**<br><sub>Social Apps Inc., Wearable Smart Device Workforce Training Program · 2021.03.01 ~ 2022.02.28</sub>
- **AI-based severity classification and prediction system for early COVID-19 response**<br><sub>Korea University Ansan Hospital, AI Convergence Center Program · 2021.01.01 ~ 2021.12.31</sub>
- **Personal sensitive information extraction using deep learning NER**<br><sub>Jiransoft, SW-Centered University Program · 2020.12.01 ~ 2021.12.31</sub>
- **NER-based sensitive information extraction deep learning model**<br><sub>Lotte Data Communication · 2020.01.01 ~ 2020.09.15</sub>

<br>

### 🏁 Activities

#### Majung · Hyundai Motor Group In-Vehicle App Contest 2026
<sub>`2026.10 ~ 2026.11` · Team ITDA, 4 members · UI, in-car navigation and external API integration</sub>

> An in-car app where the car and family phones decide together where to drop off and where to meet again. The agreed spot goes straight into the built-in navigation, and family members join with a single QR link without installing an app

- Set up the monorepo: Kotlin and Jetpack Compose car app, React and TypeScript family web, Fastify visit server
- Pleos NaviHelper integration: sends the agreed spot to the built-in navigation and confirms it with the route-started event. Overlay banner on top of navigation and scaling for large panels
- Kakao Map on the family web, proposing a spot picked on the map
- Packaged the release APK and docs

<sub>Links: [GitHub](https://github.com/majung-lab/majung-Monorepo) · [Demo](https://www.youtube.com/@ITDA.HYUNDAI)</sub>

<br>

### 🏫 Education

| Period | School | Degree |
|---|---|---|
| 2023.03 ~ 2025.02 | Hanyang University, Dept. of Artificial Intelligence | Ph.D. coursework completed |
| 2020.03 ~ 2022.02 | Hanyang University, Dept. of Computer Science, Bio-AI Convergence | M.S. |
| 2017.03 ~ 2020.02 | Seoul Hoseo Technical College, Computer Science, Academic Credit Bank | B.S. |

<br>

### 📑 Publications & Awards

- **KDBC 2021 Best Paper Award**, KIISE Database Society
- [An Efficient Multi-Turn Summarization System Using KoBART and TextRank](https://repository.hanyang.ac.kr/handle/20.500.11754/167527), 2021.11
- [A Context-Aware Question Answering System for Multi-Turn Dialogue](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE10591778), KDBC 2021.07

<br>

### 🪪 Certification

- Engineer Information Processing, HRD Korea, 2019.11

---

## 🧰 Tech Stack

**Backend**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=Python&logoColor=white"> <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white"> <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white"> <img src="https://img.shields.io/badge/Flask-3BABC3?style=for-the-badge&logo=flask&logoColor=white"> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">

**AI**<br>
<img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white"> <img src="https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/RAG-D97757?style=for-the-badge"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white">

**Database**<br>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"> <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white"> <img src="https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white"> <img src="https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white"> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"> <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white">

**Cloud & Infra**<br>
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white"> <img src="https://img.shields.io/badge/Amazon_MQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white"> <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white"> <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white"> <img src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white"> <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white"> <img src="https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white">

**DevOps & Monitoring**<br>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"> <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white"> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"> <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"> <img src="https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white"> <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white">

**App & Web**<br>
<img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white"> <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"> <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white"> <img src="https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white">

**AI Tools**<br>
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white"> <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white"> <img src="https://img.shields.io/badge/ChatGPT-000000?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/GitHub_Copilot-000000?style=for-the-badge&logo=githubcopilot&logoColor=white"> <img src="https://img.shields.io/badge/Replicate-000000?style=for-the-badge&logo=replicate&logoColor=white">

**Others**<br>
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white"> <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"> <img src="https://img.shields.io/badge/Anaconda-44A833?style=for-the-badge&logo=anaconda&logoColor=white"> <img src="https://img.shields.io/badge/FileZilla-BF0000?style=for-the-badge&logo=filezilla&logoColor=white"> <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white"> <img src="https://img.shields.io/badge/Insomnia-4000BF?style=for-the-badge&logo=insomnia&logoColor=white"> <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"> <img src="https://img.shields.io/badge/Slack-ED1944?style=for-the-badge&logo=slack&logoColor=white"> <img src="https://img.shields.io/badge/Stack_Overflow-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white"> <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white"> <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white">

**Favorite Burger**<br>
<img src="https://img.shields.io/badge/McDonald's-FBC817?style=for-the-badge&logo=mcdonalds&logoColor=white">

---

## 🧭 이렇게 일합니다

- **익숙한 방식에도 왜를 묻습니다.** 늘 해 오던 방식이라도 그대로 두지 않고, 더 나은 구조가 있는지 따져 보고 바꿉니다.
- **먼저 움직입니다.** 시키는 일을 기다리기보다 지금 필요한 일을 먼저 찾습니다. 기획이 비어 있으면 기획을 맡고, 운영이 막히면 도구를 만들어 풀어 왔습니다.
- **임의로 하지 않고 묻습니다.** 정해지지 않은 것은 혼자 판단하지 않고, 질문으로 기준을 맞춘 뒤 움직입니다.
- **팀에 도움이 되는 일을 먼저 합니다.** 반복되는 일을 자동화하고 비효율적인 과정을 고칩니다. 팀원들이 단순한 일에 쓰는 시간을 줄이는 업무 도구를 꾸준히 만들어 왔습니다.
- **함께 만듭니다.** 큰 성과는 혼자가 아니라 함께 만든다고 생각합니다. 기획, 디자인, 운영, 앱 개발까지 여러 직무의 팀원과 적극적으로 이야기하며 협업합니다.
- **AI 도구와 새 기술을 적극적으로 씁니다.** Claude, ChatGPT, Copilot 같은 AI 도구와 새로 나온 기술을 일에 바로 들여와, 반복 작업은 줄이고 더 중요한 고민에 시간을 씁니다.
- **배운 것을 나눕니다.** 더 나은 해결법을 찾으면 팀이 함께 쓸 수 있게 문서와 도구로 남깁니다.

좋은 동료들과 함께 성장하며 일하고 싶습니다. 함께 이야기 나누고 싶으시면 편하게 연락 주세요.

## 🧭 How I Work

- **I question the familiar.** Even for the way things have always been done, I ask why and change it when there is a better structure.
- **I move first.** Instead of waiting for tasks, I look for what is needed now. When planning was missing, I took it on, and when operations got stuck, I built tools to unblock them.
- **I ask instead of guessing.** When something is undecided, I align on the criteria through questions before acting.
- **I put the team first.** I automate repetitive work and fix inefficient processes, and I keep building internal tools that save teammates time on routine tasks.
- **I build together.** Great results come from teams, not individuals. I actively communicate and collaborate with planners, designers, operators, and app developers.
- **I actively use AI tools and new technology.** I bring AI tools like Claude, ChatGPT, and Copilot and new technologies into my work right away, cutting repetitive work and spending the time on problems that matter.
- **I share what I learn.** When I find a better solution, I leave it as docs and tools the whole team can use.

I'd love to grow alongside great teammates. Feel free to reach out anytime.

<div align="center">

<br>

### 감사합니다

맡은 일의 경계를 넘어, 더 나은 해결법을 찾고 팀에 나누는 동료가 되겠습니다.

**Thank you**

Beyond the boundaries of my role, I'll be a teammate who finds better solutions and shares them with the team.

<br>

**qkrtmdwls280@gmail.com** · **010-4070-2805**

</div>

---

## 📈 Stat

![](./profile-3d-contrib/profile-green-animate.svg)

## 🐑 Animal Farm

<div align="center">
  <img src="https://render.gitanimals.org/farms/tmdwls2805" width="1000" height="500" />
</div>
