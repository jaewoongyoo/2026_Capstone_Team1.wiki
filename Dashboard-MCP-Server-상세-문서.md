# MCP Server 문서

## 개요

`mcp-server`는 Dashboard 백엔드 API를 MCP(Model Context Protocol) 도구로 감싸는 TypeScript 기반 서버입니다. Claude Desktop, Cursor 같은 MCP 클라이언트에서 Dashboard API를 직접 호출할 수 있도록 인증, 대시보드, 장비, 센서, 위젯 관련 기능을 도구 형태로 제공합니다.

기준 경로: `/mcp-server`  
제외 대상: `node_modules`, 빌드 산출물, 개인 `.env`

## 기술 스택

- Node.js
- TypeScript
- MCP SDK
- REST API 연동
- stdio 기반 MCP Transport
- Dashboard Backend API

## 폴더 구조

    mcp-server/
    ├─ .env.example
    ├─ API_INTEGRATION.md
    ├─ README.md
    ├─ package.json
    ├─ package-lock.json
    ├─ tsconfig.json
    ├─ tsconfig.scripts.json
    ├─ config/
    │  ├─ api-protocol.json
    │  ├─ claude-desktop.example.json
    │  ├─ claude-desktop-no-cwd.example.json
    │  └─ cursor-mcp.example.json
    ├─ scripts/
    │  ├─ ollama-chat.ts
    │  ├─ smoke-test.ts
    │  └─ widget-test.ts
    └─ src/
       ├─ index.ts
       ├─ client/
       │  └─ dashboardApi.ts
       ├─ config/
       │  └─ env.ts
       ├─ tools/
       │  ├─ auth.ts
       │  ├─ dashboard.ts
       │  ├─ equipment.ts
       │  ├─ health.ts
       │  ├─ index.ts
       │  ├─ protocol.ts
       │  ├─ sensor.ts
       │  ├─ utils.ts
       │  └─ widget.ts
       └─ types/
          └─ api.ts

## 루트 파일 설명

### `.env.example`

MCP 서버 실행에 필요한 환경변수 예시 파일입니다. 실제 운영 환경에서는 `.env` 파일을 별도로 만들고, 민감 정보는 Git에 커밋하지 않습니다.

주요 설정 목적:

- Dashboard 백엔드 API 주소
- 테스트 또는 MCP 호출용 계정 정보
- 실행 환경별 옵션

주의사항:

- `.env`에는 실제 비밀번호나 토큰이 들어갈 수 있으므로 GitHub Wiki에는 실제 값을 올리지 않습니다.
- Wiki에는 `.env.example` 기준으로만 설명합니다.

### `package.json`

Node.js 프로젝트 설정 파일입니다.

역할:

- MCP 서버 실행 스크립트 정의
- TypeScript 빌드 스크립트 정의
- 테스트/유틸리티 스크립트 정의
- MCP SDK 및 관련 라이브러리 의존성 정의

### `package-lock.json`

npm 의존성 버전 잠금 파일입니다.

역할:

- 동일한 패키지 버전으로 재설치 가능하게 보장
- 개발자별 설치 환경 차이 최소화
- CI/CD 또는 로컬 설치 시 재현성 확보

### `tsconfig.json`

MCP 서버 본체 TypeScript 컴파일 설정입니다.

역할:

- TypeScript 컴파일 대상 지정
- 모듈 해석 방식 설정
- 출력 경로 및 타입 검사 기준 정의

### `tsconfig.scripts.json`

`scripts/` 폴더의 테스트/유틸리티 스크립트 실행을 위한 별도 TypeScript 설정입니다.

역할:

- 서버 본체와 별개로 테스트 스크립트 실행 환경 구성
- smoke test, widget test, ollama chat 스크립트 실행 지원

### `README.md`

MCP 서버 사용 가이드 문서입니다.

포함 내용:

- 프로젝트 개요
- 설치 방법
- 실행 방법
- MCP 클라이언트 연동 방법
- 주요 도구 사용 방식

### `API_INTEGRATION.md`

