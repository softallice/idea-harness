---
description: 하나 이상의 OBS-* 에서 ≥ 3개의 후보 아이디어 발산 → IDEA-NNN
argument-hint: <OBS-ID> [OBS-ID ...]
---

# /ideate — 아이디어 발산

입력 OBS 들에서 실행 가능한 후보 아이디어를 발산한다.

입력: `$ARGUMENTS` (하나 이상의 OBS-ID, 공백 구분)

## 절차

1. 각 OBS 로드, 핵심 주장·데이터 포인트 추출.
2. 다중 OBS면 공통 주제·교차 통찰 식별.
3. **`idea-generator` 호출**:
   - 보수안 / 표준안 / 도전안 ≥ 3개
   - 각 안에 도메인 태그
   - 비교 매트릭스
   - 1순위 추천
4. **`critic` 호출**: 후보 아이디어 검토.
5. critic verdict가 PROCEED 면 `ideas/IDEA-NNN.md` 저장 (NNN 단조 증가).
6. 콘솔 요약 + 다음 단계 안내.

## 산출물

- `ideas/IDEA-NNN.md`

## 출력 예시

```
IDEA-007 생성 (sources: OBS-..., OBS-...)
- A: 보수안 "기존 Cu/water 박형 VC 두께 한계 0.35mm 도전"
- B: 표준안 "biporous wick 적용 0.3mm VC + 시작품 5개"
- C: 도전안 "그래핀 스프레더 + sub-0.2mm VC"
1순위: B (TRL 4 → 5 가능, 자원 적정)

다음: /form-team IDEA-007
```

## 호출 예

```
/ideate OBS-20260426-1430-vc-paper
/ideate OBS-... OBS-...     # 다중 관찰 통합
```
