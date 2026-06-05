# Dashboard MCP Server 상세 기술 문서 (Deep Dive)

## 0. 문서 기준

이 문서는 Dashboard 프로젝트의 `mcp-server` 폴더를 GitHub Wiki에 올리기 위한 기술 문서입니다.

기준 경로:

    mcp-server/

참고 사항:

- 루트 `mcp-server`에는 현재 `src/http.ts`가 없고, `2026_Capstone_Team1/mcp-server/src/http.ts`에는 HTTP Bridge/NLP 라우터가 존재합니다.
- 기존 문서의 핵심 기능인 `http.ts` 자연어 브릿지 내용은 실제 팀 폴더 기준으로 포함했습니다.
- `node_modules`는 설치 산출물이므로 문서화/위키 업로드 대상에서 제외합니다.
- `.env` 실제 파일과 비밀번호, 토큰은 보안상 위키에 올리지 않습니다.

---

## 1. MCP Server 개요

`mcp-server`는 Dashboard 백엔드 API를 MCP(Model Context Protocol) 도구로 감싸는 TypeScript 기반 서버입니다.

주요 목적:

- Claude Desktop, Cursor 같은 MCP 클라이언트에서 Dashboard API 호출
- 대시보드, 장비, 센서, 위젯 기능을 Tool 형태로 제공
- 백엔드 API와 LLM 사이의 안전한 중간 계층 역할
- 자연어 기반 위젯 생성/조회/자동 배치 지원
- API 호출 전 식별자 매핑, 응답 제한, 권한 위험도 기준 제공

운영 방식은 크게 두 가지입니다.

1. MCP Stdio Server

    - `src/index.ts`
    - Claude Desktop, Cursor 같은 MCP 클라이언트와 stdio로 연결
    - LLM이 등록된 Tool을 호출하는 구조

2. HTTP Bridge Server

    - `src/http.ts`
    - 포트 `3333`
    - 프론트엔드 대화창에서 자연어를 보내면 자체 NLP 라우터가 의도를 해석
    - 위젯 생성 같은 위험 동작은 즉시 실행하지 않고 PendingAction으로 대기

---

## 2. 전체 디렉토리 및 파일 명세

    mcp-server/
    ├── .env.example
    ├── README.md
    ├── API_INTEGRATION.md
    ├── package.json
    ├── package-lock.json
    ├── tsconfig.json
    ├── tsconfig.scripts.json
    ├── config/
    │   ├── api-protocol.json
    │   ├── claude-desktop.example.json
    │   ├── claude-desktop-no-cwd.example.json
    │   └── cursor-mcp.example.json
    ├── scripts/
    │   ├── ollama-chat.ts
    │   ├── smoke-test.ts
    │   └── widget-test.ts
    └── src/
        ├── index.ts
        ├── http.ts
        ├── client/
        │   └── dashboardApi.ts
        ├── config/
        │   └── env.ts
        ├── tools/
        │   ├── auth.ts
        │   ├── dashboard.ts
        │   ├── equipment.ts
        │   ├── health.ts
        │   ├── index.ts
        │   ├── protocol.ts
        │   ├── sensor.ts
        │   ├── utils.ts
        │   └── widget.ts
        └── types/
            └── api.ts

---

## 3. 루트 파일 명세

### 3.1. `.env.example`

환경변수 예시 파일입니다.

역할:

- Dashboard 백엔드 API 주소 설정
- 기본 인증 토큰 또는 접속 설정 예시 제공
- SSL 검증 옵션 등 실행 환경 설정 예시 제공

보안 주의:

- 실제 `.env`는 Git에 커밋하지 않습니다.
- JWT, DB 비밀번호, 운영 계정 비밀번호는 위키에 적지 않습니다.
- Wiki에는 `.env.example` 기준으로만 설명합니다.

---

### 3.2. `README.md`

MCP 서버의 기본 사용 문서입니다.

포함 내용:

