---
description: 워치리스트의 모든 토픽을 HF/Reddit/YouTube에서 일괄 폴링해 OBS-* 생성
---

# /watch — 워치리스트 일괄 폴링

`watchlist/keywords.yaml`을 읽고 모든 토픽을 등록된 소스에서 수집한다.

## 절차

1. `watchlist/keywords.yaml` 로드, 모든 `topics[]` 순회.
2. 토픽별로 등록된 `sources` 각각에 대해 MCP 호출:
   - **huggingface**: HF MCP로 datasets / papers 검색 (키워드 + recency).
   - **reddit**: Reddit MCP로 지정 subreddits에서 hot/top 가져오기 + 키워드 필터.
   - **youtube**: YouTube MCP로 키워드 검색 + 자막 fetch (filters 적용).
3. **`content-curator` 호출** (소스별 병렬):
   - 점수화 (0–10), `min_score_to_keep` 미만 reject.
   - 중복 검사 (기존 `observations/` 비교).
   - 양식에 맞는 OBS-* 마크다운 생성.
4. 신규 OBS 카운트와 토픽별 분포 콘솔 보고.

## 출력

- `observations/OBS-YYYYMMDD-HHMM-<slug>.md` (신규만)
- 콘솔: 토픽별 신규/거부/중복 카운트

## 다음 단계 안내

신규 OBS 중 흥미로운 것을 골라:
```
/digest
/ideate OBS-YYYYMMDD-HHMM-<slug>
```

## 권장
- 외부 cron으로 매일 1–2회 실행 권장.
- MCP 인증 누락 시 해당 소스 skip + 경고.
