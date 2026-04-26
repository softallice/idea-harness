# HuggingFace Ingestion 가이드

`.mcp.json`의 `huggingface` 항목은 공식 remote MCP (`https://huggingface.co/mcp`).

## 인증

1. 첫 사용 시 브라우저 OAuth 흐름이 자동 트리거됨.
2. 또는 `HF_TOKEN` 환경 변수 (read 권한이면 충분).
3. 인증 안 되면 public 데이터만 접근 가능.

## 주요 작업

| 작업 | MCP 호출 |
|------|---------|
| 키워드로 dataset 검색 | `search_datasets({ query, sort: "trending" \| "downloads", limit })` |
| Dataset card 조회 | `get_dataset_info({ dataset_id })` |
| Trending paper 조회 | `list_papers({ days: 7 })` |
| 특정 논문 조회 | `get_paper({ paper_id })` |
| Model 검색 (옵션) | `search_models({ query, task })` |

## /watch 에서의 사용

`watchlist/keywords.yaml`의 토픽이 `sources: [huggingface, ...]` 를 포함하면:

1. 각 keyword에 대해 `search_datasets`, `list_papers` 동시 호출.
2. `filters.hf_recency_days` 와 `filters.hf_dataset_min_downloads` 적용.
3. `filters.hf_filter_kinds` 에 따라 datasets / papers / models 선택.

## OBS 변환 규칙

| HF 필드 | OBS 필드 |
|---------|---------|
| dataset_id / paper_id / model_id | source_id |
| huggingface.co/datasets/... | url |
| description | 요약 본문 |
| downloads, likes | engagement (점수화) |
| tags | domain_tags 후보 |
| createdAt / lastModified | recency 점수화 |

## 권장 토픽 예

```yaml
- id: thermal-imaging-data
  keywords: ["thermal imaging", "infrared dataset"]
  sources: [huggingface]
  priority: normal
```

## 주의

- HF MCP는 rate limit이 있다. `/watch` 빈도는 시간당 ≤ 1회 권장.
- Gated dataset은 `HF_TOKEN`에 해당 권한이 있어야 카드 본문 접근.
- 카드 본문이 매우 길 경우 `content-curator`가 핵심 발췌만 OBS에 기록 (전체 카드는 URL 참조).