- MCP 서버 개요
- 설치 방법
- 실행 방법
- Claude Desktop / Cursor 연동 방법
- MVP 범위
- 사용 가능한 Tool 설명

---

### 3.3. `API_INTEGRATION.md`

Dashboard 백엔드 API와 MCP 서버의 연동 규칙 문서입니다.

주요 내용:

- 백엔드 API 식별자 매핑 규칙
- Entity PK 사용 기준
- equipmentId, equipmentEntityId, dashboardId 혼동 방지 규칙
- 페이지네이션 처리 기준
- LLM 응답 토큰 폭주 방지를 위한 응답 제한 정책
- API 호출 실패 시 처리 정책

중요성:

- MCP는 LLM이 API를 대신 호출하는 구조이므로 잘못된 식별자 사용을 막아야 합니다.
- 특히 장비명 중복, 센서명 중복, dashboard별 데이터 범위 문제를 문서화하는 핵심 파일입니다.

---

### 3.4. `package.json`

Node.js 프로젝트 설정 파일입니다.

주요 역할:

- TypeScript 기반 MCP 서버 실행 스크립트 정의
- HTTP Bridge 실행 스크립트 정의
- 테스트 스크립트 정의
- 의존성 관리

주요 스크립트:

    npm run dev
    npm run build
    npm start
    npm run http
    npm run start:http
    npm run smoke
    npm run widget-test
    npm run ollama-chat
    npm run typecheck

주요 의존성:

- `@modelcontextprotocol/sdk`
- `zod`

개발 의존성:

- `typescript`
- `tsx`
- `@types/node`

---

### 3.5. `package-lock.json`

npm 의존성 버전 잠금 파일입니다.

역할:

- 동일한 의존성 버전으로 재현 가능한 설치 보장
- 개발자별 환경 차이 최소화
- CI/CD 또는 배포 환경에서 패키지 버전 고정

---

### 3.6. `tsconfig.json`

MCP 서버 본체 TypeScript 컴파일 설정입니다.

역할:

- `src/` 기준 컴파일 설정
- ESM 모듈 환경 설정
- `dist/` 빌드 산출물 생성 기준 정의
- 타입 검증 기준 제공

---

### 3.7. `tsconfig.scripts.json`

`scripts/` 폴더의 TypeScript 실행/검증용 설정입니다.

역할:

- smoke test, widget test, ollama chat 등 보조 스크립트 타입 검사
- 서버 본체와 테스트 스크립트 설정 분리

---

## 4. config 폴더 상세

### 4.1. `config/api-protocol.json`

MCP가 접근 가능한 Dashboard API 명세서입니다.

역할:

- API 화이트리스트 제공
- API별 권한/위험도 명세
- LLM이 호출 가능한 API 범위 제한
- 요청 파라미터와 응답 구조 참고
- MCP Tool과 백엔드 API 매핑 기준 제공

중요성:

- LLM이 임의로 아무 API나 호출하지 않도록 제한하는 안전장치입니다.
- 위험도가 높은 API는 별도 확인 절차 또는 제한 정책이 필요합니다.

---

### 4.2. `config/claude-desktop.example.json`

Claude Desktop MCP 연결 예시 파일입니다.

역할:

- Claude Desktop에서 `mcp-server`를 등록하는 설정 예시 제공
- 로컬 MCP 서버 실행 명령어와 경로 예시 제공

---

### 4.3. `config/claude-desktop-no-cwd.example.json`

`cwd` 없이 Claude Desktop에 MCP 서버를 등록하는 예시입니다.

사용 시점:

- Claude Desktop에서 작업 디렉터리 지정이 불안정한 경우
- 절대 경로 기반 실행이 필요한 경우
- Windows 환경에서 경로 문제가 발생하는 경우

---

### 4.4. `config/cursor-mcp.example.json`

Cursor MCP 설정 예시입니다.

역할:

- Cursor에서 Dashboard MCP 서버를 연결하는 설정 제공
- 개발 중 Cursor에서 직접 Dashboard Tool 호출 가능

