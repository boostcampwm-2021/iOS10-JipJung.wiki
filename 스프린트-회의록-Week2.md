## 스프린트 주제선정
- Github를 활용하기 위한 양식 선정하고 환경설정 하기 (월-오전)
- 기술스택, 아키텍쳐 보완하기 (월-오후)
- 2주차 백로그 보완 후 이슈 생성하기 (월-오후~화-오전)

### Github 관련
- issue (상진)
	
https://github.com/boostcampwm-2021/iOS10-JipJung/issues/templates/edit

- commit (현식) 
초기 제안본:
```
################
# <타입> <제목> 의 형식으로 제목을 아래 공백줄에 작성
# 제목은 72자 이내 / 변경사항이 "무엇"인지 명확히 작성 / 끝에 마침표 금지
# 예) ✨ 로그인 기능 추가

# 바로 아래 공백은 지우지 마세요 (제목과 본문의 분리를 위함)

################
# 본문(구체적인 내용)을 아랫줄에 작성
# 여러 줄의 메시지를 작성할 땐 "-"로 구분 (한 줄은 72자 이내)
# 1. 무엇을 수정했는지
# 2. 왜 수정했는지
# 3. 한글로 작성

################
# ✨:sparkles: 기능(새로운 기능) #이슈번호
# 🐛:bug: 버그 (버그 수정) #이슈번호
# ♻️:recycle: 리팩토링 #이슈번호
# 💄:lipstick: UI 변경 #이슈번호
# 🎨:art: 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음) #이슈번호
# 📝:memo: 문서 (문서 추가, 수정, 삭제) #이슈번호
# ✅:white_check_mark: 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음) #이슈번호
# 🔥:fire: 코드, 파일 삭제 #이슈번호
# 📦️:package: 관련 라이브러리 추가 (빌드 스크립트 수정 등) #이슈번호
# 🚀:rocket: 배포 관련 #이슈번호
################
```
- pr (기완)
  - pr 1개당 issue 1개? 아니면 pr은 하루작업한 것을 마무리하는 식(pr와 여러개의 issue도 가능)으로 해야할까?
    - 1개 PR에 합칠수있는 것은 합치고, 나눌수 있는 것은 나누자?
     -> 1개의 PR에 여러개의 이슈가 포함될수도 있는 것으로 결정
    - 이슈는 커밋으로 자동으로 닫고, PR에서는 명시만?
      - 이슈를 닫기위해 추가적인 커밋을 해야하는 경우가 발생할수도 있다
      - https://www.hahwul.com/2018/07/27/closing-git-issue-with-commit/ - 커밋으로 이슈닫기
      	-> 커밋으로 닫기 위해서 커밋메시지와 통일성이 떨어지는 close #번호 가 들어갈 수 있다.
				-> 커밋이 아닌 PR로 이슈 닫는 것으로 함
``` PR template
# 작업 내용
- 내용을 적어주세요

# 관련된 이슈 번호
`#숫자, #숫자, #숫자 ...`
`#숫자: 메인화면에 버튼 색상을 변경하는 부분`
`#숫자: A버튼 터치할 때 넘어가는 화면 전환 애니메이션 부분`
- 왜 관련되어있는지 간단한 설명도 적어주세요

# 스크린 샷(optional)
| 화면 제목을 적어주세요 |
|--|
| <img width="400" src="https://www.example.com"> |

