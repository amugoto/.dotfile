# 작업 공간 격리와 설계 폴더 인계

build가 코드나 설계 폴더를 바꾸기 전에 전체를 읽고 따른다. 아래 절차를 생략하거나 요약으로 대신하지 않는다. verify는 build가 기록한 작업 공간을 그대로 쓰며 새 공간을 만들지 않는다. design의 실험(spike)도 이 문서의 VCS 판별, 원본 판정, 생성 확인 규칙을 따르지만, 설계 폴더를 인계하지 않고 authoritative copy로 쓰지 않는다.

## 공간 고르기

명시적인 사용자 선택과 경로를 가장 먼저 따른다. 없으면 같은 설계·요청을 식별하는 `log.md`의 `작업 공간` 기록을 검증해 재사용하고, 그다음에만 VCS를 탐지한다. 재개할 때는 문서 생명주기의 authoritative copy 절차를 포함해 기록된 작업 공간과 원본 저장소의 등록 목록을 설계 ID·승인 범위·branch/revision·진행 기록과 대조한다. 현재 공간이나 기존 공간이 이 작업 전용이며 원본과 같은 저장소에 등록되어 있음을 확인하면 재사용하고, 같은 작업의 공간을 중복으로 만들지 않는다.

## VCS 판별

`.git` 디렉터리 유무로 판단하지 않는다.

- **Git:** `git rev-parse --show-toplevel`, `git rev-parse --git-common-dir`, `git worktree list --porcelain`으로 `.git` 파일인 linked worktree까지 확인한다.
- **JJ:** 읽기에는 `--ignore-working-copy`를 붙여 `jj --ignore-working-copy root`, `jj --ignore-working-copy workspace list`, `jj --ignore-working-copy workspace root --name <name>`으로 `.jj` workspace pointer와 등록 공간을 확인한다. `jj git root`가 성공해도 Git backend라는 뜻일 뿐 Git working tree와 colocated라는 뜻은 아니다.
- Git과 JJ가 같은 working root를 각각 실제로 인식하는 colocated 저장소라면, 명시적 사용자 선택과 이 작업의 기존 선택 기록이 모두 없을 때 어느 쪽을 쓸지 먼저 묻는다. Git만 인식하면 Git worktree, JJ만 인식하면 JJ workspace를 쓴다. 둘 다 인식하지 못하면 VCS를 몰래 초기화하지 않고 필요한 선행 조건을 묻는다.

## 원본과 목적지

원본을 현재 경로의 상위 폴더나 nested worktree라고 추측하지 않는다. Git은 등록된 primary/original worktree, JJ는 등록된 default/original/main workspace의 실제 root를 기준으로 한다. 후보가 모호하거나 등록 원본을 정할 수 없으면 묻는다.

기본 목적지는 원본 root의 형제인 `<repo>-worktree-<topic>`(Git) 또는 `<repo>-workspace-<topic>`(JJ)이다. sandbox가 형제 경로를 허용하지 않으면 접근 권한이나 대체 경로를 요청하고 저장소 안으로 임의 대체하지 않는다. 목적지가 이미 있으면 등록 관계와 작업 정체성을 검증해 일치할 때만 재사용하고, 다른 경로를 덮어쓰지 않는다.

## 격리 실패는 중단 조건이다

worktree/workspace 생성이 권한·등록 오류로 실패하면 원본의 코드와 설계 폴더를 고치지 않고 실패 원인과 필요한 권한을 보고한다. 임시 경로, 테스트 저장소, 깨끗한 저장소, 현재 요청에만 쓰인다는 추측은 원본을 격리 공간으로 다시 분류할 근거가 아니다. 사용자 지정 예외가 없으면 primary Git worktree나 default JJ workspace에서 그대로 구현하지 않는다. 재사용은 등록된 별도 공간과 이 작업의 기존 기록이 확인되거나, 사용자가 그 공간을 명시적으로 지정한 경우로 제한한다.

## 시작점과 생성

