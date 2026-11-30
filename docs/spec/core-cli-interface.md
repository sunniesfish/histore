# project-history — 스크립트 인터페이스

기존 명령 규약이다. 구현·상세화 상태는 [전체 계획](../plan/README.md), 누락·모순은 [설계 결정 관리](../plan/decisions.md)를 참고한다. 기존 확정안은 유지하고 명확한 세부 계약은 사용자 위임 범위에서 결정한다.

`packages/core`가 제공하는 실행 파일. 사용자용 CLI가 아니라 **스킬과 훅이 호출하는 내부 도구**다. 사람이 배우는 대상이 아니므로 일관성과 기계 가독성을 최우선으로 한다.

실행: `npx project-history <command> [subcommand] [flags]`
(실행 이름 `history`는 bash 내장 명령과 충돌하므로 사용하지 않음)

---

## 1. 공통 규약

**출력**
- 데이터를 반환하는 명령은 stdout에 **JSON 한 객체**. 사람이 읽는 마크다운을 반환하는 명령(`show`, `template`, `draft show`)만 예외이며 `--json`으로 구조화 출력 가능.
- `local show`는 JSON 기본 출력 규약을 따른다. 대상 정보와 내용을 한 객체로 반환하며 초안의 Markdown 본문도 JSON 문자열로 담는다(Q08l).
- 진단·로그는 stderr. stdout은 절대 오염하지 않는다.
- 훅 진입점(`hook *`)은 Claude Code와 Codex의 입력을 호스트별 adapter에서 공통 내부 이벤트로 정규화한다. 명령 계열은 공유하되 stdin·matcher·출력·종료 의미가 같다고 가정하지 않고 호스트별 응답으로 변환한다(아래 6절).

**종료 코드**
- `0` 성공
- `1` 오류 — stderr에 `{"error": "...", "hint": "..."}`
- `2` 검증 실패 / 게이트 차단 — stdout에 `{"errors": [{"field","message"}]}`. 훅에서 exit 2는 "차단"의 의미와 일치한다.

**절대 하지 않는 것**
- 대화형 프롬프트. 질문은 전부 에이전트가 사람에게 한다.
- 토큰·자격증명 입력. GitHub 접근은 `gh` CLI, git 접근은 사용자의 git 설정.
- 코드 저장소에 쓰기 (`init config`의 `.history.yml` 작성 제외).
- 트랜스크립트 원문 노출. 번들에는 발화 텍스트만 추출한다.

**설정 해석**
- `.history.yml`을 cwd에서 상위로 탐색한다. 없으면 도움말·버전, `init check/create/config`, `doctor`, `local list/show/discard`만 허용한다. 이 로컬 상태 명령은 현재 Git 저장소·origin·GitHub 인증도 요구하지 않는다(Q06g·Q08j). 다른 명령은 exit 1 + hint `run init`이다(Q06c).
- 설정이 있으면 `local list/show/discard`를 제외한 설정 사용 명령에서 필수 `history_repo`·`language`, 허용 키, 타입과 enum을 검증한다(Q08r). `local reconnect`는 이 예외에 포함하지 않는다(Q08t). 미지 키와 제거된 `review`를 포함한 스키마 오류는 exit 2다(Q06a/b/d).
- `language`는 `Intl.getCanonicalLocales`가 수락하는 BCP 47 태그이며 기본값·자동 감지가 없다. `watch`는 저장소 루트 기준 `/` glob 배열이고 생략 시 저장소 전체다. 세부 문법은 제품 설계 9절을 따른다(Q06d/e).
- 데이터 루트: `$PROJECT_HISTORY_HOME` 또는 운영체제별 사용자 데이터 디렉터리: macOS `~/Library/Application Support/project-history`, Linux·WSL2 `$XDG_DATA_HOME/project-history`(미설정 시 `~/.local/share/project-history`), Windows `%LOCALAPPDATA%\project-history` (Q08a).
- 현재 코드 저장소: `git remote get-url origin`에서 `<org>/<repo>`.
- 로컬 초안·skip의 저장소 키는 `git rev-parse --git-common-dir`의 정규화된 실제 절대 경로를 UTF-8로 인코딩한 SHA-256 해시다. 브랜치 키는 전체 브랜치 ref의 UTF-8 SHA-256 해시다. 같은 저장소의 worktree는 상태를 공유하고 별도 clone은 분리한다(Q08b).
- 저장 파일·메타데이터·native 경로 정규화의 상세 계약은 [로컬 상태 저장·경로 계약](local-state-storage.md)의 Q08v/w를 따른다. 초안의 Markdown은 로컬 JSON의 `content`에 저장하며 원격 엔트리 형식은 유지한다.
- 초안·skip의 메타데이터에 원래 전체 브랜치 ref를 함께 보존해 브랜치 삭제·이름 변경 후에도 로컬 상태 목록에 표시한다(Q08i).
- 초안·skip 최초 저장 시 이전 경로를 나중에 지정할 수 있도록 Git 공용 디렉터리의 정규화된 실제 경로를 로컬 메타데이터에 기록한다. 저장소를 옮긴 뒤에는 사용자 명시 요청에 한해 이전 키의 상태를 새 키로 복사하고 원본을 보존한다. 대상 상태가 있으면 덮어쓰지 않는다(Q08c). 재연결 명령·결과 형식은 7절의 Q08t/u를 따른다.
- 브랜치 이름이 바뀌면 새 브랜치 키에서 빈 상태로 시작한다. 사용자가 이전 브랜치명을 명시한 경우에만 같은 로컬 저장소의 초안·skip을 새 브랜치 키로 복사한다. 원본은 보존하고 대상 상태가 있으면 덮어쓰지 않는다(Q08d).
- detached HEAD에서는 현재 브랜치 ref가 없으므로 브랜치 키를 만들지 않는다. 현재 체크아웃의 초안·skip 등 브랜치 상태 쓰기와 훅의 해당 자동 쓰기는 실행하지 않고 브랜치 전환을 안내한다. 조회 및 명시적 브랜치·PR 대상의 `bundle`은 허용하며 HEAD SHA를 임시 키로 사용하지 않는다(Q08e). 명령별 오류·훅 출력은 후속 확정한다.
- 브랜치 삭제·이름 변경·저장소 이동·기간 경과·stale skip만으로 로컬 초안·skip을 삭제하지 않는다. 사용자가 대상과 내용을 확인한 뒤 명시적으로 정리한다(Q08g). 원격 저장 성공 후 연결 초안·번들 삭제는 Q09e를 따른다. 정리 명령·성공 응답·미리보기는 7절과 Q06f를 따른다.
- 같은 브랜치에서 초안과 skip은 공존하지 않는다. skip이 있으면 stale 상태라도 `skip --clear` 전의 `draft write`를 거부하고, 초안이 하나라도 있으면 모두 처리하기 전의 skip 표시를 거부한다. 충돌 시 기존 상태를 자동 삭제하지 않는다(Q08h).
- 로컬 상태 정리는 `local list/show/discard`로 현재 브랜치 밖의 저장소·브랜치까지 목록화하고 초안 본문 또는 skip 이유·스냅샷을 조회한 뒤, 로컬 저장소·브랜치 키와 단일 초안 ID 또는 skip을 지정해 삭제한다(Q08i/j). 설정 없이 접근할 수 있으며(Q06g), 성공 응답 구조는 7절의 Q08m 계약을 따른다. 나머지 오류 세부는 후속 확정한다.

