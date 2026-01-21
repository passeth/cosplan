# Cosmetic Orchestrator

화장품 브랜드 라인 기획을 자동화하는 Claude Code 스킬 시스템입니다.

## 개요

이 스킬은 화장품 상품기획의 전체 프로세스를 자동으로 오케스트레이션합니다:

1. **Phase 0**: 초기 탐색 (시장 조사, 경쟁사 분석, 컨셉 도출)
2. **Phase 1**: 심층 연구 (학술 논문 기반 성분 연구)
3. **InfraNodus Layer**: 혁신 아이디어 생성 (지식 그래프 분석)
4. **Phase 2**: Tech DNA 설계 (기술 플랫폼, 네이밍)
5. **Phase 3**: 제품 전략 (라인업, 제품 브리프, 랩 요청서)

각 단계 사이에 **Human-in-the-loop 체크포인트**가 있어 사람의 의사결정을 반영합니다.

## 주요 기능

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

## 설치 방법

### 1. 레포지토리 클론

```bash
git clone https://github.com/passeth/cosplan.git
cd cosplan
```

### 2. 프로젝트에 스킬 설치

Claude Code가 설치된 프로젝트에서 `.claude` 폴더를 복사합니다:

```bash
# 방법 1: 전체 .claude 폴더 복사
cp -r .claude /path/to/your/project/

# 방법 2: 심볼릭 링크 (권장 - 업데이트 용이)
ln -s /path/to/cosplan/.claude /path/to/your/project/.claude
```

### 3. 필요한 MCP 서버 설정 (선택사항)

InfraNodus 기능을 사용하려면 InfraNodus MCP 서버가 필요합니다:

```json
// ~/.mcp.json 또는 프로젝트의 .mcp.json
{
  "mcpServers": {
    "infranodus": {
      "command": "npx",
      "args": ["-y", "infranodus-mcp"],
      "env": {
        "INFRANODUS_API_KEY": "your-api-key"
      }
    }
  }
}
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

# 일시정지
/cosmetic-orchestrator --checkpoint pause "내일 검토 예정"
```

### 세션 재개

```bash
/cosmetic-orchestrator --resume --session="세션ID"
```

## 프로젝트 구조

```
.claude/
├── agents/
│   └── cosmetic/                           # 에이전트 프롬프트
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
        ├── README.md                       # 스킬 문서
        ├── orchestrator/
        │   └── main_orchestrator.md        # 실행 로직
        ├── checkpoints/
        │   └── checkpoint_template.md      # 체크포인트 템플릿
        └── templates/
            ├── session_template.json       # 세션 템플릿
            └── innovation_report_template.md
```

## 출력 디렉토리 구조

프로젝트 실행 시 생성되는 폴더:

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
        ├── 01_[ProductName]/
        │   ├── PRODUCT_BRIEF.md
        │   └── LAB_REQUEST.md
        └── ... (총 6개 제품)
```

## 체크포인트 안내

| 체크포인트 | Phase | 주요 검토 사항 |
|-----------|-------|---------------|
| CP1 | Phase 0 | 컨셉 방향 승인 |
| CP2 | Phase 1 | 연구 결과 검토 |
| CP3 | InfraNodus | 혁신 아이디어 선택 |
| CP4 | Phase 2 | Tech DNA 및 네이밍 승인 |
| CP5 | Phase 3 | 최종 라인업 승인 |

## 요구사항

- [Claude Code](https://claude.com/claude-code) CLI 설치
- (선택) InfraNodus MCP 서버 - 지식 그래프 분석 기능 사용 시

## 버전

- **v2.2** (2026-01-07): sessions/ 폴더 구조, 날짜 프리픽스 추가
- **v2.1** (2025-12-25): 에이전트 외부 분리, 절대 경로 시스템
- **v2.0** (2025-12-24): 오케스트레이션 시스템, InfraNodus 통합

## 라이선스

MIT License

## 기여

이슈와 풀 리퀘스트를 환영합니다.

---

**Made for cosmetic brand planning automation**
