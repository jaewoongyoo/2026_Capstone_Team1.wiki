# 범용 산업 장비 통합 모니터링 및 AI 자동화 대시보드

## 0. 문서 개요

이 문서는 2026 Capstone Team1 프로젝트의 최종 산출물을 정리한 Wiki 문서입니다. 발표 자료의 핵심 내용을 기반으로, 실제 구현된 시스템 구조와 데이터 흐름, 주요 기능, MCP 기반 자연어 자동화, 온프레미스 배포 방식, 검증 결과까지 하나의 문서로 정리했습니다.

문서에서 사용하는 프로젝트명은 **Nexus OS**입니다.

---

## 1. 프로젝트 개요

Nexus OS는 서로 다른 산업 장비의 데이터를 표준화하고, 실시간 모니터링과 MCP(Model Context Protocol) 기반 자연어 자동화를 제공하는 범용 장비 대시보드입니다.

산업 현장에서는 장비 제조사, 프로토콜, 센서 구성, 데이터 형식이 서로 달라 장비를 추가할 때마다 별도 연동과 설정 작업이 반복됩니다. 이 프로젝트는 장비 연결부터 데이터 수집, 대시보드 구성, 자연어 기반 위젯 제어까지 하나의 소프트웨어 제품으로 제공하는 것을 목표로 합니다.

| 구분 | 내용 |
| --- | --- |
| 프로젝트명 | Nexus OS |
| 핵심 주제 | 범용 산업 장비 통합 모니터링 및 AI 자동화 대시보드 |
| 주요 대상 | 반도체/제조 장비, 센서 기반 산업 장비 |
| 주요 장비 예시 | CVD-CHAMBER-01, ETCHER-01 |
| 데이터 흐름 | SECS/GEM → EdgeGateway → MQTT → Spring Backend → PostgreSQL/WebSocket → Frontend |
| 자동화 방식 | MCP 기반 자연어 명령 처리 |
| 배포 전략 | Docker Compose 기반 온프레미스 설치 |

---

## 2. 문제 정의

### 2.1. 장비 연동 문제

산업 장비는 제조사와 장비 종류에 따라 통신 프로토콜, 센서명, 데이터 타입, 단위가 다릅니다. 따라서 새로운 장비를 연결할 때마다 별도의 연동 코드와 설정 작업이 필요합니다.

주요 문제는 다음과 같습니다.

- 장비마다 SECS/GEM, Modbus, OPC-UA 등 서로 다른 통신 규격 사용
- 센서명, 단위, 데이터 타입이 장비별로 상이
- 장비 추가 시 반복적인 수동 등록과 설정 필요
- 장비 데이터 구조가 표준화되지 않아 대시보드 재사용 어려움

### 2.2. 대시보드 운영 문제

기존 대시보드는 센서별 위젯을 수동으로 구성해야 하며, 장비가 늘어날수록 반복 설정 비용이 증가합니다.

주요 문제는 다음과 같습니다.

- 장비별 센서 위젯 수동 생성
- 동일한 대시보드 구성을 여러 장비에 반복 적용
- 센서 타입에 맞는 시각화 방식을 사용자가 직접 판단해야 함
- 유지보수 및 설정 변경 비용 증가

### 2.3. 제품 제공 문제

산업 데이터는 보안 민감도가 높기 때문에 외부 클라우드 의존 방식은 부담이 있습니다. 고객사 내부망에서 독립적으로 운영할 수 있는 온프레미스 구조가 필요합니다.

주요 요구사항은 다음과 같습니다.

- 외부 클라우드 전송 없이 내부망에서 독립 운영
- 고객사 서버에 일관된 방식으로 설치
- DB, Redis, MQTT Broker, Backend, Frontend를 통합 배포
- 환경변수 기반 설정 분리
- 재시작 후에도 데이터와 설정 유지

---

## 3. 프로젝트 핵심 목표