**동시성**
- 캐시 clone에 쓰는 명령(`flush`, `ask-comment`, `sync`)은 저장소별 파일 락을 잡는다.
- push 실패(non-fast-forward)는 `pull --rebase` 후 1회 재시도. 그래도 실패하면 exit 1, 로컬 커밋은 유지.

**공통 플래그**
`--cwd <dir>` · `--json` · `--verbose` · `--dry-run` (쓰기 명령)

`--dry-run`은 `bundle`, `draft write/discard`, `skip`, `flush`, `entry set-status`, `ask-comment`, `sync`, `init create/config`, `index rebuild`, `local discard`, `local reconnect repo/branch`에만 허용한다. 설정·기존 파일과 캐시·Git·GitHub의 읽기 전용 조회는 수행할 수 있지만 디렉터리, 캐시, 인덱스, 번들, 초안, 설정, 로그, 락, 임시 파일을 만들거나 수정하지 않는다. Git 조회의 선택적 인덱스 갱신도 비활성화한다. `clone/fetch/pull/rebase/commit/branch/checkout/push`, 저장소·PR·댓글 생성과 다른 원격 변경도 실행하지 않는다. 성공 결과는 `dry_run`, `command`, `would_change[{scope,action,target}]`, `unverified[]`로 구성하며 만들지 않은 commit id·URL을 반환하지 않는다. 읽기 전용 명령과 `hook *`에 이 플래그를 주면 exit 2다(Q06f).

---

## 2. 브랜치·초안 명령

### `status --branch <b> | --pr <N>`
현재 상태를 한 번에. 스킬 `record`의 첫 호출.
```json
{
  "repo": "org/api",
  "branch": "feat/jwt",
  "drafts": [{"id": "2026-09-auth-session-to-jwt", "path": "...", "updated_at": "..."}],
  "skip": null,
  "pr": {"number": 123, "url": "...", "state": "open", "merged_at": null,
         "author": "alice", "is_current_user": true},
  "entries": ["..."],
  "last_sync": "2026-09-14T09:00:00Z"
}
```
`entries`는 이 브랜치/PR에 refs로 연결된 기존 엔트리 id. `pr`은 `gh pr view`로 조회, 없으면 `null`.

### `bundle <branch|#N> [--no-transcript] [--max-diff-lines 400]`
소스 번들 생성. 파일로 쓰고 경로와 요약을 반환한다.
```json
{
  "path": "<data-root>/bundles/org__api/feat__jwt.md",
  "sections": {
    "draft": true,
    "transcript": {"sessions": 2, "chars": 8400},
    "issues": [{"number": 88, "title": "...", "repo": "org/api", "url": "https://github.com/org/api/issues/88", "discovered_via": ["pr_body"]}],
    "pr_body": true,
    "reviews": 5,
    "diff_files": 14
  },
  "truncated": ["diff"],
  "warnings": [{"code": "transcript_redacted", "count": 2}],
  "partial": false,
  "unavailable": []
}
```
번들 파일은 마크다운, h2 섹션 고정: `## draft` `## transcript` `## issues` `## pr_body` `## reviews` `## diff_summary` `## diff`. 기본 실행에서는 `sessions.jsonl`에서 같은 로컬 저장소·브랜치에 연결된 여러 세션의 user/assistant 텍스트 발화만 추출한다(Q09a). 도구 호출·출력은 제외하며 `--no-transcript`면 발화 추출을 생략한다. 추출한 발화에서 알려진 비밀값 형식은 번들 작성 전에 `[REDACTED]`로 전체 값을 가리고, 결과의 `warnings`에 `transcript_redacted` 코드와 가림 건수를 담는다. 가림이 없으면 `warnings: []`다. 원문·일부 문자를 경고·로그에 넣지 않으며 모든 민감정보의 탐지를 보장하지 않는다(Q09b). 번들은 로컬에 두고 원격 엔트리에는 대화 전체나 트랜스크립트 경로를 저장하지 않는다. 탐지 형식 목록은 후속 결정이다.

Q09f: 번들 생성 시점 기준 최근 30일의 발화를 최대 10만 자까지 수집한다. 한도를 넘으면 최신 발화를 우선한다. 기간·크기 제한으로 빠진 내용이 있으면 번들 본문에 잘림을 알리고 결과의 `truncated`에 `transcript`를 포함한다. 의도적인 제한은 `partial` 또는 `unavailable`로 표시하지 않는다. 발화 경계·문자 수 계산은 후속 구현 계약에서 정한다.

Q09g/j: `issues`에는 PR의 GitHub 연결 정보와 PR 본문의 명시적 이슈 참조로 확인된 실제 Issue만 중복 없이 담는다. PR이 없거나 명시적 참조가 없으면 브랜치 이름으로 이슈를 추정하지 않는다. 참조 구문·코드 예제 제외·타 저장소·실제 객체 유형 확인과 `repo`·`url`·`discovered_via`는 [GitHub 소스 수집 계약](github-source-collection.md)을 따른다. 분량·이슈 댓글은 Q09l/m 답변 대기다.

Q09h/i/k: `reviews`와 번들의 `## reviews`에는 해결 여부와 관계없는 PR 리뷰 스레드 댓글, 제출한 리뷰 요약, PR 일반 댓글을 반영한다. `sections.reviews`는 ID 중복 제거 후 각 댓글·제출 리뷰 항목의 합계이며 스레드 헤더는 더하지 않는다. 소스별·중첩 페이지네이션, 유형·원본 URL·시각·스레드 상태, 정렬과 실패 범위의 추가 `unavailable.component/target`은 위 상세 규약을 따른다. 분량 한도는 Q09l 답변 대기다.

