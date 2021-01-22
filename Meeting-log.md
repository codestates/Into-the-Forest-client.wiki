## Into the Forest Meeting Note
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
<summary>1월 19일(화)</summary>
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
<summary>1월 20일(수)</summary>
<div markdown="1">

## 1월 20일 (수) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [윤지] SNS 공유 화면 정하기 
    - 미리보기 이미지 logo vs 캡쳐
    - 개별 페이지(엔드포인트) 생성 
  - [경훈] 새로 생성된 엔드포인트 비밀번호 추가 , 미니게임 브금, 미니게임 효과음(카드 뒤집기), 오브젝트 상호작용(화면 이펙트, 효과음)
    - 보너스 스테이지 검토 : 예시 - 쿠키런 보너스타임
  - [advanced] 모바일화 검토 (블루투스 키보드로 조작 가능한 상태임, 싱글모드만, 만약 한다면 IOS, 안드로이드 화면 고려 필요)
#### Conclusions
  - SNS공유 미리보기 이미지: 캡쳐, [advanced] 소셜기능(댓글, 좋아요 등)
  - 미니게임 '카드뒤집기' 브금 확정 (슬랙 공유)
  - 미니게임 '두더지 잡기' 두더지 등장 갯수 늘려나가기, 꽝은 뒤쪽에 나오기
  - 2단 점프 구현 완료. 점프대(스프링) or 발판 or 3단점프
#### To do
  - [소정] 개인/멀티 선택 페이지 구현, 포션/주캐릭터 만들기
  - [윤지] 카카오 공유하기 의견 취합하여 손보기, 미리보기 사이즈 늘리기 알아보기, 카카오 Oauth  + 장애물 이미지 만들기
  - [재진] Tile map 배치(발판, 장애물, 코인, 포션, 서브캐) 및 화면 전환 오브젝트 추가, 경훈님과 협업
  - [경훈] 두번째 미니게임 '두더지 잡기' 마무리 및 보너스 스테이지 검토(원래 위치로 돌아오기 등) , 2단 점프, 체력 게이지바 구현, 배경음악 소리 조정
</div>
</details>

<details> 
<summary>1월 21일(목)</summary>
<div markdown="1">

## 1월 21일 (목) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 
  - [경훈] 
  - [소정]
  - [윤지] 플레이어블 캐릭터 테두리 적용
#### Conclusions
  - 강아지 모델링, stage2 백그라운드 배경, 카드 앞면 배경, 폰트, 테두리 적용

#### To do
  - [전원]   
  - [소정] 모드 선택 컴포넌트 마무리, 이어지는 다른 컴포넌트 개발, 늑대, 포션
  - [윤지] 캐릭터 모델링 + 테두리, 나머지 리소스 마무리 작업
  - [재진] stage1 맵 마무리, stage3 맵 개발    
  - [경훈] 카드 게임 버그 수정, stage2 맵 개발

</div>
</details>

<details> 
<summary>1월 22일(금)</summary>
<div markdown="1">

## 1월 22일 (금) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 밤배경에 달이 따라다녔으면 함.
  - [경훈] 1.안드로이드폰으로 구동 시 경우 캐릭터 렌더링 버그 발생에 대한 수정 의견, 2.싱글모드 일때도 룸에서 렌더링(멀티모드 관련 코드 재활용). 3.자동달리기, 4.뼈다귀 먹을 때 효과음 추가
  - [소정] 포션 물약 (오렌지) 만들었고 색 의견제시. 음소거 기능 의견 제시함.
  - [윤지] 싱글모드 일 때는 화면비율 늘리자. 낮배경에 햇빛이 비추었으면 함.
#### Conclusions
  -1.싱글모드 일때도 룸에서 렌더링. 2.자동달리기 3.포션 색 및 타일 교체 4.멀티모드 시 화면 구성 합의(13인치모니터 렌더링시 사이즈 이쁘게 안나옴)
#### To do
  - [전원]   
  - [소정] 프레임 분(스토리설명페이지,캐릭터 선택) 리액트 사용 부분 코드 시작, 포션 색작업
  - [윤지] 소켓io채팅 서치 , 페이저 보너스게임 스타일 수정 
  - [재진] 스테이지 2, 스테이지3 타일맵 완성하기 , 포션, 타일맵 교체          
  - [경훈] 자동달리기(강아지,몬스터달리기), 카드게임 버그, 강아지 버그 해결하기, 서브캐릭 로직 , 싱글모드 렌더링 크기 

</div>
</details>

<details> 
<summary>1월 23일(토)</summary>
<div markdown="1">

## 1월 23일 (토) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 
  - [경훈] 
  - [소정]
  - [윤지] 
#### Conclusions
  - 
#### To do
  - [전원]   
  - [소정] 
  - [윤지] 
  - [재진]          
  - [경훈] 

</div>
</details>

<details> 
<summary>1월 24일(일)</summary>
<div markdown="1">

## 1월 24일 (일) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 
  - [경훈] 
  - [소정]
  - [윤지] 
#### Conclusions
  - 
#### To do
  - [전원]   
  - [소정] 
  - [윤지] 
  - [재진]          
  - [경훈] 

</div>
</details>

<details> 
<summary>1월 25일(월)</summary>
<div markdown="1">

## 1월 25일 (월) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 
  - [경훈] 
  - [소정]
  - [윤지] 
#### Conclusions
  - 
#### To do
  - [전원]   
  - [소정] 
  - [윤지] 
  - [재진]          
  - [경훈] 

</div>
</details>

<details> 
<summary>1월 26일(화)</summary>
<div markdown="1">

## 1월 26일 (화) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 
  - [경훈] 
  - [소정]
  - [윤지] 
#### Conclusions
  - 
#### To do
  - [전원]   
  - [소정] 
  - [윤지] 
  - [재진]          
  - [경훈] 

</div>
</details>
<details> 
<summary>1월 27일(수)</summary>
<div markdown="1">

## 1월 27일 (수) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 
  - [경훈] 
  - [소정]
  - [윤지] 
#### Conclusions
  - 
#### To do
  - [전원]   
  - [소정] 
  - [윤지] 
  - [재진]          
  - [경훈] 

</div>
</details>
<details> 
<summary>1월 28일(목)</summary>
<div markdown="1">

## 1월 28일 (목) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 
  - [경훈] 
  - [소정]
  - [윤지] 
#### Conclusions
  - 
#### To do
  - [전원]   
  - [소정] 
  - [윤지] 
  - [재진]          
  - [경훈] 

</div>
</details>
<details> 
<summary>1월 29일(금)</summary>
<div markdown="1">

## 1월 29일 (금) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 
  - [경훈] 
  - [소정]
  - [윤지] 
#### Conclusions
  - 
#### To do
  - [전원]   
  - [소정] 
  - [윤지] 
  - [재진]          
  - [경훈] 

</div>
</details>
<details> 
<summary>1월 30일(토)</summary>
<div markdown="1">

## 1월 30일 (토) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 
  - [경훈] 
  - [소정]
  - [윤지] 
#### Conclusions
  - 
#### To do
  - [전원]   
  - [소정] 
  - [윤지] 
  - [재진]          
  - [경훈] 

</div>
</details>
<details> 
<summary>1월 31일(일)</summary>
<div markdown="1">

## 1월 31일 (일) 미팅일지
### 회의 내용 SUMMARY
#### Proposal
  - [재진] 
  - [경훈] 
  - [소정]
  - [윤지] 
#### Conclusions
  - 
#### To do
  - [전원]   
  - [소정] 
  - [윤지] 
  - [재진]          
  - [경훈] 

</div>
</details>
