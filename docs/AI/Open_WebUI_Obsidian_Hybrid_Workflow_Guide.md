# Open WebUI + Obsidian 하이브리드 개인 지식 관리 가이드 (사내 Local LLM)

사내 Local LLM을 이용해 **일상적인 AI 질문·분석**과 **개인 문서 정리**를 함께 해결할 때, 가장 안정적이고 손이 덜 가는 구성은 **Open WebUI와 Obsidian을 역할에 따라 나눠 쓰는 하이브리드 방식**이다.

MCP 프록시(`mcpo`)를 띄워 두 도구를 억지로 묶는 대신, **Open WebUI는 범용 채팅·자료 분석 창구로 쓰고, Obsidian에는 `Copilot` 플러그인을 붙여 사내 LLM API를 직접 연결**한다. 이 문서는 제한된 내부망(Windows PC, GitHub 다운로드 가능) 환경에서 이 구성을 바로 세팅하고 실무에 쓰는 절차를 정리한다.

---

## 1. 하이브리드 구조 및 역할 분담

두 도구 모두 같은 사내 Local LLM 서버(`/v1`)에 직접 붙기 때문에 중간 브리지나 추가 백그라운드 프로세스가 필요 없다.

```mermaid
flowchart TB
    LLM["사내 Local LLM API<br/>(http://internal-llm/v1)"]
    OW["Open WebUI (브라우저 :8080)<br/>일반 질문 · 코드/로그 분석 · PDF 첨부"]
    OB["Obsidian + Copilot 플러그인<br/>열린 노트 요약 · 다중 노트 종합 · 원클릭 노트 저장"]

    OW <-->|"OpenAI 호환 API"| LLM
    OB <-->|"OpenAI 호환 API (직접 연결)"| LLM
```

| 작업 유형 | 사용할 도구 | 이유 |
| :--- | :--- | :--- |
| 빠른 질문, 에러 로그 분석, 코드 생성, PDF/파일 올려서 질문 | **Open WebUI** | 대화 히스토리 검색, 모델 전환, 멀티턴 채팅 UX가 가장 쾌적함 |
| 내가 쓴 메모 다듬기, 회의록 구조화, 여러 노트 묶어 요약 | **Obsidian + Copilot** | 현재 열린 노트와 `[[관련 노트]]`를 바로 컨텍스트로 불러와 즉시 마크다운으로 저장 가능 |
| 쌓인 노트 수십 개를 한꺼번에 분류·태깅·목차 정리 | **CLI 에이전트** (필요 시) | Vault 폴더에서 일괄 파일 수정할 때 가장 빠름 ([Claude Code 연동 가이드](Obsidian_Claude_Code_DeepSeek_Guide.md)) |

---

## 2. Step 1: Obsidian `Copilot` 플러그인 설치

Obsidian 안에서 사내 LLM을 직접 호출하려면 **`Copilot`**(`logancyang/obsidian-copilot`) 커뮤니티 플러그인을 설치한다. *(비슷한 대안으로 `Smart Composer`도 동일한 방식으로 사내 OpenAI 호환 API를 지원한다.)*

### 방법 A: Obsidian 마켓에서 바로 설치 (마켓 접속 가능 시)

1. Obsidian 좌측 하단 **설정(⚙️) → 커뮤니티 플러그인(Community plugins)**으로 이동한다.
2. **탐색(Browse)**에서 **`Copilot`**(제작자: Logan Yang)을 검색해 **설치 → 활성화**한다.

### 방법 B: GitHub에서 수동 설치 (사내 방화벽으로 마켓만 막힌 경우)

1. 브라우저에서 `https://github.com/logancyang/obsidian-copilot/releases` 최신 릴리스 페이지로 이동한다.
2. Assets에서 **`main.js`**, **`manifest.json`**, **`styles.css`** 3개 파일을 내려받는다.
3. PowerShell에서 내 Obsidian Vault의 플러그인 폴더를 만들고 3개 파일을 복사한다.

```powershell
# 예: Vault 경로가 C:\Users\<사용자>\Documents\MyVault 인 경우
$VaultPath = "C:\Users\<사용자>\Documents\MyVault"
$PluginDir = "$VaultPath\.obsidian\plugins\copilot"

New-Item -ItemType Directory -Force -Path $PluginDir | Out-Null
Copy-Item "$HOME\Downloads\main.js", "$HOME\Downloads\manifest.json", "$HOME\Downloads\styles.css" -Destination $PluginDir
```