| 목표 | 설명 |
| --- | --- |
| 장비 자동 인식 | 장비명과 센서 메타데이터를 자동으로 인식하고 등록 |
| 데이터 표준화 | 장비별 상이한 센서 데이터를 공통 JSON 구조로 변환 |
| 실시간 처리 | MQTT와 WebSocket 기반으로 실시간 센서 데이터 반영 |
| 사용자 맞춤형 위젯 | 센서별 위젯 유형, 위치, 크기, 색상 커스터마이징 |
| 자연어 자동화 | MCP 기반으로 조회/생성/수정/삭제 명령 자동화 |
| 온프레미스 제품화 | Docker Compose 기반 내부망 설치 패키지 제공 |
| 보안 강화 | JWT 인증, Secret 외부화, 내부망 중심 배포 |

---

## 4. 전체 시스템 아키텍처

```mermaid
flowchart LR
    A["산업 장비 / 시뮬레이터<br/>CVD-CHAMBER-01, ETCHER-01"] --> B["EdgeGateway<br/>SECS/GEM 수집 및 JSON 표준화"]
    B --> C["MQTT Broker<br/>metadata / telemetry topic"]
    C --> D["Spring Backend<br/>데이터 처리, API, WebSocket"]
    D --> E["PostgreSQL<br/>장비/센서/이력 영속 저장"]
    D --> F["Redis<br/>캐시 및 세션 보조"]
    D --> G["Frontend Dashboard<br/>실시간 모니터링"]
    D --> H["MCP Server<br/>자연어 명령 → API Tool 매핑"]
    H --> D
```

### 4.1. 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| 장비/시뮬레이터 | CVD, ETCHER 장비의 센서 데이터 생성 |
| EdgeGateway | SECS/GEM 메시지 수집, 센서 메타데이터 추출, JSON 변환 |
| MQTT Broker | metadata/telemetry 메시지 중계 |
| Spring Backend | 장비/센서 저장, REST API, WebSocket 브로드캐스트 |
| PostgreSQL | 장비, 센서, 위젯, 센서 이력 영속 저장 |
| Redis | 캐시 및 운영 보조 저장소 |
| Frontend | 실시간 대시보드, 설비 관리, 위젯 구성 UI |
| MCP Server | 자연어 명령을 Backend API 호출로 변환 |

### 4.2. 전체 파이프라인

```text
장비/시뮬레이터
  → EdgeGateway
  → MQTT Broker
  → Spring Backend
  → PostgreSQL 저장
  → WebSocket 브로드캐스트
  → Frontend Dashboard 실시간 반영
  → MCP Server 자연어 자동화
```

---

## 5. 장비 데이터 수집 구조

### 5.1. SECS/GEM 기반 수집 흐름

| 단계 | 메시지 | 설명 |
| --- | --- | --- |
| 장비 연결 확인 | S1F13 / S1F14 | 장비와 EdgeGateway 간 연결 확인 |
| 센서 목록 조회 | S1F11 / S1F12 | 장비가 보유한 센서 메타데이터 수집 |
| 실시간 데이터 수집 | S6F11 | 주기적으로 센서 telemetry 수신 |
| MQTT 발행 | QoS 1 | 표준 JSON 형태로 Broker에 발행 |

### 5.2. MQTT Topic 구조

```text
factory/equipment/{equipmentId}/metadata
factory/equipment/{equipmentId}/telemetry
factory/equipment/{equipmentId}/status
```

실제 확인된 발행 토픽은 다음과 같습니다.

```text
factory/equipment/CVD-CHAMBER-01/metadata
factory/equipment/CVD-CHAMBER-01/telemetry
factory/equipment/ETCHER-01/metadata
factory/equipment/ETCHER-01/telemetry
```

### 5.3. 장비 시뮬레이터 실행 화면

![장비 시뮬레이터 실행](./wiki-assets/01-simulator-secs-gem.jpeg)

### 5.4. MQTT Telemetry 수신 화면

![MQTT Telemetry Stream](./wiki-assets/02-mqtt-telemetry-stream.jpeg)

---

## 6. 장비·센서 자동 인식

장비가 연결되면 `equipmentId`를 기준으로 장비와 센서 메타데이터를 자동 등록합니다.

### 6.1. 자동 인식 프로세스