- 시작점은 사용자 지정 branch·revision이 있으면 그대로 쓰고, 없으면 현재 설계의 source workspace에서 식별한 revision을 기록해 쓴다. `main`을 추측하지 않는다.
- **Git:** branch 이름의 기존 등록·충돌을 확인한 뒤 `git worktree add -b <task-branch> <destination> <start-point>`처럼 시작점을 명시한다.
- **JJ:** 읽기 전용 탐색의 `--ignore-working-copy` view에는 최신 파일 변경이 반영되지 않을 수 있다. 생성은 working-copy 갱신이 필요하므로 **`workspace add`에는 `--ignore-working-copy`를 붙이지 않는다.** 생성 전에 실제 source 파일과 기록된 revision을 대조하고, 무관한 dirty 변경이 snapshot될 수 있으면 처리 방식을 묻는다. 승인된 설계 폴더만 추가된 경우에는 JJ의 정상 snapshot 가능성을 알리고 진행할 수 있다. 설치된 버전의 help를 확인한 뒤 `jj -R <source-root> workspace add --name <name> --revision <intended-revision> <destination>`처럼 부모 revision을 명시한다. 생략하면 source working-copy의 부모에서 시작해 의도한 코드가 빠질 수 있다.
- 생성 명령의 종료 코드, 등록 목록, 실제 root, 시작 revision을 모두 확인한다. JJ는 새 working-copy의 부모가 의도한 revision이며 파일 내용도 맞는지 확인한다. 실패 후 부분 생성된 공간이나 잘못된 base를 성공으로 보지 않고 멈춘다. 임의 rebase·삭제·재생성으로 복구하지 말고 문제와 필요한 조치를 보고한다.

## source의 dirty 변경

source의 dirty 변경은 그대로 둔다. 자동 stash·commit하거나 새 공간에 코드·설정을 복사하지 않는다. 구현에 꼭 필요한 dirty 코드·설정이 있거나 clean base가 모호하면 무엇을 어떻게 옮길지 먼저 묻는다. JJ의 source `@`가 이미 관련 없는 snapshot 변경을 담고 있으면 그것을 base로 조용히 퍼뜨리지 말고 clean start revision을 묻는다. JJ 작업 공간 생성과 활성 공간의 정상적인 working-copy snapshot은 JJ의 작업 모델이며 자동 Git commit 금지와 구분한다. 관련 없는 source 변경의 snapshot이나 이력 정리를 허용한다는 뜻은 아니다.

## 설계 폴더 인계

승인된 source 설계 폴더가 아직 commit/revision에 없거나 tracked 설계 폴더의 승인본이 미커밋 수정이라면, **새로 만들고 start-point까지 검증한 공간**에 그 설계 폴더(`design.md`·`log.md`와 폴더 안 보조 자산)만 아래 규칙으로 인계할 수 있다. 두 파일은 언제나 함께 다룬다. Git과 JJ 각각 설치된 버전의 help에 맞는 명령으로 start-point의 실제 base 내용, working-copy 내용, Git이면 index/staged 상태까지 비교한다.

- 대상 폴더가 base에도 working copy에도 없으면 source 폴더를 복사한다. base에는 tracked 파일이 있는데 대상에 없으면 삭제 변경이므로 충돌로 중단한다.
- 대상 내용이 source와 같으면 아무것도 하지 않는다.
- 대상이 검증된 start-point의 base 내용과 같고 staged/dirty 변경이나 별도 진행 기록이 없으면 최신 source 폴더로 교체한다.
- 대상이 base와도 다르거나, staged 변경·독립 수정·활성 구현 기록이 있거나, 어느 비교든 할 수 없으면 중단하고 묻는다.

재사용 공간의 authoritative 설계 폴더는 source로 덮어쓰지 않는다. 그 폴더를 활성 사본으로 골라 이어가거나 충돌을 해결한다. 인계 뒤에는 새 공간의 `log.md`에 `Authoritative copy`(설계 폴더 절대 경로)와 `작업 공간`(VCS 종류, 등록된 원본 root, 활성 worktree/workspace 절대 경로와 이름 또는 branch, source revision, 실제 start point)을 기록한다. 그 폴더 하나만 상태·진행·검증 기록의 authoritative copy로 쓰고 source 쪽 폴더를 함께 고치지 않는다. 완료 보고에는 실제 작업 경로를 넣는다.

## 하지 않는 것

- 승인 없이 merge, push, deploy, rebase, squash, bookmark 이동, 작업 공간 제거를 하지 않는다. 완료 뒤에도 worktree/workspace를 자동으로 정리하지 않는다.
- 상태 확인만 요청받으면 코드와 기존 기록을 읽고 보고한다. 별도 요청 없이 프로젝트 코드를 실행하거나 테스트·빌드로 캐시와 산출물을 만들지 않는다. 실행하지 않은 동작은 코드상 판단이라고 표시한다.
- 설계와 코드가 다르다고 무조건 설계를 따르지 않는다. 설계에 명시된 의도적 동작 변경, 미구현 부분, 고칠 버그는 구현할 차이다. 중요한 모순이나 코드 전제 변화는 승인 gate로 처리하고, 현재 구현 사실을 반영하는 단순한 진행 정정은 `log.md`에 기록하고 계속한다.