---

## 5. scripts 폴더 상세

### 5.1. `scripts/smoke-test.ts`

기본 연결 테스트 스크립트입니다.

검증 범위:

- MCP 서버 또는 Dashboard API 기본 연결
- 백엔드 health check
- 인증 흐름
- 주요 API 최소 응답 확인

사용 시점:

- 배포 직후
- API 주소 변경 후
- `.env` 수정 후
- MCP 서버 수정 후 빠른 정상성 확인

---

### 5.2. `scripts/widget-test.ts`

위젯 API 테스트 스크립트입니다.

검증 범위:

- 위젯 생성
- 위젯 조회
- 위젯 수정
- 위젯 삭제
- 레이아웃 관련 요청 검증
- 센서 기반 위젯 생성 흐름 검증

사용 시점:

- 프론트 위젯 연동 전
- 위젯 API 수정 후
- 자동 위젯 생성 로직 변경 후

---

### 5.3. `scripts/ollama-chat.ts`

Ollama 기반 로컬 대화형 테스트 스크립트입니다.

역할:

- 로컬 LLM과 Dashboard API/MCP 기능을 연결해 테스트
- 자연어 기반 명령이 실제 API 호출로 이어지는 흐름 검증
- HTTP Bridge 또는 Tool 호출 시나리오 보조 테스트

사용 목적:

- “장비 상태 보여줘”
- “온도 센서 위젯 만들어줘”
- “대시보드에 센서 그래프 추가해줘”

같은 자연어 명령을 로컬 환경에서 검증할 수 있습니다.

---

## 6. src 폴더 핵심 구조

`src/`는 MCP 서버의 실제 TypeScript 소스 코드입니다.

주요 구성:

- `index.ts`: MCP Stdio Server 진입점
- `http.ts`: HTTP Bridge 및 자연어 라우터
- `client/dashboardApi.ts`: Spring Backend API 클라이언트
- `config/env.ts`: 환경변수 로더
- `tools/*`: MCP Tool 구현체
- `types/api.ts`: API 타입 정의

---

## 7. 핵심 모듈 상세 분석

## 7.1. `src/index.ts`: MCP Stdio Server 진입점

MCP 클라이언트가 직접 연결할 때 사용되는 서버 진입점입니다.

역할:

- MCP Server 인스턴스 생성
- stdio transport 연결
- DashboardApiClient 초기화
- Tool Registry 등록
- Claude Desktop, Cursor 등 MCP 클라이언트 요청 처리

동작 흐름:

    1. 환경변수 로드
    2. DashboardApiClient 생성
    3. MCP Server 생성
    4. registerTools 호출
    5. stdio transport로 클라이언트와 연결
    6. LLM Tool 호출 대기

특징:

- HTTP 서버가 아니라 MCP 표준 stdio 방식입니다.
- Claude Desktop/Cursor 연동에 적합합니다.

---

## 7.2. `src/http.ts`: HTTP Bridge 및 NLP 기반 자연어 라우터 엔진

프론트엔드 대화창에서 사용자가 텍스트를 입력하면, 이 파일의 HTTP 서버가 요청을 받아 처리합니다.

기본 포트:

    3333

환경변수로 변경 가능:

    MCP_HTTP_PORT=3333

역할:

- 프론트엔드와 MCP/백엔드 사이의 HTTP Bridge
- 자연어 명령 파싱
- 장비/센서/위젯 관련 의도 분석
- 위젯 생성 계획 수립
- 사용자 확인 후 실제 API 실행
- 위험 동작의 즉시 실행 방지

---

### 7.2.1. 어휘 사전 기반 매칭

`http.ts`는 LLM API에만 의존하지 않고, 자체 정규식/어휘 사전 기반으로 사용자의 자연어를 해석합니다.

대표 사전:

- `SUPPORTED_WIDGET_VISUALIZATIONS`
- `SENSOR_KEYWORDS`