Dashboard 백엔드 API와 MCP 서버의 연동 방식을 정리한 문서입니다.

포함 내용:

- API 호출 구조
- 인증 방식
- 주요 엔드포인트 설명
- MCP 도구와 백엔드 API 매핑
- 프론트/백엔드/MCP 연동 기준

## config 폴더

`config/` 폴더는 MCP 클라이언트 연결 설정과 API 프로토콜 정보를 보관합니다.

### `config/api-protocol.json`

Dashboard API 프로토콜 명세 파일입니다.

역할:

- MCP 서버가 노출할 수 있는 API 구조 문서화
- 백엔드 API 엔드포인트, 요청 파라미터, 응답 구조 정리
- `protocol` 관련 MCP 도구에서 참조 가능

활용 방식:

- API 사용법 확인
- 프론트엔드 연동 시 API 계약 확인
- MCP 클라이언트에서 사용 가능한 기능 범위 파악

### `config/claude-desktop.example.json`

Claude Desktop에서 MCP 서버를 연결하기 위한 예시 설정 파일입니다.

역할:

- Claude Desktop MCP 서버 등록 예시 제공
- 서버 실행 명령어와 작업 디렉터리 설정 예시 포함

### `config/claude-desktop-no-cwd.example.json`

작업 디렉터리(`cwd`) 없이 Claude Desktop에 MCP 서버를 등록하는 예시 설정 파일입니다.

사용 시점:

- 클라이언트 환경에서 `cwd` 설정이 필요 없거나 동작하지 않는 경우
- 절대 경로 기반 실행이 필요한 경우

### `config/cursor-mcp.example.json`

Cursor에서 MCP 서버를 연결하기 위한 예시 설정 파일입니다.

역할:

- Cursor MCP 설정 예시 제공
- Dashboard MCP 서버를 Cursor에서 호출 가능하게 구성

## scripts 폴더

`scripts/` 폴더는 MCP 서버와 Dashboard API를 검증하기 위한 테스트/보조 스크립트를 포함합니다.

### `scripts/ollama-chat.ts`

Ollama 기반 로컬 채팅/테스트용 스크립트입니다.

역할:

- 로컬 LLM과 Dashboard API 또는 MCP 기능을 연결해 테스트
- 자연어 기반 API 호출 흐름 검증
- 개발 중 MCP 도구 호출 시나리오 확인

사용 목적:

- MCP 도구가 실제 대화형 환경에서 정상 동작하는지 확인
- 로컬 모델 기반 테스트 자동화 또는 수동 테스트 보조

### `scripts/smoke-test.ts`

기본 동작 확인용 smoke test 스크립트입니다.

검증 목적:

- 서버 기본 연결 확인
- 인증 가능 여부 확인
- 주요 API가 최소 수준으로 정상 응답하는지 확인

사용 시점:

- 서버 배포 직후
- 환경변수 변경 후
- 백엔드 API 주소 변경 후
- MCP 서버 수정 후 빠른 정상성 확인

### `scripts/widget-test.ts`

위젯 관련 API 테스트 스크립트입니다.

검증 목적:

- 위젯 생성
- 위젯 조회
- 위젯 수정
- 위젯 삭제
- 레이아웃 관련 동작 확인

사용 시점:

- 대시보드 위젯 기능 수정 후
- 프론트 위젯 연동 전 사전 검증
- 배포 후 위젯 API 정상성 확인

## src 폴더

`src/` 폴더는 MCP 서버의 실제 TypeScript 소스 코드입니다.

## src/index.ts

MCP 서버의 진입점입니다.

역할:

- MCP 서버 인스턴스 생성
- stdio transport 연결
- 각 tool 모듈 등록
- 클라이언트 요청 대기

동작 흐름:

    1. 환경 설정 로드
    2. Dashboard API 클라이언트 준비
    3. MCP 서버 생성
    4. auth/dashboard/equipment/sensor/widget 등 도구 등록
    5. stdio transport로 MCP 클라이언트와 연결

## src/client 폴더