```mermaid
flowchart TD
    A["장비 접속"] --> B["equipmentId 인식"]
    B --> C["metadata topic 수신"]
    C --> D["센서명 / 데이터 타입 / 단위 추출"]
    D --> E["공통 Sensor 모델로 변환"]
    E --> F["DB에 장비 및 센서 upsert"]
    F --> G["telemetry topic 기반 실시간 데이터 저장"]
```

### 6.2. 지원 데이터 타입

| 타입 | 예시 | 설명 |
| --- | --- | --- |
| FLOAT | 압력, 온도, 유량, 전력 | 연속적인 수치 데이터 |
| INTEGER | 처리 수량, Step Time | 정수형 데이터 |
| BOOLEAN | 밸브 상태, 펌프 상태 | ON/OFF 또는 상태 플래그 |
| STRING | Equipment State, Log Message | 상태 문자열 및 로그 |

### 6.3. 자동 등록 결과

테스트 장비 기준으로 2대 장비와 24개 센서가 자동 인식되었습니다.

| 장비 | 센서 수 |
| --- | --- |
| CVD-CHAMBER-01 | 12 |
| ETCHER-01 | 12 |

![설비 및 센서 자동 등록 화면](./wiki-assets/03-equipment-registry.jpeg)

---

## 7. 실시간 대시보드와 위젯 시스템

### 7.1. 실시간 데이터 반영

Backend는 MQTT로 수신한 telemetry 데이터를 저장하고, WebSocket(STOMP)을 통해 Frontend에 실시간으로 전달합니다.

핵심 기능은 다음과 같습니다.

- equipmentEntityId/topic 기반 실시간 구독
- WebSocket 기반 센서 데이터 브로드캐스트
- 센서 단위와 데이터 타입에 맞는 값 변환
- 장비 상태 및 로그 메시지 실시간 표시
- 연결 끊김 시 자동 재연결 지원

### 7.2. 위젯 생성 프로세스

사용자는 장비와 센서를 선택한 뒤, 시각화 방식을 선택해 대시보드에 위젯을 추가할 수 있습니다.

![위젯 생성 1단계](./wiki-assets/04-widget-create-step1.jpeg)

![위젯 생성 2단계](./wiki-assets/05-widget-create-step2.jpeg)

### 7.3. 지원 위젯 유형

| 위젯 유형 | 사용 데이터 | 설명 |
| --- | --- | --- |
| Gauge | FLOAT, INTEGER | 단일 수치 현재값 표시 |
| Trend Chart | FLOAT, INTEGER | 시간 흐름에 따른 변화 표시 |
| Bar Chart | FLOAT, INTEGER | 수치 비교 및 막대 시각화 |
| Donut Chart | 상태/비율 데이터 | 상태 비율 표시 |
| Status Widget | BOOLEAN, STRING | 장비 상태 표시 |
| Log Widget | STRING | 로그 메시지 표시 |

### 7.4. 12-Column Grid 배치

대시보드는 12-column grid 기반으로 위젯 위치와 크기를 저장합니다.

주요 저장 정보는 다음과 같습니다.

```text
dashboardId
equipmentEntityId
sensorId
widgetType
chartType
posX
posY
width
height
color/theme
```

이 구조를 통해 사용자가 설정한 대시보드 배치를 재로그인 후에도 동일하게 복원할 수 있습니다.

### 7.5. 실시간 대시보드 화면

![실시간 대시보드 기본 UI](./wiki-assets/06-realtime-dashboard-basic.jpeg)

### 7.6. 커스터마이징 대시보드 화면

![실시간 대시보드 커스터마이징 UI](./wiki-assets/07-realtime-dashboard-custom.jpeg)

---

## 8. MCP 기반 자연어 자동화

### 8.1. MCP 도입 목적

기존 GUI 방식에서는 위젯을 만들기 위해 사용자가 여러 화면을 이동해야 합니다.

기존 방식은 다음과 같습니다.

```text
대시보드 이동 → 장비 선택 → 센서 선택 → 위젯 유형 선택 → 위치/크기 설정 → 저장
```

MCP 기반 자연어 방식은 다음과 같습니다.

