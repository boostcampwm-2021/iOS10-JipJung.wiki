## 코드 품질 개선 과정
- 크리티컬한 버그 수정
  - 음원 상세화면에서 나갈 때 음원이 계속 재생되어야 하는지 불분명한 문제 (수현)
    - 음원 상세화면에서 나가면 음악 정지
    - [#167](https://github.com/boostcampwm-2021/iOS10-JipJung/issues/167)
  - Home쪽에서 Breath모드 들어갔다가 나오면 다른 음악이 Breath로 고정 (수현)
  - Maxim/Calendar의 Indicator가 여러개로 복사되는 버그 해결하기 (상진)
  	- [#158](https://github.com/boostcampwm-2021/iOS10-JipJung/issues/158) 
  - 음원상세화면에서 다운로드받고 홈 탭으로 이동할 때 앱이 죽는 문제
    - Realm의 Thread를 Main으로 고정
    - [#176](https://github.com/boostcampwm-2021/iOS10-JipJung/issues/176)
  - 뽀모도로 화면에서 시간 차오르는 게이지가 남은시간에 맞지 않는 문제 (기완)
    - [#174](https://github.com/boostcampwm-2021/iOS10-JipJung/issues/174)

- 리팩토링 진행
  - 코드 컨벤션
  - RxSwift Scheduler
  - Protocol 분리
  - Explore/Search 화면 구조 개선 (컬렉션 뷰, 배경색 .. etc)
  - 애니메이션 모듈 분리
- TODO (최종 발표 영상을 위한)
  - 뽀모도로 타이머 최소시간 단위 1분에서 5초로 줄이기(시연 용이성)
    - [#173](https://github.com/boostcampwm-2021/iOS10-JipJung/issues/173)
  - 영상 어색한 것 찾아서 현식님에게 리포트
  - 버튼이 아닌 노티에 진동붙이기
- 테스트 수행
  - UseCase 대상으로 테스트


## 수요일까지의 일정
  - 월
    - 버그잡기 + 리펙토링 + 테스트
  - 화
    - 리펙토링 + 테스트 + 발표자료 고민 
  - 수
    - 시연영상 + 발표자료 ......... 뭘 발표할지 선정하는 작업이 필요함
