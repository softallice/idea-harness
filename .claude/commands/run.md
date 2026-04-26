---
description: PLAN-NNN 을 실행 모드로 진입 (작업별 동적 에이전트 호출, 결과 outputs/ 에 누적)
argument-hint: <PLAN-ID>
---

# /run — 실행 모드

PRP의 WBS를 따라 작업을 실행한다. 본 하네스에서 가능한 부분만 자동화 (시뮬 입력 파일·문서 작성·분석). 물리 시작품·시험은 외부 작업이며, 결과 데이터를 받아 분석·통합한다.

입력: `$ARGUMENTS` (PLAN-ID)

## 절차

1. `plans/$ARGUMENTS.md` 로드.
2. WBS 작업을 의존 DAG로 정렬.
3. 각 작업을 담당 동적 에이전트(`.claude/agents/dynamic/TEAM-NNN/*.md`)에게 위임:
   - 가능한 작업 = "분석", "문서", "스크립트 작성", "시뮬 입력", "결과 후처리"
   - 불가능한 작업 = "시작품 가공", "물리 시험" → 사용자에게 핸드오프 노트 작성
4. 각 작업 완료 시 `outputs/PLAN-NNN/<task-id>/` 에 산출물 저장.
5. 게이트 도달 시 **`critic`** 호출 → PROCEED/REWORK/STOP.
6. 종료 시 `outputs/PLAN-NNN/SUMMARY.md` 작성.
7. 사용된 동적 에이전트 파일 → `outputs/PLAN-NNN/agents-snapshot/` 로 복사 (재현성).

## 산출물

```
outputs/PLAN-NNN/
├── SUMMARY.md
├── 00-execute-log.md
├── <task-id>/...
└── agents-snapshot/
```

## 핸드오프 노트 (외부 작업)

`outputs/PLAN-NNN/handoff/<task-id>.md`:
- 무엇을 외부에서 해야 하는가
- 입력 사양 (도면, BOM, 시험 조건)
- 결과로 어떤 형식의 데이터가 필요한가
- 데이터 받으면 다시 `/run`으로 이어서 처리

## 출력 예시

```
PLAN-007 실행 시작.
- 14개 작업 중 9개 자동 (분석/문서)
- 5개는 핸드오프 (시작품/시험)

자동 작업 진행:
  [R1 thermal-analyst] 1D capillary solver 작성 ✓
  [R2 wick-designer]   biporous 미세구조 도면 ✓
  ...

게이트 1 (시뮬 검증): PROCEED ✓

핸드오프 5건 생성: outputs/PLAN-007/handoff/
사용자 확인 후 시작품 발주 → 결과 받으면 /run PLAN-007 재호출
```

## 호출 예

```
/run PLAN-007
```