```text
사용자 자연어 입력 → 의도 분석 → 장비/센서/위젯 매핑 → 실행 계획 생성 → 사용자 확인 → Backend API 실행
```

예시 명령은 다음과 같습니다.

```text
"CVD 압력 센서를 막대그래프로 구성해줘"
"ETCHER 압력 위젯을 삭제해줘"
"현재 대시보드 위젯을 스마트 정렬해줘"
```

### 8.2. MCP 동작 구조

```mermaid
sequenceDiagram
    participant User as 사용자
    participant FE as Frontend Chat UI
    participant MCP as MCP HTTP Bridge
    participant API as Spring Backend
    participant DB as PostgreSQL
    participant WS as WebSocket

    User->>FE: 자연어 명령 입력
    FE->>MCP: 메시지 전달
    MCP->>MCP: 의도 분석 / 장비·센서 식별
    MCP->>API: 대상 데이터 조회
    API->>DB: 장비/센서/위젯 조회
    DB-->>API: 조회 결과
    API-->>MCP: API 응답
    MCP-->>FE: 실행 계획 반환
    User->>FE: 적용 승인
    FE->>MCP: 확인 요청
    MCP->>API: 위젯 생성/수정/삭제 API 호출
    API->>DB: 변경사항 저장
    API->>WS: 실시간 변경 브로드캐스트
    WS-->>FE: 대시보드 갱신
```

### 8.3. 자연어 지원 범위

#### 조회 기능

| 기능 | 예시 |
| --- | --- |
| 장비 목록 조회 | "장비 목록 보여줘" |
| 장비별 센서 목록 조회 | "CVD 센서 목록 보여줘" |
| 현재 장비 상태 조회 | "CVD 장비 현재 상태 보여줘" |
| 대시보드 구성 상태 점검 | "현재 대시보드 위젯 상태 알려줘" |

![MCP 장비 목록 조회](./wiki-assets/08-mcp-equipment-list.jpeg)

#### 변경 기능

| 기능 | 예시 |
| --- | --- |
| 위젯 생성 | "CVD Chamber_Pressure 센서를 게이지로 구성해줘" |
| 위젯 삭제 | "CVD 압력 위젯 삭제해줘" |
| 표시 방식 변경 | "CVD 압력 위젯을 세로 막대그래프로 바꿔줘" |
| 스마트 정렬 | "현재 대시보드 위젯을 스마트 정렬해줘" |

### 8.4. 안전한 실행 구조

자연어 명령은 표현이 다양하고 대상이 모호할 수 있으므로, 데이터 변경 작업은 즉시 실행하지 않습니다.

변경 작업 처리 방식은 다음과 같습니다.

```text
1. 대상 장비/센서/위젯 검증
2. 실행 계획 생성
3. 사용자에게 계획 표시
4. 사용자가 적용 선택
5. Backend API 실행
6. DB 변경 및 WebSocket 반영
```

안전장치는 다음과 같습니다.

- 조회 작업은 바로 실행
- 생성/수정/삭제는 계획 먼저 반환
- 사용자 확인 전 실제 DB 변경 없음
- JWT 인증으로 사용자별 데이터 접근 제한
- 동일 상태 요청은 API 미호출 처리
- 실행 계획과 API 요청 로그 기록 가능

![MCP 위젯 생성 계획](./wiki-assets/09-mcp-widget-plan.jpeg)

![MCP 위젯 생성 완료](./wiki-assets/10-mcp-widget-created.jpeg)

![MCP 위젯 삭제 계획](./wiki-assets/11-mcp-widget-delete-plan.jpeg)

![MCP 위젯 표시 방식 변경](./wiki-assets/12-mcp-widget-update.jpeg)

---

## 9. 데이터 저장 구조

실시간 센서 데이터는 데이터 타입에 따라 분리 저장합니다. 수치형 데이터와 문자열 데이터는 조회/집계 방식이 다르기 때문에 별도 이력 테이블로 관리합니다.

| 데이터 | 저장 대상 |
| --- | --- |
| 장비 정보 | equipment |
| 센서 메타데이터 | sensor |
| 대시보드 정보 | dashboard |
| 위젯 설정 | widget |
| 수치형 센서 이력 | sensor_numeric_history |
| 문자열 센서 이력 | sensor_string_history |

