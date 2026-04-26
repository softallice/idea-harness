# Idea Harness

데이터셋(HuggingFace) · Reddit · YouTube에서 관심 콘텐츠를 보면 자동으로 **아이디어 → 실행 조직 → 실행 방안**까지 만들어주는 Claude Code 메타-하네스.

## 핵심

- **메타-하네스**: 도메인 고정 조직이 아니라, 관찰된 콘텐츠 도메인에 맞는 sub-agent 팀을 매번 *동적 생성*
- **5단 워크플로**: Ingest → Ideate → Form Team → Plan → Run
- **3개 소스**: HuggingFace MCP, Reddit MCP, YouTube transcript MCP
- **키워드/주제 트리거**: `watchlist/keywords.yaml`

상세 규칙: `CLAUDE.md`

## 빠른 시작

1. **MCP 인증**: `.mcp.json` 등록된 서버 인증 (각 `ingestion/*.md` 참고)
2. **워치리스트 편집**: `watchlist/keywords.yaml`에 토픽/키워드 추가
3. **수집 → 실행**:

```
/watch                       # 워치리스트 토픽 전체 수집
/digest                      # 최근 관찰 요약
/ideate OBS-XXX              # 아이디어 발산
/form-team IDEA-NNN          # 팀 동적 구성
/plan IDEA-NNN               # 실행 방안 PRP
/run PLAN-NNN                # 실행 (선택)
```

## 폴더

| 경로 | 용도 |
|------|------|
| `.claude/agents/` | 5개 정적 sub-agent (curator, generator, architect, author, critic) |
| `.claude/agents/dynamic/<TEAM>/` | 런타임 생성된 도메인 sub-agent |
| `.claude/commands/` | 7개 슬래시 명령 |
| `.mcp.json` | MCP 서버 등록 (HF, Reddit, YouTube) |
| `watchlist/keywords.yaml` | 모니터링 토픽 |
| `ingestion/` | 소스별 MCP 사용 가이드 |
| `observations/` | OBS-* 관찰 노트 (append-only) |
| `ideas/` | IDEA-* 후보 |
| `teams/` | TEAM-* 동적 팀 스펙 |
| `plans/` | PLAN-* PRP |
| `outputs/` | 최종 산출물 |
