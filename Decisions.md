# Decisions — 핵심 설계 의사결정 기록

각 의사결정은 정량 실험(D1~D11) 또는 명시적 trade-off 분석을 근거로 합니다.

## ADR-01: Tier 1 이상 탐지 모델 → IsolationForest

- **컨텍스트**: SECOM은 비지도 이상 탐지가 어려운 표준 벤치마크
- **고려안**: IsolationForest / LOF / OC-SVM / baseline (단순 z-score)
- **결정**: IsolationForest
- **근거**: [D1](Experiments#d1) — PR-AUC 0.129 (최고, baseline 0.119 대비 우위)
- **상태**: 채택, `agents/detection.py`

## ADR-02: RAG 백엔드 → Hybrid (BM25+FAISS+RRF)

- **컨텍스트**: 도메인 용어(정확 매칭)와 의미 매칭 모두 필요
- **고려안**: keyword / FAISS / Hybrid / Hybrid+Rerank
- **결정**: `hybrid` (기본). `keyword`/`faiss`/`hybrid_rerank` 옵션 유지
- **근거**: [D6](Experiments#d6) — Hybrid가 모든 RAGAS 지표 1위 (faithfulness 0.821)
- **반전 사건**: Hybrid + Rerank가 추가 가치 없음 발견 → `hybrid_rerank` → `hybrid`로 default 변경
- **재반전 사건**: [D10](Experiments#d10) — 코퍼스 30+ 확장 후 Rerank 효과 +0.117로 반전. 환경변수로 보존
- **상태**: 채택, `agents/rag/store.py:RAG_BACKEND`

## ADR-03: Agent 패턴 → Plan-and-Execute (Conductor) 기본

- **컨텍스트**: 4-Tier agentic 시스템이 알람당 3분(autonomous loop)으로 데모 UX 저하
- **고려안**: autonomous (각 Tier가 tool 자율 호출) vs conductor (Central Planner + tier executor)
- **결정**: `AGENT_MODE=conductor` 기본, `autonomous` 환경변수 토글로 보존
- **근거**: [D11](Experiments#d11) — Latency 131→60s (-54%), 비용 -58%, 인용 깊이 동등(6.0)
- **trade-off**: autonomous는 검색 결과 보고 추가 호출하는 적응성 강점, conductor는 통신 효율
- **상태**: 채택, `agents/orchestrator.py:_agent_mode()`

## ADR-04: CRAG (self-correction) → 활성 유지

- **컨텍스트**: retrieval 품질 자체 평가 + 자동 query 재작성 패턴 (Anthropic·LangChain 권고)
- **결정**: `CRAG_ENABLED=true` 기본
- **근거**: [D8](Experiments#d8) — 본 코퍼스에선 품질 변화 미미하지만:
  - relevance_score(0~1) 노출이 production observability에 가치
  - smoke test에서 gibberish 쿼리를 fab 도메인 쿼리로 자가 정정 검증 (avg 0.0 → 0.68)
  - 비용 +31% 절대값 미미 ($2.90 / 1000알람)
- **상태**: 채택, `agents/rag/crag.py`

## ADR-05: 멀티 에이전트 분리 → Multi-Agent 유지 (Single LLM 통합 아님)

- **컨텍스트**: 4-Tier를 단일 LLM 호출로 통합할지 검토
- **결정**: 각 Tier별 분리 유지
- **근거**: [D5](Experiments#d5) — Single이 빠르고 저렴하지만:
  - Multi가 권고 깊이 1.6~1.9x detailed
  - 운영 환경(Tier별 책임자 분리, 새 step 확장)에서 모듈화 가치
  - 비용 차이 절대값 미미 ($0.01~0.02 / 알람)
- **상태**: 채택, `agents/orchestrator.py` LangGraph 분리

## ADR-06: 한국어 reranker → 채택 보류

- **컨텍스트**: D6에서 영어 reranker 부진 → 한국어 모델로 풀릴지 검증
- **고려안**: BAAI/bge-reranker-base / Dongjin-kr/ko-reranker
- **결정**: 두 reranker 모두 환경변수 옵션으로 유지, 기본은 hybrid (no rerank)
- **근거**: [D9](Experiments#d9) — 코퍼스 12 docs에선 둘 다 hybrid에 미달. [D10](Experiments#d10) — 코퍼스 34 docs에서 효과 반전. **코퍼스 규모가 진짜 원인**
- **상태**: 옵션 유지, `RERANK_MODEL` 환경변수

## ADR-07: LangSmith Observability → 기본 OFF, 옵션

- **컨텍스트**: production-grade trace 대시보드 필요
- **결정**: `LANGSMITH_TRACING=false` 기본 (LangSmith 키 없어도 정상 동작), 활성 시 자동 트레이스
- **근거**: M9 — `wrap_openai` + `@traceable`이 비활성 시 no-op이라 성능·기능 영향 없음
- **상태**: 통합 완료, 환경변수 토글

## ADR-08: Supervisor agent → autonomous 모드에서만 사용

- **컨텍스트**: threshold 기반 conditional edge → LLM-driven dynamic routing
- **결정**: autonomous 모드에 Supervisor 노드 추가. conductor 모드는 Planner가 routing 결정 통합
- **근거**: autonomous는 각 Tier의 결과를 동적으로 보고 분기 필요. conductor는 plan에서 미리 결정
- **상태**: `agents/supervisor.py` (autonomous 전용)

## ADR-09: 모델 선택 — gpt-5-mini (subagent) + gpt-4o-mini (planner/grader)

- **컨텍스트**: 비용·latency 균형
- **결정**:
  - Tier 2/3/4 LLM = `gpt-5-mini` (품질 우선)
  - Planner / CRAG grader / Supervisor = `gpt-4o-mini` (의사결정 소작업, 비용 절감)
- **근거**: subagent는 다양한 도메인 reasoning 필요 → 큰 모델. 보조 LLM은 단순 분류·평가 → 작은 모델로 충분
- **상태**: 채택, `agents/llm.py:SUBAGENT_MODEL`

## ADR-10: 코퍼스 확장 — 합성 12 + 공개 자료 22 = 34개

- **컨텍스트**: 합성 코퍼스만으로는 reranker·CRAG 효용 검증 한계
- **고려안**: 합성 유지 / 공개 자료 추가 / 두 종 혼합
- **결정**: 두 종 혼합. 합성 12 (INC/FMEA/SOP/FLOW) + 공개 22 (WIKI/IND/PAPER) 명시 분리
- **근거**: 실 fab 사내 문서는 영업비밀이라 합성 불가피, 공개 자료는 attribution 가능
- **라이센스**: WIKI = CC BY-SA, IND = 각 사 공식 자료 발췌 (시연 목적)
- **상태**: 채택, `agents/rag/knowledge/`

## 향후 검토 (미결정)

| 안건 | 상태 |
|---|---|
| 코퍼스 100+ 확장 시 reranker 재평가 (D10 후속) | pending |
| 한국어 도메인 fine-tuned reranker 직접 학습 | pending |
| 실 MES/EAP/YMS 어댑터 (tool 백엔드를 mock → 실 시스템) | pending |
| GraphRAG (Microsoft pattern) — 공정 의존성 노드 그래프 | pending |
| Agent 간 negotiation·handoff (현재 supervisor는 일방향) | pending |
