저자: Alibreo3754(S034_윤상진)

## 개요
저희는 목요일까지 열띤토론을 했었고 목요일에 와서야 작업을 시작하였습니다.

다른 iOS 캠퍼분들 처럼 이미 일주일 전에 페어(깐부) 프로그래밍을 진행하면서 다들 pbxproj가 말썽을 피운것들을 다들 겪으셨을 것이라 생각합니다.

### .gitattributes 사용하기
https://kplog.tistory.com/277
`.gitattributes`에 `*.pbxproj binary merge=union`를 추가하였습니다.

저희 팀은 작업 중간에 PR이 Merge가 되면 다음과 같은 명령어로 Upstream과 현재 Feature branch를 동기화 합니다.
```bash
git switch main
git fetch upstream
git rebase upstream/main
git switch feature
git rebase main 
```

작업을 진행하면서 파일을 생성하더라도 `gitattributes`덕분에 파일을 생성하고 PR을 하더라도 문제가 없었습니다.

### 갑자기 찾아온 충돌
목요일 4시경 저희 팀원 분이 git에 큰 문제가 있다고 하여 모두 zoom에 들어갔습니다. 그리고 열리지 않는 프로젝트가 저희를 반겨주었습니다.

![](https://i.imgur.com/yiGyrcJ.png)

원인을 분석하기 위해서 먼저 오류가 발생하신 팀원분의 fork repository를 clone하고 upstream을 등록하였습니다. GitKraken을 이용해서 그래프를 확인하였는데 너무 깔끔했고 merge 오류가 발생했을 때 나타나는 >>>>HEAD 같은 메시지도 찾을 수가 없었습니다.

![](https://i.imgur.com/DAPd7pG.png)

## 하나하나 지워가며 충돌 해결하기
### 무슨 커밋이 문제일까?
어쩔수 없이 main이후 무슨 커밋이 문제인지 찾기 위해서 fix 브랜치를 새롭게 만들어서 하나하나 cherry pick으로 가져왔습니다.

![](https://i.imgur.com/jlRyfX8.png)

다행히 원인이 바로 첫번째 커밋인 `💄 MusicPlayerViewController 추가`에 있다는 사실을 알았습니다. 
### 그럼 그 커밋에 어디가 문제일까?
`project.pbxproj`에 변경사항이 5군데 있으니 전부 빼서 하나하나 추가해보면서 원인을 찾아보았습니다. 

![](https://i.imgur.com/dTudDp6.png)

문제는 이곳이였습니다. 혹시 어디가 문제인지 바로 알 수 있으신가요?

추가된 부분 아랫부분이 처음 attribute에 추가한 `union=merge` 때문에 합쳐진 것이 문제라 생각합니다.
```
	sourceTree = "<group>";
};
```

이 부분을 수정하니 오류 없이 진행되었습니다!

![](https://i.imgur.com/0Jw0Gt3.png)

## 작업을 개선
이렇게 충돌을 찾아내고 빌드가 된 것은 좋은 일이지만 문제는 계속 일어날게 분명했습니다. 문제를 막는 유일한 방법은 폴더를 합의하면서 만드는 것인데, 그것 때문에 소통하는게 더 불편하다고 생각했습니다. 특히 저희 팀은 2인 이상의 코드리뷰 승인이 없으면 PR을 머지할 수 없는 규칙이 있기 때문에 빠르게 변경사항을 적용할 수 없기 때문입니다.
### .gitattributes를 포기
어쩔 수 없이 .gitattributes를 포기하게 되었습니다. 충돌이 났음에도 충돌 원인을 찾기 힘들어서 전전근근하기 보다 충돌을 계속 내면서 충돌이 났을때 차라리 그 사실을 확인하고 해결하는 쪽이 더 나을거라 생각했기 때문입니다. 

### 직접 충돌 해결하기
대충 시나리오를 짜서 Test1 폴더를 생성하는 Test1 브랜치와 Test2 폴더를 생성하는 Test2 브랜치를 생성하였고, Test1 브랜치를 Test2로 rebase하니 아래 그림처럼 충돌이 발생해서 직접 충돌을 해결하니 정상적으로 빌드되는 것을 확인하였습니다.

![](https://i.imgur.com/R4Xg9Yg.png)