Q09c: 일부 수집원이 실패하면 확보한 자료로 번들을 반환(exit 0)하고 `partial: true`, `unavailable: [{"source":"transcript","reason":"read_failed"}]`처럼 실패 소스와 사유 코드를 표시한다. 원래 자료가 없거나 `--no-transcript`로 생략한 소스는 실패로 표시하지 않는다. 시도한 수집원이 모두 실패해 사용 가능한 자료가 없으면 exit 1이다. 부분 번들에서 작성한 엔트리도 Q07a의 결정 내용·출처 최소 요건을 통과해야 원격 저장할 수 있다.

Q09d: 로컬 브랜치의 diff는 PR 대상 브랜치(없으면 원격 기본 브랜치)와의 merge-base부터 현재 작업 트리까지다. 커밋된 변경과 staged·unstaged 수정·삭제, ignore되지 않은 미추적 파일을 포함한다. 연결된 로컬 작업 트리가 없는 PR은 base/head diff만 사용한다. 기준을 찾지 못하면 Q09c에 따라 diff를 수집 실패로 표시한다. skip의 변경 스냅샷은 같은 범위에서 `watch` 대상만 사용하고 stage 이동·커밋만으로 최종 내용이 같을 때는 유지한다(Q06e·Q08f). 명시적 번들은 전체 변경을 수집한다.

Q09e: 기록 절차에 연결된 번들은 원격 저장 성공이 확인되면 삭제하고, 실패·중단 또는 로컬 초안 작성만 끝난 경우에는 보존한다. 독립 실행한 `bundle` 결과와 원본 트랜스크립트는 이 자동 삭제의 대상이 아니다. 독립 번들의 장기 정리 정책은 후속으로 정한다.

### `template`
빈 엔트리 마크다운을 stdout에. 자동 채움 필드(`paths`, `deciders`)는 포함하지 않는다.

### `draft write (--branch <b> | --pr <N>) --file <path> [--update-existing <id>]`
초안 저장. 입력 검증(`paths`·`deciders` 생략 허용) → 입력에 없는 필드만 `paths`(diff에서), `deciders`(PR author, PR 없으면 현재 gh 인증 사용자)로 채움 → 최종 스키마 검증 순으로 처리한다. `filled`에는 실제로 채운 필드만 담는다(Q07o). 같은 작업 대상의 같은 `id` local draft만 자동 갱신한다. 다른 작업 대상·원격 기록과 충돌한 새 기록은 `-2`, `-3` 순의 첫 빈 suffix를 사용한다. 원격 기존 기록 수정은 `--update-existing <id>`가 필요하고 입력 id와 같아야 한다(Q07h). 동시 충돌의 재검사는 Q10에서 확정한다.
대상 브랜치에 skip이 있으면 stale 여부와 관계없이 초안을 쓰지 않고 `skip --clear`를 안내한다(Q08h).
```json
{"id": "...", "path": "...", "filled": {"paths": ["src/auth/**"], "deciders": ["alice"]},
 "warnings": []}
```
검증 실패 → exit 2. 검사 대상은 frontmatter 필드·자료형·허용값(Q07l), `refs.type ∈ {pr, issue, link}`·`refs.role ∈ {implements, discusses}`·URL 형식·중복(Q07m), 본문 h2 섹션 순서·Decision 비어 있지 않음·`refs: []`일 때 Context 비어 있지 않음·빈 Alternatives/Consequences와 `missing`의 정합성(Q07n)이다. 본문 길이는 검사하지 않는다. 원격 기록의 월 변경 `date` 수정도 exit 2다(Q07k). Q07i에 따라 미지·중복 key와 YAML anchor·alias·merge key·custom tag도 exit 2다. Q01(B)에 따라 근거가 부족한 기록도 로컬 및 원격 저장할 수 있으므로, 기존의 모든 섹션 비어 있지 않음·Alternatives 항목 1개 이상을 일률적 저장 조건으로 적용하지 않는다. Q07a: 최소 내용은 결정 내용과 출처이며 이유·대안·결과는 부족함을 표시하고 보완할 수 있다. 선택 이유 부재만으로 저장을 거부하지 않는다. Q07b에 따라 부족한 항목은 메타데이터 목록과 본문 설명으로 표시한다. Q07c: missing은 필수 배열이며 허용값은 rationale/alternatives/consequences다. 부족한 항목만 포함하며 모두 채웠으면 []로 둔다. 필드 누락을 []로 대체하지 않는다. Q07d: URL 없는 대화 출처는 Context의 발언자·날짜·근거 요약으로 표현하며 refs: []를 허용한다. 대화 전체·로컬 트랜스크립트 경로는 저장하지 않는다. refs가 비었다는 이유만으로 출처 없음으로 판정하지 않는다. Q07e: id는 `YYYY-MM-<ascii-kebab-slug>`이고 새 ID 충돌은 `-2`, `-3` 순 suffix를 사용한다. Q07f: date는 실제 `YYYY-MM-DD`이고 id prefix와 연·월이 일치해야 한다. 백필 날짜를 모르면 기록일과 Context의 미확인 표시를 사용한다. Q07j: date는 UTC 날짜이며 출력에서 UTC 기준임을 명시한다. Q07g: suffix를 제외한 slug는 1–72자이며 초과 입력을 자동 절단하지 않는다. Q07h: 같은 작업 대상의 local draft만 자동 갱신하고 다른 대상·원격 기록은 암묵적으로 덮어쓰지 않는다. Q14a: verified_by는 결정자의 명시적인 기록 확인으로만 채우며 PR 머지·질문 답변만으로 자동 채우지 않는다. Q14b: 결정·이유·대안·결과의 의미가 바뀌면 기존 확인을 해제하고 재확인한다. PR URL·상태·서식만 바뀌면 유지한다. Q14c: 실제 확인한 결정자 목록을 저장하며 전원 확인을 요구하지 않는다. 확인 목록 원소는 중복 없는 GitHub login이다(Q07l). 의미 변경 판정·확인 증거 표현은 후속 확정한다.

### `draft show --branch <b> [--id <id>]` → 마크다운
### `draft discard --branch <b> [--id <id>]` → `{"discarded": ["..."]}`

### `skip --branch <b> [--reason "..."] | --clear`
"결정 없음" 마커. 표시 당시 작업의 실질 변경 스냅샷 식별값을 함께 저장한다. 현재 변경이 다르면 마커를 stale로 보고 게이트 통과 조건으로 사용하지 않는다. 다시 skip하면 현재 스냅샷으로 갱신한다(Q08f). `{"skipped": true, "branch": "...", "reason": "..."}`
초안이 하나라도 있으면 skip 표시는 거부하고 초안의 저장·삭제를 안내한다. `--clear`는 초안을 변경하지 않는다(Q08h).

