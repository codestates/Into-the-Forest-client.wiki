## Into the Forest Worklog
<details>
<summary>송윤지</summary>
<div markdown="2">
<br>

![badge](https://img.shields.io/static/v1?label=Github&message=Youn-Ji&color=skyblue&style=for-the-badge&logo=github)  
- **Role** : Team member 
- **Position** : Back-end
- **Stack** : Typescript, NestJS, Sequelize, Socket-io, JWT, Multer, Kakao SDK(share, profile), AWS Route53, EC2, ELB
- **Works** :  
1. [**서버 구축**]

- Node.js 프레임워크 NestJS  와 Typescript를 사용해 초기 서버 구축
- Mysql 을 사용해 DB 구축
- NestJS 에서 제공하는 Sequelize Module 로 DB 연동
- Sequelize ORM  을 사용해 migration, seeder 파일 생성

2. [**Kakao SDK**]

- 카카오에서 제공하는 로그인 기능을 활용해 유저의 프로필 정보 수정
- 카카오에서 제공하는 메시지 기능을 사용해 링크 공유

3. [**Socket.io server**]

- 실시간 채팅, 멀티 룸, 화상 연결 등과 같이 다자간 연결을 요구하는 소켓 통신 구축

4. [**React-hooks & Redux & TypeScript**]

- 리액트 초기 라우팅 설정
- 소켓 통신을 사용하는 컴포넌트 관여 (채팅창, 화상 통신, 멀티룸 결과 화면 등)

5. [**게임** **리소스**]

- 주 캐릭터의 달리는 애니메이션 이미지 제작
- Phaser 속 미니게임 시작 알림창과 스테이지 별 결과 화면 디자인

6. [**CSS**]

- 멀티 룸 레이아웃
- 멀티 룸 내부 프로필 설정 모달
- 그 외 다수

</div>
</details>
<br>
<details>
<summary>안경훈</summary>
<div markdown="2">
<br>

![badge](https://img.shields.io/static/v1?label=Github&message=urusara13&color=dodgerblue&style=for-the-badge&logo=github)  
- **Role** : Team Leader  
- **Position** : Front-end
- **Stack** : Typescript, React, React Hooks, Redux, Phaser, Socket-io, WebRTC, simple-peer, styled-components, Toast, AWS Route53, CloudFront, S3
- **Works** :  
1. [**게임 제작 및 상세**]
    - 게임에 들어가는 모든 리소스를 팀원과 협력해서 제작 후 스테이지 제작
        - Stage1 ~ 3 까지의 구성이며, Stage1, 2 에는 각각 Bouns Stage가 있음
    - 게임의 리소스는 서버에서 가져오는 방식이고 게임 내부에서 사용하는 데이터는 게임 내부 데이터와 `React`와 같이 게임 외부와 통신이 필요한 데이터는 `Redux`로 데이터를 주고 받음
    - 멀티 모드의 게임 시작은 `socket.io` 소켓 통신을 통해서 모든 유저가 동시에 게임 시작
    - 게임이 끝나면 `Redux` 를 통해 결과화면, 랭킹등록 컴포넌트로 이동
    - 랭킹 등록 시스템에 기존의 REST API를 사용하지 않고 WebSocket과 Token을 활용

2. [**룸 구현, 소켓 통신**]
    - 사용자는 정원 4명의 룸을 만들어서 독립적인 공간으로 사용
    - 룸 안에서는 사용자끼리만 실시간 소켓통신을 통해 화상이나 채팅기능을 사용
    - 채팅시에 서버에 소켓 통신으로 데이터를 전송하고 서버는 브로드캐스트 응답으로 전송
    - 화상은 다자간의 피어 연결을 통해 각 사용자의 미디어 스트림을 나머지 피어들에게 전달
    - `React`의 특정 이벤트를 각 사용자의 socket ID 를 사용해 전달받을 사용자를 특정하고
    - 서버로부터 전달받는 실시간 소켓 데이터를 `Redux` 혹은 `Hooks` 를 통해 관리하고 전송

3. [**서버 배포**]
    - S3 / EC2 인스턴스 생성
    - 사용할 도메인을 구매 후 Route 53을 통해 DNS를 관리
    - 해당하는 도메인에 인증서를 발급받고 CloudFront와 S3를 연동
    - EC2 또한 해당하는 도메인의 서브 도메인을 사용하여 추가 인증서를 발급받고 ELB와 연동
    - 외부적으로는 CloudFront와 ELB간 HTTPS 통신을 하지만
        - `React` 내부의 소켓통신은 ELB에 올라간 리스너를 통해 실질적 통신은 TCP로 통신
        - 화상 채팅의 미디어 스트림도 RTCDataChannel 대신 TCP 웹소켓으로 통신
</div>
</details>
<br>
<details>
<summary>이소정</summary>
<div markdown="2">
<br>

![badge](https://img.shields.io/static/v1?label=Github&message=mnmms&color=00C7B7&style=for-the-badge&logo=github)  
- **Role** : Team member  
- **Position** : Front-end
- **Stack** : Typescript, React, React-Hooks, Redux, React-Router, styled-component, Photoshop, CSS, AWS Route53, CloudFront, S3
- **Works** :  


  * 리덕스 환경 구축 및 셋팅
  * 리액트 라우터 분리
  * 캐릭터, 스테이지 별 아이템 리소스 작업
  * 랜딩 페이지 구현
  * 싱글/멀티 선택 페이지 구현
  * 멀티(방 생성, 방 참가) 모달창 유효성 검사, UI 등 구현
  * 스토리 설명 슬라이드 형식 애니메이션 구현
  * 게임 설명 및 조작키 설명 페이지(버튼 트리거로 컴포넌트 구분) 구현
</div>
</details>
<br>
<details>
<summary>이재진</summary>
<div markdown="2">
<br>

![badge](https://img.shields.io/static/v1?label=Github&message=yeongbba&color=blue&style=for-the-badge&logo=github)  
- **Role** : Team member 
- **Position** : Front-end
- **Stack** : Typescript, React, React-Hooks, Redux, Phaser, Tiled map, styled-component,  CSS, AWS Route53, CloudFront, S3
- **Works** :  
1. [**게임 리소스**] 
    - 게임 맵 구현 및 배치하기 (Tile Map 에디터를 이용해 맵 만든 뒤 `Phaser`에 적용)
    - sound effect 작업
    - 배경, 캐릭터, 아이템 등 image 서치 및 작업
    - 스토리 구상 및 엔딩에 적용
2. [**컴포넌트 작업**]
    - 게임 캐릭터 선택 페이지 구현하기 (`Redux`, `React-Hooks`)
    - 솔로모드 시 받아온 결과를 이용. 닉네임 입력 가능한 랭킹페이지 구현하기 (`Redux`, `React-Hooks`)
    - 로딩페이지 구현하기 (`React-Hooks`, CSS 애니메이션 작업)
    - 엔딩페이지 구현하기 (`React-Hooks`, CSS 애니메이션 작업)
3. [**그 외 작업**]
    - 게임(팀) 로고 제작
</div>
</details>
<br>