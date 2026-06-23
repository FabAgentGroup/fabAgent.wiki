# FabAgent 서비스 소개

반도체 fab의 공정 이상을 **탐지 → 원인 분석 → 영향 평가 → 대응 권고**로 잇는 멀티 에이전트 운영 플랫폼입니다. 현장 운영자가 알람을 클릭하면 4개의 LLM 에이전트가 협업해 약 60초 안에 원인·영향·즉시 조치를 산출합니다.

실무 고도화를 통해 그 앞뒤로 **Tier 0 알람 트리아지**부터 **리스크 정량 디스포지션·예측 기반 정비(RUL)·신뢰 캘리브레이션·감사 추적**까지 잇는 운영 레이어(4뷰)를 확장했습니다. 모든 핵심 결정은 정량 실험(D1~D16)으로 검증합니다.

- 라이브 데모: [heejJ-fabagent.hf.space](https://heejJ-fabagent.hf.space)
- 저장소: [FabAgentGroup/fabAgent](https://github.com/FabAgentGroup/fabAgent)

## 백엔드 위키 목차

### 서비스 (Service)
- [1. 서비스 개요 (Service Overview)](1.-서비스-개요)
- [2. 기술 스택 (Tech Stack)](2.-기술-스택)
- [3. 도메인 (Domain)](3.-도메인)

### 아키텍처 (Architecture)
- [4. 시스템 아키텍처 (System Architecture)](4.-시스템-아키텍처)
- [5. 4‐Tier 에이전트 파이프라인 (Agent Pipeline)](5.-4‐Tier‐에이전트‐파이프라인)
- [6. RAG 파이프라인 (RAG Pipeline)](6.-RAG‐파이프라인)
- [7. 도메인 도구 (Agent Tools)](7.-도메인‐도구)

### 기술 의사결정 (ADR)
- [8. ADR‐A1 이상 탐지 모델 (Anomaly Detection)](8.-ADR‐A1‐이상‐탐지‐모델)
- [9. ADR‐A2 RAG 백엔드 진화 (Retrieval Evolution)](9.-ADR‐A2‐RAG‐백엔드‐진화)
- [10. ADR‐A3 멀티 에이전트 분리 (Multi‐Agent vs Single)](10.-ADR‐A3‐멀티‐에이전트‐분리)
- [11. ADR‐B1 Agent 모드 (Conductor vs Autonomous)](11.-ADR‐B1‐Agent‐모드)
- [12. ADR‐B2 CRAG Self‐correction](12.-ADR‐B2‐CRAG‐Self‐correction)
- [13. ADR‐B3 Observability (LangSmith)](13.-ADR‐B3‐Observability)

### 실무 고도화 (Operational Layer, D12~D16)
- [14. Tier 0 운영 레이어 & 4뷰 (Operational Layer)](14.-Tier-0-운영-레이어)
- [15. ADR‐C1 알람 트리아지·커몬낼리티 (Triage & Commonality)](15.-ADR-C1-알람-트리아지와-커몬낼리티)
- [16. ADR‐C2 리스크 정량 디스포지션 (Disposition)](16.-ADR-C2-리스크-정량-디스포지션)
- [17. ADR‐C3 예측형 RUL (Predictive Maintenance)](17.-ADR-C3-예측형-RUL)
- [18. ADR‐C4 신뢰·도입 레이어 (Trust & Adoption)](18.-ADR-C4-신뢰-도입-레이어)