---

## 3. 저장소 쓰기 명령

### `flush --branch <b> | --pr <N> [--status proposed|accepted|rejected] [--id <id>]`
초안을 히스토리 저장소에 반영. 기본 status는 연결된 구현 PR 전체의 상태를 기준으로 판단한다. 하나 이상의 type: pr/role: implements가 모두 merged면 accepted(Q12b), 일부만 merged이고 나머지가 open이면 proposed다. discusses는 판정에서 제외한다. 구현 PR이 없으면 기본 proposed이며 코드 없는 결정의 명시적 accepted 저장은 별도다. Q12c: 구현 PR이 모두 머지 없이 closed면 rejected, 일부 closed와 open 또는 merged가 혼재하면 proposed로 두고 연결 정리를 안내한다. 명시적 --status와 자동 판정 충돌은 후속 확정한다.

동작: 검증 → 캐시 `pull --rebase` → `entries/YYYY/MM/<id>.md` 작성 → 저장하는 새 결정이 accepted일 때만 `supersedes` 대상 엔트리 `status: superseded`로 갱신(Q12a, proposed 저장은 기존 상태 유지) → 커밋(`history: add <id>` / `history: accept <id>`) → `write: direct`면 push, `write: pr`이면 `entry/<id>` 브랜치 push + `gh pr create` → 원격 저장 성공 확인 → 로컬 초안과 해당 기록에 연결된 번들 삭제(Q09e) → 인덱스 재빌드. 실패·중단 시 연결된 번들을 보존한다. PR 모드의 정확한 성공 경계와 부분 성공 복구는 Q10·Q11에서 정한다.
```json
{"flushed": [{"id": "...", "status": "proposed", "path": "entries/2026/09/....md",
              "url": "https://github.com/org/api-history/blob/main/...", "commit": "abc123"}],
 "mode": "direct"}
```

### `entry set-status <id> <status>`
상태 전이 단독 실행. `sync`가 내부적으로 쓰고, 수동 정리에도 쓴다. 커밋 메시지 `history: <status> <id>`. accepted 진입 시에만 supersedes 대상을 superseded로 갱신한다(Q12a). 허용 전이표·명시적 상태 지정과 자동 판정의 우선순위는 후속 확정한다.

### `ask-comment <#N> --entry <id> --file <questions.md>`
v1은 질문 내용·대상에 대한 사용자 승인 후에만 호출한다. auto_save는 댓글 게시 승인을 대체하지 않는다. 프로젝트 PR에 코멘트 1개 게시(`gh api`). 본문 = 질문 + `@author` + 숨은 마커 `<!-- history:q <id> -->`. 엔트리 refs에 코멘트 URL을 `discusses`로 추가하고 커밋·push.
```json
{"comment_url": "...", "entry": "...", "mentioned": "alice"}
```
동일 엔트리에 이미 마커 코멘트가 있으면 exit 1 (PR당 1개 원칙).

---

## 4. 조회 명령

### `search "<query>" [--repo <name>] [--k 10] [--min-score <f>]`
BM25 검색. 색인: title(가중 3), Context, Decision, Alternatives. 토크나이저: 한국어 바이그램 + 영어 단어 소문자. `--repo`가 주어지거나 cwd에서 추론되면 해당 저장소 `paths`를 가진 엔트리에 가산점.
```json
{"candidates": [
   {"id": "...", "title": "...", "status": "accepted", "date": "2026-03-02",
    "decision_first_line": "...", "score": 12.4, "paths": ["web:src/pricing/**"],
    "missing": ["alternatives"]}
 ],
 "no_strong_match": false}
```
Q13a: 불완전한 기록도 기본 검색에 포함한다. 각 후보에 missing 배열을 반환해 에이전트가 부족한 내용을 구분하도록 한다. 에이전트는 확인된 내용만 답하고 부족한 이유를 만들어 채우지 않는다. `nearest` 후보에도 같은 missing 정보를 포함한다. 점수 가중·별도 필터 정책은 후속 결정 대상이다.

최고 점수가 `min-score` 미만이면 `{"no_strong_match": true, "nearest": [...최대 3개]}`.

### `show <id> [--chain] [--json]`
엔트리 마크다운 출력. 마지막에 `---` 뒤 트레일러: `superseded_by: <id>` (있을 때). `--chain`이면 supersedes 양방향 체인의 id·title·date 목록을 트레일러에 추가. `--json`이면 `{frontmatter, body, superseded_by, chain}`.

### `related <file...> [--repo <name>]`
현재 작업 파일에 해당하는 결정. `by_path` 인덱스만 조회, 검색 없음.
```json
{"entries": [{"id": "...", "title": "...", "status": "accepted", "matched": "src/auth/**"}]}
```

---

## 5. 동기화·초기화

### `sync [--no-fetch] [--timeout <sec>]`
캐시 fetch → frontmatter 인덱스 + 검색 인덱스 재빌드 → proposed 및 재개방 감지가 필요한 rejected 엔트리에 연결된 구현 PR 전체의 상태 조회 후 전이(`entry set-status` + push). 하나 이상의 구현 PR이 모두 머지됐을 때만 자동 accepted로 전이하며 discusses는 제외한다(Q12b). accepted 전이에 따른 이전 결정의 superseded 갱신을 함께 수행한다(Q12a). Q12c에 따라 모두 미머지 닫힘이면 rejected, 일부 닫힘이면 proposed 유지·연결 정리 안내를 수행한다. Q12d에 따라 rejected 기록의 구현 PR이 재개방되면 proposed로 복귀한다. 이 재개방 규칙으로 superseded/reverted/accepted를 자동 복구하지 않는다. 감지 대상은 해당 기록의 연결 PR이며 전체 과거 PR 검색이 아니다.
```json
{"fetched": true, "entries": 312,
 "transitions": [{"id": "...", "from": "proposed", "to": "accepted"}],
 "index_built_at": "..."}
```

