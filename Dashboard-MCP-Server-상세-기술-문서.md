# Dashboard MCP Server 상세 기술 문서 (Deep Dive)

---

## 1. 전체 디렉토리 및 파일 명세

```text
mcp-server/
├── README.md                 # MCP 환경 구성, 실행 방법 및 MVP 범위 안내
├── API_INTEGRATION.md        # 백엔드 API 식별자(PK) 매핑 규칙 및 페이지네이션/응답 제한 정책
├── package.json              # 프로젝트 설정 (순수 TypeScript 기반 환경 구축)
├── tsconfig.json             # TypeScript 컴파일 규칙
├── config/                   
│   └── api-protocol.json     # MCP가 접근 가능한 API 화이트리스트 및 권한(Risk 레벨) 명세서
├── scripts/                  # 빌드/실행 유틸리티 스크립트 모음
└── src/
    ├── index.ts              # MCP Stdio Server 진입점. (LLM이 직접 연결될 때 사용)
    ├── http.ts               # HTTP Bridge 및 NLP 기반 자연어 라우터 엔진 (포트 3333)
    ├── client/
    │   └── dashboardApi.ts   # Spring Backend와 통신하는 커스텀 HTTP 클라이언트
    ├── config/
    │   └── env.ts            # 환경 변수 유효성 검증 및 로더 (DASHBOARD_API_BASE_URL 등)
    ├── tools/                # MCP SDK에 등록할 도구(Tool) 비즈니스 로직
    │   ├── auth.ts           # 로그인 및 세션 정보 Tool
    │   ├── dashboard.ts      # 대시보드 조회 Tool
    │   ├── equipment.ts      # 장비 목록 및 최신 상태 조회 Tool
    │   ├── health.ts         # 백엔드 서버 상태 점검 Tool
    │   ├── index.ts          # 모든 Tool을 Server 객체에 바인딩하는 레지스트리
    │   ├── protocol.ts       # 내부 API 접근 규격 정보 제공 Tool
    │   ├── sensor.ts         # 장비별/명칭별 센서 검색 Tool
    │   ├── utils.ts          # 배열 자르기(Limit), 텍스트 포맷팅 유틸
    │   └── widget.ts         # 위젯 CRUD 및 스마트 배치(Layout), 자동 생성(Auto-create) Tool
    └── types/
        └── api.ts            # 백엔드 API Request/Response의 TypeScript 타입 정의
```

---

## 2. 핵심 모듈 상세 분석 (Code-Level Deep Dive)

### 2.1. `src/http.ts`: 자체 자연어 파싱 엔진 및 HTTP 브릿지
프론트엔드에서 사용자가 대화창에 텍스트를 입력하면, 이 파일의 서버(포트 3333)가 요청을 받아 처리합니다. 

- **어휘 사전(Lexicon) 기반 매칭**:
  - `SUPPORTED_WIDGET_VISUALIZATIONS`: "선 그래프", "라인", "추이" 등의 동의어를 `TREND` 타입으로 정규화하는 사전을 내장하고 있습니다.
  - `SENSOR_KEYWORDS`: "온도", "temp", "pressure", "전력" 등 다양한 언어의 센서 동의어를 정규화하여 매칭합니다.
- **의도 파악 알고리즘 (Intent Parsing)**:
  - `isWidgetCreateRequest(text)`: 텍스트에 "위젯", "만들" 등의 생성 의도가 있고, 삭제/수정 키워드가 없는지 정규식 기반으로 판단합니다.
  - `findWidgetEquipment`, `findWidgetSensor`: `equipmentEntityId` 같은 고유 식별자가 없더라도, `normalizeLoose` 함수를 통해 공백, 하이픈 등을 무시하고 사용자의 입력값에서 실제 장비/센서 이름을 유추합니다.
- **안전 지연 실행 (PendingAction 상태 머신)**:
  - 위젯 생성이나 레이아웃 변경이 감지되면, 바로 백엔드로 POST/PUT을 쏘지 않습니다.
  - `buildWidgetPlan` 함수를 통해 어떤 장비의 어떤 센서를 어떤 그래프로 띄울지 계획(`WidgetPlan`)만 수립하여 프론트엔드에 응답합니다.
  - 동시에 `pendingActions.set(sessionKey, action)`을 통해 메모리에 5분(TTL: 5 * 60 * 1000) 동안 실행 함수를 대기시킵니다.
  - 사용자가 "적용해" (`isApplyConfirmation` == true)라고 대답하면 비로소 대기 중인 콜백을 실행해 백엔드를 호출합니다.

### 2.2. `src/tools/widget.ts`: 결정적 자동화의 핵심 (Deterministic Automation)
이 파일은 LLM이 백엔드 API 호출하도록 돕는 MCP Tool 명세서입니다. `zod` 라이브러리를 통해 철저한 파라미터 검증을 수행합니다.