예시 매핑:

    "선 그래프", "라인", "추이" -> TREND
    "막대", "바 차트" -> BAR
    "게이지", "계기판" -> GAUGE
    "상태", "status" -> STATUS
    "로그", "log" -> LOG

센서 키워드 예시:

    "온도", "temp", "temperature"
    "압력", "pressure"
    "전력", "power"
    "유량", "flow"
    "상태", "state", "status"
    "로그", "message", "log"

이 방식의 장점:

- 응답이 빠름
- 비용 없음
- 결정적 결과 제공
- 프론트 대화형 기능에서 예측 가능성 높음

---

### 7.2.2. 의도 파악 알고리즘

대표 함수:

    isWidgetCreateRequest(text)
    findWidgetEquipment(...)
    findWidgetSensor(...)
    isApplyConfirmation(...)
    normalizeLoose(...)

기능:

- 사용자가 위젯 생성을 원하는지 판단
- 삭제/수정 의도가 섞인 문장은 생성 요청에서 제외
- 장비명을 정확히 입력하지 않아도 유사 매칭
- 센서명을 정확히 입력하지 않아도 키워드 기반 매칭
- “진행해”, “적용해”, “확인”, “만들어” 같은 확인 응답 감지

예시:

    사용자 입력:
    "ETCHER 온도 선 그래프 만들어줘"

    파싱 결과:
    장비 후보: ETCHER
    센서 후보: 온도/temp 계열
    위젯 타입: TREND
    실행 방식: 즉시 생성하지 않고 PendingAction 등록

---

### 7.2.3. normalizeLoose 기반 느슨한 매칭

사용자 입력과 실제 장비/센서 이름은 완전히 일치하지 않을 수 있습니다.

예시:

    사용자 입력: "cvd chamber"
    실제 장비명: "CVD-CHAMBER-01"

    사용자 입력: "heater temp"
    실제 센서명: "Heater_Temp_Zone1"

`normalizeLoose`는 공백, 하이픈, 언더스코어, 대소문자 차이를 줄여서 비교합니다.

목적:

- 자연어 입력 허용 범위 확대
- 장비/센서명 정확 입력 부담 감소
- 프론트 대화형 UX 개선

---

### 7.2.4. 안전 지연 실행: PendingAction 상태 머신

위젯 생성이나 레이아웃 변경은 실제 DB를 변경하는 작업입니다.  
따라서 `http.ts`는 자연어를 받자마자 바로 POST/PUT 요청을 보내지 않습니다.

핵심 타입:

    PendingAction

핵심 저장소:

    pendingActions = new Map<string, PendingAction>()

TTL:

    5분
    5 * 60 * 1000

동작 방식:

    1. 사용자가 위젯 생성 요청 입력
    2. 서버가 장비/센서/위젯 타입을 분석
    3. buildWidgetPlan으로 실행 계획 생성
    4. 실제 실행 함수는 pendingActions에 저장
    5. 프론트에는 “이렇게 만들까요?” 형태로 응답
    6. 사용자가 “적용해”, “진행해”라고 입력
    7. isApplyConfirmation 통과
    8. pendingActions에서 action을 꺼내 실제 API 호출
    9. 실행 후 pending action 삭제

장점:

- 오작동으로 DB 변경되는 위험 감소
- 사용자가 최종 확인 가능
- LLM 또는 NLP 오판에 대한 안전장치 확보

---

### 7.2.5. buildWidgetPlan

대표 함수:

    buildWidgetPlan(message, equipment, widgets)

역할:

- 사용자 자연어 요청을 위젯 생성 계획으로 변환
- 장비 식별
- 센서 식별
- 위젯 타입 결정
- 차트 타입 결정
- 대시보드 내 배치 정보 계산
- 최종 실행 전 프론트 확인용 계획 생성

결과 예시:

    장비: ETCHER-01
    센서: Chamber_Pressure
    위젯 타입: TREND
    차트 타입: line
    대시보드 위치: x/y/w/h 자동 계산
    실행 상태: Pending

---