### `init check`
```json
{"gh": {"installed": true, "authenticated": true, "user": "alice"},
 "repo": "org/api", "config_exists": false}
```
### `init create --repo <org/name> [--private] [--existing]`
새 저장소 생성(`gh repo create`) 후 골격 push, 또는 `--existing`이면 write 권한 확인. 어느 쪽이든 `history.yml`의 `repos`에 현재 코드 저장소 추가.
`{"repo": "org/api-history", "created": true, "url": "..."}`
### `init config --repo <org/name> --language <tag>`
`.history.yml` 작성. `history_repo`와 canonical BCP 47 `language`를 기록하고 기본값은 `gate: block`, `write: direct`, `auto_save: true`, `ask: manual`, `agent_hook: false`다. `review`는 쓰지 않으며 입력 설정에 있으면 검증 실패다. v1은 `ask: auto`를 지원하지 않는다. `--language`가 없거나 유효하지 않으면 파일을 쓰지 않고 exit 2다(Q06d).

### `config get [key]` → 해석된 설정 JSON

전체 조회는 `config`와 각 값의 `sources`(`file` 또는 `default`)를 반환한다. 단일 key 조회와 미존재 key의 오류 형식은 후속 확정한다.

---

## 6. 훅 진입점

`hooks/hooks.json`이 호출하는 명령. stdin으로 각 호스트의 훅 JSON을 읽고 host 식별과 이벤트별 adapter를 거쳐 해당 훅 규약으로 응답한다. 공통 비즈니스 로직과 호스트 adapter를 분리하며 스킬은 이 명령들을 직접 부르지 않는다.

### `hook session-start`
1. `sessions.jsonl`에 `{session_id, repo, branch, local_repo_key, branch_key, transcript_path, started_at}` 추가. 로컬 키 2개로 Q09a의 같은 저장소·브랜치 세션을 구분한다.
2. `sync --timeout 8` (실패해도 계속)
3. 현재 브랜치 PR과 초안 확인. 연결 PR이 open/merged이고 auto_save: true면 최소 저장 요건 검증 후 전송한다. auto_save: false면 제안만 한다. 연결 PR이 없으면 초안을 유지한다.
4. 현재 PR의 기록 누락은 안내만 하고 본문·리뷰 번들은 기록 절차에서 수집한다. 대기 질문의 새 답글은 갱신을 제안한다. 전체 과거·최근 PR 누락 검사는 명시적 요청 또는 별도로 켠 검사에서만 수행한다.
5. 결과가 있으면 stdout에 **최대 5줄** plain text (아래는 자동 전송하지 않은 경우의 안내 예):
   ```
   [history] 2 drafts on feat/jwt not flushed; PR #123 is open → /history record
   [history] Current PR #123 has no decision entry → /history record #123
   [history] @bob answered your question on PR #118 → /history record #118
   ```
   결과 없으면 출력 없음. 매 세션 실행되므로 8초 넘기지 않는다.

### `hook user-prompt`
UserPromptSubmit. 마지막 넛지 이후 실질 diff 발생(`git diff --stat` 변화) + 현재 브랜치 초안 없음 + 세션 내 N턴 경과 → `{"hookSpecificOutput": {"hookEventName": "UserPromptSubmit", "additionalContext": "[history] Recent turns changed 6 files on feat/jwt and no decision draft exists. If a design decision was made, record it."}}`. 그 외 출력 없음. 차단 안 함. (Stop은 Codex에서 additionalContext 대상이 아니라 사용하지 않음)

### `hook pre-tool`
`tool_name == "Bash"`이고 `tool_input.command`가 `gh pr create` 또는 원격 `git push`(`--dry-run` 제외)에 매치될 때만 동작. 아니면 즉시 exit 0.
- 초안 있음 + auto_save: true → 최소 저장 요건 검증 → `flush --status proposed` → 성공 시 exit 0
- 최소 저장 요건을 통과한 초안 있음 + auto_save: false → 전송 제안 후 gate 값과 관계없이 exit 0으로 코드 도구 실행 허용(Q15b). 구체 안내 출력 형식은 후속 확정
- 네트워크·원격 권한 오류로 자동 전송 실패 → 초안 보존·실패 안내 후 gate 값과 관계없이 exit 0으로 코드 도구 실행 허용. 다음 자동 저장 시점에 재전송(Q15a). flush 자체의 실패를 성공으로 바꾸지 않으며 허용은 게이트의 판단이다.
- 검증 실패·기타 오류의 상세 게이트 동작은 Q15에서 확정
- 현재 실질 변경 스냅샷과 일치하는 skip 마커 → exit 0(Q08f)
- stale skip 마커 → 유효한 skip이 없는 것으로 취급하고 기록 또는 skip 재표시를 안내(Q08f)
- 둘 다 없음 → `bundle` 생성 → `gate: block`이면 exit 2 + stderr:
  ```
  [history] No decision draft for branch feat/jwt. Run /history record before creating the PR.
  Sources collected: <data-root>/bundles/org__api/feat__jwt.md
  If this branch contains no design decision, run /history skip.
  ```
  `gate: warn`이면 exit 0 + 같은 내용을 `additionalContext`로.

### `hook post-tool`
`gh pr create` 성공 시 `tool_response`에서 PR URL 파싱 → 방금 flush된 엔트리 refs에 `{type: pr, role: implements}` 추가 → 커밋·push → `additionalContext`로 PR 본문에 넣을 Context/Decision 요약 제안. 실패는 무시(exit 0, stderr 로그).

---

## 7. 내부·유지보수 명령 (스킬 비노출)

