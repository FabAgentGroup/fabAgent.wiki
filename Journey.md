# Journey — 11단계 시행착오

FabAgent는 처음부터 이 모양이었던 게 아닙니다. 정량 평가가 통념을 뒤집은 사례·자기 검증·trade-off 의사결정의 누적 narrative입니다.

## 1. 더미 데이터 → 실데이터 (M1~M3)

- **시작**: `data/demo.TIER_DATA`에 하드코딩된 Tier 1~4 결과로 UI만 시연
- **문제**: 데이터 기반 의사결정이 아니라 "시나리오 영상". 인터뷰 부적합
- **해결**: SECOM(A1·A2) + PHM 2016 CMP(A3) 실데이터 로더 + IsolationForest 실제 추론

## 2. 키워드 RAG → Hybrid → +Rerank → **다시 Hybrid** (D2, D6)

- 키워드 매칭 → BM25 + FAISS + RRF 추가 → Cross-encoder Rerank까지 production 패턴 도입
- **반전**: D6 5단계 ablation에서 Rerank가 Hybrid보다 못함
  - Hybrid faithfulness 0.821, +Rerank 0.819 (동급), answer_relevancy **0.394 → 0.167** (낙폭)
- **원인**: ~10문서 작은 코퍼스에선 Hybrid top-3이 이미 정답, Rerank가 noise로 작용
- **결정**: `hybrid_rerank` → `hybrid` 기본값 변경
- **교훈**: production 패턴 블라인드 적용 시 역효과 → 정량 평가의 가치 입증

## 3. "이게 진짜 agent인가?" 자기 검증 (M5)

- **점검**: Anthropic [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) 정의 기준으로 보면 현재는 **workflow** (각 Tier가 RAG 1회 + LLM 1회)
- **agent의 정의**: LLM이 도구를 자율 선택·반복 호출, 조건부 분기, reasoning loop
- **갭**: 도구 호출 없음 / 루프 없음 / 조건부 라우팅 없음

## 4. Workflow → Agentic 전환 (D7)

- **구현**: 7개 도메인 도구 정의 (`agents/tools/`), Tier 2/3/4를 tool-calling loop + synthesis 패턴
- **conditional routing**: LangGraph에 severity gate + cause confidence retry 분기 추가
- **D7 검증**: workflow vs agentic 3 알람 비교
  - LLM 호출: 3 → 9, Tool 호출: 0 → 13
  - 인용 깊이: 4 → 5 (+25%)
  - 비용 2.6x, Latency 2.3x
- **trade-off**: tool 호출 로그 자체가 production audit trail. 비용 정당화

## 5. LangGraph 도입 (M4)

- 결정론적 함수 호출 시퀀스 → LangGraph StateGraph + `lru_cache`로 컴파일
- mermaid 다이어그램 자동 추출 → 분기 시각화 / 동적 라우팅 확장 기반

## 6. CRAG (Self-correction) 도입 (D8)

- Anthropic·LangChain이 자주 언급하는 Corrective RAG 패턴
- `agents/rag/crag.py` - grader (gpt-4o-mini) + query refiner
- **smoke test 인상적**: gibberish 쿼리(`알수없음 xyzzy foobar`) → grader 0.0 → LLM이 `CMP 공정 실패 모드 분석...`으로 재작성 → avg 0.0 → 0.68 회복
- **D8 정량 결과**: 품질 변화 미미 (-0.1%p faithfulness). 코퍼스 작아 hybrid가 이미 잘 찾음
- **결정**: 활성 유지 (relevance_score 가시화의 observability 가치)

## 7. 한국어 reranker 후속 평가 (D9)

- D6 가설 "영어 학습 reranker가 한국어 코퍼스에서 효과 없음" 검증
- `Dongjin-kr/ko-reranker`로 재실험
- **결과**: ko 0.703 (-0.031 vs hybrid). CMP·lens 쿼리에선 우위, Etch·yield에선 손실
- **결론(잠정)**: D6 가설 부분 재확인. **코퍼스 규모가 진짜 원인**이라는 더 큰 가설 제시

## 8. Supervisor agent — LLM-driven workflow routing (M8)

- 기존 conditional edge는 threshold 기반. "진짜 agent라면 LLM이 맥락 보고 결정해야 한다"
- `agents/supervisor.py` — gpt-4o-mini가 Tier 2 결과 보고 `proceed_full` / `fast_track` / `escalate` 결정
- LangGraph 3개 분기 노드 (detect, cause, supervisor) — 정적 + LLM-driven 라우팅 조합

## 9. LangSmith Observability 통합 (M9)

- `wrap_openai` + `@traceable`로 모든 LLM·tool·agent 호출 자동 트레이스
- 환경변수 `LANGSMITH_TRACING` 토글, 비활성 시 no-op
- production observability — 인터뷰에서 "각 호출·token·latency 다 보입니다" 한 줄

## 10. 코퍼스 12 → 34 확장 + D10 가설 검증

- D9까지 누적된 가설 검증 위해 공개 자료로 코퍼스 확장:
  - 한국어 위키백과 12개 (Photo/Etch/CMP/이온주입/박막/EUV 등)
  - SK하이닉스 뉴스룸 6개 (실제 산업 운영 관점)
  - 삼성반도체 공식 3개, SKC 소재 1개, PHM Society 2016 1개
- **D10 결과** (확장 코퍼스에서 D9 재실행):
  - hybrid 0.734 → **0.592** (-0.142, noise 증가)
  - BAAI **-0.02 → +0.117 (반전!)**
  - ko **-0.03 → +0.083 (반전!)**
- **가설 정량 입증**: BM25/FAISS가 일반 자료를 잘못 가져와도 cross-encoder가 정답 골라냄
- **시리즈 의의**: D6 → D9 → D10 — "통념 → 정량 반박 → 가설 → 정량 검증" 사이클 완성

## 11. Conductor 패턴 (Plan-and-Execute) 도입 (D11)

- **상황**: agentic 시스템(D7) 도입 후 알람당 ~3분·LLM 10~13회로 데모 UX 저하. 코퍼스 확장으로 컨텍스트 더 무거워짐
- **진단**: Anthropic 문서 명시 — "autonomous"는 적응성 강점, 통신 오버헤드 단점
- **전환**: `agents/planner.py` 신규 — Central Planner Agent가 전체 워크플로우 plan을 1회 산출, Tier executor는 plan대로 tool 직접 실행 + LLM 1회 synthesis
- **D11 정량 결과** (3 알람, CRAG OFF 동일 조건):
  - LLM 호출: 10.0 → **4.0** (-60%)
  - Latency: 131초 → **60초** (-54%)
  - 비용: $33.23 → $13.80 / 1000알람 (-58%)
  - **인용 깊이**: 6.0 → 6.0 (동등, 품질 손실 없음)
- **재귀 위험 원천 차단**: `MAX_TOOL_ITERATIONS=4` 캡 의존 → plan 고정 실행으로 본질적 해결
- **핵심 narrative**: D7(workflow → agentic, 자율성 확보) → D11(agentic → conductor, 효율 회복). 두 단계 모두 정량 데이터 기반 의사결정

## 누적 메시지

- **정량 평가가 통념을 두 번 뒤집음** (D6의 Rerank, D9의 reranker 모델)
- **자기 검증**(M5) → **재설계**(D7) → **재최적화**(D11) — 같은 영역을 3번 정량적으로 검토
- **솔직한 trade-off** — autonomous의 자율성 vs conductor의 효율성, 양 모드 env var로 보존
- **재현 가능** — 9개 실험 모두 benchmark.py + results.md + charts