4. Obsidian을 재시작한 뒤 **설정 → 커뮤니티 플러그인 → 설치된 플러그인**에서 **Copilot** 토글을 켠다.

---

## 3. Step 2: 사내 Local LLM (OpenAI 호환 API) 연결

먼저 사내 LLM 서버에서 사용 가능한 정확한 모델 ID를 확인해 둔다.

```powershell
curl.exe -s "http://<사내-LLM-서버주소>/v1/models" -H "Authorization: Bearer <사내-발급-API-KEY>"
```

그다음 Obsidian에서 Copilot 모델 설정을 등록한다.

1. **설정(⚙️) → 커뮤니티 플러그인 → Copilot** 메뉴로 이동한다.
2. **Models** (또는 **BYOK / Custom Models**) 탭에서 **Add Custom Model** (또는 **Add a custom provider**)을 클릭한다.
3. 아래 항목을 사내 정보에 맞게 입력한다.
   * **Model Name (ID)**: `/v1/models` 응답의 `"id"` 값과 **완전히 동일하게** 입력 (예: `deepseek-chat`, `deepseek-reasoner`)
   * **Provider**: `OpenAI Format` (또는 `3rd party (openAI-format)`)
   * **Base URL**: `http://<사내-LLM-서버주소>/v1` *(끝에 `/v1` 포함 여부 확인)*
   * **API Key**: 사내에서 발급받은 API 키 입력
   * **CORS 옵션** (`Enable CORS` 또는 `Stream`): 사내 서버가 브라우저 CORS 헤더를 주지 않아 에러가 난다면 해당 옵션(또는 `Enable CORS` / `Use Obsidian requestUrl`)을 토글해 테스트한다.
4. **Verify / Test** 버튼으로 연결을 확인하고 저장한다.
5. Obsidian 우측 사이드바에서 **Copilot 채팅 아이콘**을 열고, 하단 모델 선택 드롭다운에서 방금 등록한 사내 모델을 고른다.

> [!NOTE]
> **임베딩 모델이 없는 사내 환경이라면?**
>
> Copilot의 **Vault QA(전체 노트 벡터 검색)** 기능은 별도의 임베딩 엔드포인트(`/v1/embeddings`)가 필요하다. 사내 서버가 채팅 모델만 제공한다면 **Embedding Model 설정은 비워 두고 기본 `Chat` 모드**로 사용하면 된다. 기본 `Chat` 모드에서도 아래 4장의 `[[노트명]]` 멘션과 현재 노트 참조 기능은 임베딩 없이 완벽하게 동작한다.

---

## 4. Step 3: 개인 문서 정리 실전 루틴 4가지

설정이 끝나면 평소 아래 4가지 패턴만 익혀 두어도 문서 정리 속도가 크게 올라간다.

### 1) 현재 열린 노트 요약·다듬기

* 정리할 메모나 회의록 노트를 열어 둔 상태에서 Copilot 채팅창에 **`{activeNote}`**를 입력하거나 상단 컨텍스트에 현재 노트를 추가한다.
* *"이 노트의 핵심 결정 사항과 내가 해야 할 Action Item만 표로 뽑아 줘."*라고 요청하면 열린 문서 내용만 정확히 읽어 정리해 준다.

### 2) 여러 노트 묶어서 종합 정리하기 (`[[노트명]]` 멘션)

* 채팅 입력창에 `[[`를 치면 내 Vault 안의 노트 목록이 자동 완성된다.
* 예: *"`[[2026-12-18_장애메모]]`와 `[[2026-12-19_원인분석]]` 두 노트를 합쳐서 사후 분석(Postmortem) 초안을 작성해 줘."*
* 임베딩 인덱싱 없이도 필요한 노트만 골라 컨텍스트로 넘기기 때문에 정확도가 높고 속도도 빠르다.

### 3) 대화 결과를 새 마크다운 노트로 바로 저장

* Copilot이 정리해 준 답변 하단의 **노트로 저장(Save as Note / Insert at Cursor)** 버튼을 누르면, 복사·붙여넣기 없이 현재 커서 위치에 삽입되거나 새 `.md` 파일로 즉시 생성된다.

