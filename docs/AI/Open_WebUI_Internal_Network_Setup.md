# 제한된 내부망 환경에서 Open WebUI 설치 및 사내 Local LLM 연동 가이드 (Python pip)

**Open WebUI**는 사내 Local LLM이나 OpenAI 호환 API를 **ChatGPT와 비슷한 웹 화면으로 사용할 수 있게 해주는 오픈소스 자체 호스팅(Self-hosted) 웹 인터페이스**다.

터미널 기반 CLI(Claude Code 등)와 달리 브라우저에서 여러 모델을 클릭 한 번으로 전환하고, 대화 히스토리를 폴더별로 보관하며, PDF·마크다운 문서를 올려 질의(RAG)하거나 자주 쓰는 시스템 프롬프트를 프리셋으로 저장해 쓸 수 있다.

Docker 없이 **Python과 `pip`만 설치된 제한된 내부망 PC(Windows/Linux)**에서 사내 Local LLM 서버(API Key 인증)를 바로 연결해 띄우는 절차를 순서대로 정리한다.

---

## 1. 사전 확인 (Python 버전 및 사내 API 통신 테스트)

### 1) Python 버전 확인
`pip`로 설치하는 `open-webui` 패키지는 메타데이터상 **`Requires-Python: >=3.11, <3.13`**(Python 3.11 권장, 3.12 지원)으로 버전이 엄격하게 제한되어 있다. **Python 3.10 이하이거나 3.13 이상이면 `pip install open-webui` 실행 시 `from versions: none` 에러로 즉시 실패한다.**

```powershell
# Windows (PowerShell)
python --version
py -0
```

`py -0` 목록에 `3.11`이나 `3.12`가 없다면 `winget install Python.Python.3.11` 또는 python.org에서 Python 3.11 설치 파일을 받아 추가 설치한 뒤 PowerShell을 다시 연다. *(Linux/macOS에서는 `python3 --version`으로 확인한다.)*

### 2) 사내 Local LLM 엔드포인트 사전 확인
Open WebUI를 설치하기 전에 사내 LLM 서버의 OpenAI 호환 API(`/v1/models`)가 현재 PC에서 정상 응답하는지 먼저 확인한다.

> [!NOTE]
> Windows PowerShell에서 `curl`은 `Invoke-WebRequest`의 별칭이라 `-H` 옵션이나 `\` 줄바꿈을 쓰면 오류가 난다. Windows 10/11 기본 내장 바이너리인 **`curl.exe`**를 한 줄로 실행하는 것이 안전하다.

```powershell
# Windows (PowerShell / CMD 공용)
curl.exe -s "http://<사내-LLM-서버주소>/v1/models" -H "Authorization: Bearer <사내-발급-API-KEY>"
```

JSON 형태로 모델 목록(`"data": [{"id": "deepseek-..."}]`)이 출력되면 Open WebUI와 바로 연동할 수 있다.

---

## 2. Step 1: 가상환경(`venv`) 생성 및 Open WebUI 설치

시스템 Python 환경과 패키지가 충돌하지 않도록 전용 작업 폴더와 가상환경을 만든다.

### Windows (PowerShell)

```powershell
# 1. 작업 폴더 생성 및 이동
New-Item -ItemType Directory -Force -Path C:\open-webui | Out-Null
Set-Location C:\open-webui

# 2. Python 3.11(또는 3.12)로 가상환경 생성 및 활성화
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1

# (Activate.ps1 실행 시 보안 정책 오류가 나면 아래 1회 실행 후 재시도)
# Set-ExecutionPolicy -Scope CurrentUser RemoteSigned

# 3. pip 업그레이드 및 open-webui 설치
python -m pip install --upgrade pip
pip install open-webui
```

### Linux / macOS (Bash)

```bash
mkdir -p ~/open-webui && cd ~/open-webui
python3 -m venv .venv
source .venv/bin/activate

