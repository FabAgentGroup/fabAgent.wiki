# Experiments (D1~D11)

핵심 의사결정마다 정량 실험을 수행했습니다. 전체 차트·rows는 [/experiments](https://github.com/FabAgentGroup/fabAgent/tree/develop/experiments) 디렉토리 참고.

## 한눈에 보는 모든 실험

| ID | 실험 | 비교 대상 | 결정 | 핵심 수치 |
|---|---|---|---|---|
| **D1** | Tier 1 이상 탐지 모델 | IsoForest / LOF / OC-SVM / baseline | IsolationForest | PR-AUC 0.129 (최고) |
| **D2** | Retrieval 백엔드 latency | keyword / FAISS / hybrid / +rerank | (단순 latency 비교) | keyword 0.5ms / hybrid 54ms / +rerank 326ms |
| **D5** | Multi vs Single LLM | 분리 vs 통합 | Multi-Agent | 권고 깊이 1.6~1.9x, 비용은 2.2x |
| **D6** | RAG paradigm 5단계 ablation | No RAG / Naive / FAISS / Hybrid / +Rerank (12 docs) | **Hybrid** 채택 | faithfulness 0.32 → 0.82 (No RAG → Hybrid) |
| **D7** | Workflow vs Agentic | 단일 LLM call vs tool-using loop | **Agentic** 채택 | tool 0→13, 인용 깊이 +25% |
| **D8** | CRAG ON vs OFF | self-correction grader | CRAG **활성 유지** | 품질 동급, refinement 발동률 20%, relevance_score 가시화 |
| **D9** | 한국어 reranker (12 docs) | hybrid vs BAAI vs ko-reranker | 둘 다 hybrid에 미달 | hybrid 0.734 / BAAI -0.02 / ko -0.03 |
| **D10** | D9 후속: 코퍼스 12→34 확장 | 동일 비교, 확장 코퍼스 | **가설 검증 - 효과 반전** | BAAI **+0.117**, ko **+0.083** |
| **D11** | Conductor vs Autonomous | Plan-and-Execute vs tool loop | **Conductor 채택** | Latency 131→60s, 비용 -58%, 인용 동등 |

## 세부 결과

### D6 — RAG paradigm 5단계 ablation

| Paradigm | Faithfulness | Answer Relevancy | Latency |
|---|---|---|---|
| No RAG | 0.321 | 0.297 | 13s |
| Naive (keyword) | 0.764 | 0.388 | 15s |
| Vector (FAISS) | 0.784 | 0.146 | 12s |
| **Hybrid** | **0.821** | **0.394** | **11s** |
| Hybrid + Rerank | 0.819 | 0.167 | 11s |

**결론**: 작은 코퍼스에서는 Hybrid가 모든 지표 1위. Rerank는 오히려 noise. → D9로 후속.

### D7 — Workflow vs Agentic

| 지표 | Workflow | Agentic | 배수 |
|---|---|---|---|
| LLM 호출 | 3 | 9 | x3 |
| Tool 호출 | 0 | 13 | - |
| 유니크 인용 | 4 | 5 | +25% |
| Latency | 83s | 194s | x2.3 |

**결론**: tool calling이 audit trail 자체. 비용 증가 감수 가치 있음.

### D10 — 코퍼스 확장 후 reranker 재평가

| 모드 | D9 (12 docs) | D10 (34 docs) | 변화 |
|---|---|---|---|
| hybrid | 0.734 | 0.592 | noise↑ |
| BAAI | 0.714 (-0.02) | **0.709 (+0.117)** | **반전** |
| ko-reranker | 0.703 (-0.03) | **0.675 (+0.083)** | **반전** |

**결론**: D6/D9의 "코퍼스 규모가 reranker 효용의 선결조건" 가설 정량 입증.

### D11 — Conductor vs Autonomous

| 지표 | Autonomous | Conductor | 변화 |
|---|---|---|---|
| LLM 호출 | 10.0 | **4.0** | **-60%** |
| Latency | 131s | **60s** | **-54%** |
| 비용/1000알람 | $33.23 | $13.80 | **-58%** |
| **인용 깊이** | **6.0** | **6.0** | **동등** |

**결론**: 품질 손실 없이 속도·비용 절반 이하로. Plan-and-Execute 패턴이 자율 agent loop의 통신 오버헤드를 해결.

## 시리즈 narrative

### Series A: RAG 평가 (D2 → D6 → D9 → D10)
- D2: latency만 비교 (정밀도 모름)
- D6: production "rerank" 패턴이 작은 코퍼스에선 역효과 발견
- D9: 한국어 reranker로도 안 풀림 → "코퍼스 규모가 진짜 원인" 가설
- D10: 코퍼스 확장 후 가설 정량 입증 (reranker 효과 반전)

### Series B: Agent 패턴 진화 (D5 → D7 → D11)
- D5: Multi-Agent vs Single LLM (Multi 채택)
- D7: Workflow → Agentic (reasoning trace 확보)
- D11: Agentic → Conductor (통신 효율 회복, 품질 유지)

### Series C: 자체 검증 도구 (D8)
- CRAG self-correction을 적용해 retrieval grader가 자체 평가
- 본 코퍼스에선 품질 변화 미미하지만 relevance_score 가시화 가치

## 실행 방법

각 실험 디렉토리에서 benchmark.py 실행:

```bash
.venv/bin/python -m experiments.tier1_detection.benchmark        # D1
.venv/bin/python -m experiments.retrieval_compare.benchmark      # D2
.venv/bin/python -m experiments.multi_vs_single.benchmark        # D5
.venv/bin/python -m experiments.rag_paradigm.benchmark           # D6
.venv/bin/python -m experiments.agentic_vs_workflow.benchmark    # D7
.venv/bin/python -m experiments.crag_eval.benchmark              # D8
.venv/bin/python -m experiments.reranker_compare.benchmark       # D9/D10
.venv/bin/python -m experiments.conductor_vs_autonomous.benchmark # D11
```

각 실험은 `results.md` + `charts/*.png` 생성.

상세 시행착오는 [Journey](Journey) 참고.