- `local list` — 저장된 로컬 초안·skip을 원래 저장소 경로·키, 브랜치 ref·키, 초안 ID 또는 skip으로 목록화해 `{ "items": [...], "warnings": [...] }`를 반환한다(Q08m/o). 일부 파일이 손상되면 정상 항목과 경고를 반환한다. 전체 목록 실패는 Q08p를 따른다.
- `local show --repo-key <hash> --branch-key <hash> (--id <id> | --skip)` — 선택한 대상의 식별 정보와 초안 본문 또는 skip 이유·스냅샷을 `{ "item": {...}, "content": ... }`로 반환한다(Q08l/m). JSON 출력을 위해 `--json`을 요구하지 않는다. 대상 부재는 Q08n, 손상·읽기 실패 등 로컬 진단은 Q08r을 따른다.
- `local discard --repo-key <hash> --branch-key <hash> (--id <id> | --skip) [--force] [--dry-run]` — 지정한 초안 하나 또는 skip 하나만 삭제하고 실제 삭제 성공 시 `{ "discarded": {...} }`를 반환한다(Q08m). `--dry-run`은 Q06f의 공통 미리보기 응답으로 대상만 보고한다. 설정·현재 Git 저장소 없이도 실행한다(Q06g·Q08i/j). 로컬 입력 검증·진단은 Q08r, 손상 대상의 명시적 강제 삭제는 Q08s를 따른다.
- `local discard`의 지정 대상이 없으면 상태 변경 없이 exit 1을 반환한다(Q08k). 공통 오류 규약에 따라 stderr의 `error`로 대상 부재를 알리고 `hint`로 `local list` 재조회를 안내한다. 이미 삭제한 대상에 대한 재실행도 성공으로 처리하지 않으며 `--dry-run`에도 같은 규칙을 적용한다. 로컬 오류 코드는 Q08r을 따른다.
- `local reconnect repo --from-path <old-common-dir> [--dry-run]` — 지정한 이전 Git 공용 디렉터리 경로의 모든 브랜치 초안·skip을 현재 로컬 저장소 키로 복사한다. 원본은 보존한다(Q08c/t).
- `local reconnect branch --from <old-branch> [--dry-run]` — 같은 로컬 저장소의 이전 브랜치 초안·skip을 현재 체크아웃한 브랜치 키로 복사한다. 원본은 보존한다(Q08d/t).
- `index rebuild` — 인덱스만 재생성
- `migrate --to <schema>` — 저장소 전체 일괄 마이그레이션, `history.yml`의 `schema` 갱신
- `cache clear [--repo]` — 캐시 삭제. 초안·skip은 삭제하지 않으며 별도 대상별 조회·정리 흐름을 사용한다(Q08g/i)
- `doctor` — gh, git, 설정, 캐시, 권한 점검

`local show`의 지정 대상이 없으면 exit 1을 반환한다(Q08n). 공통 오류 규약에 따라 stderr의 `error`로 대상 부재를 알리고 `hint`로 `local list` 재조회를 안내한다. `{item: null, content: null}`인 성공 응답은 반환하지 않으며 로컬 상태를 변경하지 않는다. 손상·읽기 실패 등 로컬 조회 오류는 Q08r을 따른다.

### 로컬 상태 성공 응답 구조 (Q08m)

에이전트·스크립트가 stdout의 JSON 한 객체를 해석하는 내부 CLI 계약이다. `items`의 각 원소, `item`, `discarded`는 같은 대상 식별 구조를 사용한다.

| 필드 | 값 |
|---|---|
| `repo_key` | 로컬 저장소 키: 64자리 소문자 16진수 SHA-256 |
| `repo_path` | 메타데이터에 보존한 원래 Git 공용 디렉터리의 정규화된 실제 절대 경로 |
| `branch_key` | 브랜치 키: 64자리 소문자 16진수 SHA-256 |
| `branch_ref` | 메타데이터에 보존한 전체 브랜치 ref(`refs/heads/...`) |
| `kind` | `draft` 또는 `skip` |
| `id` | `kind: draft`인 경우 초안 ID. `kind: skip`이면 필드를 생략 |

- `local list`의 `items`에는 대상 식별 정보만 담는다. 저장된 대상이 없고 경고도 없으면 `{ "items": [], "warnings": [] }`다(Q08o).
- `local show`의 `content`는 초안이면 Markdown 본문 문자열, skip이면 이유 `reason`과 저장된 스냅샷 `snapshot`을 담은 객체다. 스냅샷 값의 상세 표현·계산 계약은 Q09에서 정한다.
- 실제 삭제 성공의 `discarded`에는 삭제한 단일 대상의 식별 정보를 담는다. 본문은 포함하지 않는다. 대상 부재 오류는 Q08k를 따른다. `--force`의 응답 확장과 손상된 메타데이터의 필드 생략은 Q08s를 따른다.
- `local discard --dry-run`은 `dry_run`, `command`, `would_change`, `unverified`를 사용하는 Q06f 공통 규약을 따른다. 실제 삭제 성공을 뜻하는 `discarded`·`forced`는 반환하지 않는다. `--force` 병용 시의 의도 표시는 Q08s를 따른다.
- Q08o: `local list`에서 일부 로컬 상태 파일이 손상되면 정상 항목만 `items`에 담고 exit 0으로 반환한다. 같은 JSON 객체의 `warnings`에 손상된 파일의 식별 가능한 경로·대상 정보와 손상 사유를 담는다. 손상이 없으면 `warnings: []`다. 손상된 내용을 추측해 정상 항목으로 만들거나 파일을 자동 복구·삭제하지 않는다.
- Q08p: 모든 상태 파일이 손상돼 정상 항목을 하나도 얻지 못하거나 상태 디렉터리를 읽을 수 없으면 `local list`는 exit 1을 반환한다. 공통 오류 규약에 따라 stderr의 `error`로 실패 사유를 알리고 `hint`로 손상 파일·접근 권한 점검을 안내한다. 빈 목록·경고를 담은 성공 응답은 반환하지 않는다. 정상 조회로 확인한 빈 목록은 exit 0이며 일부 손상 중 정상 항목을 얻은 경우는 Q08o를 따른다. 실패 시 자동 복구·삭제하지 않는다.
- 조회 대상 부재는 Q08n, 정렬·입력 검증·진단은 Q08q/r을 따른다. 손상 파일 강제 삭제는 Q08s를 따른다.

### 로컬 상태 정렬·입력 검증·진단 (Q08q/r)

- `items`는 `(repo_path, branch_ref, kind, id, repo_key, branch_key)`의 오름차순으로 정렬한다. `kind`는 `draft` 다음 `skip`이며 skip의 정렬용 ID는 빈 문자열로 취급하되 응답에 ID를 추가하지 않는다. 문자열 비교는 Unicode 코드 포인트 순으로 하고 locale·대소문자 접기·자연수 정렬을 적용하지 않는다. 뒤의 키는 표시 정보가 같은 경우의 동점 해소용이다. 경로·ref의 저장값과 키 계산은 이 정렬을 위해 바꾸지 않는다.
- `local list/show/discard`는 `.history.yml`을 탐색·검증하지 않고 데이터 루트와 저장된 상태만 사용한다. 현재 Git 저장소·원격·인증 조회를 요구하지 않는다. 데이터 루트 또는 상태 디렉터리가 아직 없으면 만들지 않는다. `list`는 실제 빈 상태로 exit 0, 지정 대상의 `show/discard`는 대상 부재로 exit 1이다. 존재하는 디렉터리의 접근 실패는 빈 상태로 취급하지 않는다.
- 입력 검증은 상태 조회·변경 전에 한다. `--repo-key`와 `--branch-key`는 정확히 64자리 소문자 16진수여야 하며 정규화·부분 키 검색을 하지 않는다. `show/discard`는 두 키와 `--id` 또는 `--skip` 중 정확히 하나를 요구한다. 초안 ID는 Q07e–h의 형식을 따른다. 인자 누락·상충 옵션·잘못된 값은 exit 2와 stdout의 `{"errors":[{"field":"...","message":"..."}]}`를 반환한다. `field`는 `repo_key`, `branch_key`, `id`, `target` 등 해당 입력을 지목한다.
- 저장된 메타데이터·내용을 파싱하지 못하면 `local_state_corrupt`, 검증 가능한 대상 식별 정보가 지정 키·ID와 다르면 `local_state_identity_mismatch`로 구분한다. 확인 가능한 미지원 schema는 `local_state_schema_unsupported`로 구분한다(Q08v). `local show`는 이 경우 내용을 추측하지 않고 exit 1을 반환한다. 불완전한 결정 내용이나 stale skip 자체는 파일 손상을 뜻하지 않는다.
- 로컬 실행 오류는 stderr에 `{"code":"...","error":"...","hint":"..."}` 한 객체로 반환하고 stdout에 성공 객체를 출력하지 않는다. 경로를 식별할 수 있으면 `path`를 추가한다. `code`는 아래 표를 사용한다. 공통 오류의 `error`·`hint`는 유지하며 이 추가 필드 계약은 로컬 명령에 한정한다. 전체 목록 실패가 개별 파일 진단에서 발생한 경우 오류 객체의 `warnings`에 해당 진단 배열을 담는다.