### 9.1. 센서 이력 저장 기준

| Sensor dataType | 저장 테이블 | 예시 |
| --- | --- | --- |
| FLOAT | sensor_numeric_history | Chamber_Pressure, Heater_Temp |
| INTEGER | sensor_numeric_history | Step_Time, Wafer_Processed_Count |
| BOOLEAN | sensor_numeric_history 또는 상태 변환 저장 | Slit_Valve_State, Vacuum_Pump_State |
| STRING | sensor_string_history | Equipment_State, Log_Message |

### 9.2. 저장 흐름

```text
MQTT telemetry 수신
→ equipmentId 기준 장비 조회
→ sensor name / svid 기준 센서 매핑
→ dataType 판별
→ numeric 또는 string history 저장
→ WebSocket으로 현재값 브로드캐스트
```

---

## 10. 주요 API 및 프론트 연동 범위

Frontend는 RabbitMQ, Kafka, MQTT Broker를 직접 구독하지 않고 Backend API와 WebSocket만 사용합니다.

| 영역 | 프론트 연동 방식 |
| --- | --- |
| 로그인/인증 | REST API + JWT |
| 장비 관리 | Equipment REST API |
| 센서 조회 | Sensor REST API |
| 위젯 생성/수정/삭제 | Widget REST API |
| 실시간 값 반영 | WebSocket/STOMP |
| 자연어 자동화 | MCP HTTP Bridge |

### 10.1. 프론트 관점 핵심 흐름

```text
1. 로그인 후 JWT 저장
2. 대시보드 목록 조회
3. 장비 목록 및 센서 목록 조회
4. 사용자가 위젯 생성
5. 위젯 설정 DB 저장
6. WebSocket 구독
7. 실시간 센서값 반영
8. MCP 자연어 명령으로 조회/변경 자동화
```

---

## 11. 온프레미스 제품화 및 배포

### 11.1. 온프레미스 도입 이유

산업 장비 데이터는 외부 클라우드로 전송하기 어려운 경우가 많습니다. 따라서 고객사 내부망에서 독립적으로 실행되는 구조가 필요합니다.

온프레미스 제공 전략은 다음과 같습니다.

- 산업 데이터 외부 유출 최소화
- 고객사 내부망 독립 운영
- 제한적 인터넷 환경 지원
- 고객사별 장비/보안 정책에 맞춘 설정 가능
- Docker Compose 기반 일관된 설치 환경 제공

### 11.2. Docker Compose 기반 통합 설치

제공 서비스는 다음과 같습니다.

| 서비스 | 역할 |
| --- | --- |
| frontend | React Dashboard UI |
| backend | Spring Boot API, WebSocket |
| edge-gateway | 장비 데이터 수집 및 표준화 |
| postgres | 장비/센서/위젯/이력 데이터 저장 |
| redis | 캐시 및 운영 보조 |
| mqtt-broker | MQTT 메시지 중계 |
| mcp-server | 자연어 자동화 및 API Tool 매핑 |

운영 기능은 다음과 같습니다.

- Docker Compose 원클릭 실행
- `.env` 기반 DB/JWT/포트 설정 분리
- PostgreSQL 볼륨 영속화
- 컨테이너 자동 재시작
- 로그 및 상태 확인
- 네트워크 격리
- DB/Redis 외부 노출 최소화

![온프레미스 Docker Compose 실행 화면](./wiki-assets/13-onprem-docker-compose.jpeg)

### 11.3. 실행 예시

```bash
git clone https://github.com/jaewoongyoo/2026_Capstone_Team1.git
cd 2026_Capstone_Team1/deploy/onprem
cp .env.example .env
docker compose up -d
docker compose ps
```

### 11.4. 운영 확인 명령어

```bash
docker compose logs -f backend
docker compose logs -f mqtt-broker
docker compose logs -f edge-gateway
docker compose ps
```

---

## 12. 보안 및 운영 정책

### 12.1. 인증

Backend API는 JWT 기반 인증을 사용합니다.

