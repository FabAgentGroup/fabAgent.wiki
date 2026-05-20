# Setup

## 요구사항

- Python 3.11+
- OpenAI API 키
- (선택) LangSmith API 키 — observability 대시보드
- macOS / Linux (Windows는 WSL 권장)

## 로컬 실행

```bash
git clone https://github.com/FabAgentGroup/fabAgent.git
cd fabAgent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env  # OPENAI_API_KEY 입력
streamlit run app.py --server.port 8501
```

PHM 2016 CMP 캐시 (`data/phm2016/phm_cmp_features.csv`)는 저장소에 포함되어 별도 다운로드 불필요.

## 환경변수 (`.env`)

| 변수 | 기본값 | 설명 |
|---|---|---|
| `OPENAI_API_KEY` | (필수) | Tier 2/3/4 subagent + Planner 호출용 |
| `AGENT_MODE` | `conductor` | `conductor` (Plan-and-Execute, 기본) / `autonomous` (tool-using loop) |
| `RAG_BACKEND` | `hybrid` | `hybrid` (BM25+FAISS+RRF) / `keyword` / `faiss` / `hybrid_rerank` |
| `RERANK_MODEL` | `BAAI/bge-reranker-base` | `Dongjin-kr/ko-reranker` 등 (RAG_BACKEND=hybrid_rerank 시) |
| `CRAG_ENABLED` | `true` | retrieval grader + 자동 query refinement |
| `LANGSMITH_TRACING` | `false` | true 시 모든 LLM·tool 호출 트레이스 |
| `LANGSMITH_API_KEY` | (옵션) | [smith.langchain.com](https://smith.langchain.com)에서 발급 |
| `LANGSMITH_PROJECT` | `fabagent` | LangSmith 프로젝트 이름 |

## 모드 토글 예시

### 데모용 (빠르고 저렴)

```bash
AGENT_MODE=conductor CRAG_ENABLED=false streamlit run app.py
# 알람당 약 60초, $13.80 / 1000알람
```

### 정밀 분석 (자율 reasoning)

```bash
AGENT_MODE=autonomous CRAG_ENABLED=true streamlit run app.py
# 알람당 약 130초, $33.23 / 1000알람, 인용 풍부
```

### Production observability

```bash
LANGSMITH_TRACING=true LANGSMITH_API_KEY=lsv2_... streamlit run app.py
# 모든 호출이 LangSmith 대시보드로 자동 전송
```

## Hugging Face Spaces 배포

1. HF Space 생성 (SDK: Streamlit)
2. 본 저장소 연결 또는 직접 push:
   ```bash
   git push https://USER:TOKEN@huggingface.co/spaces/USER/fabagent develop:main
   ```
3. Space settings → Variables and secrets → `OPENAI_API_KEY` 추가
4. (선택) `LANGSMITH_TRACING=true` + `LANGSMITH_API_KEY` 추가

상단 frontmatter가 HF Space 설정으로 자동 인식됩니다 (`title`, `sdk`, `app_file` 등).

### Cold start 주의

첫 호출 시 sentence-transformer (~120MB), CRAG grader 모델 로드로 추가 1~2분 소요됩니다.
- BAAI/bge-reranker-base: ~280MB (10초)
- Dongjin-kr/ko-reranker: ~280MB (첫 download 117초)

## 실험 재실행

```bash
.venv/bin/python -m experiments.<name>.benchmark
# 예: experiments.conductor_vs_autonomous, experiments.rag_paradigm 등
```

각 실험은 `results.md` + `charts/*.png` 자동 생성. 전체 목록은 [Experiments](Experiments) 참고.

## 디렉토리 구조

```
fabagent/
├── app.py                       # Streamlit 엔트리포인트
├── components/                  # UI (사이드바·헤더·Tier 카드·cascade)
├── core/
│   ├── schema.py                # Tier1~4 TypedDict 계약
│   └── pipeline.py              # 알람 → Tier 데이터 라우터
├── agents/
│   ├── orchestrator.py          # LangGraph (conductor/autonomous 듀얼 모드)
│   ├── detection.py             # Tier 1 (IsoForest)
│   ├── planner.py               # Central Planner (conductor 모드)
│   ├── cause.py / impact.py / response.py  # Tier 2/3/4 (양 모드 지원)
│   ├── supervisor.py            # autonomous 모드 LLM router
│   ├── tools/                   # 7개 agent tool (knowledge/incident/equipment/process)
│   └── rag/
│       ├── store.py             # 백엔드 dispatch
│       ├── faiss_store.py / hybrid_store.py / rerank.py / crag.py
│       └── knowledge/           # 34개 도메인 문서
├── data/
│   ├── secom/                   # UCI SECOM
│   └── phm2016/                 # PHM 2016 CMP
├── experiments/                 # D1~D11 정량 비교 실험
└── styles/main.css              # 디자인 시스템
```

자세한 도구 정의·RAG 백엔드 상세는 [Agent Tools](Agent-Tools) 참고.
