---
name: cosmetic-orchestrator
user_invocable: true
description: |
  화장품 상품기획 오케스트레이션 시스템. 커맨드로 상품기획 아이디어를 입력하면
  Phase 0-3 전체 프로세스가 자동으로 실행되며, InfraNodus를 활용한 혁신 아이디어
  생성과 5개의 Human-in-the-loop 체크포인트를 통해 사람의 개입과 의사결정을
  반영합니다. 세션 기반으로 중단/재개가 가능하며 모든 진행 상황이 기록됩니다.

  v2.2 변경사항:
  - 프로젝트 폴더를 sessions/{YYYYMMDD}_{brand}_{line}/ 형식으로 변경
  - 날짜 프리픽스 추가로 세션 관리 용이성 개선

  v2.1 변경사항:
  - 에이전트 파일을 스킬 외부(.claude/agents/cosmetic/)로 분리
  - 절대 경로 시스템 도입으로 파일 저장 위치 일관성 보장
---

# Cosmetic Orchestrator

화장품 상품기획의 전체 프로세스를 오케스트레이션하는 메인 스킬입니다.

## 사용법

### 새 프로젝트 시작
```
/cosmetic-orchestrator "컨셉 키워드" --brand="브랜드명" --line="라인명" --ideas="제품아이디어1,제품아이디어2,..."
```

### 예시
```
/cosmetic-orchestrator "K-발효 안티에이징" --brand="Fraijour" --line="K발효라인" --ideas="발효토너,발효세럼,발효크림,발효아이크림,발효마스크,발효선크림"
```

### 세션 재개
```
/cosmetic-orchestrator --resume --session="세션ID"
```

### 체크포인트 응답
```
/cosmetic-orchestrator --checkpoint approve
/cosmetic-orchestrator --checkpoint approve-with-mods "수정사항"
/cosmetic-orchestrator --checkpoint request-rework "재작업 요청 사유"
/cosmetic-orchestrator --checkpoint pause "일시정지 사유"
```

## 아키텍처

### 에이전트 위치 (v2.1)
에이전트 프롬프트 파일은 스킬 외부에 위치하여 재사용성을 높입니다:

```
.claude/
├── agents/
│   └── cosmetic/                          # 화장품 기획 에이전트
│       ├── phase_0_exploration_agent.md
│       ├── phase_1_deep_research_agent.md
│       ├── phase_2_tech_dna_agent.md
│       ├── phase_3_product_strategy_agent.md
│       ├── infranodus_concept_agent.md
│       └── infranodus_innovation_agent.md
│
└── skills/
    └── cosmetic-orchestrator/             # 오케스트레이터 스킬
        ├── SKILL.md
        ├── orchestrator/
        │   └── main_orchestrator.md       # 실행 로직
        ├── checkpoints/
        └── templates/
```

### 경로 시스템 (v2.2)
모든 프로젝트는 `sessions/` 폴더 아래에 날짜 프리픽스와 함께 생성되며, 절대 경로로 관리됩니다:

```
sessions/
└── {YYYYMMDD}_{브랜드}_{라인}/             # 예: 20251224_Fraijour_K발효라인
    ├── session.json                       # 세션 상태 (경로 정보 포함)
    ├── CLAUDE.md
    ├── phase-00_initial-exploration/
    ├── phase-01_deep-research/
    ├── phase-02_tech-dna-design/
    ├── phase-03_product-strategy/
    └── _templates/
```

## 실행 흐름

### 1. 프로젝트 초기화
사용자가 커맨드를 입력하면:
1. `sessions/` 폴더 확인/생성
2. 프로젝트 폴더 생성: `sessions/{YYYYMMDD}_{brand}_{line}/`
3. 절대 경로 생성 및 `session.json` 저장
4. Phase 하위 폴더 구조 생성
5. `CLAUDE.md` 생성
6. TodoWrite로 전체 태스크 등록
7. Phase 0 Agent 실행

### 2. Phase 0: Initial Exploration
**Agent**: `.claude/agents/cosmetic/phase_0_exploration_agent.md`
**Tools**: WebSearch, WebFetch, firecrawl_search, brave_web_search
**Tasks**:
- 글로벌 화장품 시장 트렌드 조사
- 10개 경쟁 브랜드 벤치마킹
- 타겟 고객 페르소나 개발
- 컨셉 후보 4-5개 도출 및 SWOT 분석