```text
사용자 로그인
→ Access Token / Refresh Token 발급
→ API 요청 시 Authorization Header 포함
→ 사용자별 대시보드/장비/위젯 접근 제한
```

### 12.2. Secret 관리

운영 비밀값은 코드에 포함하지 않고 환경변수로 분리합니다.

분리 대상은 다음과 같습니다.

- DB 계정
- DB 비밀번호
- JWT Secret
- API Base URL
- 외부 연동 주소
- 포트 설정

### 12.3. 네트워크 보안

온프레미스 환경에서는 DB, Redis, MQTT Broker를 내부 네트워크 중심으로 운영합니다.

권장 정책은 다음과 같습니다.

- PostgreSQL 외부 직접 접근 차단
- Redis 외부 노출 차단
- MQTT는 필요한 장비/EdgeGateway에만 허용
- Frontend/Backend만 사용자 접근 허용
- 운영 환경에서는 HTTPS 적용

---

## 13. 트러블슈팅 및 운영 이슈

프로젝트 진행 중 확인한 주요 운영 이슈와 대응 방향입니다.

| 이슈 | 원인 | 대응 |
| --- | --- | --- |
| Vercel HTTPS에서 Backend HTTP 호출 차단 | Mixed Content 정책 | Backend HTTPS 적용 또는 Reverse Proxy 구성 |
| CORS 오류 | credentials 요청에서 wildcard origin 사용 | 프론트 origin 명시 허용 |
| WebSocket 연결 실패 | SockJS/STOMP endpoint 또는 CORS 설정 문제 | WebSocket endpoint와 allowed origin 점검 |
| telemetry가 DB에 저장되지 않음 | metadata 미등록 또는 equipmentId 매핑 실패 | metadata upsert 후 telemetry 처리 |
| 위젯 실시간 값 미반영 | DB 저장, WebSocket 발행, 프론트 구독 중 한 단계 실패 | 저장/브로드캐스트/구독 경로 분리 점검 |
| 배포 후 구버전 JAR 실행 | systemd restart 실패 또는 지연 | 배포 workflow에 health check 및 프로세스 검증 추가 |

---

## 14. 전체 통합 테스트

최종 검증은 다음 End-to-End 파이프라인 기준으로 진행했습니다.

```mermaid
flowchart LR
    A["장비 시뮬레이터<br/>CVD / ETCHER"] --> B["EdgeGateway<br/>SECS/GEM 수집"]
    B --> C["MQTT Broker<br/>metadata / telemetry"]
    C --> D["Backend<br/>데이터 처리"]
    D --> E["PostgreSQL<br/>이력 저장"]
    D --> F["Frontend<br/>실시간 대시보드"]
    D --> G["MCP Server<br/>자연어 자동화"]
```

검증 항목은 다음과 같습니다.

| 검증 항목 | 결과 |
| --- | --- |
| 장비 시뮬레이터 실행 | 정상 |
| EdgeGateway 데이터 수집 | 정상 |
| MQTT metadata 발행 | 정상 |
| MQTT telemetry 발행 | 정상 |
| Backend 장비/센서 등록 | 정상 |
| PostgreSQL 센서 이력 저장 | 정상 |
| WebSocket 실시간 반영 | 정상 |
| Frontend 대시보드 시각화 | 정상 |
| MCP 자연어 조회 | 정상 |
| MCP 위젯 생성/삭제/변경 | 정상 |
| Docker Compose 온프레미스 실행 | 정상 |

---

## 15. 주요 성과

### 15.1. 구현 완료 항목

- SECS/GEM 기반 장비 데이터 수집 구조 구현
- EdgeGateway를 통한 장비 데이터 JSON 표준화
- MQTT 기반 metadata/telemetry 전송
- Spring Backend 장비/센서/이력 저장 처리
- PostgreSQL 기반 영속 저장
- WebSocket 기반 실시간 대시보드 반영
- 장비/센서 자동 인식
- 사용자 맞춤형 위젯 생성 및 배치
- 12-column grid 기반 위젯 위치/크기 저장
- MCP 기반 자연어 조회/생성/삭제/변경 자동화
- PendingAction 기반 안전 실행 구조
- Docker Compose 기반 온프레미스 설치 구조

