# IntelliJ IDEA Marketplace 무료 플러그인과 AI CLI(사내 DeepSeek · Antigravity) 연동 가이드

JetBrains AI 유료 구독 없이 **IntelliJ IDEA Marketplace에서 제공하는 무료 플러그인**만으로 사내 Local LLM(DeepSeek 등 OpenAI·Anthropic 호환 API)이나 로컬 AI CLI 에이전트를 IDE에 통합해 사용하는 방법을 정리한다.

먼저 확인할 제약이 하나 있다. **공식 Antigravity CLI(`agy`)는 Google 계정 인증과 Google Cloud Code 엔드포인트의 공식 모델만 호출하므로 사내 DeepSeek API 키(BYOK)를 직접 연결할 수 없다.** 따라서 사내 DeepSeek API를 IntelliJ 안에서 쓰려면 **`Claude Code [Beta]`, `Cline`, `Continue`, `ProxyAI`** 같은 무료 Marketplace 플러그인을 선택해야 하며, `agy` 연동은 외부 모델 사용이 허용된 프로젝트에서 컴패니언 플러그인으로 분리해 구성한다.

---

## 1. JetBrains 유료 구독 없이 쓰는 Marketplace 플러그인 비교

| 플러그인 (Marketplace 검색명) | 사내 DeepSeek API 지원 | 핵심 특징 및 추천 용도 |
| :--- | :---: | :--- |
| **`Claude Code [Beta]`** (Anthropic 공식) | O (로컬 CLI 경유) | 이미 사내 DeepSeek(또는 로컬 LiteLLM 프록시)가 연결된 `claude` CLI를 IntelliJ Diff 뷰어·열린 파일 컨텍스트와 그대로 연결 |
| **`Cline`** (무료·오픈소스) | O (직접 연결) | 별도 CLI 없이 플러그인 UI에서 `OpenAI Compatible` 엔드포인트와 키만 입력해 자율 코딩 에이전트(파일 수정·터미널 실행) 사용 |
| **`Continue`** / **`ProxyAI`** (무료·오픈소스) | O (직접 연결) | 에이전트 작업 외에 **에디터 코드 자동완성(Tab)**과 드래그 인라인 편집(`Ctrl+I`)까지 사내 DeepSeek으로 처리 |
| **`Antigravity CLI Companion`** 등 | X (Google 공식 모델 전용) | IntelliJ 내장 터미널에서 실행한 `agy`에 현재 열린 파일·선택 영역 컨텍스트를 연결 |

> [!TIP]
> 위 플러그인들은 모두 JetBrains AI Assistant 유료 플랜과 무관하게 **IntelliJ Community / Ultimate 모두에서 무료로 설치**해 사용할 수 있다.

---

## 2. [추천 1] `Claude Code [Beta]` 플러그인 + 사내 DeepSeek 연결 CLI

이미 PC에 `claude` CLI가 설치되어 있고 사내 DeepSeek API(또는 [로컬 LiteLLM 다중 키 프록시](Local_LLM_Multi_Key_Parallel_Execution_Guide.md))를 연결해 쓰고 있다면 가장 손쉬운 방법이다. 터미널 텍스트 대신 **IntelliJ 네이티브 Diff 뷰어**로 변경 사항을 검토하고 수락할 수 있다.

### 설치 및 연동 절차

1. **플러그인 설치**
   * IntelliJ **Settings** (`Ctrl+Alt+S`) → **Plugins** → **Marketplace** 탭에서 **`Claude Code [Beta]`** 검색 후 설치 및 IDE 재시작
2. **사내 DeepSeek 설정 확인 (`%USERPROFILE%\.claude\settings.json`)**
   * 로컬 `claude` CLI가 사내 API(또는 로컬 LiteLLM 프록시)를 바라보도록 되어 있으면 플러그인도 같은 설정을 그대로 사용한다.
   ```json
   {
     "env": {
       "ANTHROPIC_BASE_URL": "http://localhost:4000",
       "ANTHROPIC_API_KEY": "sk-local-litellm-proxy",
       "API_TIMEOUT_MS": "600000"
     },
     "model": "company-deepseek"
   }
   ```

3. **IntelliJ와 CLI 연결**
   * 단축키(`Ctrl+Esc` / macOS `Cmd+Esc`)로 세션을 열거나, IntelliJ 하단 **Terminal** 탭에서 `claude`를 실행한 뒤 `/ide` 명령어를 입력해 현재 열려 있는 IntelliJ 창과 연결한다.
   * 연결이 완료되면 에디터에서 드래그한 코드 영역과 컴파일 오류(Problems)가 자동으로 컨텍스트에 공유되며, 코드 수정 제안이 IntelliJ Diff 탭으로 열린다.