## 7.3. `src/client/dashboardApi.ts`: 초경량 Dashboard API 클라이언트

Spring Boot 백엔드와 통신하는 커스텀 HTTP 클라이언트입니다.

특징:

- `axios` 또는 `node-fetch` 미사용
- Node 기본 `node:http`, `node:https` 사용
- `ApiResponse<T>` 표준 응답 처리
- Bearer Token 자동 주입
- HTTPS 인증서 검증 옵션 지원

주요 메서드:

    get<T>(path)
    post<T>(path, body)
    put<T>(path, body)
    delete<T>(path)
    setToken(token)

동작 흐름:

    1. AppConfig에서 DASHBOARD_API_BASE_URL 로드
    2. 요청 URL 생성
    3. JSON body 직렬화
    4. Authorization 헤더 추가
    5. 백엔드 API 호출
    6. ApiResponse<T> 파싱
    7. success=false면 Error 발생
    8. success=true면 data 반환

중요 설계:

- 백엔드가 `success=false`를 반환하면 MCP Tool까지 실패가 전달됩니다.
- LLM은 “API 호출 실패”를 인지할 수 있습니다.
- API 에러가 조용히 무시되지 않습니다.

---

## 7.4. `src/config/env.ts`: 환경변수 로더

환경 설정을 읽고 MCP 서버 실행에 필요한 AppConfig를 구성합니다.

관리 대상:

- Dashboard API Base URL
- Dashboard API Token
- HTTPS 인증서 검증 여부
- 기타 실행 환경 옵션

주의사항:

- 운영 비밀값은 코드에 넣지 않습니다.
- `.env.example`에는 예시만 둡니다.
- 실제 운영 설정은 서버 환경변수 또는 별도 secret으로 관리합니다.

---

## 7.5. `src/types/api.ts`: 백엔드 API 타입 정의

Dashboard 백엔드 API Request/Response 타입을 정의합니다.

역할:

- `ApiResponse<T>` 표준 응답 타입
- Dashboard 타입
- Equipment 타입
- Sensor 타입
- Widget 타입
- Auth 타입
- Sensor History 타입

목적:

- Tool 구현 시 타입 안정성 확보
- 백엔드 응답 필드 변경 시 컴파일 단계에서 문제 발견
- 잘못된 API 응답 접근 방지

---

## 8. tools 폴더 상세

`src/tools/`는 MCP SDK에 등록되는 Tool 비즈니스 로직입니다.

각 파일은 특정 도메인의 API를 MCP Tool 형태로 변환합니다.

---

### 8.1. `src/tools/index.ts`

모든 Tool을 MCP Server 객체에 바인딩하는 레지스트리입니다.

역할:

- auth tool 등록
- dashboard tool 등록
- equipment tool 등록
- sensor tool 등록
- widget tool 등록
- health tool 등록
- protocol tool 등록

`src/index.ts`는 이 파일을 통해 전체 Tool을 한 번에 등록합니다.

---

### 8.2. `src/tools/auth.ts`

인증 관련 Tool입니다.

주요 기능:

- 로그인
- 토큰 설정
- 현재 사용자 정보 조회
- 인증 상태 확인

사용 목적:

- Dashboard API 호출 전 인증
- 권한 필요한 API의 선행 작업
- MCP 클라이언트에서 세션 확보

---

### 8.3. `src/tools/dashboard.ts`

대시보드 관련 Tool입니다.

주요 기능:

- 대시보드 조회
- 대시보드 목록 조회
- 대시보드 생성
- 대시보드 수정
- 대시보드 삭제

사용 목적:

- 사용자의 대시보드 리소스 관리
- 장비/센서/위젯이 연결될 상위 컨테이너 관리

---

### 8.4. `src/tools/equipment.ts`

장비 관련 Tool입니다.

주요 기능:

- 장비 목록 조회
- 장비 단건 조회
- 대시보드별 장비 조회
- 장비 검색
- 현재 상태 조회
- 자동 탐지 장비 반영

