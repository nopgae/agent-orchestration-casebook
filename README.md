# agent-orchestration-casebook

**Claude Code 세션 여러 개를 "리더 1 + 작업자 여럿 + 감사 1"로 나눠 며칠씩 돌리면서 생긴 사고와, 그때마다 규칙·코드로 고친 기록.**
이 문서는 Claude Code가 작업 로그를 바탕으로 작성했다. 회사·사이트 이름은 '채용 사이트 A'처럼 바꿨다.

## 구조

```mermaid
flowchart TB
  U(["사용자"]) -->|"목표·결정"| L["리더 세션<br/>(Claude Code)"]
  L -->|"하트비트: 세션 안 예약 작업<br/>30~60분마다 점검"| L
  L -->|"지시"| W1["작업자: 취업 지원"]
  L -->|"지시"| W2["작업자: 웹앱 개선"]
  A["감사 세션"] -.->|"사후 점검·지적"| L
  R[["규칙 파일<br/>RULES · HEARTBEAT"]] --> L
  R --> W1
  F[("사실 원장<br/>확인된 문장만")] --> W1
  W1 -->|"REVIEW READY: 건"| L
  L -->|"원장·규칙과 대조 → APPROVED: 건"| W1
  W1 -->|"승인된 건만 1회 제출"| S["채용 사이트"]
  W1 --- P["페이스<br/>사이트별 간격·하루 상한·차단 시 정지"]
  P --- S
  W1 -->|"handOff: 비밀번호·인증번호·본인인증"| U
```

