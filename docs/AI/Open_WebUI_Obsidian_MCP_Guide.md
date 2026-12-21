# Open WebUI와 Obsidian MCP 연동 가이드 (및 더 나은 개인 문서 정리 대안)

사내 Local LLM을 연결해 띄운 **Open WebUI**에서 채팅하면서 내 **Obsidian Vault(로컬 마크다운 노트)**를 직접 읽고, 검색하고, 대화 내용을 노트로 바로 저장하려면 **MCP(Model Context Protocol)**로 두 도구를 연결하면 된다.

이 문서는 이미 [내부망 Open WebUI 설치 가이드](Open_WebUI_Internal_Network_Setup.md)로 Windows PC(Python 3.11 `.venv`)에 Open WebUI를 띄운 상태를 기준으로 **Node.js 없이 Python `pip`만으로 Obsidian MCP를 연동하는 절차**와, **개인용 LLM 채팅 + 문서 정리 목적에서 더 편한 대안**을 함께 비교·추천한다.

---

## 1. 연동 구조 한눈에 보기

Open WebUI는 웹 서버 형태이기 때문에 로컬 표준 입출력(`stdio`) 기반의 MCP 서버를 직접 띄우지 않고, Open WebUI 공식 프록시인 **`mcpo`(MCP-to-OpenAPI Proxy)**를 중간에 두어 OpenAPI(REST) 도구 서버로 연결하는 방식이 가장 안정적이다.

```mermaid
flowchart LR
    U["브라우저 (Open WebUI :8080)"] --> M["mcpo 프록시 (:8000)"]
    M -->|"stdio"| O["mcp-obsidian"]
    O -->|"Local REST API (:27124)"| V["Obsidian 앱 (내 Vault)"]
```

* **`Obsidian Local REST API` 플러그인**: 실행 중인 Obsidian 앱에 로컬 API 엔드포인트를 열어 준다.
* **`mcp-obsidian`**: `Local REST API`와 통신해 노트 조회·검색·생성·수정 도구를 제공하는 Python MCP 서버다.
* **`mcpo`**: `mcp-obsidian`을 Open WebUI가 바로 등록할 수 있는 OpenAPI HTTP 서버(`http://127.0.0.1:8000/obsidian`)로 감싸 준다.

---

## 2. Step 1: Obsidian `Local REST API` 플러그인 설정

1. Obsidian을 열고 좌측 하단 **설정(⚙️) → 커뮤니티 플러그인(Community plugins)**으로 이동한다.
2. 커뮤니티 플러그인 사용을 켠 뒤 **탐색(Browse)**에서 **`Local REST API`**를 검색해 설치·활성화한다.
3. 좌측 하단 **Local REST API** 설정 화면에서 다음 두 가지를 확인한다.
   * **API Key**: 자동 생성된 키를 복사해 둔다.
   * **Port**: 기본값 `27124` (HTTPS) 유지. *(Obsidian이 켜져 있어야 API가 응답한다.)*

> [!NOTE]
> 사내 방화벽 때문에 Obsidian 커뮤니티 플러그인 마켓 접속이 막혀 있다면, GitHub(`coddingtonbear/obsidian-local-rest-api`)의 Releases 페이지에서 `main.js`, `manifest.json`, `styles.css` 3개 파일을 내려받아 `<내 Vault 폴더>\.obsidian\plugins\obsidian-local-rest-api\` 경로에 복사한 뒤 Obsidian을 재시작하면 활성화할 수 있다.

---

## 3. Step 2: `mcpo`와 `mcp-obsidian` 설치 (Windows PowerShell)

기존에 만들어 둔 `C:\open-webui\.venv` 가상환경을 그대로 사용하면 Node.js나 `uv`를 별도로 설치하지 않아도 된다.

```powershell
Set-Location C:\open-webui
.\.venv\Scripts\Activate.ps1

