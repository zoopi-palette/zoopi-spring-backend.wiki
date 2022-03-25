## Git Branch Convention

### Github Flow
![image](https://user-images.githubusercontent.com/68049320/160158953-1fbfc872-b44f-477d-8e54-cff821423864.png)

### Branch Structure
`type/name`

### The Type
- **master** (Main branch)
- **develop** (Main branch)
- **feature**/`{Issue number}` or `{Feature name}/{Short description}`
- **release**/`{Version number}`
- **hotfix**/`{Issue number}`

### Master branch
- **출시할 수 있는 branch**
- 최종 배포 이력을 관리하기 위한 최상위 branch
- **배포 가능한 상태**만 관리

### Develop branch
- **다음 출시 버전을 개발하는 branch**
- `Master`에서 분기되어, 이 branch를 기반으로 개발을 진행
- 모든 기능이 추가되고, 버그가 수정되어 배포 가능한 안정적인 상태가 되면 `release`에 병합

### Feature branch
- **기능을 개발하는 branch(local)**
- 기능 추가/변경/삭제 및 버그 수정이 필요할 때마다 `develop`에서 분기하여 사용
- 개발이 완료되면 `develop`에 병합 후 branch 삭제

### Release branch
- **이번 출시 버전을 준비하는 branch**
- **모든 기능이 정상적인 상태 or 목표 개발 기간이 종료**되었을 때 Release branch 생성
- 이후 QA 및 테스트를 진행하고, 버그가 발견되는 경우 `hotfix`로 분기하여 작업 후 병합
- 기능에 대한 병합 작업은 하지 않으며, 마지막 검토 단계에 해당
- 모든 버그 및 문서 수정이 완료되면 `master`에 병합 및 버전 tag 부여 후 출시
- 버전 형식은 `[Major].[Minor].[Patch]`을 준수한다.

### Hotfix branch
- **출시 버전에서 발생한 버그를 수정하는 branch**
- 배포를 했지만, 갑작스럽게 수정해야 하는 경우 `master` 혹은 `release`에서 분기하여 작업
- 작업이 끝나면, `develop`, `relasea`에 병합 및 Patch 버전을 새롭게 변경 후 branch 삭제
    > ex) release/1.2 -> hotfix -> release/1.2.1

### Reference
- [A successful Git branching model (by Vincent Driessen)](https://nvie.com/posts/a-successful-git-branching-model/)