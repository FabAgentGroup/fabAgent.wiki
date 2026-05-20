# Architecture

## 전체 구조

FabAgent는 LangGraph StateGraph로 조정되는 **4-Tier 멀티 에이전트 시스템**입니다.
환경변수 `AGENT_MODE`로 두 실행 패턴을 전환할 수 있습니다.

### Conductor 모드 (기본, `AGENT_MODE=conductor`)

```
[ML] Detection (IsolationForest)
      ↓ (score ≥ 0.30)
[LLM] Planner Agent (gpt-4o-mini)
      → 전체 워크플로우 plan 1회 산출 (tier2/3/4 정보 채널 + action + severity)
      ↓
[LLM] Tier 2 Cause Executor (plan대로 tool 실행 + LLM 1회 synthesis)
      ↓
      ├─ proceed_full/escalate → [LLM] Tier 3 Impact Executor
      └─ fast_track → [No LLM] fast_impact (deterministic 경량)
      ↓
[LLM] Tier 4 Response Executor (escalate 시 🚨 prepend)
      ↓
      END
```

- **LLM 호출 / 알람**: 4회 (Planner 1 + Tier2/3/4 synthesis 각 1)
- **Latency**: 평균 60초
- **장점**: 통신 최소, 재귀·무한루프 위험 원천 차단

### Autonomous 모드 (`AGENT_MODE=autonomous`)

```
[ML] Detection
      ↓ (score ≥ 0.30)
[LLM Loop] Tier 2 Cause (tool calling iteration 2~3회 + synthesis)
      ↓
      max pct < 40 → cause_retry (1회 한정)
      ↓
[LLM] Supervisor Agent (proceed_full/fast_track/escalate)
      ↓
      ├─ proceed_full/escalate → [LLM Loop] Tier 3 Impact
      └─ fast_track → fast_impact
      ↓
[LLM Loop] Tier 4 Response (tool calling iteration 3~4회 + synthesis)
      ↓
      END
```

- **LLM 호출 / 알람**: 9~13회
- **Latency**: 평균 131초
- **장점**: 적응성 (검색 결과 보고 추가 호출 가능), reasoning trace 풍부

## Tier별 역할

| Tier | 모듈 | 역할 | 도구 (autonomous) / 정보 채널 (conductor) |
|---|---|---|---|
| 1 Detection | `agents/detection.py` | IsolationForest 이상 탐지 + 기여 센서 식별 | ML only (SECOM/PHM 분기) |
| 2 Cause | `agents/cause.py` | 원인 2~3개 산출 + 기여도(%) + citation | `search_knowledge`, `lookup_incident_history`, `get_pm_history` |
| 3 Impact | `agents/impact.py` | yield_loss 추정 + downstream 영향 | `query_wip_status`, `get_downstream_steps`, `get_yield_baseline`, `get_pm_history` |
| 4 Response | `agents/response.py` | immediate 조치 + longterm + refs | `search_knowledge`, `lookup_incident_history`, `get_pm_history`, `check_pm_schedule` |

각 모듈은 `plan` 인자 유무로 conductor / autonomous 분기.

## 도메인 데이터 매핑

| 알람 | 공정 | 데이터 소스 | 특이사항 |
|---|---|---|---|
| **A1** | Photo (노광) | UCI SECOM | 590개 익명 센서, narrative 라벨 |
| **A2** | Etch (식각) | UCI SECOM (다른 row) | 동일 데이터셋, 다른 fail row |
| **A3** | CMP (연마) | **PHM 2016 CMP** | **25개 명명 센서** (SLURRY_FLOW 등), 실제 도메인 의미 |

## 자가 학습 루프

운영자가 Tier 4 권고를 승인하면 `agents/rag/learn.py`가 `INC-AUTO-YYYY-MM-DD-{alarm_id}.md` 형태로 자동 인시던트 기록 → 다음 RAG 검색에 즉시 반영.

## LangSmith Observability

환경변수 `LANGSMITH_TRACING=true` 활성 시:
- `wrap_openai`로 모든 `chat.completions.create` 자동 트레이스
- `@traceable`로 각 agent (Planner, Tier 2~4, Supervisor) + tool dispatcher를 nested run 시각화
- LangSmith 대시보드에서 알람별 trace tree, latency, token, 비용 추적

자세한 도구 정의는 [Agent Tools](Agent-Tools) 참고.
