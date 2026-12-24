# 멀티에이전트 오케스트레이터 아키텍처와 역할별 모델 등급 전략

실무 멀티에이전트(Multi-Agent) 시스템에서는 전체 흐름을 지휘하는 주체를 **오케스트레이터(Orchestrator / Supervisor)**, 실제 도메인 작업을 실행하는 하위 에이전트를 **워커(Worker / Sub-agent)**로 분리해 설계한다.

이 문서는 개발·검증·운영·감시를 아우르는 **상태 기반 하이브리드 슈퍼바이저 아키텍처**, 비용과 성능을 함께 잡는 **역할별 LLM 모델 등급(Tier) 배치 전략**, 그리고 구축 시 자주 놓치는 **3가지 핵심 설계 원칙**을 정리한다.

---

## 1. 핵심 용어와 역할 분리

* **오케스트레이터 (Orchestrator / Supervisor / Planner)**: 전체 작업의 지휘자다. 사용자의 목표를 작은 작업 단위로 분해(Planning)하고, 적합한 워커에 할당(Routing)하며, 워커가 반환한 결과물을 취합·검증(Synthesis)한다. **직접 코드를 작성하거나 서버를 조작하지 않는 것**이 원칙이다.
* **워커 (Worker / Specialist)**: 특정 도메인에 특화된 실행 주체다. 각 워커는 전용 시스템 프롬프트와 **최소한의 도구(Tool/MCP) 권한**만 부여받는다. 예를 들어 개발 워커는 Git과 테스트 러너 권한만, 감시 워커는 로그·메트릭 조회(Read-Only) 권한만 갖는다.

---

## 2. 추천 아키텍처: 상태 기반 하이브리드 슈퍼바이저 구조

개발·보완(동기적 파이프라인)과 운영·감시(비동기적 상시 트리거)는 실행 주기가 다르다. 단순한 1:N 지시 구조보다는 **중앙 오케스트레이터 + 공유 상태(Shared State) + 이벤트 트리거**가 결합된 하이브리드 구조가 안정적이다.

```mermaid
flowchart TB
    User["사용자 목표 / 요청"] --> Orch["컨트롤 플레인<br/>Orchestrator (Supervisor)"]
    State[("Shared State Store<br/>JSON / DB / Git PR·Issue")] <--> Orch

    subgraph SyncLoop["개발 · 검증 루프 (동기 파이프라인)"]
        Dev["Dev Worker<br/>(코드 작성 · 테스트)"]
        SecQA["Security / QA Worker<br/>(SAST · 리뷰 · 엣지케이스)"]
        Dev -->|"결과물(Artifact)"| SecQA
        SecQA -->|"반려 (Reflexion, 최대 3회)"| Dev
    end

    subgraph OpsLayer["운영 자동화 계층"]
        HITL{"Human-in-the-Loop<br/>승인 게이트 (PR / Slack)"}
        Ops["Ops Worker<br/>(CI/CD · IaC · 배포/롤백)"]
        HITL -->|"승인"| Ops
    end

    subgraph AsyncLayer["상시 감시 계층 (비동기 트리거)"]
        Mon["Monitoring Worker<br/>(로그·메트릭 감시 / 1차 트리아지)"]
    end

    Orch --> Dev
    SecQA -->|"검증 통과"| Orch
    Orch --> HITL
    Mon -->|"이상 징후 에스컬레이션"| Orch
```

### 계층별 구성

1. **컨트롤 플레인 (Orchestrator & Shared State Store)**
   * 현재 단계, 할당된 이슈, 실패 횟수, 수정된 파일 목록 등 작업 전체 상태를 구조화된 상태 객체(JSON/DB 또는 Git PR/Issue)로 관리한다.
   * 에이전트 간에 대화 로그 전체를 넘기면 토큰이 급증하고 컨텍스트가 오염되므로, 반드시 **최종 결과물과 핵심 요약(Artifact)**만 상태를 통해 주고받는다.
2. **개발·검증 루프 (Dev ↔ Security/QA Worker)**
   * **Dev Worker**: 스펙에 따라 코드를 작성하고 단위 테스트를 추가해 로컬 빌드·테스트를 실행한다.
   * **Security / QA Worker**: 정적 분석(SAST), 린트, 보안 취약점 및 엣지케이스 리뷰를 수행한다.
   * 문제가 발견되면 최소한의 핸드오프로 Dev Worker에게 반려하는 **Reflexion 루프**를 돌리되, 무한 루프를 막기 위해 **최대 재시도 횟수(예: 3회)**를 강제한다.
3. **운영 자동화 계층 (Ops Worker + HITL 승인 게이트)**
   * **Ops Worker**: 검증이 끝난 코드의 CI/CD 트리거, IaC(Helm, Terraform 등) 변경, 배포 및 롤백 스크립트를 실행한다.
   * **Human-in-the-Loop(HITL) 게이트**: 프로덕션 배포나 DB 스키마 변경 같은 파괴적 작업(Destructive Action) 직전에는 반드시 사람의 최종 승인(Slack 승인 버튼, PR Approve 등)을 거친다.