**Outputs**:
- `{phase_00}/PHASE_0_REPORT.md`
- `{phase_00}/planning/concept_candidates.json`
- `{phase_00}/market-research/market_insights.md`
- `{phase_00}/market-research/competitor_analysis.md`

**→ CHECKPOINT 1: 컨셉 방향 승인**

### 3. Phase 1: Deep Research
**Agent**: `.claude/agents/cosmetic/phase_1_deep_research_agent.md`
**Tools**: academic-researcher subagent, WebSearch, PubMed/ScienceDirect fetch
**Tasks**:
- 연구 토픽별 논문 수집 (7-10편/토픽, 총 50-70편)
- 논문 데이터 JSON 구조화
- 성분 시너지 검증
- 제형 파라미터 도출

**Outputs**:
- `{phase_01}/PHASE_1_SYNTHESIS_REPORT.md`
- `{phase_01}/research_synthesis.json`
- `{phase_01}/ingredient_data/*.json`
- `{phase_01}/paper_citations.json`

**→ CHECKPOINT 2: 연구 결과 검토**

### 4. InfraNodus Integration Layer

#### 4.1 Concept Analysis Agent
**Agent**: `.claude/agents/cosmetic/infranodus_concept_agent.md`
**Tools**: InfraNodus MCP tools
- `generate_knowledge_graph`: 연구 결과 → 지식 그래프
- `generate_topical_clusters`: 토픽 클러스터 추출
- `generate_content_gaps`: 콘텐츠 갭 분석

**Outputs**:
- InfraNodus 그래프 URL
- `{phase_01}/infranodus/topical_clusters.json`
- `{phase_01}/infranodus/content_gaps.json`

#### 4.2 Innovation Ideas Agent
**Agent**: `.claude/agents/cosmetic/infranodus_innovation_agent.md`
**Tools**: InfraNodus MCP tools
- `generate_research_ideas`: 혁신 아이디어 생성
- `develop_conceptual_bridges`: 개념적 브릿지
- `develop_latent_topics`: 잠재 토픽 발굴

**Outputs**:
- `{phase_01}/innovation/INNOVATION_REPORT.md`
- `{phase_01}/innovation/innovation_ideas.json`
- `{phase_01}/innovation/tech_dna_seeds.json`

**→ CHECKPOINT 3: 혁신 아이디어 선택**

### 5. Phase 2: Tech DNA Design
**Agent**: `.claude/agents/cosmetic/phase_2_tech_dna_agent.md`
**Tasks**:
- 기술 플랫폼 설계 (Sequential pH, 발효 시스템 등)
- 네이밍 전략 (5-10 후보)
- 원료 소싱 전략
- 브랜드 아키텍처 수립

**Outputs**:
- `{phase_02}/TECH_DNA_v1.0.md`
- `{phase_02}/NAMING_STRATEGY.md`
- `{phase_02}/BRAND_ARCHITECTURE.md`
- `{phase_02}/sourcing/INGREDIENT_SOURCING.md`

**→ CHECKPOINT 4: Tech DNA 및 네이밍 승인**

### 6. Phase 3: Product Strategy
**Agent**: `.claude/agents/cosmetic/phase_3_product_strategy_agent.md`
**Tasks**:
- 라인업 전략 (6 SKU 구성)
- 제품별 PRODUCT_BRIEF 작성
- 제품별 LAB_REQUEST 작성

**Outputs**:
- `{phase_03}/LINEUP_BRIEF.md`
- `{phase_03}/products/*/PRODUCT_BRIEF.md` x6
- `{phase_03}/products/*/LAB_REQUEST.md` x6

**→ CHECKPOINT 5: 최종 라인업 승인**

### 7. 프로젝트 완료
- `PROJECT_SUMMARY.md` 생성
- 세션 아카이브
- 다음 단계 권장사항

## 체크포인트 상세

### CHECKPOINT 1: 컨셉 방향 승인
**제시 내용**: 시장 분석, 경쟁사 벤치마킹, 컨셉 후보 3-5개
**결정 사항**: 컨셉 선택, 타겟 고객 확정, 연구 방향

### CHECKPOINT 2: 연구 결과 검토
**제시 내용**: 논문 분석 결과, 성분 효능, 시너지 검증
**결정 사항**: 연구 품질 승인, 추가 연구 요청, InfraNodus 분석 범위

### CHECKPOINT 3: 혁신 아이디어 선택
**제시 내용**: 지식 그래프, 콘텐츠 갭, 혁신 아이디어 5-10개
**결정 사항**: 채택할 아이디어 선택, Tech DNA 방향