python3 -m pip install --upgrade pip
pip install open-webui
```

> [!WARNING]
> **`No matching distribution found for open-webui (from versions: none)` 에러가 발생했을 때**
>
> `pip install open-webui`에서 이 에러가 뜨면 아래 3가지를 순서대로 점검한다. 가장 정확한 원인은 `pip install -v open-webui`로 상세 로그를 출력해 보면 바로 확인할 수 있다.
>
> 1. **Python 버전 불일치 (가장 흔한 원인)**: 현재 가상환경의 Python이 `3.10` 이하이거나 `3.13` 이상이면 PyPI에 접속되더라도 호환 배포판이 0개로 필터링된다.
>    * **해결 (Windows PowerShell)**: 기존 `.venv`를 `Remove-Item`으로 삭제한 뒤 Python **3.11**(또는 3.12)로 가상환경을 다시 생성한다. *(PowerShell에서 `rmdir`은 `Remove-Item`의 별칭이라 CMD 문법인 `rmdir /s /q .venv`를 실행하면 에러가 난다.)*
>    ```powershell
>    # 기존 .venv 삭제 후 Python 3.11로 재생성 (Windows PowerShell)
>    deactivate
>    Remove-Item -Recurse -Force .venv
>    py -3.11 -m venv .venv
>    .\.venv\Scripts\Activate.ps1
>    python --version    # Python 3.11.x 확인
>    pip install open-webui
>    ```
>    *(PC에 3.11/3.12가 없다면 `winget install Python.Python.3.11` 실행 후 PowerShell을 새로 열거나, `conda create -n openwebui python=3.11` · `uv venv --python 3.11`로 생성해도 된다. CMD(`cmd.exe`)를 쓰는 경우에만 `rmdir /s /q .venv`를 사용한다.)*
> 2. **사내 PyPI 미러(`index-url`)에 패키지가 없는 경우**: `pip config list`를 실행해 사내 Nexus/Artifactory 주소가 기본값으로 고정되어 있는지 확인한다.
>    * **해결**: 공식 PyPI를 직접 지정해 설치한다.
>    ```powershell
>    pip install -i https://pypi.org/simple --trusted-host pypi.org --trusted-host files.pythonhosted.org open-webui
>    ```
> 3. **사내 방화벽이 `pypi.org` 접속이나 SSL 인증서를 차단한 경우**: `-v` 로그에 `SSLCertVerificationError`가 보이면 `--trusted-host`를, 연결 타임아웃(`ConnectionError`)이 보이면 `--proxy http://<프록시주소>:<포트>`를 추가한다. PyPI 자체가 완전히 막혀 있다면 인터넷이 되는 PC에서 동일 OS·Python 3.11로 `pip download open-webui -d ./wheels`를 받아 사내 PC에서 `pip install --no-index --find-links=./wheels open-webui`로 설치한다. ([오프라인 venv 및 pip 패키지 설치 가이드](../Language/Python/Offline_Venv_Pip_Guide.md) 참고)

---

## 3. Step 2: 제한된 내부망 전용 실행 스크립트 작성

`pip`로 설치한 Open WebUI는 Docker와 달리 **현재 폴더의 `.env` 파일을 자동으로 읽지 않는다.** 매번 터미널에 환경 변수를 치지 않도록 전용 실행 스크립트를 만들어 둔다.

### 내부망 필수 환경 변수 설명

