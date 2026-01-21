# Cosmetic Orchestrator

화장품 상품기획 오케스트레이션 시스템을 실행합니다.

## 사용법

### 새 프로젝트 시작
```
/cosmetic-orchestrator "컨셉 키워드" --brand="브랜드명" --line="라인명" --ideas="제품1,제품2,..."
```

### 예시
```
/cosmetic-orchestrator "K-발효 안티에이징" --brand="Fraijour" --line="K발효라인" --ideas="발효토너,발효세럼,발효크림"
```

### 세션 재개
```
/cosmetic-orchestrator --resume --session="세션ID"
```

### 체크포인트 응답
```
/cosmetic-orchestrator --checkpoint approve
/cosmetic-orchestrator --checkpoint approve-with-mods "수정사항"
/cosmetic-orchestrator --checkpoint request-rework "재작업 요청"
/cosmetic-orchestrator --checkpoint pause "일시정지 사유"
```

---

## 실행

`.claude/skills/cosmetic-orchestrator/orchestrator/main_orchestrator.md`의 워크플로우를 실행하세요.

### Phase 0: Initial Exploration
- Agent: `.claude/agents/cosmetic/phase_0_exploration_agent.md`
- 글로벌 시장 트렌드 조사
- 경쟁 브랜드 벤치마킹
- 타겟 고객 페르소나 개발
- 컨셉 후보 도출 및 SWOT 분석
- **CHECKPOINT 1**: 컨셉 방향 승인

### Phase 1: Deep Research
- Agent: `.claude/agents/cosmetic/phase_1_deep_research_agent.md`
- 논문 수집 및 분석 (50-70편)
- 성분 시너지 검증
- 제형 파라미터 도출
- **CHECKPOINT 2**: 연구 결과 검토

### InfraNodus Integration
- Agent: `.claude/agents/cosmetic/infranodus_concept_agent.md`
- Agent: `.claude/agents/cosmetic/infranodus_innovation_agent.md`
- 지식 그래프 생성
- 콘텐츠 갭 분석
- 혁신 아이디어 생성
- **CHECKPOINT 3**: 혁신 아이디어 선택

### Phase 2: Tech DNA Design
- Agent: `.claude/agents/cosmetic/phase_2_tech_dna_agent.md`
- 기술 플랫폼 설계
- 네이밍 전략
- 원료 소싱 전략
- 브랜드 아키텍처
- **CHECKPOINT 4**: Tech DNA 및 네이밍 승인

### Phase 3: Product Strategy
- Agent: `.claude/agents/cosmetic/phase_3_product_strategy_agent.md`
- 라인업 전략 (6 SKU)
- PRODUCT_BRIEF 작성
- LAB_REQUEST 작성
- **CHECKPOINT 5**: 최종 라인업 승인

## 산출물

`sessions/{YYYYMMDD}_{brand}_{line}/` 폴더에 생성:
- Phase별 리포트
- TECH_DNA_v1.0.md
- LINEUP_BRIEF.md
- 6개 제품별 PRODUCT_BRIEF.md + LAB_REQUEST.md
- PROJECT_SUMMARY.md

---

**스킬 참조**: `.claude/skills/cosmetic-orchestrator/SKILL.md`