Dashboard 백엔드 API 호출을 담당하는 클라이언트 코드가 위치합니다.

### `src/client/dashboardApi.ts`

Dashboard 백엔드와 통신하는 REST API 클라이언트입니다.

역할:

- API base URL 관리
- 로그인/토큰 기반 인증 처리
- 공통 HTTP 요청 처리
- JSON 요청/응답 처리
- API 에러 응답 처리
- 각 tool에서 공통으로 사용할 API 호출 함수 제공

주요 책임:

- MCP 도구는 직접 fetch를 반복하지 않고 이 클라이언트를 통해 백엔드와 통신합니다.
- 인증 토큰이 필요한 요청에 Authorization 헤더를 붙입니다.
- 백엔드 응답 형식을 MCP 도구에서 쓰기 쉬운 형태로 전달합니다.

## src/config 폴더

환경변수와 실행 설정을 관리합니다.

### `src/config/env.ts`

MCP 서버 실행 환경을 읽고 정리하는 파일입니다.

역할:

- `.env` 또는 프로세스 환경변수 로드
- Dashboard API 주소 설정
- 계정/인증 관련 설정 로드
- 기본값 처리
- 잘못된 환경 설정 방지

관리 포인트:

- 운영 환경에서는 실제 비밀값을 코드에 넣지 않습니다.
- 배포 또는 로컬 실행 시 환경변수로 설정합니다.

## src/tools 폴더

MCP 클라이언트에 노출되는 도구들이 위치합니다.

각 파일은 특정 도메인의 Dashboard API를 MCP tool 형태로 등록합니다.

### `src/tools/index.ts`

tool 모듈 통합 등록 파일입니다.

역할:

- auth, dashboard, equipment, sensor, widget, health, protocol 도구를 한 곳에서 묶어 등록
- `src/index.ts`에서 전체 tool 등록을 단순화

### `src/tools/auth.ts`

인증 관련 MCP 도구를 정의합니다.

주요 기능:

- 로그인
- 현재 사용자 정보 조회
- 인증 토큰 기반 요청 테스트
- 인증 상태 확인

사용 목적:

- MCP 클라이언트가 Dashboard API를 호출하기 전 인증을 수행
- API 호출 권한이 필요한 도구들의 선행 단계

### `src/tools/dashboard.ts`

대시보드 관련 MCP 도구를 정의합니다.

주요 기능:

- 대시보드 생성
- 대시보드 목록 조회
- 대시보드 상세 조회
- 대시보드 수정
- 대시보드 삭제

사용 목적:

- 사용자의 대시보드 구성 관리
- 장비/위젯이 연결될 상위 리소스 관리

### `src/tools/equipment.ts`

장비 관련 MCP 도구를 정의합니다.

주요 기능:

- 장비 생성
- 장비 조회
- 대시보드별 장비 조회
- 전체 장비 검색
- 장비 수정
- 장비 삭제
- Discovery 또는 자동 탐지 결과 반영

사용 목적:

- 프론트의 장비 목록/검색/자동 검색 기능과 연결
- MQTT 또는 시뮬레이터 기반 장비 등록 흐름 검증
- 대시보드에 장비를 매핑하는 작업 지원

### `src/tools/sensor.ts`

센서 관련 MCP 도구를 정의합니다.

주요 기능:

- 센서 생성
- 센서 조회
- 장비별 센서 조회
- 센서 검색
- 센서 이력 조회
- 숫자형/문자형 센서 데이터 확인

사용 목적:

- 장비 하위 센서 관리
- 실시간 데이터 저장 결과 확인
- 위젯 데이터 소스 확인

### `src/tools/widget.ts`

위젯 관련 MCP 도구를 정의합니다.

주요 기능:

- 위젯 생성
- 위젯 조회
- 대시보드별 위젯 조회
- 위젯 수정
- 위젯 삭제
- 위젯 레이아웃 검증
- 센서 기반 위젯 연결 확인

사용 목적:

- 프론트 대시보드 화면 구성 검증
- 실시간 센서 데이터를 표시할 위젯 설정 관리
- 위젯 위치/크기/데이터 소스 관련 API 테스트