| code | 조건 |
|---|---|
| `local_state_not_found` | 지정한 초안 또는 skip이 없음(Q08k/n) |
| `local_state_corrupt` | 저장된 메타데이터·내용을 파싱하지 못함 |
| `local_state_identity_mismatch` | 검증 가능한 대상 식별 정보가 지정 키·ID와 불일치 |
| `local_state_read_failed` | 상태 디렉터리·파일 읽기 실패 |
| `local_state_delete_failed` | 정상적으로 식별한 대상의 삭제 실패 |
| `local_state_invalid_target` | 관리 경로 밖 파일·디렉터리·심볼릭 링크 등 삭제할 수 없는 대상(Q08s) |
| `local_state_schema_unsupported` | 저장된 파일의 schema를 현재 버전에서 지원하지 않음(Q08v) |
| `local_state_path_unresolved` | 현재 Git 공용 디렉터리의 실제 경로·UTF-8 표현을 확정하지 못함(Q08w) |

`local list`의 경고 객체는 `{code, path, message, target?}`다. `code`는 손상·식별 불일치·읽기 실패·미지원 schema 코드 중 해당 값을 사용하고, `path`는 해당 로컬 상태 파일의 절대 경로, `message`는 원인 설명이다. `target`은 검증 가능한 대상 식별 필드만 담으며 아무 필드도 확인할 수 없으면 생략한다. 원래 경로·브랜치 ref를 해시에서 역산하거나 현재 Git 상태로 추측하지 않는다. 경고 배열은 `(path, code)`의 코드 포인트 오름차순으로 정렬한다. 정상 항목이 있으면 개별 파일 실패는 Q08o의 부분 목록으로, 정상 항목이 없으면 Q08p의 전체 실패로 처리한다. 상태 디렉터리 자체를 읽지 못하는 경우는 Q08p의 오류다.

조회·검증 과정은 자동 복구·삭제하지 않는다. 손상된 단일 대상의 강제 삭제만 Q08s의 명시적 예외를 적용하며 검증 가능한 식별 정보가 불일치하는 삭제는 거부한다.

### 손상된 단일 상태의 명시적 강제 삭제 (Q08s)

- 손상된 초안·skip은 기본 `local discard`에서 exit 1과 `local_state_corrupt`로 거부하고 파일을 보존한다. `hint`에는 대상 경로와 명시적 `--force` 재시도 방법을 안내한다. 실제 저장된 내용의 파싱 실패만 이 예외의 대상이며 내용 자체를 복구·수정하지 않는다.
- `--force`는 `local discard`에만 허용한다. 저장소 키·브랜치 키와 초안 ID 또는 skip을 여전히 요구하고, 지정한 관리 경로 안의 단일 일반 파일만 삭제한다. 디렉터리·심볼릭 링크·관리 경로 밖 파일이면 exit 1과 `local_state_invalid_target`으로 거부한다. 잘못된 입력은 기존대로 exit 2다.
- 검증 가능한 대상 정보가 요청 키·ID와 다르면 `local_state_identity_mismatch`로 거부한다. 대상 부재, 읽기·삭제 실패도 기존대로 exit 1이다. `--force`는 이 오류를 성공으로 바꾸거나 여러 파일·공유 메타데이터를 삭제하는 옵션이 아니다.
- 확인 가능한 미지원 schema도 `local_state_schema_unsupported`로 거부하고 `--force`로 우회하지 않는다(Q08v).
- `--force`로 실제 삭제에 성공하면 `{discarded: {...}, forced: true, path: "...", warnings: [...]}`를 반환한다. `path`는 실제 삭제한 상태 파일의 절대 경로다. `discarded`에는 요청으로 확정한 `repo_key`, `branch_key`, `kind`, 초안의 `id`와 검증 가능한 `repo_path`·`branch_ref`를 담는다. 손상 때문에 확인하지 못한 표시 필드는 이 응답에 한해 생략한다. 경로·ref를 추측하지 않는다. 손상 진단은 Q08r 구조의 `warnings`에 남기고 정상 파일에 `--force`를 사용했다면 `warnings: []`다.
- `--dry-run --force`는 동일한 대상 검사 후 Q06f 공통 응답에 `force: true`와 `warnings`를 추가한다. `would_change`는 실제로 삭제할 단일 파일 경로를 `target`에 담는다. 파일·메타데이터·락·임시 파일을 변경하지 않으며 실제 삭제를 뜻하는 `discarded`·`forced`를 반환하지 않는다. 대상 부재·경로·식별 오류는 실제 실행과 같은 종료 코드로 반환한다.
- 손상 파일 강제 삭제의 동시 변경 재확인·락 처리는 Q10의 공통 로컬 쓰기 계약에서 구체화한다.

### 로컬 상태 재연결 (Q08t/u)

두 명령은 Q08c/d의 복사 동작을 구체화하며 `--cwd`로 선택한 현재 저장소를 대상으로 한다. 유효한 `.history.yml`과 현재 Git 저장소·붙어 있는 브랜치 ref를 요구한다. 설정 없음은 Q06c의 exit 1과 init 안내, 잘못된 설정은 Q06b의 exit 2다. 설정 없이 허용하는 Q06g의 범위는 `local list/show/discard`로 유지한다. origin·GitHub 인증·네트워크는 재연결의 전제 조건이 아니며 조회·변경하지 않는다. detached HEAD에서는 Q08e에 따라 쓰기와 미리보기를 모두 exit 1로 거부하고 브랜치 전환을 안내한다.

