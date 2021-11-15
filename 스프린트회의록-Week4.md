# 스프린트 Week4
 
## 데이터 구조 개선
firebase 파일 압축 + 이름 짓기
```json
"Media" : [
    {
      "id": "N000",  // 001, 002 ...
      "name": "귀뚜라미",
      "mode": 0,
      "tag": "자연/야외", // "Nature/Urban" -> let arr: [String] = tag.split(sepeartor: "/").map{String($0)}
      "thumbnailImageFileName": "N000.jpg",  //
      "videoFileName": "N000.mp4", // 001.mp4
      "audioFileName": "N000.wav", // 001.wav
      //  wav: 5mb -> mp3 <= 1mb
    }
]
```

>- All
>- Nature
>- Urban
>- Relax
>- Focus
>- Cafe
>- Lounge
>- Club

### 썸네일
- 현재 썸네일 에셋, 명언 데이터 셋 없음
  - 현식님께서 사진 촬영하신다고 함 + 각자 폰 앨범 찾아보기
  - Plan B [pixabay](https://pixabay.com/ko/)

## 사용자 시나리오 구현 목표

- Home
  - UI 전반 구현
    - Page Control
    - CollectionView 가로 스크롤 애니메이션
    - ScrollView 세로 스크롤 시, 배경 아이템 투명화

  - CollectionView
    - 선호 음원
    - 최근에 들은 음원

- Explore 화면
  - 검색 기능 구현
  - 음원 상세 화면 연결 및 구현(뷰 모델 연결)

- 집중모드: Breath모드
  - 다른 집중모드 구현된 것처럼 구현

- 명언 화면
  - UI

- 음원 상세 화면
  - 실제 데이터 연동

## 목요일 프리징 이후
- font랑 enum(rawString, viewSize) 전체 개선