| 환경 변수 | 권장 값 | 설정 이유 |
| :--- | :--- | :--- |
| `OFFLINE_MODE` | `true` | 외부 버전 업데이트 확인과 온라인 모델 카탈로그 조회를 비활성화해 기동 지연을 막는다 |
| `HF_HUB_OFFLINE` | `1` | 시작 시 HuggingFace 서버에 접속해 임베딩 모델 등을 내려받으려다 타임아웃 나는 현상을 방지한다 |
| `ENABLE_OLLAMA_API` | `false` | 로컬 PC에 Ollama가 없을 때 `localhost:11434` 연결 시도와 에러 로그를 끈다 |
| `OPENAI_API_BASE_URL` | `http://<사내-LLM>/v1` | 사내 Local LLM의 OpenAI 호환 엔드포인트 (끝에 `/v1` 포함 여부 확인) |
| `OPENAI_API_KEY` | `<사내-발급-API-KEY>` | 사내 서버에서 발급받은 API 키 |
| `DATA_DIR` | `./data` | 대화 이력과 SQLite DB(`webui.db`)가 가상환경 내부가 아닌 현재 폴더에 저장되도록 고정 |
| `WEBUI_AUTH` | `false` (개인 PC용) | 혼자 쓰는 PC라면 로그인·회원가입 화면을 건너뛰고 바로 채팅 화면으로 진입 (공용 서버는 `true` 유지) |

### Windows 실행 스크립트 (`C:\open-webui\start-openwebui.ps1`)

아래 내용에서 `OPENAI_API_BASE_URL`과 `OPENAI_API_KEY`만 사내 정보로 수정해 저장한다.

```powershell
# C:\open-webui\start-openwebui.ps1
Set-Location $PSScriptRoot
.\.venv\Scripts\Activate.ps1

# 1. 데이터 저장 경로 (업그레이드 시 대화 내역 보존)
$env:DATA_DIR = "$PSScriptRoot\data"

# 2. 제한된 내부망 필수 설정 (외부 HuggingFace/버전 체크 차단)
$env:OFFLINE_MODE = "true"
$env:HF_HUB_OFFLINE = "1"
$env:ENABLE_OLLAMA_API = "false"

# 3. 사내 Local LLM (OpenAI 호환 API) 연결 정보
$env:OPENAI_API_BASE_URL = "http://internal-llm.company.local/v1"
$env:OPENAI_API_KEY = "sk-your-company-api-key"

# 4. 개인 PC 단독 사용 시 로그인 생략 (팀 공용 서버라면 "true"로 변경)
$env:WEBUI_AUTH = "false"

# 5. Open WebUI 서버 실행 (기본 포트 8080, 변경 필요 시 --port 3000 지정)
open-webui serve --host 127.0.0.1 --port 8080
```

실행 명령:

```powershell
.\start-openwebui.ps1
```

### Linux / macOS 실행 스크립트 (`~/open-webui/start-openwebui.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"
source .venv/bin/activate

export DATA_DIR="$PWD/data"
export OFFLINE_MODE="true"
export HF_HUB_OFFLINE="1"
export ENABLE_OLLAMA_API="false"

export OPENAI_API_BASE_URL="http://internal-llm.company.local/v1"
export OPENAI_API_KEY="sk-your-company-api-key"

export WEBUI_AUTH="false"

open-webui serve --host 127.0.0.1 --port 8080
```

```bash
chmod +x start-openwebui.sh
./start-openwebui.sh
```

> [!NOTE]
> 같은 사내망의 다른 팀원도 내 PC의 Open WebUI에 접속하게 하려면 `--host 127.0.0.1` 대신 `--host 0.0.0.0`으로 열고, `WEBUI_AUTH`를 반드시 `"true"`로 변경해 계정 인증을 활성화한다.

---

## 4. Step 3: 브라우저 접속 및 모델 연결 확인

1. 터미널에 `Uvicorn running on http://127.0.0.1:8080` 로그가 뜨면 브라우저에서 **`http://localhost:8080`**에 접속한다.
2. 상단 모델 선택 드롭다운에 사내 Local LLM 모델(예: `deepseek-chat`, `deepseek-reasoner` 등)이 자동으로 표시되면 즉시 대화를 시작할 수 있다.
3. 만약 모델이 보이지 않거나 API 키를 추가·수정해야 한다면 UI에서 직접 변경할 수 있다:
   * 좌측 하단 프로필(또는 우측 상단 설정) → **관리자 패널(Admin Panel)** → **설정(Settings)** → **연결(Connections)**
   * **OpenAI API** 항목이 켜져 있는지 확인하고, 주소(`http://<사내-LLM>/v1`)와 API 키를 입력한 뒤 우측 **연결 확인 버튼(🔄)**을 눌러 초록색 성공 메시지를 확인한다.
   * 사내 서버가 여러 개이거나 [로컬 LiteLLM 다중 키 프록시](Local_LLM_Multi_Key_Parallel_Execution_Guide.md)(`http://localhost:4000/v1`)를 함께 쓰고 싶다면 `+` 버튼으로 연결을 여러 개 등록할 수 있다.

