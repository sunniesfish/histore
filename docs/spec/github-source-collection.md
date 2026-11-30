# GitHub 소스 수집 계약

관련 결정: Q09g–k. [소스 번들 계획](../plan/03-source-bundle.md)과 [CLI bundle 규약](core-cli-interface.md)의 상세 계약이다. 이 문서는 수집 동작을 설계하며 구현 완료를 뜻하지 않는다. 리뷰·이슈의 분량 한도(Q09l)와 이슈 댓글 포함 여부(Q09m)는 사용자 답변 전까지 확정하지 않는다.

## 관련 이슈의 발견·검증 (Q09j)

PR이 있는 대상에서만 PR의 GitHub 연결 정보와 PR 본문을 확인한다. 로컬 브랜치명·커밋 메시지·diff의 숫자로 관련 이슈를 만들지 않는다. 발견한 이슈의 본문·댓글에서 다른 이슈를 재귀 수집하지 않는다.

GitHub 연결 정보는 GraphQL `closingIssuesReferences`를 사용하고 `excludeUserLinked: false`로 수동 연결도 포함한다. 이 연결은 닫힘 관계를 제공하므로 단순 역참조·댓글 언급·프로젝트 검색 결과를 동일한 연결로 확대하지 않는다. 닫힘 관계가 없는 명시적 PR 본문 참조는 아래 구문으로 별도 발견한다.

| 본문 참조 | 대상 |
|---|---|
| `#88`, `GH-88` | PR이 속한 저장소의 88번 항목 |
| `owner/repo#88` | 명시한 저장소의 88번 항목 |
| `https://<host>/owner/repo/issues/88` | 명시한 호스트·저장소의 88번 항목 |
| Markdown 링크·자동 링크의 위 URL | 링크 대상의 88번 항목 |

- 번호는 양의 정수다. 일반 문장·목록·인용·링크에서 독립된 참조 토큰을 인식한다. `Closes` 같은 닫힘 키워드를 필수로 요구하지 않는다. 잘못된 숫자·부분 일치·브랜치명 숫자·외부 티켓의 커스텀 autolink는 이슈 참조로 추정하지 않는다.
- Markdown 구조를 먼저 구분해 inline code·fenced/indented code block·HTML 주석·이스케이프한 번호를 제외한다. 코드 예제에 나온 참조를 실제 관련 이슈로 수집하지 않는다. Markdown 파서·라이브러리는 구현 시 선택하되 전체 본문에 정규식 하나만 적용하는 방식으로 이 구분을 생략하지 않는다.
- 같은 `gh` API 호스트 안에서는 명시적 타 저장소 참조도 현재 인증으로 조회한다. 번호만 쓴 참조는 fork의 head 저장소가 아니라 PR이 속한 저장소를 기준으로 한다. 다른 호스트 URL은 일반 링크로 남기고 해당 호스트의 인증·API로 자동 전환하지 않는다. 이 규칙은 GitHub Enterprise의 지원 범위·검증을 확정한 것이 아니며 Q05에서 따로 추적한다.
- URL의 query·fragment는 이슈 본체를 식별할 때 제거한다. 본문에 `/pull/88`을 썼거나 API 확인 결과 실제 객체가 PR이면 관련 이슈 목록에 넣지 않는다. `#88`과 `owner/repo#88`도 번호만 믿지 않고 실제 객체 유형을 확인한다. 확인된 PR 참조는 `reference_not_issue` 경고로 알리며 읽기 실패로 세지 않는다.
- 인증·접근 실패 또는 부재를 구분할 수 없는 응답은 `not_found_or_inaccessible`로 기록한다. 없는 이슈의 제목·본문을 빈 값으로 만들어 넣지 않는다. 원본 GitHub 연결 조회 실패와 본문 참조 조회 실패는 Q09c에 따라 서로 독립적인 수집 실패로 남긴다.

읽기에 성공한 이슈는 `(host, GitHub node ID)`를 기준으로 중복 제거한다. 연결 정보와 본문 참조에서 같은 이슈가 나오면 한 번만 수집하고 `discovered_via`에 `github_link`, `pr_body`를 해당 순서로 함께 표시한다. API가 반환한 실제 저장소·번호·URL을 사용하며 저장소 rename·대소문자 표기를 자체 추정하지 않는다. 이슈 표시는 `(host, repo, number)` 순으로 정렬하고 번호는 정수로 비교한다.

