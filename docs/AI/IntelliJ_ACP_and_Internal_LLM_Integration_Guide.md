# IntelliJ IDEA 플러그인과 AI CLI(Antigravity · 사내 DeepSeek API) 연동 가이드

IntelliJ IDEA 내부의 AI 채팅·코드 Diff 기능에 외부 AI CLI 에이전트를 합쳐 사용하려면 JetBrains가 지원하는 표준 프로토콜인 **ACP(Agent Client Protocol)** 설정 파일(`acp.json`)을 활용한다.

다만 **공식 Antigravity CLI(`agy`)는 Google 계정 인증과 Google Cloud Code 엔드포인트를 통해 제공되는 모델만 호출하므로 사내 DeepSeek 같은 커스텀 API 키(BYOK)를 기본 지원하지 않는다.** 따라서 사내 Local LLM API를 써야 하는 업무 환경과 Google 공식 모델을 써도 되는 개인·외부 프로젝트 환경에 맞춰 연동 구성을 분리해야 한다.

---

## 1. 환경별 연동 구조 비교

```mermaid
flowchart LR
    subgraph IJ["IntelliJ IDEA"]
        Chat["AI Chat 도구 창\n(ACP 호스트 + Visual Diff)"]
        Plugin["Continue 플러그인\n(Tab 자동완성 + 인라인 편집)"]
    end

    subgraph Agents["로컬 CLI 에이전트 (stdio ACP)"]
        OC["OpenCode / Claude Code\n(사내 DeepSeek 연결)"]
        AGY["Antigravity CLI\n(agy acp --stdio)"]
    end

    subgraph Endpoints["LLM 엔드포인트"]
        Internal[("사내 Local LLM / DeepSeek\n(또는 로컬 LiteLLM 다중 키 프록시)")]
        Google[("Google Cloud Code\n(Gemini 등 공식 모델)")]
    end

    Chat -->|"~/.jetbrains/acp.json\n(업무용 사내 LLM)"| OC --> Internal
    Chat -->|"~/.jetbrains/acp.json\n(외부 허용 프로젝트)"| AGY --> Google
    Plugin -->|"~/.continue/config.yaml"| Internal
```

| 사용 목적 | 권장 구성 | 사내 DeepSeek API 지원 | IntelliJ 통합 방식 |
| :--- | :--- | :---: | :--- |
| **사내 DeepSeek API로 IntelliJ 에이전트 사용** | **IntelliJ ACP (`acp.json`) + OpenCode / Claude Code** | O | IntelliJ **AI Chat** 패널에 에이전트 직접 통합 및 Visual Diff 수락 |
| **사내 DeepSeek API로 자동완성(Tab)·인라인 편집까지 사용** | **Continue 플러그인 + 사내 API (또는 로컬 LiteLLM 프록시)** | O | 전용 플러그인 사이드바, 코드 자동완성, 드래그 인라인 수정 |
| **Antigravity CLI(`agy`)를 IntelliJ에 통합** | **IntelliJ ACP (`acp.json`) + `agy acp --stdio`** | X (Google 공식 모델 전용) | IntelliJ **AI Chat** 패널에 `agy` 직접 통합 |

> [!WARNING]
> 커뮤니티에 `free-antigravity-cli`처럼 로컬 프록시로 요청을 가로채 Antigravity CLI에 커스텀 API를 붙이는 비공식 래퍼도 존재한다. 다만 `agy` 업데이트 시 동작이 깨지거나 사내 보안 정책에 위배될 수 있으므로, 사내 DeepSeek API가 필수인 환경에서는 공식적으로 커스텀 엔드포인트를 지원하는 **OpenCode·Claude Code(ACP)** 또는 **Continue 플러그인** 조합이 안정적이다.

---

## 2. 사내 DeepSeek API를 IntelliJ 플러그인에 연동하기

### 방법 A. IntelliJ ACP (`acp.json`)에 OpenCode · Claude Code 연결

IntelliJ IDEA의 **AI Chat(AI Assistant)** 도구 창은 표준 입출력(`stdio`) 기반의 JSON-RPC 프로토콜인 **ACP**로 로컬 CLI 에이전트를 연결한다. 별도 플러그인을 새로 개발하지 않아도 터미널에서 쓰던 에이전트를 IDE 안으로 그대로 끌어들일 수 있다.

#### 1) `acp.json` 설정 파일 열기

1. IntelliJ 우측 **AI Chat** 도구 창을 연다.
2. 우측 상단 메뉴(`...` 또는 에이전트 선택 드롭다운)에서 **Add Custom Agent**를 클릭한다.
3. 전역 설정 파일이 자동으로 생성되거나 열린다.
   * **Windows**: `%USERPROFILE%\.jetbrains\acp.json`
   * **macOS / Linux**: `~/.jetbrains/acp.json`