주의사항:

- equipmentId 문자열은 장비명처럼 쓰일 수 있습니다.
- 실제 DB PK가 필요한 경우 equipmentEntityId를 사용해야 합니다.
- 여러 dashboard에 같은 장비명이 있으면 모호성이 발생할 수 있습니다.

---

### 8.5. `src/tools/sensor.ts`

센서 관련 Tool입니다.

주요 기능:

- 센서 조회
- 장비별 센서 조회
- 센서 검색
- 센서 현재값 조회
- 센서 이력 조회

사용 목적:

- 위젯 데이터 소스 확인
- MQTT/Telemetry 저장 결과 확인
- 장비 하위 센서 구조 확인

---

### 8.6. `src/tools/widget.ts`: 결정적 자동화의 핵심

위젯 관련 Tool입니다.

주요 기능:

- 위젯 생성
- 위젯 조회
- 위젯 수정
- 위젯 삭제
- 장비별 위젯 조회
- 위젯 레이아웃 검증
- 장비 기반 자동 위젯 생성

---

### 8.6.1. get_widgets 응답 제한

위젯이 수백 개 이상 존재할 경우, LLM 컨텍스트가 과도하게 커질 수 있습니다.

따라서 `limitArray()`를 통해 응답 개수를 제한합니다.

기본 정책:

    기본 limit: 50
    최대 limit: 200

목적:

- LLM 토큰 초과 방지
- MCP 응답 안정성 확보
- 불필요한 대용량 응답 차단

---

### 8.6.2. auto_create_widgets_for_equipment

장비 하나를 기준으로 센서 목록을 조회한 뒤, 센서 타입에 맞는 위젯을 자동 생성합니다.

핵심 함수:

    inferWidgetType(sensor)
    inferChartType(widgetType)

자동 분류 규칙:

    센서명에 log 포함:
        LOG 위젯
        chartType: log
        width: 6
        height: 3

    dataType이 BOOLEAN 또는 STRING:
        STATUS 위젯
        chartType: status
        width: 3
        height: 3

    dataType이 FLOAT 또는 INTEGER:
        GAUGE 또는 TREND 계열
        chartType: line 또는 gauge 계열
        width: 3
        height: 3

장점:

- LLM이 잘못된 차트 타입을 선택하는 위험 감소
- 백엔드 API validation 에러 감소
- 센서 데이터 타입과 위젯 표현 방식 일관성 확보
- 프론트에서 바로 표시 가능한 위젯 구성 가능

---

### 8.7. `src/tools/health.ts`

서버 상태 점검 Tool입니다.

주요 기능:

- 백엔드 health check
- API 연결 확인
- MCP 서버 설정 확인
- 운영 진단용 정보 제공

사용 시점:

- 배포 직후
- API 주소 변경 후
- 서버 장애 확인 시
- MCP Tool 호출 실패 원인 분석 시

---

### 8.8. `src/tools/protocol.ts`

API 접근 규격 정보를 제공하는 Tool입니다.

역할:

- `config/api-protocol.json` 내용을 MCP Tool로 제공
- LLM이 사용 가능한 API 범위를 이해하도록 도움
- API별 위험도, 권한, 요청 구조 확인

---

### 8.9. `src/tools/utils.ts`

공통 유틸리티 함수입니다.

주요 기능:

- 배열 응답 제한
- Tool 응답 텍스트 포맷팅
- 반복 로직 분리

대표 함수:

    limitArray()
    toToolText()

목적:

- Tool 구현 중복 제거
- 대용량 응답 방지
- MCP 응답 형식 통일

---

## 9. 데이터 플로우

