---
description: 최근 신규 OBS-* 를 점수·토픽별로 요약 표시
argument-hint: <선택: 일수, 기본 7>
---

# /digest — 최근 관찰 요약

지정 기간(기본 7일) 내 신규 OBS를 그룹·정렬해 보여준다.

입력: `$ARGUMENTS` (일수, 기본 7)

## 절차

1. `observations/` 의 모든 OBS 파일 frontmatter 파싱.
2. `captured_at` 기준 최근 N일 필터.
3. **그룹**: `topic_match` 또는 `domain_tags`별.
4. **정렬**: 점수 내림차순.
5. 표 형식 출력 (콘솔):

```
=== Digest (최근 7일, 12건) ===

[Topic: vapor-chamber] 5건
  9.2  OBS-...  Reddit: "0.3mm VC 분해기"
  8.5  OBS-...  YouTube: "Asia Vital factory tour"
  ...

[Topic: ai-agents] 7건
  ...

신규/미처리 (아직 IDEA 없음): 8건
권장 다음 단계: /ideate <OBS-ID>
```

## 출력

- 콘솔 텍스트만. 파일 변경 없음.

## 호출 예

```
/digest          # 최근 7일
/digest 14       # 최근 14일
/digest 1        # 오늘
```