### 4) Open WebUI → Obsidian 연계 루틴

* 복잡한 기술 조사나 긴 로그 분석은 화면이 넓은 **Open WebUI**에서 먼저 충분히 질문한다.
* 결론이 나오면 마지막에 *"지금까지 논의한 내용을 나중에 다시 보기 좋게 마크다운 요약본으로 정리해 줘"*라고 한 번만 요청한 뒤, 복사 버튼으로 Obsidian `Inbox/` 폴더에 붙여 넣는다.
* 이후 Obsidian에서 관련 프로젝트 노트들과 `[[백링크]]`로 연결하고 Copilot으로 다듬어 보관한다.

---

## 5. Step 4: 등록해 두면 편한 Custom Prompt 3종

Obsidian **설정 → Copilot → Custom Prompts**에 자주 쓰는 정리 지시문을 저장해 두면, 채팅창에서 `/`만 입력해 바로 실행할 수 있다.

### ① 회의록·메모 구조화 (`/회의정리`)
```text
아래 노트 내용을 다음 형식으로 정리해 줘. 없는 내용은 지어내지 말고 원문 사실만 사용해.
1. 한 줄 요약
2. 주요 논의 및 결정 사항 (불릿)
3. 할 일 (담당자 / 작업 내용 / 기한 표)
4. 추후 확인이 필요한 미결 사항

{activeNote}
```

### ② 트러블슈팅 기록화 (`/장애정리`)
```text
아래 작업 메모를 재사용 가능한 트러블슈팅 문서로 다듬어 줘.
- 증상 (에러 메시지 포함)
- 원인
- 해결 방법 (실행 명령어·설정 변경점 위주)
- 재발 방지 체크포인트

{activeNote}
```

### ③ 주간 업무 요약 (`/주간요약`)
```text
첨부된 노트들에서 이번 주에 완료한 작업, 진행 중인 작업, 다음 주 우선순위를 각각 3~5개 항목으로 간결하게 정리해 줘.
```

---

## 6. 내부망 환경 트러블슈팅

| 증상 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| Copilot에서 요청 시 `Failed to fetch` 또는 `CORS` 오류 발생 | 사내 LLM 서버가 `Access-Control-Allow-Origin` 헤더를 내려주지 않음 | Copilot 모델 설정에서 **CORS 우회 옵션(`Enable CORS` / `Use Obsidian request`)**을 켜거나, 로컬에 [LiteLLM 프록시](Local_LLM_Multi_Key_Parallel_Execution_Guide.md)를 띄워 경유 |
| `404 Not Found` 또는 `model not found` 오류 | Base URL 끝에 `/v1` 누락 또는 모델 ID 오타 | PowerShell에서 `curl.exe -s "http://<주소>/v1/models"`로 확인한 정확한 `"id"`와 `/v1` 경로를 그대로 입력 |
| Vault QA(전체 검색) 실행 시 임베딩 에러 발생 | 사내 LLM 서버가 `/v1/embeddings` 엔드포인트를 제공하지 않음 | Vault QA 모드 대신 일반 **Chat 모드**에서 `[[노트명]]` 멘션과 `{activeNote}` 기능 사용 |
| 사내 Local LLM 응답 속도가 너무 느려 타임아웃 발생 | 추론 모델(`reasoner` 등) 응답 지연 또는 단일 키 병목 | 일반 정리 작업에는 경량/빠른 채팅 모델을 기본값으로 두고, 대량 정리 시 [다중 키 병렬 실행 가이드](Local_LLM_Multi_Key_Parallel_Execution_Guide.md) 참고 |

---

## 7. 관련 문서

* [제한된 내부망 환경에서 Open WebUI 설치 및 사내 Local LLM 연동 가이드](Open_WebUI_Internal_Network_Setup.md)
* [Open WebUI와 Obsidian MCP 연동 가이드 (및 더 나은 개인 문서 정리 대안)](Open_WebUI_Obsidian_MCP_Guide.md)
* [Obsidian · Claude Code 연동 가이드 (DeepSeek API)](Obsidian_Claude_Code_DeepSeek_Guide.md)
* [사내 Local LLM 다중 API 키 로드밸런싱 및 에이전트 병렬 실행 가이드](Local_LLM_Multi_Key_Parallel_Execution_Guide.md)
