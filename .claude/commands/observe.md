---
description: 단일 URL 또는 쿼리를 즉시 캡처해 OBS-* 생성 (수동 관찰)
argument-hint: <url 또는 "source:query">
---

# /observe — 단일 항목 캡처

사용자가 직접 발견한 흥미로운 콘텐츠를 즉시 OBS로 만든다.

입력: `$ARGUMENTS`
- URL: `https://www.reddit.com/r/...`, `https://youtu.be/...`, `https://huggingface.co/datasets/...`
- 또는 명시적 쿼리: `youtube:vapor chamber 0.3mm`, `reddit:r/hardware 베이퍼챔버`, `hf:dataset:thermal-imaging`

## 절차

1. URL/쿼리 파싱 → 소스 자동 판별.
2. 해당 MCP 호출:
   - YouTube → 메타데이터 + transcript
   - Reddit → 본문 + 상위 댓글
   - HF → dataset card / paper page
3. **`content-curator` 호출**: OBS 양식으로 정제.
4. 점수가 `min_score_to_keep` 미만이어도 사용자가 명시적으로 요청했으니 **저장은 함**. 다만 점수와 사유 표시.
5. 워치리스트에 매칭된 토픽 있으면 자동 태그.

## 출력

- `observations/OBS-YYYYMMDD-HHMM-<slug>.md`
- 콘솔: 점수, 매칭 토픽, 다음 명령 제안

## 호출 예

```
/observe https://www.reddit.com/r/hardware/comments/xyz/ultra_thin_vapor_chamber/
/observe youtube:0.3mm vapor chamber teardown
/observe hf:datasets/thermal-imaging-2024
```
