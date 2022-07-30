
Welcome to the FrontEnd wiki!
## StockHub 

### git commit

* 의미 없는 주석 & console.log 삭제 후 커밋

* 지정된 커밋 메세지 사용, 추가 내용 밑줄에 상세 설명 기록

* 수정 . message : 구조변경 등의 간단한 수정

* setting . message : 라이브러리 등 세팅

* fix . message : 에러 수정

* update_HTML . message : 전반적인 build up
* update_CSS . message : 전반적인 build up
* update_JS . message : 전반적인 build up


### 충돌 해결 
* 기본적으로 자신의 브런치에서만 작업
* 다른 사람이 담당하는 컴포넌트를 건들 경우 상의 후 커밋
* 자신이 담당하는 파일 외 충돌이 날 경우 해당 담당자와 상의 후 충돌 해결
* DEV pr전 DEV 브런치 pull 후 병합이 필요할 경우 병합 후 pr


### recoil

* client : client data 관리, 로그인 상태 등 사용자 행동에 따라 저장할 데이터
* server : server data 관리, 채팅 등 서버에서 받아 관리가 필요한 데이터


### 비동기 통신 & 상태관리
* recoil 
* axios
* react-query

### Components
* import 순서 : 패키지 >  컴포넌트 > 커스텀 훅 > 모듈(recoil key) > CSS
* (dispatch, useParam, useNavigate 등 한 번만 선언하는 것) > useSelector > useState > useRef > useEffect 순으로 작성 
* stlyed-components는 최 하단에 작성

### CSS
* 작성 순서 (position , display, margin, padding, width, height)을 제일 상단에 작성

### 폴더 
* Auth : 소셜 로그인 관련 주소 
* CSS :  CSS 파일
* shared : cookie , token, api 세팅
* state: recoil 상태관리 폴더 - client / server 폴더 위 목적에 맞게 분류
* page : Route 페이지 컴포넌트만 작성
* components : Route 페이지 명으로 폴더 생성 후 관련 컴포넌트만 작성 / repeat에 있는 컴포넌트에 하위 컴포넌트만 작성
* repeat : 반복되는 컴포넌트
* custom : 커스텀 훅 작성
* elem : 가장 작은 단위에 컴포넌트 GlobalStyle , 프로필 이미지
* image : 이미지 파일 (svg, png, webp 등... )
* data : 하드 코딩 및 dummy 데이터 


### 라이브러리 설치
* yarn 통일