### `src/tools/health.ts`

서버 상태 및 진단 관련 MCP 도구를 정의합니다.

주요 기능:

- 백엔드 서버 health check
- API 연결 상태 확인
- MCP 서버와 Dashboard API 간 통신 가능 여부 확인
- 배포 후 기본 정상성 점검

사용 목적:

- 배포 직후 서버 상태 확인
- API base URL 설정 오류 확인
- 장애 발생 시 1차 진단

### `src/tools/protocol.ts`

API 프로토콜 정보를 제공하는 MCP 도구를 정의합니다.

주요 기능:

- `config/api-protocol.json` 기반 API 명세 조회
- 사용 가능한 API 목록 확인
- 요청/응답 구조 확인

사용 목적:

- 프론트엔드 연동 전 API 계약 확인
- MCP 클라이언트에서 사용 가능한 기능 파악
- Swagger 외부에서도 API 구조 참고

### `src/tools/utils.ts`

tool 구현에서 공통으로 사용하는 유틸리티 함수 모음입니다.

역할:

- 공통 응답 포맷 처리
- 에러 메시지 정리
- 입력값 변환
- 반복되는 tool 처리 로직 분리

## src/types 폴더

TypeScript 타입 정의가 위치합니다.

### `src/types/api.ts`

Dashboard API 요청/응답 타입을 정의합니다.

역할:

- API 응답 타입 정의
- 인증 응답 타입 정의
- 대시보드/장비/센서/위젯 관련 타입 정의
- tool 구현 시 타입 안정성 제공

사용 목적:

- API 응답 구조 변경 시 영향 범위 확인
- TypeScript 기반 컴파일 타임 검증
- 잘못된 필드 접근 방지

## 실행 방법

### 1. 의존성 설치

    cd mcp-server
    npm install

### 2. 환경변수 설정

`.env.example`을 참고해서 `.env` 파일을 생성합니다.

    cp .env.example .env

예시 설정 항목:

    DASHBOARD_API_BASE_URL=http://localhost:8080
    DASHBOARD_USERNAME=테스트계정
    DASHBOARD_PASSWORD=테스트비밀번호

주의:

- 실제 비밀번호는 GitHub Wiki에 올리지 않습니다.
- 운영 서버에서는 환경변수 또는 별도 secret 관리 방식을 사용합니다.

### 3. 빌드

    npm run build

### 4. MCP 서버 실행

    npm start

또는 개발 모드 스크립트가 있는 경우 package.json 기준으로 실행합니다.

    npm run dev

## MCP 클라이언트 연결

### Claude Desktop

`config/claude-desktop.example.json` 또는 `config/claude-desktop-no-cwd.example.json`을 참고해 Claude Desktop 설정 파일에 MCP 서버를 등록합니다.

설정 목적:

- Claude Desktop에서 Dashboard MCP 도구 호출
- 자연어로 Dashboard API 테스트
- 대시보드/장비/센서/위젯 관리 자동화

### Cursor

`config/cursor-mcp.example.json`을 참고해 Cursor MCP 설정에 서버를 등록합니다.

설정 목적:

- Cursor에서 Dashboard API 도구 호출
- 개발 중 API 테스트 및 문서 확인
- 코드 작업 중 MCP 기반 기능 확인

## 주요 MCP 도구 범위

MCP 서버는 다음 도메인의 기능을 제공합니다.

### Auth

- 로그인
- 사용자 인증 확인
- 현재 사용자 정보 조회

### Dashboard

- 대시보드 생성
- 대시보드 목록 조회
- 대시보드 수정
- 대시보드 삭제

### Equipment

- 장비 생성
- 장비 검색
- 대시보드별 장비 조회
- 장비 수정
- 장비 삭제
- 자동 탐지 장비 등록

### Sensor

- 센서 생성
- 센서 조회
- 장비별 센서 조회
- 센서 검색
- 센서 이력 조회

### Widget

- 위젯 생성
- 위젯 조회
- 위젯 수정
- 위젯 삭제
- 레이아웃 검증

