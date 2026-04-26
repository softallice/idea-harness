---
description: IDEA-NNN 의 1순위 컨셉에 맞는 도메인 특화 sub-agent 팀을 동적 생성 (Harness 메타-스킬)
argument-hint: <IDEA-ID>
---

# /form-team — 동적 실행 조직 구성

선정된 아이디어에 맞는 sub-agent 팀을 *생성*한다. 정적 5개 에이전트는 그대로 유지하고, 도메인 전문가 3–7명을 새로 만든다.

입력: `$ARGUMENTS` (IDEA-ID)

## 절차

1. `ideas/$ARGUMENTS.md` 로드, 1순위 컨셉·도메인 태그 확인.
2. **`team-architect` 호출**:
   - 도메인 분석 → 필요 역량 도출
   - 역할 정의 (3–7명, 명확한 산출물)
   - 협업 DAG
   - 외부 자원·MCP 식별
3. `team-architect`가 다음 산출물을 만든다:
   - `teams/TEAM-NNN.md` — 팀 스펙
   - `.claude/agents/dynamic/TEAM-NNN/<role>.md` — 각 역할별 에이전트 파일
4. **`critic` 호출**: 역할 중복·갭·사이즈 검토.
5. critic verdict가 PROCEED 면 확정. 아니면 `team-architect`에게 재시도.
6. 콘솔에 팀 구성 + 에이전트 파일 경로 출력.

## 산출물

- `teams/TEAM-NNN.md`
- `.claude/agents/dynamic/TEAM-NNN/*.md` (3–7개)

## 출력 예시

```
TEAM-007 생성 (idea: IDEA-007, size: 5)

R1 thermal-analyst        — 1D capillary balance, 한계 해석
R2 wick-designer          — biporous wick 미세구조 설계
R3 manufacturing-engineer — 공정 tolerance, sintering 윈도우
R4 test-validator         — 시험계획·불확도
R5 literature-scout       — SOTA 비교, 특허 회피

협업 흐름:
  R5 → R1 → R2 → R3
              ↘ R4

에이전트 파일:
  .claude/agents/dynamic/TEAM-007/thermal-analyst.md
  .claude/agents/dynamic/TEAM-007/wick-designer.md
  ...

다음: /plan IDEA-007
```

## 호출 예

```
/form-team IDEA-007
```

## 주의

- 동일 IDEA로 재호출하면 기존 TEAM 파일을 *덮어쓰지 않고* TEAM-NNN+1 로 새로 생성.
- 사용 끝난 동적 에이전트는 PLAN 종료 시 `outputs/PLAN-NNN/agents-snapshot/` 으로 아카이브.
