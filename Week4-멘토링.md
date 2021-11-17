# Week4 멘토링

## 멘토님께 할 질문 목록
- CollectionView의 배경에 AVPlayerLayer를 깔아놓은 상황에서 셀 재사용 때문에 무한 스크롤 시, 동영상 데이터를 다시 가져오면서 깜빡임이 발생하는데 셀의 재사용에 직접 관여할 수 있는 방법이 있을까요? [영상](https://github.com/boostcampwm-2021/iOS10-JipJung/pull/106)
- 저희들의 프로젝트와 깃레포를 보았을 때, iOS 분야로 취업 가능한 레벨일까요? 보완해야 될 점이 있다면 무엇이 있을까요?
- 기술 면접 준비는 어떻게 하셨는지 궁금합니다 :웃으며_눈물을_흘리는_얼굴:
- 빨리 작성하고 수정하는게 좋다고 얘기해주신게 기억에 나는데, 실제로 작업하실 때도 정말로 간단하게 작성하시고 개선하는 로직을 떠올리시는지 궁금합니다. 이번에 작업한 CollectionView 같은 경우엔 DB에서 데이터를 한번에 다 가져오기보다 조금씩 가져와야하는 경우가 있었는데 어떻게해야 효율적으로 작성할 수 있을지 고민하다가 시간이 많이 걸린 것 같습니다.
- 화면이 전환될 때 특정 뷰가 움직이는 애니메이션이 있어서 viewWillAppear에 추가하였는데 이쪽에 있어도 괜찮을까요? 아니면 CATransitionAnimating 객체에서 ViewController내부 프로퍼티에 움직임을 주도록 해서 Animation을 한번에 처리해주는 쪽이 좋을지 궁금합니다.


### CollectionView의 무한 스크롤에 있는 깜빡임 처리하기
- Scroll을 했을 때 다른 콘텐츠는 괜찮은데 끝에서 끝으로 이동할 때 깜빡인다.
	- 왜 그럼 옆에 있는 콘텐츠는 괜찮을까요?
		- cell간의 거리가 문제가 있지 않을까?
	- 만약 Cell간의 거리가 문제라면 3개이상 4개이상으로 테스트해볼 수 있을 것
	- Offset을 알 수 잇는 delegate가 있는데 그걸로 미리 업데이트 시켜놓을 방법이 있을 것이고, 그런 문제가 아니라면 새로운 문제가 있을수도 있다. 테스트를 통해서 원하는 값을 찾아내도록 하자.
	- 테스트를 통해 깜빡거림의 이유를 찾아내고 그 이유를 해결하자. 디버깅을 하는 것에 희열을 느껴보자

### viewWillAppear
- navigation bar 같은 경우 조금만 스와이프해도 자주 호출된다.
- 다만 제약조건 등이 안잡혀있는 경우가 생길 수도
  - viewDidLayoutSubviews를 활용하는 것이 좋을지도?
- CATransitionAnimating 관련은 코딩 스타일의 차이라서 의존 관계만 다시 고민해보자

# 캐싱
할 수 있는 수준은 RealmDB에서 이미지 이름(url) 가져오는 부분을 개선하는 쪽 정도
# 면접질문-(😳) 핵md엄청느림
- 어떤 프로젝트를 했는가?
	- 면접관은 집중에 대해서 아무것도 모른다. 그래서 뭘 썻고 뭘 했고 시행착오가 뭐였고 그런것들을 말할 수 있도록 하자.
- RxSwift, Snapkit, AVFoundation, Animation, Realm 등등 을 써봤다. 파고 드는 질문 대비. 특히 RxSwift에 대한 깊이있는 질문이 들어왔을 때 대답 재대로 못하면 힘들어짐.
- 시행착오와 해결한 방법
  - 설명할 수 있는 시나리오 준비
  - 커뮤니케이션, 협업 과정에서 발생한 문제점
  - 공통적인 부분에서 준비
- 기술 질문
	- POP
	- 클로져
	- 함수()
	- value, reference 차이
	- mutating
	- app,view life cycle
	- optional 개념
	- GCD 개념(무조건 나옴)
	  - 멀티쓰레드 아시나요?, 동시성 프로그래밍 아시나요?
	  - Serial(순서대로 한번에 하나씩 스레드 할당)/ Concurrent Queue (동시에, Deadlock 위험성)
	  - Dispatch Queue와 Thread는 다름 (동일한 스레드를 보장하는 것은 Main Thread 뿐.)
	  - 정리해서 확실하게 알아두기
	  - Dispatch Queue Sync / Async 차이점 : 기다리냐, 안기다리냐
	- 퍼포먼스를 끌어올릴 방법을 고민하기
	- ARC <-> MRC <-> 가비지콜렉터 비교
	- Owned / Weak / Strong 차이점, 잘못사용했을 때 문제
	- AutoRelease Pool
	- 객체지향원칙
	- 암호화
	- 비동기 소통 패턴 (async 시 completionblock 사용빈번할때)
	- Convention, Lint
	- CRUD
	- 유독 iOS에서 main sync하면 터짐. 그 이유는? (안드로이드에서는 유연하게 작동)
	  - apple이 그렇게 설계했기 때문

- 면접 팁
  - 면접관이 질문을 하도록 기다리지말고 먼저 내가 준비한 질문으로 유도하기
  - 프로젝트 설명 하면서 ARC, GCD 와 같은 키워드 계속 말하면서 면접관이 물도록 유도하기
  - 꼬리에 꼬리물수있게 준비하기
    - 예시) AutoRelease Pool을 사용해서 UIImage를 100개만들었던거를 효율적으로 풀어서 설명함
    - GCD DispatchQueue Barrier 사용경험
  - 기술 배경 잡담 준비도 좋다
	
