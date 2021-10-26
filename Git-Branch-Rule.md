#### GitLab Flow
 - git flow의 모든 기능들을 사용하기에는 프로젝트의 스케일에 걸맞지 않다고 판단함
 - github flow는 자주 배포되는 Saas 애플리케이션에 적절함
 - gitlab flow와 같이 production 브랜치를 이용하는 것이 버전 관리에 용이하다고 생각하여 해당 브랜치 전략을 선택함
 - gitLab flow에서는 master 브랜치에 작업 사항들이 업데이트 되므로 project, issue, pr 연동이 편함

 - 참고) [gitlab 공식 홈페이지](https://docs.gitlab.com/ee/topics/gitlab_flow.html#production-branch-with-gitlab-flow)
  ![](https://i.imgur.com/GIknY4O.png)

```
master: pr merge 및 issue 관리용 브랜치
staging: production에 배포하기 전, 통합 테스트를 수행하는 브랜치
production: 배포용 브랜치

새로운 기능을 작업 할 때: feature/taskID 으로 브랜치 생성
새로운 기능 개발이 끝났을 때: feature/taskID 를 master에 merge하고 PR 메시지로 해당하는 task를 닫는다.

master에서 버그가 발견되었을 때: bug/issueID로 브랜치 생성
발견한 버그를 수정하였을 때: bug/issueID 를 master에 merge하고 PR 메시지로 해당하는 issue를 닫는다.
ex: Resolve #1, Closed #1

배포를 할 때: master에서 staging으로 merge 후, staging에서 통합테스트를 통화하면 production으로 merge
```