| 명령 | 원본 선택 | 복사 범위 | 충돌 검사 범위 |
|---|---|---|---|
| `reconnect repo` | `local list`에 표시된 원래 Git 공용 디렉터리의 저장된 절대 경로 | 원본 저장소의 모든 브랜치 초안·skip. 삭제된 브랜치의 상태도 포함 | 현재 저장소 키 아래의 전체 초안·skip |
| `reconnect branch` | 같은 로컬 저장소의 이전 브랜치명 또는 전체 `refs/heads/...` | 원본 브랜치의 모든 초안 또는 skip | 현재 브랜치 키 아래의 초안·skip |

- `repo --from-path`는 저장된 정규화 절대 경로 문자열을 그대로 받는다. 그 UTF-8 SHA-256 키와 저장된 메타데이터가 일치해야 한다. 이미 사라진 이전 경로에 `realpath`·Git 조회를 요구하지 않고 현재 경로나 원격에서 원본을 추측하지 않는다. 상대 경로·부분 경로 검색은 허용하지 않는다. 현재 경로 정규화와 과거 경로 검증은 Q08w를 따른다.
- `branch --from`은 짧은 브랜치명을 전체 ref로 바꿔 Q08b의 키를 계산한다. Git 브랜치명 규약에 맞는 `refs/heads/...`만 대상으로 하며 커밋 SHA·tag·원격 추적 ref는 허용하지 않는다. 원본 ref가 현재 Git에 존재할 필요는 없고 저장된 메타데이터와 일치해야 한다.
- 저장소 이동과 브랜치 이름 변경이 함께 일어난 경우 `reconnect repo` 후 `reconnect branch`를 각각 실행한다. 저장소 복사는 브랜치 ref를 바꾸지 않으며 브랜치 복사는 로컬 저장소 키를 바꾸지 않는다. 원본과 대상 키가 같은 재연결은 exit 2와 `field: source` 검증 오류다.
- 원본에 상태가 없으면 exit 1이다. 해당 범위에 손상·읽기 실패·식별 불일치 또는 같은 브랜치의 초안·skip 공존이 있으면 일부만 복사하지 않고 전체 요청을 거부한다. 대상 범위에 상태가 하나라도 있으면 내용이 같아도 전체 요청을 거부한다. 다른 브랜치에만 상태가 있는 경우 `reconnect branch`는 실행할 수 있다. 손상된 대상도 빈 상태로 취급하지 않는다. `--force`·덮어쓰기·일부 항목 선택 옵션은 제공하지 않는다.
- 초안 ID·Markdown 본문·PR 연결·기록 시각·skip 이유·저장된 스냅샷은 보존한다. 복사본의 로컬 저장소·브랜치 식별 메타데이터만 대상에 맞춘다. skip의 기준 스냅샷을 현재 변경으로 갱신하지 않으며 유효성은 기존 Q08f/Q09d로 판정한다. 세션 인덱스·트랜스크립트·번들·캐시·원격 기록은 재연결 복사 대상이 아니다.
- 원본 파일과 원본 메타데이터는 항상 보존한다. 전체 원본·대상 사전 검증을 통과한 뒤 한 재연결 작업으로 복사하며 정상 처리 중 실패하면 새로 작성한 복사본만 되돌려 대상에 부분 상태를 남기지 않는다. 동시 쓰기·프로세스 중단에도 이 경계를 지킬 락·복구 방식은 Q10에서 정한다. 원본의 추후 정리는 `local list/show/discard`로 명시적으로 수행한다(Q08g/i).

성공 시 stdout에 `{reconnected: {mode, from, to, copied, source_preserved: true}}` 한 객체를 반환한다. `mode`는 `repo` 또는 `branch`다. `from`·`to`는 저장소 작업이면 `repo_key`·`repo_path`, 브랜치 작업이면 여기에 `branch_key`·`branch_ref`를 추가한다. `copied`는 `[{from: <원본 item>, to: <복사본 item>}]`이며 각 item은 Q08m의 공통 식별 구조다. 배열은 복사본 item의 Q08q 순서로 정렬한다. 원본이 보존되고 대상에 상태가 생기므로 동일 명령 재실행은 기존 대상 충돌로 처리한다.

오류는 Q08r의 stderr `{code, error, hint, path?}`와 exit 1을 따른다. 개별 파일 진단은 Q08r의 `warnings` 배열로 추가할 수 있다.

| code | 조건 |
|---|---|
| `local_state_context_required` | 현재 Git 저장소·붙어 있는 브랜치를 확인할 수 없음 |
| `local_state_source_not_found` | 지정한 원본 범위에 복사할 상태가 없음 |
| `local_state_target_conflict` | 대상 범위에 기존 상태가 있음 |
| `local_state_copy_failed` | 복사 중 쓰기 실패. 정상 처리에서는 새 복사본을 정리하고 원본 보존 |
| Q08r의 손상·식별 불일치·읽기 실패 코드 | 원본·대상 상태 또는 메타데이터 검증 실패 |

`--dry-run`은 같은 설정·현재 브랜치·원본·대상 검사를 읽기로 수행하고 Q06f의 공통 응답만 반환한다. `would_change`에는 작성할 대상 파일·필요한 대상 메타데이터의 예정 경로를 표시한다. 실제 복사 성공 응답인 `reconnected`는 반환하지 않으며 파일·디렉터리·메타데이터·락·임시 파일·Git 상태를 변경하지 않는다. 실제 쓰기 권한과 동시성 전제는 `unverified`로 표시한다.

---

## 8. 스킬 ↔ 명령 매핑 요약

| 스킬 단계 | 명령 |
|---|---|
| record 1 | `status` |
| record 2 | `bundle` |
| record 3 (없음) | `skip` |
| record 5 | `template`, `draft write` |
| record 6 | 명시적 기록 요청이면 `flush`. 대화 중 자동 기록은 로컬 저장에서 종료하고 원격 전송은 auto_save 트리거에 따름 |
| record 7 | `ask-comment` |
| ask 2–3 | `search`, `show` |
| SKILL 공통 | `related` |
| init | `init check`, `init create`, `init config`, `sync` |
| 훅 | `hook session-start|user-prompt|pre-tool|post-tool` |
