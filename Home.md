# FabAgent Wiki

반도체 공정 이상의 **탐지 → 원인 분석 → 영향 평가 → 대응 권고**를 잇는 멀티 에이전트 운영 플랫폼.

[![Hugging Face Spaces](https://img.shields.io/badge/HF%20Spaces-Live%20Demo-blue)](https://heejJ-fabagent.hf.space) [![Repo](https://img.shields.io/badge/GitHub-FabAgentGroup/fabAgent-181717?logo=github)](https://github.com/FabAgentGroup/fabAgent)

## 한눈에 보기

| 영역 | 핵심 |
|---|---|
| **아키텍처** | 4-Tier 멀티 에이전트 (Detection / Cause / Impact / Response) + Central Planner Agent (Plan-and-Execute) |
| **데이터** | UCI SECOM (590 익명 센서) + PHM 2016 CMP (25개 명명 센서) |
| **RAG** | BM25 + FAISS + Reciprocal Rank Fusion + CRAG self-correction + 34 도메인 문서 |
| **모델** | gpt-5-mini (subagent) + gpt-4o-mini (planner/grader) |
| **Observability** | LangSmith trace + 9개 정량 실험 (D1~D11) |
| **속도** | 알람당 약 60초 (Conductor) / 130초 (Autonomous) |

## 페이지

### 시스템 이해
- **[Architecture](Architecture)** — 4-Tier 파이프라인 + LangGraph orchestrator + Conductor/Autonomous 듀얼 모드
- **[Agent Tools](Agent-Tools)** — 7개 도메인 도구 + RAG 백엔드 (keyword/FAISS/hybrid/+rerank) + CRAG
- **[Setup](Setup)** — 로컬 실행 · HF Spaces 배포 · 환경변수 토글

### 데이터·근거
- **[Experiments](Experiments)** — D1~D11 정량 비교 실험 결과·차트
- **[Journey](Journey)** — 11단계 시행착오 narrative (통념 → 정량 반박 → 가설 → 검증 사이클)
- **[Decisions](Decisions)** — 핵심 설계 의사결정 기록 (모델·아키텍처·trade-off)

## 핵심 정량 결과 (요약)

| ID | 실험 | 결정 | 핵심 수치 |
|---|---|---|---|
| **D6** | RAG paradigm 5단계 ablation | Hybrid 채택 | faithfulness 0.32 → **0.82** (No RAG → Hybrid) |
| **D7** | Workflow vs Agentic | Agentic 채택 | reasoning trace 확보 (인용 깊이 +25%) |
| **D8** | CRAG ON/OFF | 활성 유지 (관측 가치) | refinement 발동률 20%, 비용 +31% |
| **D10** | 코퍼스 12→34 후 reranker 재평가 | 가설 검증 | BAAI **+0.117**, ko **+0.083** (D9의 -0.02 → 반전) |
| **D11** | Conductor vs Autonomous | **Conductor 채택** | Latency **131→60s (-54%)**, 비용 -58%, 인용 동등 |

## 빠른 시작

```bash
git clone https://github.com/FabAgentGroup/fabAgent.git
cd fabAgent
pip install -r requirements.txt
cp .env.example .env  # OPENAI_API_KEY 입력
streamlit run app.py
```

자세한 내용은 [Setup](Setup) 페이지 참고.
