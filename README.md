<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:2563EB&height=200&section=header&text=Backend%20Developer&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Experience%20into%20System&descSize=18&descAlignY=58&animation=fadeIn" width="100%" />

### 직접 겪어 본 경험을 시스템으로 바꾸는 백엔드 개발자 안병준입니다

[![Service](https://img.shields.io/badge/Service-jjikmuk.com-2563EB?style=for-the-badge)](https://jjikmuk.com)
[![Gmail](https://img.shields.io/badge/Gmail-abjsky1@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abjsky1@gmail.com)

</div>

<br />

## 🛠 Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,mysql,redis,aws,docker,nginx,githubactions,git,python,flutter&perline=11" />

</div>

| 분야 | 기술 |
|:---:|---|
| **Backend** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![MyBatis](https://img.shields.io/badge/MyBatis-B22222?style=flat-square) ![Spring AOP](https://img.shields.io/badge/Spring_AOP-6DB33F?style=flat-square&logo=spring&logoColor=white) ![WebSocket](https://img.shields.io/badge/WebSocket(STOMP)-4B5563?style=flat-square) ![JWT](https://img.shields.io/badge/JWT-4B5563?style=flat-square&logo=jsonwebtokens&logoColor=white) |
| **Database** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white) |
| **Infra** | ![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square) ![AWS RDS](https://img.shields.io/badge/AWS_RDS-FF9900?style=flat-square) ![AWS S3](https://img.shields.io/badge/AWS_S3-FF9900?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |
| **AI** | ![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) |
| **Frontend** | ![JSP](https://img.shields.io/badge/JSP-007396?style=flat-square) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) |
| **협업** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-4B5563?style=flat-square&logo=github&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white) |

<br />

## 🚀 Projects

### 🍽️ 찍먹 &nbsp;`개인 프로젝트` `운영 중`

> 음식 사진 한 장으로 칼로리를 분석하고, 다른 사람의 음식 기록을 함께 보는 서비스

**기간** 2026.10 ~ 운영 중 (11.03 첫 배포)<br />
**링크** [jjikmuk.com](https://jjikmuk.com) &nbsp;|&nbsp; [GitHub](https://github.com/abjsky1/personal_project) &nbsp;|&nbsp; [트러블슈팅 기록 24건](https://github.com/abjsky1/personal_project/tree/main/docs/troubleshooting)<br />
**기술** Spring Boot, JPA, MyBatis, JSP, MySQL, AWS (EC2, RDS, S3), Docker, Nginx, GitHub Actions, Gemini API

- **비동기 AI 분석**: 글은 먼저 저장하고 Gemini 칼로리 분석은 `@Async`로 뒤에서 처리합니다. 배포로 재시작돼 남은 분석은 몇 분마다 다시 넣습니다.<br />
  📄 [`FoodAnalysisService.java`](https://github.com/abjsky1/personal_project/blob/main/backend/src/main/java/backend/analysis/service/FoodAnalysisService.java) [`PendingAnalysisRequeuer.java`](https://github.com/abjsky1/personal_project/blob/main/backend/src/main/java/backend/analysis/service/PendingAnalysisRequeuer.java)
- **CI/CD**: PR마다 테스트를 돌리고, main에 머지하면 Docker 이미지를 GHCR에 올린 뒤 AWS 키 없이 OIDC와 SSM으로 EC2에 배포합니다(약 5분).<br />
  📄 [`ci.yml`](https://github.com/abjsky1/personal_project/blob/main/.github/workflows/ci.yml) [`deploy.sh`](https://github.com/abjsky1/personal_project/blob/main/deploy/deploy.sh)
- **트러블슈팅, 배포 직후 첫 요청 지연**: 화면마다 첫 요청이 2~3초 걸리던 문제를 배포 스크립트에서 주요 화면을 미리 데워 0.1초 안팎으로 줄였습니다.<br />
  📄 [`기록`](https://github.com/abjsky1/personal_project/blob/main/docs/troubleshooting/2026-11-18-deploy-first-request-slow.md)
- **트러블슈팅, 큰 사진 메모리 부족**: 점검 중 48MP 세로 사진이 운영 힙(512MB)에서 실패하는 것을 재현했고, 긴 변 2560으로 줄여 읽게 바꿔 필요한 최소 힙을 896MB에서 320MB로 줄였습니다.<br />
  📄 [`ImageProcessor.java`](https://github.com/abjsky1/personal_project/blob/main/backend/src/main/java/backend/image/ImageProcessor.java) [`기록`](https://github.com/abjsky1/personal_project/blob/main/docs/troubleshooting/2026-11-19-large-photo-oom.md)
- **운영**: 15일 동안 화면 조회 6,195회, AI 분석 p50 2.4초, p95 4.1초 (운영 127건, 실패 0건)

<br />

### 🚚 MACROSS &nbsp;`팀 프로젝트 4명` `팀장, 백엔드`

> 화주의 운송 요청과 물류기업을 이어 주는 화주-운송사 매칭 플랫폼

**기간** 2026.09 ~ 2026.10<br />
**링크** [Backend](https://github.com/abjsky1/main_project_back) &nbsp;|&nbsp; [Frontend](https://github.com/abjsky1/main_project_front)<br />
**기술** Spring Boot, JPA, MySQL, Redis, WebSocket(STOMP), JWT, Spring AOP, React, Gemini API

- **매칭**: 필수조건 13가지로 후보를 거른 뒤 노선, 물량, 품목, 일정, 경험 5개 항목(100점)으로 점수를 매기고, Gemini 프롬프트로 화주별 조건에 맞춰 추천을 개인화했습니다.<br />
  📄 [`MatchingService.java`](https://github.com/abjsky1/main_project_back/blob/main/src/main/java/main_project/matching/service/MatchingService.java) [`MatchingAiService.java`](https://github.com/abjsky1/main_project_back/blob/main/src/main/java/main_project/matching/service/MatchingAiService.java)
- **감사 로그 AOP**: Spring AOP 한 곳에서 모든 컨트롤러를 감싸, API 24개를 기록하면서도 컨트롤러 11개에는 로그 코드를 한 줄도 넣지 않았습니다. 새 API는 등록표에 한 줄만 더하면 됩니다.<br />
  📄 [`AuditAspect.java`](https://github.com/abjsky1/main_project_back/blob/main/src/main/java/main_project/audit/aop/AuditAspect.java) [`AuditTargets.java`](https://github.com/abjsky1/main_project_back/blob/main/src/main/java/main_project/audit/aop/AuditTargets.java)
- **실시간 고객센터 채팅**: 연결할 때 JWT로 회원을, 구독할 때마다 방 권한을 확인했고, Redis 캐시와 카운터, Stream 일괄 저장으로 메시지당 SQL을 4개에서 0개로 줄였습니다.<br />
  📄 [`ChatChannelInterceptor.java`](https://github.com/abjsky1/main_project_back/blob/main/src/main/java/main_project/chat/config/ChatChannelInterceptor.java) [`ChatService.java`](https://github.com/abjsky1/main_project_back/blob/main/src/main/java/main_project/chat/service/ChatService.java)
- **팀 기여**: 팀 커밋 230개 중 93개(약 40%)로 팀에서 가장 많이 커밋했고, Jira 작업 72개를 스프린트 2번에 나눠 진행했습니다.

<br />

### 🤖 로봇 용접기 예지보전 시스템 &nbsp;`졸업작품` `팀 4명`

> 센서 데이터로 용접기 이상을 미리 찾아 알려 주는 시스템

**기간** 2026.03 ~ 2026.06 (2026.10 졸업작품 제출)<br />
**기술** Python, scikit-learn, TensorFlow, Streamlit, Telegram Bot

- **문제**: 가이드북 방식(Conv1D 오토인코더)은 학습 시드만 바꿔도 전류 임계치가 최대 5.7배 흔들렸습니다.
- **해결**: 센서마다 다른 전문가 모델을 두는 주파수 Multi-Expert 모델을 만들었습니다.
- **결과**: 10회 반복 검증에서 진동과 전류 모두 재현율 1.0(놓친 이상 0건)을 얻었고, 시드를 고정해 기준 결과와 값을 대조할 수 있게 했습니다.
- 센서 이상탐지 결과를 Streamlit 대시보드와 Telegram 알림, 원격 제어로 연결했습니다.

<br />

### 🏦 Fink! &nbsp;`팀 프로젝트 5명` `진행 중`

> 이상거래 탐지부터 계좌 동결, 소명, 해제까지 한 흐름으로 처리하는 은행 통합 업무 플랫폼

**기간** 2026.11 ~ 진행 중<br />
**기술** Spring Boot, JPA, Redis, Flutter, Python, AWS

<br />

## 📚 Study

풀스택 과정에서 날마다 배우며 작성한 코드입니다. 폴더마다 날짜가 붙어 있어 배운 순서대로 볼 수 있습니다.

<details>
<summary><b>공부 저장소 5개 펼쳐 보기</b></summary>
<br />

| 기간 | 저장소 | 내용 |
|:---:|---|---|
| 2026.07 | [HTML_JS_CSS](https://github.com/abjsky1/HTML_JS_CSS) | HTML, CSS, JavaScript 기초, DOM, 웹 스토리지, 게시판 기능 만들기 |
| 2026.07 ~ 08 | [JAVA_BACKEND](https://github.com/abjsky1/JAVA_BACKEND) | Java 문법, Controller, DAO, DTO 구조로 게시판과 상품 관리 만들기, MySQL SQL |
| 2026.08 ~ 10 | [springweb](https://github.com/abjsky1/springweb) | Spring Boot MVC(Controller, Service), JPA 연동, REST API |
| 2026.09 ~ 10 | [B_react](https://github.com/abjsky1/B_react) | React 컴포넌트, 라우터, Hooks(useRef, useMemo, useCallback), axios 외부 API, 게시판 화면 |
| 2026.10 ~ 11 | [python](https://github.com/abjsky1/python) | Python 기초부터 머신러닝(군집화, 텍스트), 딥러닝 실습 |

</details>

<br />

## 📊 GitHub Stats

<div align="center">

<img src="./profile-3d-contrib/profile-night-view.svg" width="100%" />

<img src="./profile/stats.svg" width="49%" />
<img src="https://streak-stats.demolab.com?user=abjsky1&hide_border=true&ring=2563EB&fire=2563EB&currStreakLabel=0F172A&border_radius=0" width="49%" />

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,100:0F172A&height=120&section=footer" width="100%" />
