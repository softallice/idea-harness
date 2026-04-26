# Reddit Ingestion 가이드

`.mcp.json`의 `reddit` 항목은 커뮤니티 MCP 서버 (`@hawstein/mcp-server-reddit` 등).
다른 Reddit MCP (예: 자체 빌드, OAuth 지원형)을 사용해도 무방하며 도구 이름만 일치하면 된다.

## 인증

환경 변수 (Reddit App 등록 후 발급):
- `REDDIT_CLIENT_ID`
- `REDDIT_CLIENT_SECRET`
- `REDDIT_USER_AGENT` (예: `idea-harness/0.1 by u/<username>`)

`.env` 또는 셸 export로 노출. `.mcp.json`이 `${VAR}` 치환을 지원.

## 주요 작업

| 작업 | MCP 도구 (이름은 서버에 따라 다름) |
|------|--------------------------------|
| 서브레딧 hot/top | `get_subreddit_hot({ subreddit, limit, time })` |
| 키워드 검색 | `search({ query, subreddit?, sort, time })` |
| 포스트 본문 | `get_post({ post_id })` |
| 댓글 트리 | `get_comments({ post_id, depth })` |

## /watch 에서의 사용

`topics[i].sources` 가 `reddit` 을 포함하면:

1. `topics[i].subreddits` 각각에 대해 `get_subreddit_hot` 호출.
2. 키워드 매칭으로 1차 필터.
3. `filters.reddit_min_score`, `reddit_min_comments`, `reddit_time_window` 적용.
4. 통과한 포스트의 본문 + 상위 3개 댓글 fetch.

## OBS 변환 규칙

| Reddit 필드 | OBS 필드 |
|------------|---------|
| post_id | source_id |
| permalink (full URL) | url |
| title + selftext | 본문 |
| score, num_comments | engagement |
| subreddit | domain_tags 후보 |
| created_utc | captured_at 비교 |

상위 3개 댓글의 본문도 OBS의 "큐레이터 메모" 또는 "발췌" 섹션에 포함.

## 권장 토픽 예

```yaml
- id: hardware-trends
  keywords: ["thermal", "cooling", "vapor chamber"]
  sources: [reddit]
  subreddits: [hardware, ECE, AskEngineers, buildapc]
  priority: high
```

## 민감 정보 / 모더레이션

- `content-curator`가 PII 패턴 (이메일, 전화) 자동 redact.
- NSFW 또는 banned subreddit은 자동 skip.
- 사용자 이름은 `u/<username>` 그대로 보존 (공개 정보).

## 주의

- Reddit API 제약: 분당 60 요청.
- 비공개 / quarantined subreddit은 인증 시에만 접근.
- 매우 긴 댓글 트리는 상위 3개로 자름.