`sections.issues`의 각 기존 `{number, title}` 항목에는 `repo`, `url`, `discovered_via`를 추가한다. `repo`는 실제 `owner/repo`, `url`은 해당 이슈의 API 제공 URL이다. 다른 저장소의 같은 번호를 구분할 수 있어야 한다. 본문과 확인 가능한 상태·작성자·생성/수정 시각은 번들의 해당 이슈 헤더에 함께 보존한다. 이슈 댓글 수집은 Q09m의 답변 전까지 포함·제외를 확정하지 않는다.

## 리뷰·댓글의 소스 구분 (Q09k)

| 소스 | 조회 경로 | 번들 식별 유형 |
|---|---|---|
| 리뷰 스레드의 각 댓글 | PR `reviewThreads` → 각 thread의 `comments` | `review_comment` |
| 제출한 리뷰의 요약·결과 | PR `reviews` | `review_summary` |
| PR 일반 댓글 | PR `comments` 또는 동등한 IssueComment API | `pr_comment` |

해결 여부·outdated 여부로 리뷰 스레드를 제외하지 않는다(Q09h). 스레드 ID·`isResolved`·`isOutdated`와 확인 가능한 파일·줄 위치를 보존한다. 스레드를 해결한 시점·내용을 추측하지 않는다. 댓글은 스레드 안에서 묶어서 표시하고 API가 제공한 원본 댓글 URL을 출처로 사용한다.

리뷰 요약은 제출된 리뷰를 대상으로 한다. 제출 전 개인 리뷰 초안은 제출 요약으로 취급하지 않는다. 제출된 리뷰의 요약이 비어 있어도 리뷰 상태·작성자·제출 시각이 있는 항목은 보존한다. 일반 PR 댓글과 리뷰 댓글을 동일한 출처 유형으로 합치지 않는다. 수집 자료를 승인·결정자의 기록 확인·질문 답변으로 자동 판정하지 않는다(Q14).

각 소스 항목은 GitHub node ID·원본 URL·소스 유형·작성자·API의 생성/수정 또는 리뷰 제출 시각을 보존한다. 작성자가 삭제됐거나 API가 알려주지 않으면 `null`로 표시하며 다른 필드에서 추측하지 않는다. 시각은 API의 UTC 의미를 유지하고 같은 순간의 ISO 8601 UTC 표기로 정리한다. API가 제공하지 않은 값은 누락·미확인으로 구분한다.

중복 제거는 `(host, GitHub node ID)`를 사용한다. 같은 API 항목이 중복 페이지나 다른 경로에서 다시 반환된 경우만 한 번 담는다. 내용이 같아도 ID가 다른 댓글·리뷰는 각각 보존한다. 조회 중 수정된 같은 ID가 다시 보이면 API의 더 최신 수정 시각에 해당하는 값을 유지하고, 수정 시각이 같으면 뒤에 관측한 값을 사용한다. 이 수집은 여러 API 호출의 결과이며 GitHub 전체의 한 시점 스냅샷이라고 주장하지 않는다.

제출 리뷰 요약·일반 댓글은 소스 시각 → 유형 → node ID 순으로 정렬한다. 스레드는 확인한 가장 이른 댓글 시각 → thread ID 순, 댓글은 생성 시각 → node ID 순으로 정렬한다. 미확인 시각은 해당 그룹 뒤에 두고 ID로 순서를 고정한다. 문자열 동점 비교는 locale에 의존하지 않는 코드 포인트 순이다.

`sections.reviews`는 중복 제거 후 수집한 `review_comment`·`review_summary`·`pr_comment`의 합계다. 스레드 헤더는 별도로 더하지 않는다. 실제 정상 빈 소스는 0으로 반환한다. 번들의 출처 헤더와 외부 본문을 구분해 원문 안의 Markdown 제목이 번들의 고정 h2 섹션이나 출처 헤더를 대신하지 않도록 인용한다.

## 페이지네이션·부분 실패 (Q09k)

