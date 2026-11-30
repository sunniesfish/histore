# 로컬 상태 저장·경로 계약

관련 결정: Q08v/w. 이 문서는 초안·skip의 로컬 식별·저장 형식을 정의한다. 명령과 응답은 [CLI 규약 7절](core-cli-interface.md), 결정 근거와 미결 범위는 [설계 결정 관리](../plan/decisions.md)를 따른다. 구현 완료 문서가 아니다.

## 파일 배치 (Q08v)

`<data-root>`는 Q08a의 데이터 루트다. 아래 키는 Q08b의 64자리 소문자 16진수이며 초안 ID는 Q07e–h의 검증된 값만 경로 구성에 사용한다.

```text
local-repos/<repo-key>.json
drafts/<repo-key>/<branch-key>/<id>.json
skip/<repo-key>/<branch-key>.json
```

- 초안 하나는 로컬 식별 메타데이터와 전체 Markdown을 포함한 JSON 파일 하나로 저장한다. 별도 Markdown·sidecar 쌍을 만들지 않아 단일 초안 삭제가 파일 하나에 대응한다. `draft write --file`의 입력은 기존대로 Markdown이며 `draft show`·`local show`는 저장 객체에서 Markdown을 꺼내 각 명령 규약대로 반환한다. 원격 엔트리는 기존 `.md` 형식을 유지한다.
- skip 하나도 메타데이터·이유·저장된 스냅샷을 JSON 파일 하나로 저장한다. 같은 저장소·브랜치에 초안과 skip을 동시에 쓰지 않는다(Q08h).
- `local-repos`의 저장소 설명 파일은 이전 경로 선택을 위한 공유 메타데이터다. 개별 상태 파일에도 식별 정보를 보존하므로 설명 파일 없이 단일 상태의 이름·내용을 조회할 수 있다. 설명 파일을 사용해야 하는 재연결에서는 부재·손상·불일치를 오류로 처리하고 자동 재구성하지 않는다.
- `local list`의 항목은 초안·skip 파일이다. 저장소 설명 파일·빈 디렉터리는 항목으로 세지 않는다. `local discard`와 강제 삭제는 선택한 상태 파일만 지우며 공유 설명 파일을 삭제하지 않는다. 재연결 대상의 충돌 여부도 초안·skip 상태를 기준으로 하되 사용하는 메타데이터의 유효성은 따로 확인한다.

## JSON 필드 (Q08v)

모든 파일은 UTF-8 JSON이며 BOM 없이 들여쓰기 2칸·LF·마지막 개행을 사용한다. JSON 문자열 안의 Markdown 개행·공백·문자열은 보존한다. 중복 key·미지 필드·필수 필드 누락·자료형 오류를 허용하지 않는다. `schema`는 정수 `1`이다.

| 공통 식별 필드 | 계약 |
|---|---|
| `schema` | 정수 `1` |
| `repo_key` | `repo_path`의 UTF-8 SHA-256 |
| `repo_path` | Q08w로 계산해 최초 저장한 Git 공용 디렉터리 절대 경로 |
| `platform` | 경로를 기록한 실행 환경의 `darwin`, `linux`, `win32`. 경로 구문 검증용이며 키에 덧붙이지 않음 |
| `branch_key` | 전체 `branch_ref`의 UTF-8 SHA-256 |
| `branch_ref` | 전체 `refs/heads/...`. 현재 Git에 남아 있을 필요 없음 |

저장소 설명 파일은 위 표의 `schema`, `repo_key`, `repo_path`, `platform`만 가진다. 예를 들어 다음 경로·키는 서로 일치한다.

```json
{
  "schema": 1,
  "repo_key": "081241f35f352cd92ffb62c998a2765580b686b9f4a7f6fa568fe0d9578a9fa7",
  "repo_path": "/work/api/.git",
  "platform": "linux"
}
```

초안·skip 파일은 공통 식별 필드 전체와 아래 해당 필드를 가진다. 저장 경로의 키와 파일 안의 키도 일치해야 한다.

