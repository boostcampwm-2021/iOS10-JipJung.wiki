###🌲Git branch rule

``` md
# master: 배포용 브랜치
# develop: 개발 브랜치
# 작업을 시작할 때: 자신의 클래스 개발 브랜치에서 <클래스>-feature/기능명 으로 브랜치 생성
# ex) iOS-feature/기능명
# review를 위해 리뷰 브랜치를 생성한다.
# ex) fe-review
# 이슈 단위로 개발한다.
# 작업이 완료되었으면, 작업하던 브랜치에서 개발 브랜치(develop)로 Pull Request를 생성한다.
# 머지를 완료했으면 기능(feature)브랜치는 github과 local git에 모두 삭제한다.
# BE는 Pull request 시 상대방은 assignee에 할당하고, 할당받은 사람은 해당 pull request를 확인 후, merge 한다.
# dev 브랜치로 merge 될 때, PR 메시지로 해당하는 issue를 닫아준다.
# 예시: Resolve #1, Closed #1..
# default branch는 develop으로 설정한다.
```