pip install mcpo mcp-obsidian
```

설치가 끝나면 가상환경 안에 실행 파일 두 개가 생성된다.

* `C:\open-webui\.venv\Scripts\mcpo.exe`
* `C:\open-webui\.venv\Scripts\mcp-obsidian.exe`

---

## 4. Step 3: `mcpo` 설정 파일 및 실행 스크립트 작성

### 1) `C:\open-webui\mcpo-config.json` 작성

`OBSIDIAN_API_KEY`에 Step 1에서 복사한 Local REST API 키를 넣는다. JSON 안에서 Windows 경로 역슬래시는 `\\`로 이스케이프해야 한다.

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "C:\\open-webui\\.venv\\Scripts\\mcp-obsidian.exe",
      "args": [],
      "env": {
        "OBSIDIAN_API_KEY": "<Obsidian-Local-REST-API-키>",
        "OBSIDIAN_HOST": "127.0.0.1",
        "OBSIDIAN_PORT": "27124"
      }
    }
  }
}
```

### 2) `C:\open-webui\start-mcpo.ps1` 작성 및 실행

```powershell
# C:\open-webui\start-mcpo.ps1
Set-Location $PSScriptRoot
.\.venv\Scripts\Activate.ps1

# mcpo 프록시 실행 (포트 8000, Open WebUI 연결용 임의 API 키 지정)
mcpo --config "$PSScriptRoot\mcpo-config.json" --host 127.0.0.1 --port 8000 --api-key "local-mcpo-secret"
```

새 PowerShell 창을 열어 실행한다. (Open WebUI가 떠 있는 창은 그대로 둔다.)

```powershell
.\start-mcpo.ps1
```

정상 기동 여부는 다른 PowerShell 창에서 아래 명령으로 확인한다. OpenAPI JSON 스펙이 출력되면 준비 완료다.

```powershell
curl.exe -s "http://127.0.0.1:8000/obsidian/openapi.json" -H "Authorization: Bearer local-mcpo-secret"
```

---

## 5. Step 4: Open WebUI에 Obsidian 도구 서버 등록

1. 브라우저에서 Open WebUI(`http://localhost:8080`)에 접속한다.
2. 좌측 하단 프로필 → **관리자 패널(Admin Panel) → 설정(Settings) → 외부 도구(External Tools)**(버전에 따라 **통합(Integrations)** 또는 **도구(Tools)** 메뉴)로 이동한다.
3. **`+` (연결 추가)** 버튼을 누르고 아래 값을 입력한다.
   * **Type**: `OpenAPI`
   * **URL**: `http://127.0.0.1:8000/obsidian`
   * **Auth**: `Bearer` / 키 값: `local-mcpo-secret` (`start-mcpo.ps1`에서 지정한 값)
4. 우측 **연결 확인(🔄)**을 눌러 초록색 성공 표시가 뜨는지 확인하고 저장한다.
5. 새 채팅을 열고 입력창 좌측의 **`+` / 도구(Tools)** 아이콘에서 **obsidian** 서버를 켠다.

### 사용 예시 프롬프트

* *"내 Obsidian Vault에서 `Kafka` 관련 노트를 검색해서 핵심만 3줄로 요약해 줘."*
* *"방금 정리한 장애 원인 분석 내용을 `Inbox/2026-12-21_장애요약.md` 노트로 저장해 줘."*
* *"`Weekly/2026-W51.md` 파일 끝에 오늘 완료한 작업 3가지를 추가해 줘."*

> [!WARNING]
> **사내 Local LLM에서 도구 호출이 동작하지 않을 때**
>
> MCP 도구 연동은 LLM의 **Function Calling(Tool Use)** 능력에 크게 의존한다. 사내 Local LLM 모델이 도구 호출을 제대로 못 하거나 JSON 인자를 깨뜨린다면:
> 1. **워크스페이스(Workspace) → 모델(Models) → 사용 중인 모델 편집 → 고급 매개변수(Advanced Params)**에서 **Function Calling** 옵션을 `Native` 대신 `Default`로 바꿔 테스트해 본다.
> 2. 모델 자체가 Tool Calling을 지원하지 않는 구버전/경량 모델이라면 MCP 연동 대신 아래 6장의 **Obsidian 플러그인 직접 연동**을 쓰는 편이 훨씬 안정적이다.

---

## 6. 이보다 더 나은 방법은 없을까? (목적별 비교 및 추천)

