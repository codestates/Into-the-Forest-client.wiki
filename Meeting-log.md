## Scraper Meeting Note
<details>
<summary>1월 18일(월) - 힘든 월요일을 이겨내고 다같이 으쌰으쌰</summary>
<div markdown="2">

## 1월 18일 (월) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [경훈] 미니 게임 아이디어 제안
    - 스테이지 중간에 카드게임, 두더지게임 추가하기로 함
  - [경훈, 소정] wiki 수정 
    - work flow 플랫폼 변경 figma -> miro (보류)
    - directory structure 추가
    - 사용 스택 (technologies used) 수정 
  - [윤지] .env 파일 dev, production 나누기  
#### To do
  - [경훈] 카드게임 90% 완료 및 두더지 게임 만들기. <br/> webRTC로 스크린 레코드 찾아보기 (화상 : mediaDevices.getUserMedia, 게임 스트리밍 : RecordRTC)
  - [소정] 리액트/리덕스 컴포넌트 계획 및 구성, work flow 보면서 상태 관리 계획 
  - [재진] phaser플랫폼에 tile map 기술을 이용. 포인트,포션 등의 위치정보 로드 및 렌더링.(Tiled Map Editor 이용) <br/> 추후 포션, 코인(뼈다귀), 바위, 구덩이 오브젝트 추가 예정
  - [윤지] api 문서 수정, 엔드포인트 /record/load에서 password 구분 추가, 카카오 Oauth, 공유 기능 찾아보기


</div>
</details>
<details>
<summary>1월 19일(화) - 후달달</summary>
<div markdown="1">

## 1월 19일 (화) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 타일맵 오브젝트 배치, 리소스 선정, 배경음악 소리 크기 설정, 미니게임 '카드 뒤집기'에서 꽝 카드 넣기
    - 포션, 코인 등 이미지 확정 짓기 
    - 타일맵 배치(몬스터 제외)
    - 현재 설정된 속도로 1분 달리면 게임 종료 : 14,000px
  - [경훈] 게임 밸런싱 잡기, 로고 만들기 
    - 체력: 스테이지별 감소, 증가폭 정하기 - 디폴트값, 포션, (미니게임), 몬스터, 장애물
    - 스코어: 코인, 서브캐, 스테이지 클리어 스코어 증가폭 정하기 
  - [소정] 리소스 선정
    - 몬스터 : 늑대, 멧돼지 이미지 확정짓기
#### Conclusions
  - 모든 아이템에 테두리 추가 
  - 포션: 작은포션-빨간색, 중간포션-주황색, 스테이지포션-우주 이미지(슬랙공유)
  - 늑대, 멧돼지: 이미지 확정 후 제작 완료
  - 벌, 독버섯, 바위: 이미지 확정 후 제작 중
  - 주캐릭터 : 강아지 3마리 확정 후 제작 중  
  - 로고 : 확정. 살짝의 수정 필요
  - 게임 속도 전반적 설정  
    - 주캐 속도: 550 (src/phaser/scenes/Stage1.ts 174번째줄)
    - 배경: 0.3 (src/phaser/scenes/Stage1.ts 175번째줄) - 임의
    - 중력: 3500 (src/phaser/index.ts 33번째줄) -임의 
    - 점프 높이: -800 (src/phaser/scenes/Stage1.ts 192번째줄) -임의
#### To do
  - [전원] AWS EC2의 로드밸런스(ELB)를 사용해 https 요청을 http로 리다이렉팅  
  - [소정] 점심시간 전까지 리소스 작업 마무리, 후에는 개인/멀티 선택 페이지 구현, 포션/주캐릭터 만들기
  - [윤지] 카카오 Oauth, 공유 기능 적용 시작, 장애물 이미지 만들기
  - [재진] Tile map에 서브캐, 포션, 코인 본격 배치, 로고 살짝 수정         
  - [경훈] 두번째 미니게임 '두더지 잡기' 구현, 체력 게이지바 구현, 재진님과 Phaser 개발, 배경음악 소리 조정



