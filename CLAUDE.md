# Idea Harness

콘텐츠(HuggingFace 데이터셋·Reddit·YouTube)에서 관심 항목을 관찰 → **아이디어 발굴** → **실행 조직 동적 구성** → **실행 방안(PRP)** 까지 자동화하는 메타-하네스.

## 설계 철학

- **도메인 무관**. 관찰된 콘텐츠의 도메인에 따라 매번 *다른 sub-agent 팀*이 동적으로 구성된다.
- **고정 조직 ≠ 메타 하네스**. 정적 sub-agent 9개 같은 구조는 여기서 쓰지 않는다 (그건 도메인-특화 하네스의 역할).
- **관찰 → 아이디어 → 팀 → 계획 → 실행**의 5단을 강제 분리. 단계 점프 금지.

## 5단 워크플로

```
[Source: HF / Reddit / YouTube] ─ MCP ─►
   ┌──────────────────────────────────────────────────────────┐
   │ Step 1. INGEST       (/watch, /observe)                  │
   │   → observations/OBS-XXX.md                              │
   │ Step 2. IDEATE        (/ideate OBS-XXX)                  │
   │   → ideas/IDEA-XXX.md (≥ 3 ideas)                        │
   │ Step 3. FORM TEAM     (/form-team IDEA-XXX) ← Harness     │
   │   → teams/TEAM-XXX.md                                    │
   │   → .claude/agents/dynamic/<team>/<role>.md (생성)        │
   │ Step 4. PLAN          (/plan IDEA-XXX)                   │
   │   → plans/PLAN-XXX.md (PRP)                              │
   │ Step 5. RUN           (/run PLAN-XXX) — 선택              │
   │   → outputs/                                              │
   └──────────────────────────────────────────────────────────┘
```

## 트리거

- **수동**: `/observe <url>` 한 건 캡처, `/watch` 워치리스트 일괄 실행
- **자동(세션 시작)**: `.claude/settings.json`의 `SessionStart` 훅이 새 관찰을 요약 표시
- **외부 cron**(권장): 시스템 cron이 `claude /watch` 형태로 주기 실행

## 워치리스트

`watchlist/keywords.yaml` — 모니터링 토픽·키워드·소스·필터 정의.
이 파일을 갱신하면 다음 `/watch`부터 즉시 반영된다.

## 데이터 소스 (MCP)

`.mcp.json`에 다음 3개를 등록한다 (자세한 사용법은 `ingestion/*.md`).

| 소스 | MCP | 주 사용처 |
|------|-----|---------|
| HuggingFace | 공식 remote MCP (`huggingface.co/mcp`) | datasets, models, papers 트렌드 |
| Reddit | 커뮤니티 MCP | 서브레딧 hot/top, 키워드 검색 |
| YouTube | transcript MCP | 채널 신규 영상 + 자막 본문 |

## 5개 핵심 Sub-Agent (정적)

`.claude/agents/`. 이 5명은 항상 존재한다.

| 에이전트 | 역할 |
|---------|------|
| `content-curator` | 수집된 raw 콘텐츠를 워치리스트와 매칭, 점수화, 도메인 분류 |
| `idea-generator` | 관찰을 입력으로 ≥ 3개 아이디어 발산 (RIPER Innovate 스타일) |
| `team-architect` | **Harness 메타-스킬**: 아이디어 도메인에 맞는 sub-agent 팀을 *동적 생성* |
| `plan-author` | 팀의 분석 결과를 PRP(Product Requirement Plan) 양식으로 출력 |
| `critic` | 모든 단계의 산출물에 대한 red-team 검토 |

## 동적 Sub-Agent (런타임 생성)

`team-architect`는 매 아이디어마다 `.claude/agents/dynamic/<TEAM-ID>/` 아래에 도메인 특화 에이전트 파일을 생성한다.

예: 아이디어가 "베이퍼챔버 박형화"면 → thermal-analyst, wick-designer, ... 생성
예: 아이디어가 "Reddit 트렌드 기반 뉴스레터"면 → content-curator, copywriter, audience-analyst, ... 생성

생성된 동적 에이전트는 해당 PLAN 실행 동안만 유효하며, PLAN 종료 시 `outputs/<PLAN>/agents-snapshot/`로 아카이브한다.

## 파일 명명 규칙

- 관찰: `observations/OBS-YYYYMMDD-HHMM-<slug>.md`
- 아이디어: `ideas/IDEA-NNN.md` (NNN 단조 증가)
- 팀: `teams/TEAM-NNN.md`
- 계획: `plans/PLAN-NNN.md`
- 동적 에이전트: `.claude/agents/dynamic/TEAM-NNN/<role>.md`

## 운영 규칙

1. **모든 인용에 출처 URL**. HF dataset ID, Reddit permalink, YouTube video ID 필수.
2. **관찰은 변경 불가**. OBS-* 파일은 append-only. 정정은 새 OBS로.
3. **단계 점프 금지**. IDEA 없이 PLAN 못 만든다. TEAM 없이 PLAN 못 만든다.
4. **민감 데이터**: 개인정보 포함 콘텐츠는 자동 redact. `content-curator`가 1차 필터.
5. **언어**: 한국어 우선, 기술 용어 영문 병기. 원문 인용은 원어 그대로.

## 빠른 시작

```
/watch                          # 워치리스트 전체 폴링 → OBS-* 생성
/digest                         # 최근 신규 관찰 요약
/ideate OBS-20260426-1430-xxx   # 그 관찰에서 아이디어 ≥3개
/form-team IDEA-001             # 팀 동적 생성 (Harness)
/plan IDEA-001                  # PRP 산출
/run PLAN-001                   # (선택) 실행
```
