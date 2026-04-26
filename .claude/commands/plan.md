---
description: TEAM-NNN 산출물을 통합해 PRP(실행 방안) PLAN-NNN 작성
argument-hint: <IDEA-ID>
---

# /plan — 실행 방안 PRP 작성

해당 아이디어의 동적 팀이 분석한 결과를 통합해 PRP(Product Requirement Plan)를 만든다.

입력: `$ARGUMENTS` (IDEA-ID)

## 절차

1. `ideas/$ARGUMENTS.md` 와 매칭되는 `teams/TEAM-NNN.md` 로드.
2. 팀의 각 동적 에이전트를 호출해 자기 책임 영역 분석:
   - 병렬 호출 (Task tool) — 의존성 없는 작업은 동시.
   - 의존 있는 작업은 DAG 순서대로.
3. 각 에이전트 산출물을 `plans/PLAN-NNN.draft/` 임시 보관.
4. **`plan-author` 호출**:
   - 모든 단편 통합
   - 모순 해결 (필요시 `critic` 호출)
   - PRP 양식으로 합성
5. **`critic` 호출**: PRP 최종 검토.
   - Critical 0개여야 PROCEED.
6. `plans/PLAN-NNN.md` 확정.

## 산출물

- `plans/PLAN-NNN.md` (PRP, 한 문서)
- `plans/PLAN-NNN.draft/` (팀 단편, 추적용)

## 출력 예시

```
PLAN-007 작성 완료 (idea: IDEA-007, team: TEAM-007)

목표:
  - R_th ≤ 0.08 K/W @ 50W (정량)
  - 두께 0.3 mm (정량)
  - 시작품 5개 (정량)

WBS: 14개 작업, 6주 일정
위험 top 5: 1) 충전 정밀도 ±2% 미달, 2) sintering 결합력, ...
게이트 1: 시뮬 검증 (3주 차)
게이트 2: 시작품 시험 통과 (6주 차)

다음: /run PLAN-007  (또는 사람이 직접 실행)
```

## 호출 예

```
/plan IDEA-007
```

## 회귀 규칙

- 모순/불충분 → critic이 REWORK 선언 → /form-team 또는 /ideate 회귀.
- 자원 부족 → 사용자 확인 후 IDEA 변경 또는 PLAN 축소.
