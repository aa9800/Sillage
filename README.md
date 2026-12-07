# Sillage · 향의 아틀리에

> 향이 지나간 자리에 남는 것 — *The trace a scent leaves*

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI + MCP](https://img.shields.io/badge/FastAPI-%2B%20MCP-009688?style=flat-square)
![React + Vite](https://img.shields.io/badge/React-%2B%20Vite-646CFF?style=flat-square)

An educational perfume web app for people who know little about perfume: pick notes, describe a scene, or upload a photo (requires an OpenAI API key; not analyzed in demo mode) to watch the bottle liquid and background shift color together, then get commercial perfume recommendations backed by verified notes and overlap reasons.  
향을 잘 몰라도 노트를 골라 섞거나 장면·사진(OpenAI API 키 필요, 체험 모드 미지원)을 입력하면 **병 속 액체와 배경 색이 함께 바뀌고**, 노트가 실제로 겹치는 시판 향수를 근거와 함께 추천하는 교육용 웹 서비스입니다.

[Screenshots](#screenshots) · [English Overview](#english-overview) · [한국어 안내](#한국어-안내)

---

## Screenshots

All captures below were taken from the running app at **1440×900 in demo mode (no OpenAI key)**. Recommendations shown are rule-based and chat replies are demo-mode replies, while weather and perfume lookups run through the same MCP tools as with a key.  
*(아래 화면은 OpenAI 키 없이 **체험 모드**에서 1440×900으로 캡처한 실제 실행 화면입니다.)*

![Landing page with the animated shader background](docs/screens/01-hero.jpg)

| | |
| :---: | :---: |
| ![Scroll story, heart notes chapter](docs/screens/02-story.jpg) | ![Atelier with a three-stage blend](docs/screens/03-atelier.jpg) |
| **Scroll story (heart notes).** Blender (Cycles) bottle render with scroll-driven color flow. | **Atelier.** Pick notes per stage; stage colors are mixed in OKLab and applied to both the bottle liquid and the background. |
| ![Chat calling the MCP weather tool](docs/screens/04-mcp-chat.jpg) | ![Chat calling the MCP perfume lookup](docs/screens/07-mcp-perfume.jpg) |
| **MCP weather tool.** Live Open-Meteo reading for Seoul swaps notes automatically. | **MCP perfume lookup ("Like Tam Dao").** Fills the blend from retailer-page notes in the DB, with nearest-note and family fallbacks (cardamom for coriander seed, cypress for empty heart stage). |
| ![Selection screen with three perfumes](docs/screens/05-curation.jpg) | ![Shareable result card](docs/screens/06-card.jpg) |
| **Curation result (Tam Dao blend).** Reference perfume (Tam Dao) first, followed by 2 matching perfumes (3 cards total) with overlapping notes and source links. | **Result card.** Save as PNG, share, or copy a shareable blend URL. |

---

## English Overview

### Key Features

- **Scroll story:** Teaches notes, top/middle/base structure, scent families, ingredients, concentration, and how to smell, with the bottle and background color flowing along.
- **Note blending:** Pick up to 3 notes per stage from 35 notes; colors mix in OKLab space inside a bottle rendered with Blender (Cycles).
- **AI curation (RAG):** Retrieves candidates from 55 perfumes whose notes were extracted from product pages and cross-checked against source text. The LLM selects up to 3 strictly from those candidates (up to 2 when a reference perfume is pinned first), while overlapping notes are computed in code.
- **Chat with MCP tools:** The LLM calls tools on [`mcp_server.py`](mcp_server.py) (`search_perfumes`, `find_perfume`, `describe_note`, `get_weather`) to adjust notes—for example, picking a scent for today's weather via Open-Meteo (if unreachable, it falls back to Seoul's climate normal for the current month and notes that in the reply).
- **Result card & demo mode:** Export a PNG result card, share, or copy a blend URL (works only on the same PC until deployed). Runs without an API key in demo mode with blending, rule-based recommendations, and MCP weather (with Seoul's current-month normal fallback) and perfume lookups.

### Tech Stack

| Layer | Stack |
| --- | --- |
| Frontend | React, Vite, three.js (experimental 3D bottle), GSAP, Lenis, lottie-web, Meta Astryx |
| Backend & AI | FastAPI, MCP Python SDK, OpenAI API (`gpt-4o-mini`, `text-embedding-3-small`, optional) |
| 3D & Media | Blender (Cycles), OKLab color mixing, Open-Meteo |
| Testing | pytest (35 tests, offline & no API key required) |

### Quick Start

Requires **Python 3.10+** (the pre-built UI is already included in [`dist/`](dist/)).

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn server:app --host 127.0.0.1 --port 8765
```

- Open `http://127.0.0.1:8765`. On macOS/Linux, run `sh run.sh`.
- **No API key required:** When `LLM_CHAT_URL`, `LLM_MODEL`, and `LLM_API_KEY` are all empty, the app starts in **demo mode**. If only some are set, status reads `incomplete` and chat returns `503`.

### Role & Limitations

- **Solo project:** Designed, built, tested, and documented by one person (`aa9800`), working with AI coding assistants (Claude, Codex); every commit records the Claude co-author line.
- **Known limitations:** Some perfumes list only 2–3 representative notes on official pages; LLM note judgment is at `gpt-4o-mini` level (stage mismentions in prose are corrected in code on actual application); recommendations are reference-only based on note overlap, and actual scent varies by skin and environment; shareable URLs only open locally until deployed.

---

## 한국어 안내

향을 잘 몰라도 노트를 골라 섞거나, 장면을 말하거나, 사진(OpenAI API 키 필요, 체험 모드 미지원)을 올리면 **병 속 액체와 배경 색이 함께 바뀌고**, 실제로 노트가 겹치는 시판 향수를 근거와 함께 추천하는 교육용 웹 서비스입니다.  
기획·구현·테스트·문서화를 혼자 진행한 **1인 프로젝트**이며, AI 코딩 도구(Claude, Codex)와 함께 작업했습니다. 화면 캡처는 위 [Screenshots](#screenshots)에 있습니다(OpenAI 키 없이 **체험 모드**로 촬영).

### 3분 시연 순서

1. **첫 화면 스크롤:** 노트란? → 탑·미들·베이스 → 계열 → 향료 → 농도 → 시향법 순으로 배경색이 자연스럽게 이어집니다. 마지막에서 *Find your scent*를 누릅니다.
2. **상담 화면 — 날씨 기반 추천:** 노트를 누르면 병 속으로 들어갑니다. 오른쪽 아래 **말로 찾기**에서 **"오늘 서울 날씨에 맞는 향"** 예시를 누르면 MCP 날씨 도구로 기온을 확인하고 노트를 바꿉니다(날씨 API에 연결하지 못하면 서울의 해당 월 평년 기온으로 대신 고르고 `"평년값 기준"`을 안내합니다). 대화 아래에 `오늘 날씨 확인 · 서울 ○°C`처럼 확인한 정보가 남습니다(키가 있으면 AI가 도구를 호출하고, 체험 모드에서는 서버가 '날씨' 키워드를 보고 같은 도구를 직접 호출합니다).
3. **향수 따라 만들기:** **"탐다오 같은 향으로 만들어 줘"**를 입력하면 향수 DB에서 출처 판매처 페이지 기준 노트를 찾아 블렌드를 채웁니다. 목록에 없는 노트는 가장 가까운 노트로 옮기고(예: 유자 ≈ 자몽, 고수 씨 ≈ 카다멈), 빈 단계는 같은 계열 노트로 채웁니다.
4. **결과 보기 (*See your selection*):** 결과 화면이 커튼처럼 열리며 맨 앞에 *기준 향수*, 이어서 추천 향수 2개(총 3개)가 노트 피라미드·겹치는 노트와 함께 표시됩니다. OpenAI 키가 있으면 *AI 큐레이션*과 추천 이유가, 체험 모드에서는 규칙 기반 추천과 향수 설명이 나옵니다. 결과 화면에서도 **말로 바꾸기**로 즉시 재추천받을 수 있습니다.
5. **저장 및 공유:** 카드의 **♡**로 저장 → **✦ 결과 카드 만들기** → 공유하기·이미지 저장·링크 복사.

### 주요 기능

| 기능 | 설명 |
| --- | --- |
| 스크롤 스토리 | 노트란? → 탑·미들·베이스 → 향의 계열 → 향료 → 농도 → 시향법을 순서대로 안내합니다. 스크롤에 맞춰 글·병·배경 색이 이어집니다. |
| 향수병 렌더 | 병 5종(보석형·리본 마개·기둥·사각·타원)을 Blender(Cycles)로 병 1종당 31개 각도에서 실제 빛 계산으로 유리·마개와 액체 마스크를 따로 렌더하고([`scripts/render_bottles.py`](scripts/render_bottles.py), [`scripts/pack_bottles.py`](scripts/pack_bottles.py)), 마우스·스크롤에 맞춰 프레임을 넘겨 회전합니다. 두꺼운 유리 바닥과 각진 면의 반사가 각도마다 달라지며, 액체는 마스크 위에 선택한 탑·미들·베이스 색을 화면에서 칠합니다. 이전 사진 병은 `?flat=1`, 실험용 three.js 병은 `?3d=1`로 확인할 수 있습니다. |
| 노트 블렌딩 | 탑 13·미들 11·베이스 11, 총 35개 노트(실사 재료 사진)에서 단계마다 최대 3개를 고릅니다. 색은 OKLab 공간에서 섞여 병 속에 층을 이룹니다. |
| AI 큐레이션 (RAG) | 실제 상품 페이지에서 검증한 향수 55종 DB에서 노트가 겹치는 후보를 찾고, LLM이 후보 안에서만 최대 3개(기준 향수가 있을 때는 최대 2개)를 골라 이유를 작성합니다. 겹치는 노트는 코드가 계산합니다. |
| 대화로 노트 바꾸기 | "너무 달아요, 비 온 뒤 숲처럼"처럼 말하면 LLM이 현재 선택을 짚고 노트를 직접 바꾸며, 실제 변경은 `−/+` 표시로 보여 줍니다. "달지 않게" 같은 조건은 AI 큐레이션에도 반영돼 단 향수(바닐라·통카·꿀 등)를 제외합니다. |
| MCP 도구 | 상담 LLM이 [`mcp_server.py`](mcp_server.py) 도구를 호출해 실제 정보를 확인합니다(Open-Meteo 날씨, 향수 DB 조회, 두 향수 비교, 노트 설명). 확인 내용은 대화 아래에 '오늘 날씨 확인', '향수 노트 확인'으로 표시되며(마우스 오버 시 MCP 도구 안내), 내부 DB 검색은 숨깁니다. 체험 모드에서도 날씨·향수 조회는 같은 MCP 도구로 동작합니다. |
| 저장한 향수 | 추천 카드의 **♡**로 저장한 향수는 현재 브라우저에만 보관됩니다. 상담과 AI 큐레이션이 저장된 취향을 참고하며, '이 향처럼 블렌드'로 바로 적용할 수 있습니다. |
| 결과 카드 | 현재 병 속 액체 층과 탑·미들·베이스, 시향 추천 향수를 카드로 생성합니다. 공유하기(모바일 공유 창), 이미지 저장(`sillage_탑-미들-베이스_날짜.png`, Chrome·Edge는 저장 위치 선택 창 제공), 링크 복사를 지원합니다. 카드는 브라우저에서 그리며 서버로 전송하지 않습니다. |
| 공유 링크 | `?top=bergamot&heart=lavender,iris&base=vetiver&bottle=oval` 형태로 블렌드와 병을 URL에 담습니다. 링크를 열면 스토리를 건너뛰고 같은 병과 블렌드로 상담 화면을 열어 추천을 다시 계산하며, 서버에는 저장하지 않습니다(기준 향수와 대화에서 얻은 추천 조건은 링크에 포함되지 않아 원래 추천과 달라질 수 있습니다). 로컬 실행 중에는 같은 PC에서만 열리고, 배포 후 다른 사람과 공유할 수 있습니다. |
| 사진으로 향 찾기 | OpenAI API 키가 있을 때 사진을 올리면 장면의 색·빛·계절을 읽어 노트를 고릅니다(체험 모드 미지원). 사진은 서버에 저장하지 않습니다. |
| 효과음 | 실제 녹음한 유리잔·크리스털·물소리입니다. 기본값은 꺼짐이며 오른쪽 위 *Sound* 버튼으로 켭니다. |

### 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 프론트엔드 | React, Vite, three.js(실험용 3D 병), GSAP, Lenis, lottie-web, Meta Astryx(입력창·버튼) |
| 백엔드 · AI | FastAPI, MCP Python SDK, OpenAI API(`gpt-4o-mini` Responses API, `text-embedding-3-small`, 선택) |
| 그래픽 · 외부 API | Blender(Cycles), OKLab 색 혼합, Open-Meteo 날씨 API |
| 테스트 · 배포 | pytest, Render Blueprint([`render.yaml`](render.yaml)) |

### 실행 및 배포

#### 1. 로컬 실행 (Windows / macOS · Linux)

**Python 3.10 이상**만 있으면 바로 실행할 수 있습니다. 빌드된 화면이 [`dist/`](dist/)에 포함되어 있습니다.

- **Windows 간편 실행:** 폴더의 [`실행.bat`](실행.bat)을 더블클릭합니다(최초 1회 패키지 설치 1~2분 소요). 실행 후 `http://127.0.0.1:8765`가 열립니다.
- **Windows 직접 실행:**
  ```powershell
  python -m venv .venv
  .\.venv\Scripts\python.exe -m pip install -r requirements.txt
  .\.venv\Scripts\python.exe -m uvicorn server:app --host 127.0.0.1 --port 8765
  ```
- **macOS · Linux:** `sh run.sh` 실행 후 `http://127.0.0.1:8765` 접속.
- **프론트엔드 수정 시:** Node.js 20 이상에서 `npm ci` 후 `npm run build`를 실행합니다.

#### 2. OpenAI API 키 설정 (선택)

키가 없어도 **체험 모드**로 화면, 노트 블렌딩, 규칙 기반 추천, MCP 날씨·향수 조회가 모두 동작합니다.  
LLM 상담, AI 큐레이션, 사진 분석을 쓰려면 아래 중 하나를 선택합니다.

- **화면에서 입력 (간편):** 상담 화면 오른쪽 위 **체험 모드** 또는 대화창 아래 **AI 키 넣기**에서 OpenAI 키(`sk-...`)를 입력한 뒤 **저장**을 누릅니다. 키는 현재 브라우저 탭에만 보관되고 탭을 닫으면 지워지며, 서버는 키를 저장하거나 기록하지 않고 OpenAI 호출에만 사용합니다.
- **`.env` 파일:** [`.env.example`](.env.example)을 `.env`로 복사해 `LLM_API_KEY`를 채운 뒤 서버를 재시작합니다.
  - `LLM_CHAT_URL`, `LLM_MODEL`, `LLM_API_KEY`가 모두 비어 있으면 체험 모드로 실행됩니다.
  - 일부만 채워져 있으면 상태가 `incomplete`가 되고 채팅 API는 `503`을 반환합니다.

사용 모델은 `gpt-4o-mini`(Responses API)와 `text-embedding-3-small`이며, API 과금은 OpenAI 요금과 호출당 토큰·이미지 사용량에 따라 달라집니다.

#### 3. 온라인 데모 배포 (Render, 무료)

[`render.yaml`](render.yaml)을 사용해 [Render](https://render.com) 무료 웹 서비스에 배포할 수 있습니다. 빌드된 `dist/`가 포함되어 있어 Node 없이 Python만으로 실행됩니다.

1. Render에 GitHub 계정으로 로그인 → **New → Blueprint** → 이 저장소를 선택합니다.
2. API 키는 설정하지 않습니다. 데모는 **체험 모드**로 열리며, AI 상담은 방문자가 화면에서 본인 키를 넣어 사용합니다.
3. 무료 플랜은 15분간 접속이 없으면 슬립 상태가 되어, 이후 첫 접속 시 30초~1분 정도 걸립니다.

### 동작 원리

```text
[브라우저 React]  노트 선택 · 대화 · 사진
       │
       ▼
[FastAPI server.py]
  ├─ /api/blend      규칙 점수로 즉시 추천
  ├─ /api/recommend  RAG: rag.py가 노트 겹침(단계 가중) + 계열 + 임베딩 유사도로 후보 8개 선정
  │                  → gpt-4o-mini가 후보 id 안에서만 최대 3개(기준 향수 고정 시 최대 2개) 선택 + 이유 작성 (JSON 스키마 enum 강제)
  └─ /api/chat       대화·사진 → gpt-4o-mini가 필요 시 MCP 도구 호출 (최대 3회)
                     → 노트 변경(changes)을 구조화 출력 → 서버가 적용
       │   MCP 클라이언트 (mcp 2.x, 동일 프로세스 내 연결)
       ▼
[mcp_server.py]  MCP 서버 — search_perfumes · find_perfume · describe_note · get_weather
       │
       ▼
[data/perfumes.json]  검증된 향수 55종 (향수별 출처 URL)   ·   Open-Meteo 날씨 API (키 불필요)
```

- **날씨 폴백:** 인터넷 차단 등으로 날씨 API에 연결하지 못하면 서울의 이달 평년 기온으로 대신 선택하고, 답변과 확인 정보에 `"평년값 기준"`을 표시합니다.
- **같은 노트 vs 비슷한 노트:** 향수 55종의 공식 노트 320개 중 앱의 35개 노트와 정확히 일치하는 것은 205개(약 64%)입니다. 나머지는 [`rag.py`](rag.py)의 '가까운 노트' 사전으로 가장 비슷한 노트에 연결하며(예: 유자 ≈ 자몽, 정향 ≈ 카다멈, 주니퍼 ≈ 사이프러스, 망고 ≈ 서양 배; 미연결은 체리 2개뿐), 추천 점수에서 같은 노트보다 낮게 가중하고 화면과 답변에서 `'비슷한 노트 · 원래 노트 ≈ 우리 노트'`로 구분해 표시합니다.
- **환각 방지 (코드 검증):**
  - `"○○ 같은 향"` 요청 시 서버가 해당 향수의 실제 노트로 블렌드를 채우고, 답변도 그 결과에 맞춥니다.
  - 날씨를 확인했는데 빈 단계가 있으면 날씨에 맞는 노트로 보충합니다.
  - `"달지 않게"` 조건은 사용자가 실제로 언급했을 때만 활성화해 LLM이 취향을 임의로 추가하지 못하게 합니다.

### MCP 서버 단독 연동

[`mcp_server.py`](mcp_server.py)는 표준 MCP(stdio) 서버이므로 Claude Desktop, Claude Code 같은 MCP 클라이언트에 바로 연결할 수 있습니다.

```json
{
  "mcpServers": {
    "sillage": {
      "command": "C:/경로/Sillage/.venv/Scripts/python.exe",
      "args": ["C:/경로/Sillage/mcp_server.py"]
    }
  }
}
```

| 도구 | 역할 |
| --- | --- |
| `search_perfumes(notes, avoid_sweet, family, limit)` | 노트 조합과 겹치는 향수를 검증된 DB에서 검색합니다. |
| `find_perfume(name)` | 향수 이름(영문 또는 '탐다오' 같은 한국어 통칭)으로 실제 노트 피라미드와 대응하는 앱 노트를 반환합니다. |
| `describe_note(note)` | 노트의 느낌, 계열, 해당 노트가 포함된 향수를 안내합니다. |
| `get_weather(city)` | Open-Meteo 현재 날씨를 조회해 어울리는 향의 방향과 노트를 제안합니다. |

**향수 DB 구축 방식 ([`scripts/build_catalog.py`](scripts/build_catalog.py))**
1. 웹 검색으로 각 향수의 공식 또는 대형 판매처 상품 페이지를 찾습니다.
2. 페이지를 직접 내려받아 **본문에서만** 노트를 추출합니다.
3. 추출된 노트가 원문에 실제로 존재하는지 코드로 대조해 없는 노트는 버립니다.

봇 차단으로 자동 수집이 어려운 페이지는 브라우저로 노트 영역을 저장해([`data/pages/`](data/pages/)) 동일한 검증을 거쳤습니다. LLM만으로 추천할 때 실제와 다른 노트를 지어내는 문제를 막기 위한 설계입니다.

### 폴더 구조

```text
server.py            FastAPI 서버 (API + 빌드된 화면 제공, MCP 클라이언트)
mcp_server.py        MCP 서버 (향수 검색·조회, 노트 설명, 날씨 도구)
rag.py               향수 검색 (노트 사전, 점수 계산, 임베딩)
blend-notes.json     노트 35개 (이름, 느낌, 색, 계열)
data/perfumes.json   검증된 향수 55종
data/pages/          브라우저로 저장한 원문 조각 (검증 입력)
src/                 React 화면 (main.jsx, bottle3d.jsx 실험용 3D 병(?3d=1), 셰이더 배경, 효과음)
tests/               pytest 테스트 (MCP 도구, 추천, API)
docs/screens/        README 화면 캡처
public/notes/        노트 재료 사진 (배경 제거 webp)
public/sounds/       효과음
scripts/             DB 구축, 병 렌더, 노트 사진 수집·배경 제거 스크립트
dist/                빌드된 화면 (npm run build 결과)
```

### 테스트

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pytest -q tests
```

OpenAI 키와 인터넷 없이 **35개 테스트**가 실행됩니다.

- MCP 클라이언트에서 도구 4종 실제 호출 (목록, 향수 조회, 검색, 노트 설명, 날씨)
- **노트 환각 검증:** 55종 전체에 대해 `'○○ 같은 향'`으로 옮긴 노트가 검증된 노트 범위 안에만 있는지 확인
- `'달지 않게'` 필터 적용 시 단 향수 제외 여부 및 겹치는 노트가 사용자 선택 노트뿐인지 확인
- 날씨 API 장애 시 서울 평년값 폴백 동작 확인
- 체험 모드 API(향수 따라 만들기, 비교, 잘못된 단계 노트 거절, 실제 변경 노트 일치 여부) 및 webp 이미지 형식 확인
- **AI 대화 경로(가짜 응답):** 사실 오류·단맛 회피 환각 보정, 빈 단계 채우기, 잘못된 단계 이동, 비정상 응답 방어 확인
- 한국어 오탐 방지 (`'달라서'`, `'이번 달'` → 단맛 회피 오인 방지 / `'휠체어'` → 향수 *Hwyl* 오인 방지)

### 알려진 한계

- 일부 향수(조말론, 메종 마르지엘라, 디올 등)는 공식 페이지에 대표 노트 2~3개만 공개되어 있어 DB에도 그만큼만 수록되어 있습니다.
- 노트 판단 품질은 `gpt-4o-mini` 수준입니다. LLM이 답변 문장에서 노트의 단계를 잘못 말할 때가 있으나, 실제 적용은 올바른 단계로 처리되며 화면의 `−/+` 표시가 정확한 결과를 보여 줍니다.
- 시향 추천은 노트 겹침을 기준으로 한 참고용이며, 실제 향은 피부와 환경에 따라 다릅니다.

### 역할 및 개발 방식

- **1인 프로젝트 (`aa9800`):** 기획·구현·테스트·문서화를 1인으로 진행했으며, AI 코딩 도구(Claude, Codex)와 함께 작업했습니다.
- **AI 도구 역할 및 커밋 기록:** 향수 DB 보완 과정에서 Codex가 21종의 공식·판매처 페이지 노트 원문을 수집했고, Claude가 실제 상품 페이지 표본을 대조했으며, 모든 커밋에 Claude co-author 라인이 기록되어 있습니다.

### 자료 출처와 라이선스

- **노트 재료 사진 35장:** Wikimedia Commons (CC0, 퍼블릭 도메인, CC BY, CC BY-SA, GFDL — 카다멈 1장). 아이리스·통카 빈·무화과 잎·바다 소금·프리지아는 실제 재료에 더 가까운 사진으로 교체했고, 레몬·생강·블랙커런트·작약·담배잎을 추가했으며 배경 제거·자르기·크기 조정을 적용했습니다. 사진별 저작자와 라이선스는 [`public/notes/CREDITS.json`](public/notes/CREDITS.json)과 상담 화면 하단 '재료 사진 출처'에서 확인할 수 있습니다.
- **효과음 4개:** Freesound, 모두 CC0 1.0 ([`public/sounds/CREDITS.json`](public/sounds/CREDITS.json)).
- **향수 노트 정보:** 각 브랜드 공식 사이트 및 판매처 상품 페이지. 향수별 출처 URL은 [`data/perfumes.json`](data/perfumes.json)의 `source`에 기록되어 있으며, 브랜드명과 향수명은 각 브랜드의 상표입니다.
- **폰트:** Cormorant Garamond, Noto Serif KR (Google Fonts, OFL), Pretendard (OFL).
- **날씨:** Open-Meteo (키 불필요, CC BY 4.0).
- **라이브러리:** React, Vite, three.js(실험용 3D 병), GSAP, Lenis, lottie-web, Meta Astryx(입력창·버튼), FastAPI, MCP Python SDK.