**"편하게 LLM을 쓰면서 개인 문서 정리도 함께 한다"**가 목적이라면, Open WebUI + Obsidian MCP 방식은 생각보다 손이 많이 가는 구조다. 채팅할 때마다 **Open WebUI + mcpo + Obsidian 앱 3개를 동시에 띄워 둬야 하고**, 사내 Local LLM의 Tool Calling 정확도가 조금만 떨어져도 파일 저장·수정이 어긋나기 때문이다.

실제 사용 패턴에 맞춰 아래 3가지 대안 중 선택하는 편을 권장한다.

| 방식 | 구성 요소 | 장점 | 단점 | 추천 상황 |
| :--- | :--- | :--- | :--- | :--- |
| **A. Open WebUI + Obsidian MCP** *(본 문서)* | Open WebUI + `mcpo` + Obsidian | 채팅창 하나에서 대화와 노트 저장을 모두 처리 | 프로세스 3개 상시 실행 필요, Local LLM의 Tool Calling 품질에 민감 | 채팅 흐름 그대로 특정 노트에 자동 기록하고 싶을 때 |
| **B. 하이브리드 (가장 추천)**<br/>일반 채팅은 Open WebUI + 문서 정리는 **Obsidian 플러그인(`Copilot` / `Smart Composer`)** | Open WebUI + Obsidian (API 직접 연결) | `mcpo` 불필요, Tool Calling 약한 모델도 정상 동작, 현재 열린 노트 요약·Vault 검색(RAG)이 가장 빠름 | 화면을 두 곳(브라우저 / Obsidian)으로 나눠 씀 | **일상 LLM 질문과 개인 지식 관리를 둘 다 쾌적하게 쓰고 싶을 때** |
| **C. Open WebUI 단독 사용**<br/>(내장 **Notes** + **Knowledge Base**) | Open WebUI 단독 | 앱을 하나만 띄우면 됨, 추가 설치·플러그인 없음 | Obsidian의 로컬 `*.md` 파일 관리·백링크·그래프 뷰 불가 | 가벼운 메모·문서 Q&A만 필요하고 Obsidian 고집이 없을 때 |
| **D. Obsidian Vault + CLI 에이전트**<br/>(Claude Code / OpenCode) | Obsidian + 터미널 CLI | 마크다운 파일 수십 개 일괄 분류·태깅·목차 정리 속도 압도적 | 브라우저 채팅 UX보다 터미널 작업에 가까움 | 쌓인 노트를 한꺼번에 구조화·리팩터링할 때 |

### 현실적인 최적 추천: **B안 (하이브리드) + 필요 시 D안**

*(단계별 설치·설정과 실전 프롬프트 템플릿은 [Open WebUI + Obsidian 하이브리드 개인 지식 관리 가이드](Open_WebUI_Obsidian_Hybrid_Workflow_Guide.md) 참고)*

1. **평소 빠른 질문·코드/로그 분석·문서 첨부 Q&A**: 지금 띄워 둔 **Open WebUI**에서 편하게 대화한다.
2. **개인 노트 작성·요약·Vault 기반 검색**: Obsidian 안에 **`Copilot`**(또는 **`Smart Composer`**) 커뮤니티 플러그인을 설치하고, 설정의 **Custom OpenAI Model**에 사내 Local LLM 주소(`http://<사내-LLM>/v1`)와 API 키를 직접 넣는다.
   * MCP 브리지 없이도 현재 보고 있는 노트를 바로 요약하거나, Vault 전체 노트를 대상으로 질문하고, 대화 결과를 클릭 한 번으로 새 노트로 저장할 수 있다.
   * Tool Calling 성능이 아쉬운 사내 Local LLM에서도 안정적으로 동작한다.
3. **노트가 많이 쌓였을 때 일괄 정리**: Vault 폴더에서 CLI 에이전트([Obsidian · Claude Code 연동 가이드](Obsidian_Claude_Code_DeepSeek_Guide.md))를 한 번 돌려 태그·폴더·요약본을 정리한다.

---

## 7. 관련 문서

* [제한된 내부망 환경에서 Open WebUI 설치 및 사내 Local LLM 연동 가이드](Open_WebUI_Internal_Network_Setup.md)
* [Obsidian · Claude Code 연동 가이드 (DeepSeek API)](Obsidian_Claude_Code_DeepSeek_Guide.md)
* [상황별 MCP 선택과 빠른 연결](MCP_Selection_Guide.md)