### 9.1. MCP Stdio 방식

    Claude Desktop / Cursor
        ↓
    MCP Tool 호출
        ↓
    src/index.ts
        ↓
    src/tools/*.ts
        ↓
    DashboardApiClient
        ↓
    Spring Boot Backend API
        ↓
    PostgreSQL / Redis / RabbitMQ / MQTT 연동 데이터
        ↓
    응답 반환

---

### 9.2. HTTP Bridge 자연어 방식

예시 입력:

    "ETCHER 장비 온도 센서를 선 그래프로 만들어줘"

처리 흐름:

    1. 프론트엔드 대화창에서 HTTP Bridge로 메시지 전송
    2. src/http.ts가 메시지 수신
    3. normalizeLoose로 텍스트 정규화
    4. isWidgetCreateRequest로 위젯 생성 의도 확인
    5. findWidgetEquipment로 대상 장비 추론
    6. findWidgetSensor로 대상 센서 추론
    7. SUPPORTED_WIDGET_VISUALIZATIONS에서 TREND/line 결정
    8. buildWidgetPlan으로 실행 계획 생성
    9. pendingActions에 5분 TTL로 저장
    10. 프론트에 확인 메시지 반환
    11. 사용자가 "적용해" 또는 "진행해" 입력
    12. isApplyConfirmation 통과
    13. pending action 실행
    14. Dashboard API로 위젯 생성 요청
    15. 생성 결과 반환

---

## 10. 안전 설계 포인트

### 10.1. 즉시 실행 방지

자연어 요청이 들어와도 DB 변경 API를 바로 호출하지 않습니다.

적용 대상:

- 위젯 생성
- 위젯 수정
- 레이아웃 변경
- 자동 위젯 구성

사용자 확인 후 실행합니다.

---

### 10.2. API 화이트리스트

`config/api-protocol.json`을 통해 MCP가 접근 가능한 API 범위를 제한합니다.

목적:

- LLM의 임의 API 호출 방지
- 위험 API 구분
- 권한/리스크 기준 문서화

---

### 10.3. 응답 제한

`limitArray()`를 통해 대량 데이터를 제한합니다.

목적:

- LLM context limit 초과 방지
- 응답 지연 방지
- MCP 클라이언트 안정성 확보

---

### 10.4. 타입 기반 위젯 생성

센서 타입에 따라 적합한 위젯을 강제합니다.

예시:

    BOOLEAN -> STATUS
    STRING -> STATUS 또는 LOG
    FLOAT -> GAUGE/TREND
    INTEGER -> GAUGE/TREND
    log/message 계열 -> LOG

목적:

- 백엔드 validation 실패 방지
- 프론트 렌더링 오류 방지
- 사용자 요청 결과 예측 가능성 확보

---

## 11. 실행 방법

### 11.1. 의존성 설치

    cd mcp-server
    npm install

---

### 11.2. 환경변수 설정

`.env.example`을 참고해 `.env`를 구성합니다.

예시:

    DASHBOARD_API_BASE_URL=http://localhost:8080
    DASHBOARD_API_TOKEN=
    REJECT_UNAUTHORIZED=true
    MCP_HTTP_PORT=3333

주의:

- 실제 토큰/비밀번호는 GitHub Wiki에 올리지 않습니다.
- 운영 환경에서는 환경변수 또는 secret manager를 사용합니다.

---

### 11.3. MCP Stdio Server 실행

개발 모드:

    npm run dev

빌드:

    npm run build

빌드 결과 실행:

    npm start

---

### 11.4. HTTP Bridge 실행

개발 모드:

    npm run http

빌드 후 실행:

    npm run start:http

기본 접속:

    http://localhost:3333

---

### 11.5. 타입 체크

    npm run typecheck

---

## 12. 테스트 방법

### 12.1. Smoke Test

    npm run smoke

검증 대상:

- 백엔드 API 연결
- health check
- 인증 흐름
- 주요 API 최소 호출

---

### 12.2. Widget Test

    npm run widget-test

검증 대상:

- 위젯 생성
- 위젯 조회
- 위젯 수정
- 위젯 삭제
- 자동 위젯 구성

---

### 12.3. Ollama Chat Test

    npm run ollama-chat

검증 대상:

- 로컬 LLM 기반 자연어 명령
- Dashboard API 호출 흐름
- 자연어 기반 위젯 생성 시나리오

---

## 13. 운영 및 유지보수 체크리스트

### 13.1. 백엔드 API 변경 시 확인할 파일

    config/api-protocol.json
    src/types/api.ts
    src/client/dashboardApi.ts
    src/tools/*.ts
    API_INTEGRATION.md
    scripts/smoke-test.ts
    scripts/widget-test.ts

---

### 13.2. Tool 추가 시 작업 순서

    1. 백엔드 API 명세 확인
    2. src/types/api.ts 타입 추가
    3. src/client/dashboardApi.ts 호출 함수 추가
    4. src/tools/하위 파일에 Tool 구현
    5. src/tools/index.ts에 등록
    6. config/api-protocol.json 업데이트
    7. 테스트 스크립트 추가 또는 수정
    8. npm run typecheck 실행
    9. smoke/widget 테스트 실행

---

### 13.3. HTTP Bridge 자연어 기능 수정 시 확인할 부분

    src/http.ts
    SENSOR_KEYWORDS
    SUPPORTED_WIDGET_VISUALIZATIONS
    isWidgetCreateRequest
    findWidgetEquipment
    findWidgetSensor
    buildWidgetPlan
    PendingAction TTL
    isApplyConfirmation

주의:

- 자연어 매칭 규칙은 프론트 UX와 직접 연결됩니다.
- 잘못 수정하면 사용자가 입력한 문장이 엉뚱한 위젯 생성으로 이어질 수 있습니다.
- DB 변경 작업은 반드시 PendingAction 확인 흐름을 유지해야 합니다.

---

### 13.4. 위젯 자동 생성 로직 수정 시 확인할 부분

    src/tools/widget.ts
    inferWidgetType
    inferChartType
    auto_create_widgets_for_equipment
    limitArray
    Widget 관련 API DTO

주의:

- 센서 타입과 위젯 타입 매핑이 깨지면 프론트 렌더링 오류가 발생할 수 있습니다.
- LOG/STATUS/TREND/GAUGE 매핑 기준은 백엔드와 프론트 위젯 타입 정의와 일치해야 합니다.

---

## 14. 보안 주의사항

위키에 올리면 안 되는 값:

- JWT Secret
- 실제 JWT Token
- DB 비밀번호
- 운영 계정 비밀번호
- AWS Access Key
- GitHub Token
- `.env` 실제 값
- 서버 private key
- PEM 키

위키에 올려도 되는 값:

- `.env.example` 형태의 키 이름
- 로컬 개발용 예시 주소
- API 경로
- Tool 이름
- 타입 구조
- 실행 명령어

---

## 15. 요약

`mcp-server`는 Dashboard 백엔드 API를 LLM/MCP 환경에서 안전하게 호출하기 위한 중간 서버입니다.

핵심 구성:

- `src/index.ts`: MCP Stdio Server 진입점
- `src/http.ts`: 프론트 대화창용 HTTP Bridge 및 자연어 라우터
- `src/client/dashboardApi.ts`: Spring Backend API 클라이언트
- `src/tools/*.ts`: MCP Tool 비즈니스 로직
- `src/tools/widget.ts`: 위젯 자동 생성/배치 핵심 로직
- `config/api-protocol.json`: API 화이트리스트 및 접근 규칙
- `API_INTEGRATION.md`: 백엔드 API 식별자/응답 제한 정책
- `scripts/*.ts`: smoke/widget/ollama 테스트 스크립트

가장 중요한 설계 원칙:

1. LLM이 직접 위험 API를 무제한 호출하지 않도록 제한한다.
2. 자연어 요청은 즉시 DB 변경하지 않고 PendingAction 확인 단계를 거친다.
3. 장비/센서/위젯 식별자는 백엔드 PK 기준으로 명확히 매핑한다.
4. 대량 응답은 limit을 걸어 MCP/LLM context overflow를 방지한다.
5. 센서 타입에 따라 적절한 위젯 타입을 결정적으로 선택한다.