#### 2) 사내 DeepSeek API가 연결된 CLI 에이전트 등록
**OpenCode**는 OpenAI 호환 사내 DeepSeek API와 `acp` 모드를 기본 지원한다. **Claude Code**는 이미 `%USERPROFILE%\.claude\settings.json`에 사내 DeepSeek API(또는 [로컬 LiteLLM 다중 키 프록시](Local_LLM_Multi_Key_Parallel_Execution_Guide.md))가 설정되어 있다면 ACP 어댑터(`@zed-industries/claude-code-acp`)를 통해 그대로 연결된다.

```json
{
  "agent_servers": {
    "opencode-deepseek": {
      "command": "opencode",
      "args": ["acp"],
      "use_idea_mcp": true,
      "use_custom_mcp": true
    },
    "claude-code-deepseek": {
      "command": "npx",
      "args": ["-y", "@zed-industries/claude-code-acp"],
      "use_idea_mcp": true,
      "use_custom_mcp": true
    }
  }
}
```

* **`use_idea_mcp: true`**: 에이전트가 IntelliJ 내부 프로젝트 인덱스, 현재 열린 파일, 컴파일 오류(Problems) 정보를 MCP 도구로 함께 조회할 수 있게 허용한다.
* 설정 저장 후 **IntelliJ를 재시작**하면 AI Chat 상단 드롭다운에서 `opencode-deepseek` 또는 `claude-code-deepseek`을 선택해 사용할 수 있다.

---

### 방법 B. 코드 자동완성(Tab)과 인라인 편집까지 통합 (`Continue` 플러그인)

ACP 기반 채팅 에이전트에 더해 에디터 내부 **Tab 자동완성(Autocomplete)**과 선택 영역 인라인 수정(`Ctrl+I`)까지 사내 DeepSeek API로 처리하려면 IntelliJ 마켓플레이스에서 오픈소스 **Continue** 플러그인을 설치한다.

1. IntelliJ **Settings** → **Plugins** → Marketplace에서 `Continue` 검색 후 설치
2. `%USERPROFILE%\.continue\config.yaml` (macOS/Linux: `~/.continue/config.yaml`) 작성

```yaml
name: Company DeepSeek Config
version: 1.0.0
schema: v1
models:
  - name: Company DeepSeek Chat
    provider: openai
    model: company-deepseek
    apiBase: http://localhost:4000/v1   # 사내 LLM /v1 주소 또는 로컬 LiteLLM 다중 키 프록시
    apiKey: sk-company-key-01
    roles:
      - chat
      - edit
      - apply
      - autocomplete
```

`apiBase`에 [로컬 LiteLLM 다중 키 로드밸런서](Local_LLM_Multi_Key_Parallel_Execution_Guide.md)(`http://localhost:4000/v1`)를 연결해 두면, IntelliJ 플러그인에서 동시에 발생하는 자동완성 요청과 채팅 요청도 발급받은 여러 개의 사내 API 키로 자동 분산된다.

---

## 3. Antigravity CLI (`agy`)를 IntelliJ 플러그인에 연동하기 (Google 공식 모델)

외부 클라우드 모델 사용이 허용된 프로젝트에서 **Antigravity CLI(`agy`)**를 IntelliJ AI Chat 패널에 직접 통합하려면 `agy`에 내장된 **`agy acp`** 서브커맨드를 `acp.json`에 등록한다.

### 1) CLI 로그인 및 ACP 지원 확인

```bash
# 설치 및 서브커맨드 확인
agy acp --help

# 최초 1회 Google 계정 인증
agy acp --login
```

### 2) `~/.jetbrains/acp.json`에 `antigravity` 등록

```json
{
  "agent_servers": {
    "antigravity": {
      "command": "agy",
      "args": ["acp", "--stdio"],
      "use_idea_mcp": true,
      "use_custom_mcp": true
    }
  }
}
```

* Windows 환경에서 IntelliJ가 PATH의 `agy`를 찾지 못한다면 PowerShell에서 `where.exe agy`로 확인한 절대 경로(예: `C:\\Users\\<계정>\\...\\agy.exe`)를 `"command"`에 직접 기입한다.
* IntelliJ 재시작 후 AI Chat 에이전트 선택 목록에서 `antigravity`를 고르면 프로젝트 루트의 `.agents/skills/`와 `.gemini/GEMINI.md` 규칙이 그대로 적용된 상태로 IntelliJ 안에서 작업할 수 있다.

---

## 4. 관련 문서

* [사내 Local LLM 다중 API 키 로드밸런싱 및 에이전트 병렬 실행 가이드](Local_LLM_Multi_Key_Parallel_Execution_Guide.md)
* [Claude CLI - 다중 모델(Multi-Model) 및 DeepSeek 연동 가이드 (Windows)](Claude_CLI_DeepSeek_Setup.md)
* [Antigravity CLI 설정](Antigravity_CLI_Configuration.md)
* [Antigravity CLI (`agy`) vs OpenCode 비교](AGY_vs_OpenCode_Comparison.md)