```

## 깃허브 활용하기
PR, Issue, Project등의 깃허브의 추가 기능들을 적극적으로 활용한다.
### PR 규칙
1. Review
  - 기본적으로 모든 사람이 리뷰하는 것을 권장
  - 2인 이상의 approve가 있을 경우, merge 가능
2. PR에는 연관된 이슈를 작성하고 close시켜야 하는 이슈가 있다면 PR메시지에 명시적으로 포함시켜서 close 시킨다.
  - 예시1. Close #1
  - 예시2. Closes #2, #3, #4
  - 예시3. Fix #5
3. PR을 보낼 때 비슷한 기능의 task(issue) 함께 묶어서 보내서 리뷰를 요청한다.
### Issue 규칙
1. 1Task 1Issue를 지키고 적당한 라벨을 단다.
2. 이슈 생성 시 프로젝트를 할당한다.
		![](https://i.imgur.com/xiixg1E.png)
### Project 활용
1. Issue추가 시 Project에 추가하면 자동으로 TO DO에 등록된다.
2. 백로그의 Assignee에 할당된 사람이 작업을 시작할 때 In Progress로 이동한다.
3. 리뷰를 진행하면 Review In progress, Reviewer approved로 이동된다.
4. 이슈가 메인에 머지되면 Done으로 이동한다.


### Git 환경설정을 위해 첫 PR 때 추가할 파일들
- [x] 깃 커밋 메시지 템플릿
- [x] 깃 pr 템플릿
- [x] gitignore
  - [템플릿](https://www.toptal.com/developers/gitignore/api/macos,swift,swiftpackagemanager,xcode)
- [x] .gitattributes(.xcodeproj 파일 binary merge)
  - *.pbxproj binary merge=union
- [] project에서 storyboard 제거
- [] 필요 라이브러리 SPM 추가
  - Rxswift, SwiftLint, SnapKit, RealmSwift, Firebase 관련
  - swift lint 파일 추가


## SPM에서 Cocoapod으로 변경
 이유: SwiftLint가 SPM에서 아직 제대로 지원되지 않고 있음. 추후 다른 라이브러리 추가할 때를 생각하여 안정적이라고 판단되는 cocoapod으로 사용하기로 함


## 라이브러리 선택 관련

 - CoreData, Realm
   - 데이터베이스 관련 라이브러리를 써야하는가?
     - 사용하는 이유: 음원 정보를 관리하기 위함
   - CoreData vs Realm -> Realm
   - <CoreData 장단점>
   - 장점 : 데이터 모델 편집기 지원, 데이터 모델 버전 관리, 프레임워크의 마이그레이션 지원
   - 단점 : 높은 러닝커브, Realm 보다 상대적으로 낮은 속도
   
   - <Realm 장단점>
   - 장점 : 다양한 플랫폼 지원, 속도가 CoreData보다 훨씬 빠름, 높은 보안, 낮은 러닝커브, 스레드 간의 일관성(Core Data의 중요한 단점은 관리 개체 컨텍스트가 동기화되지 않을 수 있다)
   - 단점 : 13MB 수준의 고용량
 
   Realm 선택 이유: Realm의 러닝커브가 낮고 성능이 CoreData보다 뛰어남. 우리 프로젝트에 이러한 Realm의 장점이 필요하다고 판단하여 Realm을 사용하기로 함.

## 깃 브랜치 전략
기본적으로 main에 병합할 때는 merge를 이용하고, 개별 작업 브랜치에서 main에 변경사항이 있을 경우(ex: HotFix) fetch & rebase로 업데이트한다.

## 프로젝트 기본 설정
- 코드 베이스로 작성하기 위해 storyboard 파일 제거, Main Interface 공백으로 초기화
  - SceneDelegate 파일 수정해서 기본 화면이 뜨게 설정함

## 폴더 구조

- 기능을 기준으로 폴더나누기
https://github.com/kudoleh/iOS-Clean-Architecture-MVVM 
- 화면 기준으로 폴더나누기
https://blog.cleancoder.com/uncle-bob/2011/09/30/Screaming-Architecture.html
https://github.com/iron-mental/americano

<img width="800" src="https://user-images.githubusercontent.com/38206212/139652668-d7344aa2-c1c0-4959-84db-4e7abd1dfd5e.png">

- Application
  - AppDelegate
  - SceneDelegate

- UI
  - Home
    - main
			-> viewController
			-> viewModel
			-> view
    - Categories
    - Focus(Infite, Default, Pomodoro, Breath)
  - Explore
    - main
    - Search
  - Me
    - main
    - Favorite Sound
    - Favorite Maxim
    - Setting
  - Sound
    - main
  - Common
  	- views
    - extenstions
      -> Uiview+Extension

- Domain
  - Usecase
    - ex) ImageLoader
    - 음악재생
    - 음악 정보
    - 명언 정보
  - Entity
  - Provider: Usecase 연결 Protocol

- Data
  - Repository
  - Interface: Repository 연결 Protocol

- Infra
  - Network
  - File
  - InnorDB
  - Plist

- Router??
	- 의존성 주입을 효율적으로 하기위해서 사용되나 ViewController에서 주입하는 구조를 잘 작성하면 현재는 필요하지 않은 기능이라 생각하여 필요시 추가할 예정
