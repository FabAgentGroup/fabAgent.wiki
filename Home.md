# 🟦 FabAgent 서비스 소개

반도체 fab의 공정 이상을 **탐지 → 원인 분석 → 영향 평가 → 대응 권고**로 잇는 멀티 에이전트 운영 플랫폼입니다. 현장 운영자가 알람을 클릭하면 4개의 LLM 에이전트가 협업해 약 60초 안에 원인·영향·즉시 조치를 산출합니다.

- 🌐 라이브 데모: [heejJ-fabagent.hf.space](https://heejJ-fabagent.hf.space)
- 💻 저장소: [FabAgentGroup/fabAgent](https://github.com/FabAgentGroup/fabAgent)

## 📖 백엔드 위키 목차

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