- **`get_widgets` 응답 제한**: 위젯이 수백 개일 경우 LLM의 토큰 제한(Context Limit)이 터지는 것을 막기 위해 `limitArray()`를 사용하여 기본 50개(최대 200개)까지만 반환하도록 제약이 걸려 있습니다.
- **`auto_create_widgets_for_equipment` (초정밀 자동 구성)**:
  - 사용자가 장비 1개를 선택하고 자동 구성을 지시했을 때 동작합니다.
  - 장비의 센서 목록을 가져온 뒤, `inferWidgetType(sensor)` 및 `inferChartType(widgetType)` 함수를 통해 **센서의 데이터 타입에 따라 위젯 종류를 엄격하게 강제 배정**합니다.
  - 로직 1: 센서명에 "log"가 포함되면 무조건 `LOG` 위젯 (가로 6칸, 세로 3칸).
  - 로직 2: 센서 데이터 타입이 `BOOLEAN`이거나 `STRING`이면 무조건 `STATUS` (상태) 위젯 (가로 3칸, 세로 3칸).
  - 로직 3: 그 외 수치형(`FLOAT`, `INTEGER`)은 기본적으로 `GAUGE` 또는 `TREND`로 렌더링.
  - 이 알고리즘 덕분에 AI가 잘못된 차트 타입으로 API를 쏘아 백엔드 에러가 나는 것을 사전에 차단합니다.

### 2.3. `src/client/dashboardApi.ts`: 초경량 API 클라이언트
- `axios`, `node-fetch` 등을 쓰지 않고 `node:http`와 `node:https`를 래핑한 자체 클래스입니다.
- **기능**: 생성자에서 `AppConfig`를 주입받아 `DASHBOARD_API_BASE_URL`를 구성하며, `setToken`으로 동적으로 헤더에 Bearer 토큰을 추가합니다.
- 백엔드가 반환하는 `ApiResponse<T>`의 `success` 필드를 검증하고, 실패 시 곧바로 Exception을 던져 MCP가 에러를 낚아채서 LLM에게 "API 호출이 실패했다"고 알릴 수 있도록 설계되었습니다.

---

## 3. 데이터 플로우 (Data Flow Summary)

1. **(자연어 모드)** 사용자 💬 "ETCHER 장비 온도 센서를 선 그래프로 만들어줘"
2. **(HTTP 브릿지)** `http.ts`가 정규식 사전을 돌려 타겟 추출: 장비=`ETCHER`, 센서=`temp`, 시각화=`TREND`(`line`).
3. **(검증 및 계획)** `dashboardApi.ts`를 통해 백엔드에서 ETCHER 장비의 실제 PK와 센서 메타데이터 조회. `buildWidgetPlan()`이 레이아웃을 계산해 메모리에 `PendingAction` 적재.
4. **(사용자 확인)** 사용자 💬 "진행해" (`isApplyConfirmation` 통과)
5. **(최종 실행)** `dashboardApi.post('/api/dashboard/widgets', ...)` 호출 및 결과 반환.

## 4. 환경 설정 및 구동 방식 (Setup & Execution)

MCP 서버는 외부망 의존성을 줄이고 사내(온프레미스)망에서 유연하게 작동하도록 순수 Node.js 환경으로 구성되어 있습니다.

### 4.1. 필수 환경 변수 (`.env`)
프로젝트 루트의 `.env` 파일에 다음 환경 변수를 주입하여 백엔드 API와 LLM 엔진을 연결합니다.
```bash
# Spring Backend API 연결 정보
DASHBOARD_API_BASE_URL=http://backend:8080 # (또는 실제 운영 서버 URL)
DASHBOARD_API_TOKEN=                       # (필요 시 정적 토큰 주입)
DASHBOARD_TLS_REJECT_UNAUTHORIZED=false    # (내부망 자체 인증서 사용 시 false)

# Local LLM (Ollama) 연결 정보
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen2.5:3b
```

### 4.2. 설치 및 실행
별도의 무거운 프레임워크(Express, NestJS) 없이 경량화되어 있어 즉시 실행이 가능합니다.

```bash
# 1. 의존성 설치
npm install

# 2. 로컬 개발/테스트 모드 실행
npm run dev
```

### 4.3. 테스트 방법 (Ollama 연동)
터미널을 두 개 열어 로컬 LLM과 MCP 서버가 정상적으로 자연어 통신을 하는지 테스트할 수 있습니다.

- **터미널 1 (Ollama 실행)**: `ollama serve`
- **터미널 2 (자연어 라우터 테스트)**: 
  ```bash
  MCP_TEST_USERNAME=test_user MCP_TEST_PASSWORD=test_pw npm run ollama-chat
  ```
  이후 나오는 프롬프트 창에 `"CVD 압력 위젯을 막대그래프로 바꿔줘"` 등을 입력하여 `PendingAction` 파이프라인이 정상적으로 동작하는지 로그를 확인합니다.