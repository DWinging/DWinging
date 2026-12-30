# 👋 최동욱(Choi Dongwook)

**Java Backend | Algorithm | Software Testing**

논리적으로 문제를 분석하고 해결하는 과정을 좋아하며, 알고리즘과 자료구조를 꾸준히 학습하고 있습니다. 최근에는 이를 바탕으로 Java/Spring 기반 Backend 개발 경험을 쌓고 있습니다.

프로젝트를 진행하며 기능을 구현하는 것뿐만 아니라, 동작을 검증하는 과정까지 관심사를 넓히고 있습니다. 테스트 케이스 작성 및 수행, 결함 분석, 일부 E2E 테스트 자동화를 경험하며 개발 이후의 검증 과정까지 함께 고민하고 있습니다.

수업 조교와 튜터 활동, 알고리즘 동아리 운영, 웹북 집필을 통해 배운 내용을 정리하고 공유하고 있습니다.

**✉️ E-Mail:** choi.dongwook20@gmail.com <br>
**📚 Blog:** [velog.io/@dong20](https://velog.io/@dong20/series) <br>
**📖 Web Book:** [아니 그래서 어떻게 푸는데~!](https://dwinging.github.io/Algorithm_webbook/)

---

## 📝 Projects

### AI 기반 디지털 헬스케어 키오스크: 내눈 바이탈 플러스

`2026.10 ~ 2026.11` | Android / QA | 5인 팀, Pixelro 기업 연계

- 눈 건강 게임 8종을 독립적으로 개발/관리할 수 있도록 App과 Feature를 분리한 멀티 모듈 구조 설계
- App 공통 모듈 및 눈 건강 게임 2종(새들의 집 찾기, 주변시 훈련) 개발
- WebView 기반 결과지 조회/인쇄 기능 구현 및 백엔드 API 연동
- 검사부터 결과지 출력까지 E2E 통합 테스트 수행, 외부 디스플레이 화면 회전 제약을 기기 / OS별로 교차 검증
- `Kotlin` `Jetpack Compose` `MVVM` `WebView` `Jira`

### 투자 학습 서비스: 클라셋(CLAsset)

`2026.08 ~ 2026.09` | Backend / QA | 6인 팀

- 지식/성향 테스트, 학습 콘텐츠 API, 인증 시스템 구현
- 31개 화면 콘텐츠를 20개 유형으로 분류한 뒤 8개 공통 요소로 구조화하여 JSON 콘텐츠 규격 설계
- 콘텐츠와 판단 조건을 코드에서 분리하여 콘텐츠 변경 시 로직 수정 범위 최소화
- 테스트 케이스 309개 관리 (통과 300건, 실패 6건, 생략 3건)
- 임시 데이터 재사용으로 학습 콘텐츠가 비정상 해금되는 경로 발견 및 재검증
- `Java` `Spring Boot` `PostgreSQL` `Flyway` `TestRail` `Jira`

### AlgoAPI

`2026.08.10 ~ 2026.08.15 개발` | `2026.08.20 배포` | `2026.11 운영 종료` | 개인, 생성형 AI 활용

- 직접 선별한 알고리즘 문제의 메타데이터를 기반으로 하루 한 문제를 추천하는 API 서비스
- 웹 사용자용 JWT와 외부 프로그램용 API Key 인증 분리
- 문제 추천, 추천 이력 조회, API Key 발급 REST API 구현
- UNIQUE 제약 조건, 트랜잭션, 비관적 락을 활용한 일일 추천 중복 생성 방지
- 인증서 갱신 후 Nginx에 반영되지 않는 문제를 자동 reload hook으로 해결
- 직접 푼 알고리즘 문제를 바탕으로 DB 구축, [풀이 색인](https://github.com/DWinging/Algorithm/blob/main/docs/log.md) 235건 관리 (2026.12.28 기준)
- `Java` `Spring Boot` `MySQL` `Docker` `GCP` `Nginx` `Firebase Hosting`
- [GitHub](https://github.com/DWinging/AlgoApi)

### 프롬프트 실력 향상 서비스: 모두의 프롬프트(prompt.practice)

`2026.07 ~ 2026.08` | QA | 6인 팀 | 🏆 SSAFY 2학기 공통 프로젝트 우수상

- 요구사항 기반 테스트 케이스 144개 설계 및 수행 (통과 136건, 실패 6건, 생략 2건)
- TestRail 결과 기록, Jira 결함 등록, 수정 확인 후 재테스트/회귀 테스트까지 결함 관리
- 문제와 무관한 프롬프트가 코드에 반영되는 결함 분석 및 공유, 팀에서 관련성 검증을 추가한 2단계 구조로 개선
- AI 생성 코드와 입력 프롬프트 간 일관성 검증 및 개선 방향 공유
- Playwright 기반 로그인/회원가입 E2E 테스트 자동화
- `TestRail` `Jira` `Playwright` `Swagger`

### 내 실력에 딱 맞춘, AI 기반 레벨별 테크 큐레이션 서비스: GYUL

`2026.05 ~ 2026.06` | QA | 🏆 SSAFY 1학기 프로젝트 최우수상

- 기능 명세 기반 테스트 케이스 작성 및 수행
- 발견된 결함 재현 및 정리
- Playwright 기반 로그인/회원가입 E2E 테스트 자동화 구현

### BOJ Random Picker

`2026.03.17 ~ 2026.03.31 개발` | `2026.11.20 v3.0.0 업데이트` | 개인, 생성형 AI 활용

- 난이도와 알고리즘 분류를 기준으로 백준 문제를 추천하는 Chrome Extension 개발 및 배포
- 요구사항 및 화면 흐름을 문서화하고 생성형 AI를 활용해 구현
- 난이도 및 알고리즘 유형에 따른 문제 추천 조건 설정 기능 구현
- 기능 누락 및 런타임 예외 확인/수정
- solved.ac 공식 API 기반으로 전환 및 UI 개선, 현재 배포 유지
- 이후 Bot 및 AlgoAPI로 기능 확장
- `JavaScript` `solved.ac API` `Gemini` `Codex`
- [GitHub](https://github.com/DWinging/vibe-coding-boj) / [Chrome Web Store](https://chromewebstore.google.com/detail/ijfpnmabjoobcklmokacphodhmechhdk)

### 캠퍼스 가이드 앱: HanshinInfo

`2024.07 ~ 2024.11 개발` | `2025.07 ~ 2025.09 리팩토링` | 팀장, Android 개발, UI/UX 설계 | 4인 팀 / 개인 리팩토링 | 🏆 2024 한신 AISW 페스티벌 일반부 장려상

- 대학 생활에 도움이 되는 정보를 담은 캠퍼스 가이드 앱
- 앱 전체 UI/UX 설계/구현 및 코드 통합
- 건물 선택 시 이름, 사진, 편의시설 정보를 제공하는 캠퍼스 지도 구현
- 캠퍼스 지도, 전화번호, 주변 상권, 마스코트 정보의 SQLite DB 구축 및 삽입, 삭제, 조회 구현
- 리팩토링: Kotlin / Jetpack Compose 전환, MVVM 구조 적용, 학사 일정/전화번호 크롤링 기반 자동 갱신
- 리팩토링: 건물 사진 갱신, 학사 일정 UI 목록형으로 개선, 갱신이 어려운 상권 정보 제거
- `Android` `Java` `SQLite` → `Kotlin` `Jetpack Compose` `RoomDB` `Firebase`
- [GitHub (팀 프로젝트)](https://github.com/HanshinInfo/SummerProject2024) / [GitHub (개인 리팩토링)](https://github.com/DWinging/HanshinInfo_Refactoring)

### BLE 기반의 Beacon과 AR을 활용한 역사 내 내비게이션 앱: 다님길

`2024.03 ~ 2024.12`

- BLE Beacon과 AR을 활용한 실내 내비게이션 앱 개발
- 프로젝트 결과를 기반으로 학술대회 논문 발표

### Discord 채팅 봇

`2023.06 ~ 2023.10` | 팀장, 4인 팀 | 🏆 제29회 한신대학교 컴퓨터공학부 소프트웨어공모전 은상

- Discord 명령어 기반으로 자격증 일정 조회, 북마크, 투표 등 14개 기능을 제공하는 채팅 봇
- Python을 활용한 북마크, 숫자야구 게임 및 투표 기능 구현
- SQLite3 데이터베이스 설계, 서버/사용자별 데이터 분리 및 중복 투표 방지
- 북마크의 채팅방별 노출 범위 제한, 숫자야구의 사용자별 진행 상태 분리로 독립 플레이 지원
- SHA-512를 활용한 서버 및 사용자 ID 해시 처리
- 전체 코드 통합 및 최적화
- `Python` `SQLite3`
- [GitHub](https://github.com/2023DiscordBotProject/discord-bot-project)

---

## ⛏️ Skills & Tools

| 구분 | 많이 해봤어요 | 해본 적 있어요 |
| --- | --- | --- |
| **Language** | Java, Python, Kotlin | C, JavaScript |
| **Backend** |  | Spring Boot, Spring Data JPA, Spring Security, REST API, JSP, Firebase |
| **Frontend** | Android | Jetpack Compose, MVVM, HTML5, CSS, Swing, Vue, Chrome Extension |
| **RDBMS** | MySQL | PostgreSQL, SQLite, RoomDB, Flyway |
| **Test / QA** |  | JUnit, Playwright, TestRail, Jira, Swagger |
| **DevOps / Tools** | Git, GitHub | Linux, Gradle, Docker, GCP, Nginx, Firebase Hosting, Notion |
| **AI** |  | 생성형 AI 활용 |

---

## 🧩 Algorithm

<a href="https://solved.ac/dong20">
<img src="http://mazassumnida.wtf/api/v2/generate_badge?boj=dong20" height="170" />
</a>

- 삼성 SW 역량테스트 **B형(Professional)**
- PCCP Java **Lv.4**
- Baekjoon / Programmers / LeetCode / SWEA 문제 풀이
- Velog / [GitHub](https://github.com/DWinging/Algorithm) 풀이 기록 ([풀이 색인](https://github.com/DWinging/Algorithm/blob/main/docs/log.md))
- 알고리즘 동아리 [모코숲](https://github.com/RED-selection/algoitzy) 운영
- 알고리즘 문제 풀이 및 사고 과정을 정리한 Web Book 작성

### 📖 Algorithm Web Book

<strong>「아니 그래서 어떻게 푸는데~!」</strong>
<sub><a href="https://dwinging.github.io/Algorithm_webbook/">Web Book ↗</a></sub>
<br>
<em>알고리즘 4년 차의 문제 풀이 이야기</em>

- `2026.07.31` 발행, GitHub Pages 공개 배포
- 4년간의 알고리즘 학습 경험을 바탕으로 학습 콘텐츠 집필
- 문제 분석부터 접근 방법 선정, 풀이 설계 및 구현까지의 사고 과정 정리
- PC, 태블릿, 모바일 환경을 지원하는 반응형 웹북

---

## 💼 Experience

### Java 수업 조교 / Python 실습 근로장학생

`2023.03 ~ 2024.12` | 한신대학교

- Java 3학기, Python 3학기 동안 수업당 30~40명의 프로그래밍 실습 지원
- 학생 코드를 분석하여 컴파일, 런타임, 논리 오류의 원인 파악 및 디버깅 지도
- 프로그래밍 개념 설명 및 실습 관련 질의응답

### 코딩 클린 클리닉 튜터

`2024.09 ~ 2024.12` | 한신대학교

- 튜티 6명을 대상으로 Java / Python 알고리즘 문제 풀이 지도
- 작성한 코드의 논리 구조 및 구현 방식 검토
- 알고리즘 적용 원리와 코드 최적화 피드백 제공

### 자가제빵 선명희피자

`2021.12 ~ 2025.12`

- 4년간 주문, 포장, 고객 응대 등 매장 업무 수행
- 업무 우선순위와 작업 동선을 조정하며 효율적인 운영 방식 고민

---

## 🎒 Activities

### 2026 FLY ASIA 아이디어 해커톤

`2026.10.07 ~ 2026.10.08` | 4인 팀

- SSAFY 우수교육생으로 선발되어 참가
- 자율운항 선박 산업 및 안전 항해 관련 문제 조사
- 선박 충돌 회피와 행동 예측을 위한 AI 솔루션 기획

### 알고리즘 동아리 모코숲

`2026.04 ~ 2026.12` | 6명 | 운영 / 멘토링

- 주 1회 알고리즘 문제 풀이 공유 및 코드 리뷰 진행
- Java, Python, C++, Kotlin 기반의 다양한 풀이 방식과 접근 방법 공유
- 참여자의 이해 수준에 맞춰 풀이 원리와 개선 방향 설명
- [GitHub](https://github.com/RED-selection/algoitzy)

### SSAFY 15기

`2026.01 ~ 2026.12`

- Java / Algorithm / Web Backend 과정
- 프로젝트 개발 및 테스트 경험

### 전공 스터디

`2023.04 ~ 2023.06 / 2023.09 ~ 2023.12 / 2024.09 ~ 2024.12`

- Java 기초 문법부터 객체지향 프로그래밍까지 단계별 커리큘럼 구성 및 수업 진행
- Swing 기반 자판기 실습 콘텐츠 제작, GUI 개발 및 MySQL 연동 실습
- 단계별 예제와 힌트를 제공하여 스터디원의 독립적인 구현 유도
- Baekjoon 알고리즘 문제 풀이

### 학부 LAB

- 패턴인식 LAB `2019.03 ~ 2023.02`
- 인터넷보안 LAB `2023.03 ~ 2025.02`
- 인터넷보안 LAB Study 운영
- 프로젝트 및 공모전 참가

---

## 🏆 Awards

- **SSAFY 2학기 공통 프로젝트 우수상 (5반 3등)** <br>
    삼성전자주식회사, 2026.08

- **SSAFY 1학기 프로젝트 최우수상 (7반 1등)** <br>
    삼성전자주식회사, 2026.06

- **SSAFY 1학기 성적우수상 (7반 2등)** <br>
    삼성전자주식회사, 2026.06

- **2024 한국디지털콘텐츠학회 추계종합학술대회 대학생 논문경진대회 은상** <br>
    (사)한국디지털콘텐츠학회, 2024.11

- **2024 한신 AISW 페스티벌 캡스톤 동상** <br>
    한신대학교 AISW대학, SW중심대학사업단, 2024.11

- **2024 한신 AISW 페스티벌 일반부 장려상** <br>
    한신대학교 AISW대학, SW중심대학사업단, 2024.11

- **2024 한국디지털콘텐츠학회 하계종합학술대회 대학생 논문경진대회 은상** <br>
    (사)한국디지털콘텐츠학회, 2024.06

- **제29회 한신대학교 컴퓨터공학부 소프트웨어공모전 은상** <br>
    한신대학교 컴퓨터공학부, 2023.11

- **제28회 한신대학교 컴퓨터공학부 소프트웨어공모전 동상** <br>
    한신대학교 컴퓨터공학부, 2022.11

---

## 🏅 Certifications

- **TOEIC Speaking IM1**: 2026.08.23, 한국TOEIC위원회
- **SQL 개발자(SQLD)**: 2026.06.19, 한국데이터산업진흥원
- **ISTQB Certified Tester Foundation Level (CTFL)**: 2026.06.11, KSTQB
- **삼성 SW 역량테스트 B형(Professional)**: 2026.03.14
- **PCCP Java Lv.4**: 2025.09.21, ㈜그렙
- **정보처리기사**: 2025.06.13, 한국산업인력공단

---

## 🎓 Education

### 한신대학교 컴퓨터공학부

- `2019.03 ~ 2025.02` 졸업
- **학점: 4.06 / 4.5**

---

## 📜 Paper

### BLE 기반의 비콘(Beacon)과 증강현실(AR)을 활용한 역사 내 직관적인 내비게이션 애플리케이션

`2024.12`

- 졸업 논문
- 공동 저자

### BLE Beacon 기반 역사 내 AR 내비게이션 개발

`2024.10`

- 2024 한국디지털콘텐츠학회 추계종합학술대회 대학생 논문경진대회
- 공동 저자

### Beacon과 AR을 활용한 역사 내 내비게이션 앱

`2024.05`

- 2024 한국디지털콘텐츠학회 하계종합학술대회 대학생 논문경진대회
- 공동 저자