| 필드 | 초안 | skip |
|---|---|---|
| `kind` | `draft` | `skip` |
| `id` | 필수. 파일명의 ID 및 Markdown frontmatter의 ID와 일치 | 필드 없음 |
| `created_at` | 최초 초안 저장 시각 | 최초 skip 표시 시각 |
| `updated_at` | 초안 내용 갱신 시각 | skip 재표시 시각 |
| `content` | 최종 입력·자동 채움·검증을 거친 전체 Markdown 문자열. frontmatter 포함 | 필드 없음 |
| `reason` | 필드 없음 | 문자열. 이유 미입력은 빈 문자열 |
| `snapshot` | 필드 없음 | 표시 당시 실질 변경 스냅샷 객체. 내부 필드·정규화·digest 계산은 Q09 후속 계약 |

시각은 UTC `YYYY-MM-DDTHH:mm:ss.sssZ`다. 조회·정렬만으로 시각을 갱신하지 않는다. 재연결은 본문·이유·스냅샷·두 시각을 보존하고 복사본의 로컬 식별 필드만 대상에 맞춘다(Q08t/u). 본문의 불완전성·stale skip 자체를 파일 손상으로 보지 않는다.

파일이 있는데 JSON·필수 구조를 읽을 수 없으면 `local_state_corrupt`, 경로·필드·본문에서 확인 가능한 식별 정보가 다르면 `local_state_identity_mismatch`다. JSON에서 미지원 정수 `schema`를 확인한 경우는 `local_state_schema_unsupported`로 구분해 exit 1로 거부한다. 미지원 스키마를 손상 파일로 간주해 `--force`로 삭제하거나 자동 변환하지 않는다. 미지원 상태는 목록에서 경고하고 정상 항목이 있으면 Q08o, 없으면 Q08p를 따른다.

`repo_path`는 저장된 `platform`의 경로 구문으로 검증한다. 저장된 과거 경로를 현재 파일시스템에서 다시 해석하지 않으며 경로·ref의 해시 검증은 저장된 문자열 그대로 수행한다. `platform`은 경로 해석 정보이며 운영체제가 다르다는 이유로 같은 키에 다른 내용을 덮어쓰는 근거가 아니다.

초안의 작업 대상 PR 매핑·번들 연결과 skip 스냅샷 내부 필드는 Q09/Q10에서 따로 구체화한다. 파일 교체·공유 설명 파일 작성·초안/skip 상호 배제·재연결 복사본 공개의 원자성·중단 복구는 Q10을 따른다. 이 미결 계약이 닫히기 전 전체 저장 계층을 구현 준비 완료로 표시하지 않는다. 출시 전이므로 이 형식을 위한 기존 사용자 데이터 자동 이관은 추가하지 않는다.

## 현재 저장소의 경로 정규화 (Q08w)

1. 명령 실행에 사용할 `cwd`를 먼저 고정한다. Git 공용 디렉터리를 절대 경로로 받는 `git rev-parse --path-format=absolute --git-common-dir` capability를 사용한다. 해당 capability가 없으면 `init check`에서 구체적으로 안내하고 지원 판정에 실패한다. worktree별 Git 디렉터리·프로젝트 루트·origin으로 대체하지 않는다.
2. 존재하는 공용 디렉터리에 Node.js `fs.realpath.native` 또는 같은 native 의미의 `fsPromises.realpath`를 적용한다. 디렉터리·UTF-8 표현·읽기 가능 여부를 확인한다. 실패하면 exit 1과 `local_state_path_unresolved`를 반환하고 원래 입력 문자열의 해시로 fallback하지 않는다.
3. POSIX에서는 반환된 실제 경로의 대소문자·Unicode 표현을 보존한다. Windows에서는 native 결과의 경로 구분자·디렉터리·UNC 서버와 공유 이름을 보존하고 드라이브 문자가 있는 경우 그 문자만 대문자로 고정한다. 후행 구분자는 파일시스템 루트에 필요한 부분 외에는 제거한다. 경로 전체 소문자화, Unicode NFC/NFD 변환, 공백 trim, URL 인코딩·디코딩을 하지 않는다.
4. 이 결과를 `repo_path`로 저장하고 그 UTF-8 바이트의 SHA-256을 `repo_key`로 사용한다. 운영체제명·원격·inode를 해시 입력에 추가하지 않는다. 브랜치도 전체 ref의 실제 문자열을 보존하고 UTF-8 SHA-256을 계산한다.

