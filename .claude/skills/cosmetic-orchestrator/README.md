# Cosmetic Orchestrator v2.2

화장품 상품기획의 전체 프로세스를 자동으로 오케스트레이션하는 Claude Code 스킬입니다.

## 개요

이 스킬은 화장품 브랜드 라인 기획의 전체 프로세스를 자동화합니다:

1. **Phase 0**: 초기 탐색 (시장 조사, 경쟁사 분석, 컨셉 도출)
2. **Phase 1**: 심층 연구 (학술 논문 기반 성분 연구)
3. **InfraNodus Layer**: 혁신 아이디어 생성 (지식 그래프 분석)
4. **Phase 2**: Tech DNA 설계 (기술 플랫폼, 네이밍)
5. **Phase 3**: 제품 전략 (라인업, 제품 브리프, 랩 요청서)

각 단계 사이에 **Human-in-the-loop 체크포인트**가 있어 사람의 의사결정을 반영합니다.

## 특징

### 자동 오케스트레이션
- 커맨드 하나로 전체 프로세스 실행
- Phase별 에이전트가 순차적으로 작업 수행
- 컨텍스트가 자동으로 다음 Phase로 전달

### Human-in-the-loop
- 5개의 체크포인트에서 사람의 검토와 의사결정
- 승인, 수정 후 승인, 재작업 요청, 일시정지 선택 가능
- 모든 개입 내용이 기록됨

### InfraNodus 통합
- 연구 데이터를 지식 그래프로 시각화
- 콘텐츠 갭 분석으로 혁신 기회 발견
- AI 기반 혁신 아이디어 생성

### 세션 관리
- 중단/재개 가능한 세션 기반 실행
- 모든 진행 상황이 `session.json`에 기록
- 에러 발생 시 롤백 가능

## 파일 구조

```
.claude/
├── agents/
│   └── cosmetic/                           # 에이전트 (스킬 외부)
│       ├── phase_0_exploration_agent.md
│       ├── phase_1_deep_research_agent.md
│       ├── phase_2_tech_dna_agent.md
│       ├── phase_3_product_strategy_agent.md
│       ├── infranodus_concept_agent.md
│       └── infranodus_innovation_agent.md
│
├── commands/
│   └── cosmetic-orchestrator.md            # 커맨드 정의
│
└── skills/
    └── cosmetic-orchestrator/
        ├── SKILL.md                        # 스킬 정의 (전체 문서)
        ├── README.md                       # 이 파일
        ├── orchestrator/
        │   └── main_orchestrator.md        # 실행 로직
        ├── checkpoints/
        │   └── checkpoint_template.md
        └── templates/
            ├── session_template.json       # 세션 템플릿 (paths 포함)
            └── innovation_report_template.md
```

## 사용법

### 새 프로젝트 시작

```bash
/cosmetic-orchestrator "컨셉 키워드" --brand="브랜드명" --line="라인명" --ideas="제품1,제품2,..."
```

**예시:**
```bash
/cosmetic-orchestrator "K-발효 안티에이징" --brand="Fraijour" --line="K발효라인" --ideas="발효토너,발효세럼,발효크림"
```

### 체크포인트 응답

```bash
# 승인
/cosmetic-orchestrator --checkpoint approve

# 수정사항 포함 승인
/cosmetic-orchestrator --checkpoint approve-with-mods "타겟 연령 30-45로 수정"

# 재작업 요청
/cosmetic-orchestrator --checkpoint request-rework "경쟁사 분석 추가 필요"
```

### 세션 재개

```bash
/cosmetic-orchestrator --resume --session="세션ID"
```

## 출력 디렉토리 구조

```
sessions/{YYYYMMDD}_{브랜드}_{라인}/
├── session.json                           # 세션 상태 + 경로 정보
├── CLAUDE.md
├── phase-00_initial-exploration/
│   ├── PHASE_0_REPORT.md
│   ├── planning/
│   │   └── concept_candidates.json
│   └── market-research/
│       ├── market_insights.md
│       ├── competitor_analysis.md
│       └── target_personas.md
├── phase-01_deep-research/
│   ├── PHASE_1_SYNTHESIS_REPORT.md
│   ├── ingredient_data/
│   ├── infranodus/
│   └── innovation/
├── phase-02_tech-dna-design/
│   ├── TECH_DNA_v1.0.md
│   ├── NAMING_STRATEGY.md
│   └── sourcing/
└── phase-03_product-strategy/
    ├── LINEUP_BRIEF.md
    └── products/
```

## 버전 히스토리

### v2.2 (2026-01-07)
- sessions/ 폴더로 변경
- YYYYMMDD 날짜 프리픽스 추가

### v2.1 (2025-12-25)
- 에이전트 외부 분리 (`.claude/agents/cosmetic/`)
- 절대 경로 시스템 도입
- `projects/` 폴더 표준화

### v2.0 (2025-12-24)
- 오케스트레이션 시스템 도입
- InfraNodus 통합
- Human-in-the-loop 체크포인트 5개

### v1.0 (2025-11-05)
- cosmetic-project-kit 기반
- 단순 폴더 구조 생성

---

**Made for cosmetic brand planning automation**