### CHECKPOINT 4: Tech DNA 및 네이밍 승인
**제시 내용**: Tech DNA v1.0, 네이밍 후보, 브랜드 아키텍처
**결정 사항**: Tech DNA 승인, 네이밍 선택, 원료 방향

### CHECKPOINT 5: 최종 라인업 승인
**제시 내용**: LINEUP_BRIEF, 6개 제품 PRODUCT_BRIEF/LAB_REQUEST
**결정 사항**: 라인업 승인, 제품별 승인, 다음 단계 진행

## 세션 관리

### 세션 상태
- `initializing`: 초기화 중
- `running`: 실행 중
- `awaiting_human_review`: 체크포인트 대기
- `paused`: 일시정지
- `completed`: 완료
- `failed`: 실패

### 세션 재개
중단된 세션은 언제든 재개 가능:
```
/cosmetic-orchestrator --resume --session="세션ID"
```
현재 상태에서 이어서 실행됩니다.

### 세션 목록 조회
```
/cosmetic-orchestrator --list-sessions
```

## 출력 디렉토리 구조 (v2.2)

```
sessions/{YYYYMMDD}_{brand}_{line}/
├── session.json                           # 세션 상태 + 경로 정보
├── CLAUDE.md                              # 프로젝트 가이드
├── PROJECT_SUMMARY.md                     # 최종 요약 (완료 시)
│
├── phase-00_initial-exploration/
│   ├── PHASE_0_REPORT.md
│   ├── planning/
│   │   └── concept_candidates.json
│   ├── market-research/
│   │   ├── market_insights.md
│   │   ├── competitor_analysis.md
│   │   └── target_personas.md
│   └── discussions/
│       └── CP1_checkpoint_record.md
│
├── phase-01_deep-research/
│   ├── PHASE_1_SYNTHESIS_REPORT.md
│   ├── research_synthesis.json
│   ├── paper_citations.json
│   ├── synergy_analysis.md
│   ├── ingredient_data/
│   │   └── [topic]_research.json
│   ├── infranodus/
│   │   ├── topical_clusters.json
│   │   ├── content_gaps.json
│   │   └── CONCEPT_ANALYSIS_SUMMARY.md
│   ├── innovation/
│   │   ├── INNOVATION_REPORT.md
│   │   ├── innovation_ideas.json
│   │   └── tech_dna_seeds.json
│   └── discussions/
│       ├── CP2_checkpoint_record.md
│       └── CP3_checkpoint_record.md
│
├── phase-02_tech-dna-design/
│   ├── TECH_DNA_v1.0.md
│   ├── NAMING_STRATEGY.md
│   ├── BRAND_ARCHITECTURE.md
│   ├── PHASE_3_GUIDE.md
│   ├── sourcing/
│   │   └── INGREDIENT_SOURCING.md
│   └── discussions/
│       └── CP4_checkpoint_record.md
│
├── phase-03_product-strategy/
│   ├── LINEUP_BRIEF.md
│   ├── products/
│   │   ├── 01_[Product]/
│   │   │   ├── PRODUCT_BRIEF.md
│   │   │   └── LAB_REQUEST.md
│   │   └── ... (x6)
│   └── discussions/
│       └── CP5_checkpoint_record.md
│
└── _templates/                            # 복사된 템플릿
```

## 주의사항

1. **체크포인트 응답 필수**: 체크포인트에서 응답하지 않으면 프로세스가 진행되지 않습니다.
2. **세션 ID 보관**: 재개를 위해 세션 ID를 기록해두세요.
3. **InfraNodus 계정**: InfraNodus MCP 도구 사용을 위해 계정이 설정되어 있어야 합니다.
4. **네트워크 의존성**: 웹 검색, 논문 검색 등 네트워크 작업이 포함됩니다.
5. **경로 일관성**: 에이전트는 전달받은 절대 경로에만 파일을 저장해야 합니다.

## 연관 스킬

- `cosmetic-project-kit`: 프로젝트 폴더 구조만 생성 (오케스트레이션 없음)
- `cosmetic-pdp`: PDP(상세페이지) 기획 스킬

---
**Version**: 2.2
**Last Updated**: 2026-01-07
**Changes**:
- v2.2: sessions/ 폴더로 변경, YYYYMMDD 날짜 프리픽스 추가
- v2.1: 에이전트 외부 분리, 절대 경로 시스템 도입
- v2.0: Initial orchestration system