### 15.2. 정량적 결과

| 항목 | 결과 |
| --- | --- |
| 검증 장비 수 | 2대 |
| 자동 인식 센서 수 | 24개 |
| 지원 센서 데이터 타입 | FLOAT, INTEGER, BOOLEAN, STRING |
| 주요 위젯 유형 | Gauge, Trend, Bar, Donut, Status, Log |
| 데이터 전송 방식 | MQTT QoS 1 |
| 실시간 반영 방식 | WebSocket STOMP |
| 배포 방식 | Docker Compose |

---

## 16. 역할 및 기여 범위

프로젝트는 장비 시뮬레이터, EdgeGateway, Backend, Frontend, MCP, 배포 환경이 결합된 통합 시스템으로 구성되었습니다.

주요 기여 범위는 다음과 같습니다.

| 영역 | 주요 작업 |
| --- | --- |
| Backend | 장비/센서/위젯 API, 실시간 데이터 저장, WebSocket 연동 |
| Infra | PostgreSQL, Redis, MQTT Broker, Docker Compose 구성 |
| Real-time | MQTT telemetry 수신, sensor history 저장, 실시간 브로드캐스트 검증 |
| MCP | 자연어 명령 처리, 위젯 생성/삭제/변경 자동화, 안전 실행 구조 |
| Frontend 연동 | 장비 검색, 센서 조회, 위젯 생성, WebSocket 실시간 반영 검증 |
| 운영/배포 | EC2/Docker/systemd/GitHub Actions 기반 배포 이슈 분석 및 보완 |
| 문서화 | 발표 자료, 최종 Wiki, MCP Server 기술 문서 정리 |

---

## 17. 향후 확장 계획

| 확장 방향 | 설명 |
| --- | --- |
| 실제 장비 연동 확대 | 다양한 제조사의 실제 산업 장비 연동 |
| 프로토콜 확장 | SECS/GEM 외 Modbus, OPC-UA 등 지원 |
| 알람/이상탐지 고도화 | AI 기반 이상 탐지 및 알림 시스템 추가 |
| 대용량 스케일아웃 | 다수 장비 환경을 위한 메시지 처리 확장 |
| RBAC 강화 | 역할 기반 접근 제어 기능 확장 |
| 감사 로그 강화 | 자연어 명령과 API 실행 이력 추적 |
| 배포 자동화 개선 | 설치 스크립트, 백업/복구 스크립트 고도화 |

---

## 18. 기술 스택

### 18.1. Frontend

- React
- TypeScript
- WebSocket/STOMP
- 실시간 위젯 UI
- 12-column grid 기반 대시보드

### 18.2. Backend

- Spring Boot
- REST API
- WebSocket/STOMP
- JWT 인증
- MQTT Consumer
- PostgreSQL
- Redis

### 18.3. Edge / Messaging

- SECS/GEM
- EdgeGateway
- MQTT Broker
- Metadata / Telemetry Topic

### 18.4. AI / Automation

- MCP Server
- HTTP Bridge
- 자연어 의도 분석
- Tool 기반 Backend API 매핑
- PendingAction 기반 사용자 확인 절차

### 18.5. Deployment

- Docker
- Docker Compose
- On-Premise 배포
- 환경변수 기반 Secret 분리
- 컨테이너 자동 재시작

---

## 19. 최종 결론

Nexus OS는 서로 다른 산업 장비의 데이터를 하나의 표준 구조로 수집하고, 실시간 대시보드와 MCP 기반 자연어 자동화를 제공하는 범용 장비 모니터링 플랫폼입니다.

이 프로젝트를 통해 장비 연결, 센서 자동 인식, 데이터 표준화, 실시간 시각화, 자연어 기반 위젯 제어, 온프레미스 배포까지 하나의 흐름으로 검증했습니다.

최종적으로 고객사 내부망에 설치 가능한 Docker Compose 기반 제품 구조를 갖추었으며, 향후 실제 장비 연동 확대와 이상 탐지, RBAC, 대용량 처리 구조로 확장할 수 있습니다.