---

## 3. [추천 2] `Cline` 플러그인으로 사내 DeepSeek 직접 연결 (CLI 불필요)

별도 CLI 도구나 터미널 연동 없이 **IntelliJ 사이드바 안에서 바로 자율 코딩 에이전트**를 쓰고 싶다면 **Cline**이 가장 간편하다.

### 설치 및 설정 절차

1. **Settings** → **Plugins** → **Marketplace**에서 **`Cline`** 검색 후 설치 및 재시작
2. 우측 사이드바에서 **Cline** 패널을 열고 설정(⚙️) 클릭
3. **API Provider** 항목에서 **`OpenAI Compatible`** 선택 후 아래 값 입력:
   * **Base URL**: `http://사내-LLM-서버주소/v1` (다중 키 병렬 프록시 사용 시 `http://localhost:4000/v1`)
   * **API Key**: 발급받은 사내 DeepSeek API 키
   * **Model ID**: 사내 서버에 등록된 모델명 (예: `deepseek-chat`, `deepseek-reasoner`, `company-deepseek`)
4. 저장 후 사이드바 채팅창에서 프로젝트 분석, 멀티 파일 수정, Gradle/Maven 테스트 실행을 바로 지시한다.

---

## 4. [추천 3] `Continue` / `ProxyAI`로 코드 자동완성(Tab)까지 통합

자율 에이전트 외에 코딩 중 실시간 **Tab 자동완성(Autocomplete)**과 선택 영역 인라인 편집까지 사내 DeepSeek으로 쓰고 싶다면 **Continue** 또는 **ProxyAI**를 설치한다.

### Continue 설정 예시 (`%USERPROFILE%\.continue\config.yaml`)

1. **Settings** → **Plugins** → **Marketplace**에서 **`Continue`** 설치 및 재시작
2. Continue 사이드바의 설정(⚙️)을 열어 `config.yaml`에 사내 엔드포인트 등록:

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

> **ProxyAI**를 선호한다면 Marketplace에서 `ProxyAI`를 설치한 뒤 **Settings → Tools → ProxyAI → Providers → Custom OpenAI**에서 동일한 Base URL, API Key, Model ID를 UI로 입력하면 YAML 작성 없이 바로 사용할 수 있다.

---

## 5. Antigravity CLI (`agy`)를 IntelliJ Marketplace 플러그인으로 연동하기

외부 모델 사용이 허용된 개인·오픈소스 프로젝트에서 **Antigravity CLI(`agy`)**를 IntelliJ와 함께 쓰고 싶을 때의 구성이다.

1. **Marketplace 플러그인 설치**: **Settings → Plugins → Marketplace**에서 `Antigravity`를 검색해 컴패니언 플러그인(예: `Antigravity CLI Companion`, `Switch2Antigravity` 등)을 설치한다.
2. **내장 터미널 연동**: IntelliJ 하단 **Terminal** 탭에서 프로젝트 루트 기준으로 `agy`를 실행한다. 플러그인이 열어 둔 로컬 컨텍스트 브리지(MCP)를 통해 현재 편집 중인 파일과 커서 위치 정보를 공유하며 작업할 수 있다.

---

## 6. (참고) JetBrains AI Assistant 유료/번들 환경의 ACP 연동

만약 이미 JetBrains AI Assistant(AI Chat)를 사용 중인 환경이라면 별도 서드파티 플러그인 없이 `~/.jetbrains/acp.json` (Windows: `%USERPROFILE%\.jetbrains\acp.json`)에 **ACP(Agent Client Protocol)** 지원 CLI를 직접 등록할 수 있다.

```json
{
  "agent_servers": {
    "opencode-deepseek": {
      "command": "opencode",
      "args": ["acp"],
      "use_idea_mcp": true,
      "use_custom_mcp": true
    },
    "antigravity": {
      "command": "agy",
      "args": ["acp", "--stdio"],
      "use_idea_mcp": true,
      "use_custom_mcp": true
    }
  }
}
```

---

## 7. 관련 문서

* [사내 Local LLM 다중 API 키 로드밸런싱 및 에이전트 병렬 실행 가이드](Local_LLM_Multi_Key_Parallel_Execution_Guide.md)
* [Claude CLI - 다중 모델(Multi-Model) 및 DeepSeek 연동 가이드 (Windows)](Claude_CLI_DeepSeek_Setup.md)
* [Antigravity CLI 설정](Antigravity_CLI_Configuration.md)
* [Antigravity CLI (`agy`) vs OpenCode 비교](AGY_vs_OpenCode_Comparison.md)
