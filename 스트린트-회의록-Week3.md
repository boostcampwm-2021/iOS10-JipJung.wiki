## 이번 주 구현 범위
> 범위 선정 기준: Home 화면 위주로 선정하되 다른 기능들이 선행되어야 하는 경우 먼저 이슈를 발행하지 않고 추후 발행을 하도록 한다.
- Home 화면
    - 메인 화면
        - 필요 정보 로딩
            - ViewModel
            - UseCase
            - Repository
        - UI
        - 애니메이션
    - focus
        - 필요 정보 로딩
            - ViewModel`
            - UseCase
                - UserDefaults
            - Repository
                - UserDefaults
        - UI
        - 타이머
            - ViewModel
            - UseCase
                - 종류별
        - 애니메이션

## 사용자 시나리오(데모)
- 

## task 정제
- Home 화면에서 음원 재생과 동영상 재생을 하나의 task로 통합
- 아직 기능이 구현되지 않은 부분에 종속된 task를 제외

## 6주차 리팩토링 대상
- 집중 화면의 ViewController 재사용성 개선 (상진님 제안)
- 타이머 기능을 앱 죽고 나서도 유지하기 (기완님 제안)
    - Apple 기본 앱 중 시계 - 스탑워치 기능은 앱을 죽여도 타이머가 살아있음
- 정밀한 타이머로 개선