4. **상시 감시 계층 (Monitoring Worker → 에스컬레이션)**
   * **Monitoring Worker**: 평상시에는 오케스트레이터와 독립적으로 로그·메트릭·알람을 감시하며 노이즈 필터링과 장애 원인 1차 요약(Triage)만 수행한다.
   * 실제 이상 징후가 확정되면 이벤트를 발생시켜 오케스트레이터를 깨우고, 오케스트레이터가 Dev/Ops 워커를 투입해 핫픽스나 롤백을 진행한다.

---

## 3. 역할별 LLM 모델 등급(Tier) 설정 전략

모든 워커에 최상위 모델을 붙이면 비용과 지연 시간(Latency)이 급격히 악화된다. 핵심 원칙은 **"설계·판단·검증은 최상위 모델, 실행은 중급 특화 모델, 상시 감시는 경량·로컬 모델"**로 나누는 것이다.

| 역할 | 권장 모델 등급 | 핵심 요구 역량 | 배치 이유 및 실무 팁 |
| :--- | :--- | :--- | :--- |
| **Orchestrator** (지휘/계획) | **Tier 1** (최상위 추론 모델) | 복잡한 문제 분해, 아키텍처 판단, 예외 상황 복구 | 호출 횟수는 적지만 판단이 틀리면 하위 워커 전체가 헛돈다. 비용을 아끼지 말아야 할 구간. |
| **Dev Worker** (개발) | **Tier 1.5 ~ 2** (코딩 특화 상위/중급 모델) | 긴 컨텍스트 이해, 멀티파일 편집, 정확한 Tool Calling | 단순 보일러플레이트·테스트는 중급 모델, 복잡한 비즈니스 로직·동시성 제어는 상위 모델로 동적 라우팅 권장. |
| **Security / QA Worker** (보완/리뷰) | **Tier 1** (상위 추론 모델) | 엣지케이스 탐색, 취약점 추론, 비판적 검토 | **Dev Worker와 다른 계열(벤더)의 모델**을 쓰는 편이 효과적이다(같은 모델은 동일한 논리적 맹점을 공유하는 경향이 있음). |
| **Ops Worker** (운영 자동화) | **Tier 2** (안정성 높은 중급 모델) | 엄격한 스키마 준수, 낮은 환각, 정확한 CLI/API 호출 | 창의성보다 정해진 스크립트와 도구를 실수 없이 호출하는 결정론적 안정성이 최우선. |
| **Monitoring Worker** (감시) | **Tier 3** (경량/초저가 API 또는 로컬 LLM) | 빠른 응답 속도, 저렴한 토큰 단가, 로그 패턴 분류 | 24시간 대량 로그를 훑어야 하므로 비용 최적화가 필수. 1차 필터링만 맡기고 심각한 건만 상위 모델로 에스컬레이션. |

---

## 4. 실무 구축 시 놓치기 쉬운 3가지 설계 원칙

### 1) 최소 권한의 원칙 (Least Privilege)
하나의 에이전트에 모든 MCP/도구를 한꺼번에 붙이지 않는다. 도구가 많아질수록 LLM의 도구 선택 정확도가 떨어지고, 개발 워커가 테스트 도중 운영 DB를 건드리는 식의 보안 사고 위험이 커진다.

### 2) 컨텍스트 격리 (Context Isolation)
개발 워커가 컴파일 에러를 다섯 번 고치며 쌓은 긴 디버깅 로그는 워커 내부에서만 소비하고 폐기한다. 오케스트레이터에게는 **"작업 완료, 수정된 파일 3개, 테스트 통과, 핵심 변경 요약"**만 반환하도록 설계해야 전체 시스템의 토큰 비용과 추론 품질이 안정적으로 유지된다.

### 3) 모델 게이트웨이 분리 (Role-based Routing)
에이전트 코드 내부에 특정 모델명을 하드코딩하지 않는다. 앞단에 모델 라우팅 프록시(예: LiteLLM 등)를 두고 `role:planner`, `role:coder`, `role:monitor` 같은 **역할 별칭(Alias)**으로 호출한다. 새 모델이 출시되거나 특정 API에 장애가 발생해도 코드 수정 없이 등급별 모델 교체와 폴백(Fallback)이 가능해진다.

---

## 5. 관련 문서

* [프로젝트 자율 재귀 개선 멀티에이전트 마스터 프롬프트와 필수 단서 조항](Autonomous_Recursive_Multi_Agent_Prompt.md)
* [사내 Local LLM 다중 API 키 로드밸런싱 및 에이전트 병렬 실행 가이드](Local_LLM_Multi_Key_Parallel_Execution_Guide.md)
* [에이전트 오케스트레이터 (Orca & Paseo)](AI_Coding_Agent_Orchestrators_Orca_Paseo.md)
* [상황별 MCP 선택과 빠른 연결](MCP_Selection_Guide.md)