Git 명령 출력의 끝 줄 구분자는 프로토콜에 맞게 제거하되 경로 자체의 공백은 보존한다. 입력 경로의 일부를 소문자화해 먼저 탐색하지 않는다. 드라이브·UNC·긴 경로 표기는 native API로 실제 경로를 구한 뒤 처리하고, 장치 네임스페이스 접두사를 문자열 치환만으로 제거해 별도 경로를 만들지 않는다.

심볼릭 링크·junction을 거쳐도 같은 정규화 결과를 얻으면 같은 저장소 키를 사용한다. Windows 드라이브 문자 대소문자는 이 계약으로 통일한다. 디렉터리명 전체를 소문자화하면 대소문자를 구분하는 저장소를 합칠 수 있으므로 그렇게 하지 않는다. bind mount·하드 링크·서로 다른 네트워크 별칭 등 native 경로 결과가 다른 접근은 자동 통합하지 않는다. Git 공용 디렉터리의 정규화 경로가 달라졌다면 Q08c의 명시적 재연결을 사용한다. 별칭이 같은 키가 되는지는 반환된 경로로 판단하며 inode 기반 자동 연결을 추가하지 않는다.

존재하지 않는 과거 경로를 선택하는 `reconnect repo --from-path`는 이 현재 경로 정규화 절차를 다시 실행하지 않는다. 저장된 경로 문자열·키·메타데이터를 그대로 확인한다. Linux·WSL2와 Windows 경로를 서로 자동 변환하거나 상태를 자동 공유하지 않는다. 관리 중인 초안·skip 파일의 경로 검사와 강제 삭제에서 링크를 거부하는 규칙(Q08s)은 Git 저장소를 링크 경유로 여는 지원과 구분한다.

이 절은 키 계산 규칙을 정한 것이며 네트워크 파일시스템의 락·내구성·장애 복구를 보장한 것은 아니다. UNC 공유·긴 경로·대소문자 구분 설정·Node LTS별 실제 native 결과는 Q16의 운영체제 검증에 포함한다. native 해석에 실패하는 환경에서는 안전하게 오류를 반환해야 한다.

## 근거와 검증 범위

- [Git rev-parse 문서](https://git-scm.com/docs/git-rev-parse)는 절대 경로 출력 옵션이 공용 Git 디렉터리 조회에 적용됨을 정의한다.
- [Node.js 22 파일시스템 문서](https://nodejs.org/docs/latest-v22.x/api/fs.html#fspromisesrealpathpath-options)는 native 실제 경로 해석과 UTF-8 경로 범위를 정의한다. 일반 `realpath`만으로 고유 경로·대소문자 통일이 보장된다고 해석하지 않는다.
- [libuv 파일시스템 문서](https://docs.libuv.org/en/v1.x/fs.html#c.uv_fs_realpath)는 Windows native 경로 해석의 드라이브 문자 대소문자 등 한계를 설명한다. 드라이브 문자만 통일하고 나머지 경로는 실제 반환값을 사용하는 것은 이를 반영한 제품 결정이다.
- [Microsoft 경로 명명 문서](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file)는 드라이브·UNC 구문과 대소문자 관련 차이를 설명한다. 모든 디렉터리를 일괄 case-fold하는 근거로 사용하지 않는다.

필수 fixture: 메타데이터 예시의 해시·경로 일치, 초안 JSON에서 Markdown 왕복 보존, skip 이유 생략과 스냅샷 보존, 미지·중복 필드·잘못된 schema 구분, 재연결 후 내용·시각 보존과 식별 필드 갱신, 설명 파일 없이 단일 상태 조회, 미지원 schema에 대한 강제 삭제 거부. 경로 fixture는 worktree·심볼릭 링크·Windows junction, 드라이브 문자 대소문자, 공백·비ASCII·서로 다른 Unicode 표현, 대소문자를 구분하는 두 디렉터리, UNC·긴 경로·해석 실패, 저장된 과거 경로의 재연결을 포함한다. 이 목록은 실환경 검증의 통과 결과가 아니다.