- 모든 connection에 `first`와 개별 cursor를 사용한다. 페이지 크기는 최대 100으로 하고 쿼리 복잡도에 따라 줄일 수 있다. 한 페이지를 소스 전체로 간주하지 않는다. 본문의 수집 한도와 API의 페이지 크기는 별개다.
- `closingIssuesReferences`, `reviewThreads`, 각 thread의 `comments`, `reviews`, PR의 `comments`를 각각 페이지네이션한다. 이슈 댓글을 포함하기로 결정하면 각 이슈 댓글 connection도 독립적으로 처리한다. 부모 connection의 cursor로 자식의 후속 페이지까지 수집했다고 간주하지 않는다.
- 각 connection은 `hasNextPage`와 `endCursor`를 확인한다. 다음 페이지가 있다고 했는데 cursor가 없거나 이전 cursor와 반복되면 정상 완료가 아니라 `pagination_failed`다. 정책상 의도적으로 정한 한도에 도달한 경우에만 `truncated`로 표시하며 Q09l의 답변 전에는 그 한도를 새로 정하지 않는다.
- 읽기·인증·권한·rate limit·후속 페이지 실패는 확보한 자료를 보존하고 Q09c의 `partial: true`·`unavailable`에 표시한다. 실패한 소스를 정상 빈 소스로 표시하지 않는다. 모든 시도가 실패해 사용 가능한 자료가 없으면 기존 Q09c대로 번들 생성 오류다.
- `unavailable`의 `source`는 기존 `issues` 또는 `reviews`를 사용한다. 필요한 경우 `component`(`github_links`, `issue_lookup`, `review_threads`, `thread_comments`, `review_summaries`, `pr_comments`)와 `target`(조회 저장소·번호·thread ID·URL 중 확인 가능한 값)을 추가해 실패 범위를 식별한다. 이슈 댓글 component는 Q09m의 포함 여부 결정 뒤 정한다.
- `reason`은 `not_found_or_inaccessible`, `unauthorized`, `forbidden`, `rate_limited`, `request_failed`, `pagination_failed` 중 실제 응답으로 확인할 수 있는 원인을 사용한다. 404만으로 비공개 자료의 부재와 접근 불가를 억지로 구분하지 않는다. API 오류·제공 데이터 범위만 기록하며 자격증명을 결과에 넣지 않는다.

예를 들어 한 스레드의 후속 댓글 페이지가 실패한 경우 그 스레드의 이미 읽은 댓글은 보존하고 다음처럼 실패 범위를 알린다. 이때 의도적인 분량 제한을 적용한 것이 아니므로 `truncated`를 추가하지 않는다.

```json
{
  "partial": true,
  "unavailable": [
    {
      "source": "reviews",
      "component": "thread_comments",
      "reason": "pagination_failed",
      "target": {
        "repo": "owner/repo",
        "number": 123,
        "thread_id": "example-thread-id"
      }
    }
  ]
}
```

## 남은 선택과 구현 계약

- Q09l: 기간·건수·문자수 제한 없이 전체 수집할지, 한도를 두고 최신 자료를 우선할지 사용자 답변 대기.
- Q09m: 관련 이슈의 제목·본문에 댓글까지 포함할지 사용자 답변 대기.
- 공통 API 타임아웃·재시도·rate limit 대기 정책, 번들 장기 보존·재생성, 소스 단위 원문 직렬화와 세션 발화 탐지 형식은 별도 Q09 후속 계약이다. 무제한 재시도나 완전한 동일 시점 수집을 이 규약으로 약속하지 않는다.

## 근거·검증

- [GitHub 참조 문서](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/autolinked-references-and-urls)는 번호·`GH-`·저장소 지정·URL 형태를 설명한다. 코드 예제 제외와 실제 Issue 유형 확인은 이를 사용하는 제품 계약이다.
- [PR GraphQL 문서](https://docs.github.com/en/graphql/reference/pulls)는 닫힘 이슈 연결·수동 연결 포함 옵션, 리뷰 스레드·댓글·리뷰 요약을 별도 connection으로 제공한다.
- [GitHub 페이지네이션 문서](https://docs.github.com/en/graphql/guides/using-pagination-in-the-graphql-api)는 cursor 순회와 요청당 1–100 범위를 설명한다. 전체 수집 한도는 API의 페이지 크기에서 도출하지 않는다.
- [IssueComment API 문서](https://docs.github.com/en/rest/issues/comments)는 이슈와 PR의 일반 댓글이 리뷰 댓글 API와 구분됨을 설명한다.

필수 fixture: PR의 저장소와 fork의 head 저장소가 다른 번호 참조, 같은 번호의 타 저장소 이슈, 코드·주석·escaped 참조 제외, Markdown 링크와 query/fragment 정리, 실제 PR을 가리킨 번호 제외, 연결·본문 중복과 발견 근거 병합, 비공개/없는 이슈 조회 실패, 100개 초과 connection과 중첩 댓글 후속 페이지, 해결·미해결·outdated 스레드, 빈 제출 요약·삭제된 작성자, 같은 내용의 다른 ID 보존, 중복 페이지·동시 수정·순서 고정, 후속 페이지 실패의 부분 결과 보존과 실패 위치 표시. 한도·이슈 댓글의 구체 기대값은 Q09l/m 답변 후 확정한다.