### Health

- 백엔드 서버 상태 확인
- API 연결 상태 확인

### Protocol

- Dashboard API 프로토콜 조회
- API 명세 확인

## 테스트 방법

### Smoke Test

기본 연결과 인증, 주요 API 응답을 빠르게 확인합니다.

    npm run smoke-test

또는 스크립트를 직접 실행합니다.

    npx tsx scripts/smoke-test.ts

### Widget Test

위젯 관련 API 동작을 확인합니다.

    npx tsx scripts/widget-test.ts

### Ollama Chat Test

로컬 LLM 기반 대화형 테스트를 수행합니다.

    npx tsx scripts/ollama-chat.ts

## 운영 시 주의사항

### 1. 비밀값 관리

다음 값은 GitHub Wiki나 Git 저장소에 올리지 않습니다.

- 실제 사용자 비밀번호
- JWT 토큰
- 운영 DB 비밀번호
- 운영 API Secret
- 개인 `.env`

### 2. API Base URL 관리

환경별로 Dashboard API 주소가 다를 수 있습니다.

예시:

    로컬: http://localhost:8080
    운영: https://api.example.com
    EC2 직접 접근: http://서버IP:8080

프론트가 HTTPS 환경에서 동작하는 경우, 백엔드도 HTTPS로 제공되어야 Mixed Content 문제가 발생하지 않습니다.

### 3. MCP 서버와 백엔드 버전 일치

백엔드 API가 변경되면 다음 파일들을 함께 확인해야 합니다.

- `config/api-protocol.json`
- `src/types/api.ts`
- `src/client/dashboardApi.ts`
- 관련 `src/tools/*.ts`
- `API_INTEGRATION.md`

### 4. Swagger와 MCP 도구 동기화

Swagger에 새 API가 추가되면 MCP 서버에도 필요한 도구를 추가해야 합니다.

확인 순서:

    1. Swagger에서 새 API 확인
    2. api-protocol.json 업데이트
    3. types/api.ts 타입 추가
    4. dashboardApi.ts에 호출 함수 추가
    5. tools 폴더에 MCP tool 등록
    6. smoke-test 또는 별도 테스트 스크립트로 검증

## 유지보수 체크리스트

백엔드 API 변경 시:

- API 경로가 바뀌었는지 확인
- 요청 DTO가 바뀌었는지 확인
- 응답 DTO가 바뀌었는지 확인
- 인증 필요 여부가 바뀌었는지 확인
- MCP tool 입력 스키마를 수정해야 하는지 확인
- 테스트 스크립트가 깨지는지 확인

MCP 도구 추가 시:

- `src/tools`에 tool 구현 추가
- `src/tools/index.ts`에 등록
- 필요한 API 타입을 `src/types/api.ts`에 추가
- 필요한 API 호출 함수를 `src/client/dashboardApi.ts`에 추가
- `config/api-protocol.json` 업데이트
- smoke test 또는 전용 테스트 추가

환경 변경 시:

- `.env.example` 업데이트
- README 실행 방법 업데이트
- Claude Desktop/Cursor 예시 설정 업데이트
- 실제 secret 값은 문서에 포함하지 않음

## 요약

`mcp-server`는 Dashboard 백엔드 API를 MCP 클라이언트에서 사용할 수 있게 연결하는 중간 서버입니다.

핵심 구성은 다음과 같습니다.

- `src/index.ts`: MCP 서버 진입점
- `src/client/dashboardApi.ts`: Dashboard API HTTP 클라이언트
- `src/tools/*`: MCP로 노출되는 기능별 도구
- `src/types/api.ts`: API 타입 정의
- `config/*`: API 프로토콜 및 MCP 클라이언트 설정 예시
- `scripts/*`: 테스트 및 검증 스크립트

이 서버를 통해 Claude Desktop, Cursor, 로컬 테스트 스크립트에서 Dashboard의 인증, 대시보드, 장비, 센서, 위젯 기능을 직접 호출하고 검증할 수 있습니다.