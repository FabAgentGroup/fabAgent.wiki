# Agent Tools

## 7개 도메인 도구

LLM이 자율 호출(autonomous) 또는 Planner가 사전 지정(conductor)하는 도구 모음. 정의: [`agents/tools/`](https://github.com/FabAgentGroup/fabAgent/tree/develop/agents/tools)

| 도구 | 반환 | 사용 Tier | 비고 |
|---|---|---|---|
| `search_knowledge` | INC/FMEA/SOP/FLOW/WIKI/IND/PAPER 문서 hybrid 검색 (snippet + relevance_score) | 2, 4 | CRAG 활성 시 grader+refinement |
| `lookup_incident_history` | 과거 incident 구조화 레코드 (원인·해결책·yield 회복률) | 2, 4 | symptom 키워드 매칭 |
| `get_pm_history` | 장비 마지막 PM 일자·경과일·overdue 여부 | 2, 3, 4 | 알람별 장비 매핑 |
| `check_pm_schedule` | 다음 7일 가용 PM 윈도우 | 4 | 즉시 조치의 실행 시점 |
| `query_wip_status` | 영향 받는 WIP lot/wafer 수 | 3 | MES 모의 (data/wip.py) |
| `get_downstream_steps` | 후공정 의존성 (typical delta·severity) | 3 | 공정 흐름 매핑 |
| `get_yield_baseline` | 공정 최근 30일 yield 기준선 | 3 | yield_loss 정량화 |

## Tier별 노출 도구

```python
# agents/tools/__init__.py
TOOLS_CAUSE   = [search_knowledge, lookup_incident, get_pm_history]
TOOLS_IMPACT  = [query_wip_status, get_downstream_steps, get_yield_baseline, get_pm_history]
TOOLS_RESPONSE = [search_knowledge, lookup_incident, get_pm_history, check_pm_schedule]
```

각 도구는 OpenAI function calling JSON schema로 정의. `dispatch_tool(name, args)`로 통일된 진입점.

## 장비 매핑

| 알람 | 공정 | 장비 ID | PM 주기 |
|---|---|---|---|
| A1 | Photo | ASML-PH-01 | 21일 |
| A2 | Etch | TEL-ET-03 | 30일 |
| A3 | CMP | AMAT-CMP-02 | 21일 |

`agents/tools/equipment.py:ALARM_EQUIPMENT` 참고.

## RAG 백엔드 (`RAG_BACKEND`)

| 옵션 | 구성 | 특징 |
|---|---|---|
| `keyword` | 단어 빈도 매칭 | 빠르고 의존성 없음, 의미 매칭 약함 |
| `faiss` | sentence-transformer + 코사인 | 의미 매칭 강함, 정확 ID 약함 |
| `hybrid` (**기본**) | BM25 + FAISS + Reciprocal Rank Fusion | sparse + dense 결합, production 표준 |
| `hybrid_rerank` | hybrid top-10 + cross-encoder 정렬 | 정밀도↑, latency +330ms |

코퍼스 규모에 따라 정밀도 차이 발생 — [D9, D10 실험](Experiments#d10) 참고.

## CRAG (Corrective RAG)

`agents/rag/crag.py` — `CRAG_ENABLED=true` 시 활성.

```
search_knowledge(query) 호출
  ↓
hybrid retrieval top-K
  ↓
LLM grader (gpt-4o-mini)가 각 doc 관련성 0~1 채점
  ↓
avg_score >= 0.5 → 그대로 반환
avg_score <  0.5 → LLM refiner가 쿼리 재작성 → re-search (max 1회)
  ↓
hits + relevance_score 반환
```

운영자는 답변에 노출된 relevance_score로 "이 권고가 얼마나 강한 근거에 기반하는가" 판단.

[D8 실험](Experiments#d8) 결과 본 코퍼스에선 품질 변화 미미하지만 관측 가치 유지.

## 자가 학습 루프

`agents/rag/learn.py` — 운영자가 Tier 4 승인 시:

```python
# INC-AUTO-{YYYY-MM-DD}-{alarm_id}.md 자동 생성
record_incident(alarm, tier1, tier2, tier3, tier4)
```

생성된 문서는 다음 RAG 검색에서 즉시 인용 가능. 코퍼스가 자연 증식.

## 도구 확장 방법

신규 도구 추가:

1. `agents/tools/<category>.py`에 함수 + OpenAI function schema 정의
2. `agents/tools/__init__.py`의 `_REGISTRY`에 등록
3. 해당 Tier의 `TOOLS_*` 리스트에 schema 추가
4. (conductor 모드) `agents/planner.py`의 PLAN_SCHEMA에 정보 채널 추가 + Tier executor의 `_execute_tier{n}_plan`에 dispatch 분기 추가

코드 예시는 [`agents/tools/equipment.py`](https://github.com/FabAgentGroup/fabAgent/blob/develop/agents/tools/equipment.py) 참고.

## Observability

`@traceable(name="tool_call", run_type="tool")` 데코레이터가 `dispatch_tool`에 적용되어, `LANGSMITH_TRACING=true` 시 모든 tool 호출이 LangSmith 대시보드에 nested run으로 시각화됩니다.

Tier 2/3/4 agent + Supervisor + Planner도 동일하게 트레이스. trace tree로 알람별 호출 흐름·tool 사용 패턴·token·latency 추적 가능.