</div>
</details>
<details>
<summary>12월 23일(수) - 우리들만의 규칙 설정</summary>
<div markdown="1">

# 12월 23일 (수) 미팅일지
**회의 내용 Summary**
- 어제 정한 프로토타입에 대하여 와이어프레임 세부 사항 조율(회원정보 수정 화면, 카테고리 필터링)
- git 이슈 탬플릿 제작과 규칙 정하기
- 규칙은 feature 브랜치 명명, milestone, issue, PR 규칙
- git flow 복습(동영상 녹화본 공유하기)
- git wiki를 어떻게 쓸지 생각해 보기. notion을 git wiki로 아예 처음부터 옮겨 작성할 것인가, 아니면 마지막에 wiki로 옮길 것인지)
- 동영상 녹화본 주소 [https://lovekey.pe.kr:5001/d/f/594174353673855023](https://lovekey.pe.kr:5001/d/f/594174353673855023)
**정해진 상세 규칙들**
- feature 브랜치 명명 규칙 -> feature/1-init-project 형식. 앞의 숫자는 issue 카드 넘버 참조.
- Milestone: 큰 분류만 적기.(ex: 로그인 기능 구현)
- issue: ex) [task] milestone보다 하위의 세부 작업, [meeting] xx월 xx일 meeting
- PR 규칙: 이름/milestone 큰 분류/feature/1-init-project
- Commit 규칙: 원활한 의사소통을 위해 한글로 작성.
- ex) #4-시퀄라이저로 스키마 생성/[상세 작업 내용]
**aws 주소들**
- S3 [http://4-scrapers.s3-website.ap-northeast-2.amazonaws.com](http://4-scrapers.s3-website.ap-northeast-2.amazonaws.com/)
- EC2 [http://52.79.228.106](http://52.79.228.106:5000/)
- RDS [scraper-database.combsimofxas.ap-northeast-2.rds.amazonaws.com](http://scraper-database.combsimofxas.ap-northeast-2.rds.amazonaws.com/)
**어떤 이슈가 있었는지, 어떻게 해결했는지 잊지 않도록 회고 작성하기**
- 클라이언트 github 페이지에 에 회고 project를 만들어 놓았음.
- 회고 주소: [https://github.com/codestates/4-scrapers-client/projects/2](https://github.com/codestates/4-scrapers-client/projects/2)
</div>
</details>
<details>
<summary>12월 24일(목) - UI Design과 API 문서</summary>
<div markdown="1">
# 12월 24일 (목) 미팅일지
**회의 내용 SUMMARY**
- 지난 회의 내용 리뷰
- 백엔드와 프론트엔드 일정 교류
- 변경된 규칙 교류
    - `commit`
    - `PR`
- Team Code Review 및 Design Review
- `PR` 진행 시 Git Network 확인
✅ **변경된 규칙**
- `commit` 진행 시 # 제거**
    - [IssueNumber] - [IssueTitle] / [Actual Processing Content]
    - 예) 4 - 시퀄라이저로 스키마 생성 / [상세 작업 내용]
- `PR` 진행 시 규칙 수정**
    - 기존
        - 1 Branch - 1 PR
        - [Name] / [Milestones] / Feature / [IssueNumber] - [Shortly TaskName]
    - 수정
        - 연관된 `branch` 작업일 경우, 마지막 `IssueNumber` 로 `PR`
        - 예) 금교중, 김란영 / API 엔드포인트, 컨트롤러 설계 및 API 문서 작성 / Feature/7 endpoint controller design
**Back-End Schedule**
- Schema 디자인 및 migration
    - sequelize ORM을 이용하여 테이블 관계 설정
    - Scraper DBdiagram: [**https://dbdiagram.io/d/5fc8931f3a78976d7b7e5408**](https://dbdiagram.io/d/5fc8931f3a78976d7b7e5408)
    - `seed`를 이용한 카테고리 테이블 설정
- VS code 디렉토리 구조 설계
    - /controllers
        - /newsSearch
        - /users
        - /index.js
    - /routes
        - /newsSearch.js
        - /users.js
- API 엔드포인트 설계와 문서작성
    - Scraper API 문서: [**https://app.gitbook.com/@david419kr/s/scraper/**](https://app.gitbook.com/@david419kr/s/scraper/)
**Front-End Schedule**
- 페이지 별 UI 완성하기
    - [x]  로고
    - [x]  메인 컬러 및 서브 컬러
    - [x]  폰트
    - [x]  카드 디자인
    - [x]  인풋 & 버튼 디자인
    - [x]  컴포넌트 레이아웃 잡기
- CSS 규칙 통일 하기
    - px 단위보다도 rem 단위로 맞추어서 크기 조절하기
    - 카드 컴포넌트들을 잘 배치할 수 있는 방법 고민하기
    - 위치를 맞출 때는 % 단위를 사용하기
    - 컴포넌트 별 구현 계획 말해보기
</div>
</details>
<details>
<summary>12월 28일(월) - Main Page(F) / 로그인&로그아웃(B) 구현</summary>
<div markdown="1">
# 12월 28일 (월) 미팅일지
**회의 내용 SUMMARY**
- 지난 주 Schedule 리뷰
- 백엔드와 프론트엔드 일정 공유
- `Merge` 룰 수정
- `Wiki` 업데이트 및 사용방법 공유
- `프론트엔드`에서 `Token` 요청과 `백엔드`에서 `Token` 을 어떻게 받을지
    (현재 `UI` 작업을 진행중이기에 차후에 `Token` 요청 방식 논의)
**변경된 규칙**
- `Merge` 규칙 변경
    - 변경이유
        - 작업 완료 후 `Merge` 상황일 때, 각 파트별 팀원들에게 공유를 한 후 작업을 진행해야하기 때문에 작업의 효율성이 떨어짐
    - 기존
        - 프론트엔드와 백엔드 팀원들 모두 모여서 코드리뷰 후 `Merge`
        - 시간 : Team Code Review 때  `Merge` 진행
    - 변경
        - 1차적으로 각 파트 팀원들끼리 코드리뷰 후 `Merger`
        - 2차적으로 Team Code  Review 시간에 프론트엔드와 백엔드 파트 팀원들에게  `Merge` 상황을 공유
**Back-End Schedule**
- DB 수정
    - `user` DB에 `refreshToken` 레코드 추가
- `Token` 유효성 검사를 위한 `Token`엔드포인트 추가 작성
- 로그인과 로그아웃 구현
- 회원가입과 회원탈퇴 구현
    - 회원가입시 `password`암호화를 위해 `bcrypt` 사용
**Front-End Schedule**
- Directory  및 React & Redux 환경 세팅
- `Main Page`의 Header 컴포넌트 UI & 기능 구현
    - 화면 크기 줄어들 때, Search 바가 같이 줄어들 수 있도록 구현
- `Main Page` 의 Card 컴포넌트 UI & 기능 구현
    - 화면 크기 줄어들 때, Card 컴포넌트의 크기가 줄어들지 않고, 아래 라인으로 떨어지게끔 구현
</div>
</details>
<details>
<summary>12월 29일(화) - Login&Logout UI(F) / 프로필 이미지 업로드(B) 구현</summary>
<div markdown="1">
# 12월 29일 (화) 미팅일지
**회의 내용 SUMMARY**
- 프론트엔드 의견 - 같은 페이지의 TASK는 웬만하면 한 사람이 작성하는 것이 좋을 것 같다.
- 내일 API가 어느 정도 진행 될 것 같으니 서로 deploy 해서 어느정도 잘 돌아가는지 맞춰보기.
- 위키에 잊지 않고 틈틈히 worklog 작성하기. 몰아서 쓰려고 하면 까먹는다!
**새로운 규칙**
- 수정할때는 `fix` 브랜치를 만들자. 형식은 기존과 같이. 다만 이름만 feature가 아니라 `fix`.
**오늘의 Backend 작업**
- 회원 탈퇴시 비밀번호와 token 인증을 하도록 변경.
- config를 json에서 js로 바꿔서 .env 사용 가능하도록 함.
- users 테이블을 수정하여 프로필 아이콘 url을 보관 할 수 있도록 함.
- `multer`를 이용하여 서버에 프로필 아이콘 업로드 기능 구현.
- GET으로 유저 정보를 받아올 수 있도록 작성.
- 유저 정보 변경 기능 구현(진행 중)
**오늘의 Frontend 작업**
- 헤더 마무리 작업 - CSS 수정 ( 반응형 CSS는 각 메뉴는 사이즈 그대로, 서치바만 길이 축소 )
- 헤더 마무리 작업 - 컴포넌트 분리 
기존: 헤더 하나의 컴포넌트에서 작업
현재: 각 컴포넌트 생성 ( Logo, Home, Scrap, Searchbar, SignIn, SignUp component )
- 헤더, 카드 컴포넌트 병합
- 로그인, 회원가입 모달창 구현
- 더보기 컴포넌트 UI 구현
- 기존 CSS 폰트, 컬러 변수화 시켜서 적용
</div>
</details>
<details>
<summary>12월 30일(수) - 유저 페이지&스크랩 페이지(F) / 버그 수정(B)</summary>
<div markdown="1">
# 12월 30일 (수) 미팅일지
**회의 내용 SUMMARY**
- 개발 문서 정리
    - 이소정 - `Technologies used`
    - 김란영 - `flowchart`
    - 금교중 - `final app view`
    - 이영모 - `ReadMe`
- 4월 5일의 발표는 어떻게 진행되는지 물어보기
- network 확인 시 `branch` 관리 잘 되고 있는 중
- Frontend에서 API 사용해서 연동하는 작업 진행하기
**작업 관련 내용**
- 저장소의 페이지 네비게이션은 메인 페이지와 같이 `더보기`로 구현하기.
- 카테고리를 입력하지 않고 저장 시 빈 문자열 보내기
- status 코드는 성공 시 `200`, 실패 시 `400`으로 통일
**오늘의 Backend 작업**
- 배포테스트 작업
- 회원정보 수정 작업 중 발생한 `Error` 해결
    - `name` 수정 시 변경이 안되는 `Error` 발생
    - 해결 : 패스워드 변경시 암호화(`bcrypt`)작업을 해야하는 조건에만 추가
- EC2 배포테스트 중 발생한 `버그` 해결
    1. 회원 프로필 사진 업로드 버그
        - Error 메세지 : `404 NOT Found`
        - 엔드포인트 수정(`/icon` → `/user/icon`)
    2. 회원 탈퇴 버그
        - 기존 : 회원 탈퇴 시 유저의 이메일을 제공(`req.body.email`)
        - 수정 : 회원 탈퇴 시 `token`의 정보를 받아(`token.email`) 패스워드 체크 후 삭제
- 소셜 로그인 구현 예정
    - `google` , `Facebook`
**오늘의 Frontend 작업**
- `회원가입 폼` UI / 유효성 검사 완성
- `user edit modal` 창 작업 진행 중.
- `scrap 저장소 카테고리` UI 구현 진행 중.
</div>
</details>
<details>
<summary>1월 4일(월) - 마무리 발표 작업 </summary>
<div markdown="1">
# 1월 4일 (월) 미팅일지
**회의 내용 SUMMARY**
- [scrap.ml](http://scrap.ml) 도메인 취득
- aws route53에 도메인 적용.
- 도메인 적용에 의해 클라이언트 주소가 바뀌었으니 그에 맞춰서 deploy 코드 수정
- 란영님께서 플로우차트 제작
- 영모님께서 발표 준비 ppt 제작
- 소정님께서 사용 스택 이미지 제작
- 저(금교중)는 gif로 실제 서비스 작동 영상 촬영
- 마지막으로 클라이언트의 스크랩 저장소 파트 마무리하기로.
</div>
</details>