---

## 5. 제한된 내부망 트러블슈팅

| 증상 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `Could not find a version that satisfies the requirement open-webui (from versions: none)` / `No matching distribution found` | ① Python 버전이 `3.10` 이하 또는 `3.13` 이상(`Requires-Python: >=3.11, <3.13` 불일치)<br/>② `pip config list`에 사내 미러가 고정되어 `open-webui` 미검색<br/>③ `pypi.org` SSL/방화벽 차단 | `pip install -v open-webui`로 원인 확인 후 ① Python **3.11/3.12**로 `.venv` 재생성, ② `-i https://pypi.org/simple --trusted-host pypi.org --trusted-host files.pythonhosted.org` 지정, ③ PyPI 차단 시 wheel 오프라인 반입 |
| `open-webui serve` 실행 후 몇 분 동안 멈춰 있거나 `ConnectionError: huggingface.co` 발생 | 기본 설정이 문서 검색(RAG)용 로컬 임베딩 모델(`sentence-transformers`)을 HuggingFace에서 자동 다운로드하려 시도함 | 실행 스크립트에 `OFFLINE_MODE=true`와 `HF_HUB_OFFLINE=1`을 모두 추가 |
| 채팅 화면 모델 목록이 비어 있거나 `404 Not Found` 발생 | 사내 LLM 서버 주소 끝에 `/v1`이 빠졌거나 중복 입력됨 | `curl.exe -s "http://<주소>/v1/models"`로 응답하는 정확한 경로를 확인해 `OPENAI_API_BASE_URL`에 반영 |
| PDF/문서 첨부(RAG) 시 임베딩 생성 실패 | 오프라인 모드에서 로컬 임베딩 모델 파일이 없음 | **관리자 패널 → 설정 → 문서(Documents)**에서 임베딩 엔진을 `OpenAI`로 바꾸고 사내 서버의 임베딩 엔드포인트·모델을 지정하거나, 단순 첨부 시 프롬프트에 텍스트를 직접 붙여넣어 사용 |
| PowerShell에서 `.\.venv\Scripts\Activate.ps1` 또는 `.\start-openwebui.ps1` 실행 시 스크립트 실행 정책 오류 발생 | Windows 기본 PowerShell 실행 정책이 `Restricted`로 설정됨 | PowerShell에서 1회 실행: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| PowerShell에서 `rmdir /s /q .venv` 실행 시 매개 변수 오류 발생 | PowerShell의 `rmdir`은 CMD 명령이 아니라 `Remove-Item`의 별칭이라 `/s /q` 옵션을 인식하지 못함 | PowerShell에서는 `Remove-Item -Recurse -Force .venv` 사용 (`rmdir /s /q .venv`는 `cmd.exe` 전용) |

---

## 6. 관련 문서

* [Open WebUI와 Obsidian MCP 연동 가이드 (및 더 나은 개인 문서 정리 대안)](Open_WebUI_Obsidian_MCP_Guide.md)
* [사내 Local LLM 다중 API 키 로드밸런싱 및 에이전트 병렬 실행 가이드](Local_LLM_Multi_Key_Parallel_Execution_Guide.md)
* [Ollama 설치 및 외부 API 설정 가이드](Ollama.md)
* [오프라인 venv 및 pip 패키지 설치 가이드](../Language/Python/Offline_Venv_Pip_Guide.md)