- **규칙 파일**: 모든 세션이 지키는 선(하지 않는 일, 밖으로 나가는 행동의 절차, 속도 제한)을 한 파일에 둔다. 사고가 나면 여기에 한 줄을 더한다. 발췌: [`rules/RULES.example.md`](rules/RULES.example.md), [`rules/HEARTBEAT.example.md`](rules/HEARTBEAT.example.md).
- **하트비트**: 리더 세션이 Claude Code의 세션 안 예약 작업으로 주기적으로 깨어나, 작업자의 마지막 턴 로그와 git diff를 직접 읽고 "확인했다"는 주장을 다시 돌려 본 뒤 다음 지시를 보낸다.
- **사실 원장**: 지원서에 쓸 수 있는 문장의 목록. 원장에 없는 숫자·도구·경험은 코드가 막는다([job-apply-agent](https://github.com/nopgae/job-apply-agent)).
- **REVIEW READY → APPROVED**: 제출·메일·가입은 작업자가 직전까지 준비하고 멈춘다. 리더가 원장과 대조해 승인한 건만 한 번 낸다.
- **페이스**: 모든 요청이 한 모듈을 거친다. 사이트마다 한 번에 하나, 무작위 간격, 하루 상한, 429·403·보안문자를 보면 그 사이트를 멈추고 재시도하지 않는다.
- **handOff**: 비밀번호·인증번호·본인인증은 사람만 한다. 작업자는 그 직전까지 채우고 브라우저 탭을 사용자에게 넘긴다. 번호를 묻지도, 받아 대신 넣지도 않는다.

## 사후 분석

| # | 상황 | 고친 것 |
|---|---|---|
| [01](postmortems/01-reposted-duplicate.md) | 공고 번호만 바뀐 재게시 공고를 새 공고로 보고 승인까지 감 — 감사가 제출 전에 잡음 | 후보를 올리기 전 지원 기록을 회사 이름으로 대조 |
| [02](postmortems/02-daily-limit.md) | 아침 검색이 하루 요청 상한을 다 써서 그날 승인된 제출 3건을 못 냄 | 제출이 있는 날은 제출 먼저, 검색은 뒤 |
| [03](postmortems/03-autosuggest.md) | 작업자 입력창의 자동 제안 문구를 사용자 메모로 읽어 틀린 전제가 보고에 들어감 | 보내기 전 터미널을 ANSI로 읽어 흐린 글씨(자동 제안)인지 확인 |
| [04](postmortems/04-idle-session.md) | 브라우저 자동화 세션이 30분 유휴로 끊기며 사용자에게 넘긴 탭이 함께 닫힘 | 대기 중 10분마다 가벼운 유지 동작, 다시 켤 때 옛 명령이 재실행되지 않게 |
| [05](postmortems/05-stale-deploy.md) | 큐에 늦게 남은 옛 실행이 새 배포를 옛 빌드로 덮음, continue-on-error로 실패 단계가 success로 보여 잘못된 보고가 사용자까지 감 | 배포 직전 main 끝과 같은 커밋인지 확인, 실패 원인 코드를 로그에 남김 |

## How I work with frontier models

공식 문서로 이름·동작을 확인했고, 이 작업에서 실제로 쓴 것만 적었다.

| 기능 (공식 문서) | 어디에 | 결과 | 증거 |
|---|---|---|---|
| [Print 모드 `claude -p` + `--output-format json` + `--json-schema`](https://code.claude.com/docs/en/headless) | 공고 요건과 사실 원장 대조 | 모델 답을 JSON Schema로 받고, "충족"의 근거 인용이 원장에 없으면 코드가 missing으로 내림. 가짜 `claude`로 끝까지 테스트 | [match.py](https://github.com/nopgae/job-apply-agent/blob/main/match.py), [eval/test_match.py](https://github.com/nopgae/job-apply-agent/blob/main/eval/test_match.py), 커밋 [8bab4dc](https://github.com/nopgae/job-apply-agent/commit/8bab4dc) |
| [Agent Skills (`SKILL.md`)](https://code.claude.com/docs/en/skills) | 매장 주차 정보 검색 | 데이터와 검색 스크립트를 스킬 하나에 묶어 네트워크 없이 답함 | [SKILL.md](https://github.com/nopgae/starbucks-parking-finder/blob/main/skills/starbucks-parking/SKILL.md), 커밋 [70fbcb1](https://github.com/nopgae/starbucks-parking-finder/commit/70fbcb1) |
| [MCP — 로컬 stdio 서버 (`claude mcp add`)](https://code.claude.com/docs/en/mcp) | 같은 검색을 도구로 노출 | 검색 스크립트를 `find_parking` 도구로 감싼 MCP 서버를 Claude Code에 연결 | [mcp/server.py](https://github.com/nopgae/starbucks-parking-finder/blob/main/mcp/server.py), [mcp/smoke_test.py](https://github.com/nopgae/starbucks-parking-finder/blob/main/mcp/smoke_test.py), 커밋 [ed6a662](https://github.com/nopgae/starbucks-parking-finder/commit/ed6a662) |
| [세션 안 예약 작업 (CronCreate)](https://code.claude.com/docs/en/scheduled-tasks) | 리더 하트비트 | 리더가 주기적으로 작업자 로그·diff를 읽고 검증 주장을 다시 돌려 봄 | [rules/HEARTBEAT.example.md](rules/HEARTBEAT.example.md) |
| [CLAUDE.md · auto memory](https://code.claude.com/docs/en/memory) | 세션을 넘는 규칙과 정정 | 사고에서 나온 규칙(지원 기록 대조, 인증번호는 사람만 등)을 메모리 노트로 남겨 다음 세션도 지킴 | 각 사후 분석의 '고친 것' |
| 코드 검증 + CI | 사실 검사기 평가 | 라벨 붙인 문장 42개로 재현율 0.52 → 0.72(오탐률은 0 → 0.08), 기준 미달이면 GitHub Actions 실패 | [eval/RESULTS.md](https://github.com/nopgae/job-apply-agent/blob/main/eval/RESULTS.md), [check.yml](https://github.com/nopgae/job-apply-agent/blob/main/.github/workflows/check.yml) |
| [MCP — 공식 TypeScript SDK, stdio 서버](https://code.claude.com/docs/en/mcp) | 공매 데이터(약 7.9만 건)를 에이전트 도구로 | `claude -p`로 실제 실행한 기록 3개를 웹에서 재생, 정답이 데이터로 정해지는 질문 10개로 도구 선택·숫자 옮기기 평가 10/10 — 평가 중 에이전트가 원본 데이터 오류를 찾음 | [docs/MCP.md](https://github.com/nopgae/used-car-compare/blob/main/docs/MCP.md), [docs/EVAL.md](https://github.com/nopgae/used-car-compare/blob/main/docs/EVAL.md), [/agent](https://nopgae.github.io/used-car-compare/agent/) |
| 검색 + 인용 검증 (BM25, MCP 도구 `search_docs`·`verify_quote`) | 프로젝트 문서에서 근거 찾기 | 인용이 원문 부분 문자열인지 코드로 확인, 검색 평가 22문항 hit@3 14 → 17/22(띄어쓰기로 자르기 → 한글 조사 떼기) | [docs/SEARCH-EVAL.md](https://github.com/nopgae/used-car-compare/blob/main/docs/SEARCH-EVAL.md) |
| [플러그인 마켓플레이스 (`.claude-plugin/marketplace.json`)](https://code.claude.com/docs/en/plugin-marketplaces) | 직접 만든 스킬·MCP 서버를 남이 설치하게 | `claude plugin validate --strict` 통과, GitHub에서 추가 → 설치 → MCP 서버 2개·도구 8개 연결 확인(2026-12-22) | [claude-plugins](https://github.com/nopgae/claude-plugins) |

## 돌려 볼 조각

중복 구현하지 않고 원래 저장소를 가리킨다.

- [`claims.py`](https://github.com/nopgae/job-apply-agent/blob/main/claims.py) — 초안의 숫자·영문 도구 이름·금지 표현이 원장에 없으면 종료 코드 1. `python3 eval/run_eval.py`로 평가 표.
- [`match.py`](https://github.com/nopgae/job-apply-agent/blob/main/match.py) — 모델의 "충족" 판단을 원장 인용으로 다시 검증. `python3 eval/test_match.py`는 모델 호출 없이 끝까지 돈다.

## 한계

- 사람 승인 단계가 마지막 안전장치다. 리더도 틀린다(01은 리더가 승인한 것을 감사가 잡았다).
- 사람만 할 수 있는 단계(인증·비밀번호)는 사람이 없으면 멈춘다. 그 사이 마감이 지나간 건도 있었다.
- 규칙 대부분은 코드가 아니라 문서와 절차로 지킨다. 코드로 옮긴 것은 페이스·사실 검사·인용 검증이다.
