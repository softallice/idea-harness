# YouTube Ingestion 가이드

`.mcp.json`의 `youtube` 항목은 transcript MCP (`@anaisbetts/mcp-youtube` 등).
인증이 필요 없는 공개 자막 기반 서버를 권장.

## 인증

- 공개 영상 자막만 다루면 인증 불필요.
- 채널 구독·플레이리스트 등은 별도 OAuth MCP 필요 (현재 워크플로에서는 사용 안 함).

## 주요 작업

| 작업 | MCP 도구 |
|------|---------|
| 키워드 검색 | `search_videos({ query, max_results })` (서버에 따라 일부만 지원) |
| 영상 메타데이터 | `get_video_info({ video_id })` |
| 자막 fetch | `get_transcript({ video_id, lang? })` |
| 채널 신규 영상 | `list_channel_videos({ channel_id, since })` (옵션) |

자막을 직접 지원하지 않는 MCP면 `WebFetch`로 보조 (단 robots / rate limit 주의).

## /watch 에서의 사용

1. `topics[i].keywords`로 `search_videos` 호출 (지원 시).
2. `topics[i].youtube_channels` 비어있지 않으면 채널별 신규 영상도 수집.
3. `filters.youtube_min_views`, `youtube_recency_days`, `youtube_min_duration_sec` 적용.
4. 통과한 영상에 대해 `get_transcript` 호출 (한국어 + 영어 우선, 실패 시 [auto-caption] 표시).

## OBS 변환 규칙

| YouTube 필드 | OBS 필드 |
|-------------|---------|
| video_id | source_id |
| https://youtu.be/<id> | url |
| title | 제목 |
| description + transcript 핵심 발췌 | 본문 |
| views, likes | engagement |
| channel name | domain_tags 후보 + source_authority |
| publishedAt | recency 점수화 |

자막이 매우 길면 `content-curator`가 5분 단위 청크로 요약, 핵심 인용 5개 이내 선별.

## 권장 토픽 예

```yaml
- id: vc-teardown
  keywords: ["vapor chamber teardown", "smartphone cooling"]
  sources: [youtube]
  youtube_channels: []         # 키워드 only
  priority: high

- id: ai-paper-explained
  keywords: ["multi-agent", "agentic AI"]
  sources: [youtube]
  youtube_channels: ["@AnthropicAI", "@TwoMinutePapers"]
  priority: normal
```

## 주의

- 자막 비공개 영상은 skip + 사유 기록.
- 영상 길이 < `youtube_min_duration_sec` (기본 120s) → shorts로 간주, skip.
- 채널 ID 대신 핸들(`@channel`) 입력 시 MCP가 변환 지원하는지 확인.
- 자동 생성 자막 품질 낮을 때: `content-curator`가 `[auto-caption, low confidence]` 태그 부여.
