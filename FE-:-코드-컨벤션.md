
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
* 남의 컴포넌트는 건들지 않기, 건든다면 말하고 건들기
* 추가 라이브러리 설치 시 말하기 


### Redux

* Action type : 변수 = "<파일명>/<변수명>"
* Reducer : CRUD 순으로 작성


### 비동기 통신 
* axios
* react-query

### Components
* import 순서 : 패키지 >  컴포넌트 > 커스텀 훅, CSS 컴포넌트 > 모듈(action creator) > CSS
* (dispatch, useParam, useNavigate 등 한 번만 선언하는 것) > useSelector > useState > useRef > useEffect 순으로 작성 
* stlyed-components는 최 하단에 작성

### CSS
* 작성 순서 (position , display, margin, padding, width, height)을 제일 상단에 작성

### 폴더 
* shared : cookie , token, api 세팅
* redux : config module폴더 ( 파일명은 api url 첫 단어 )
* page : Route 페이지 컴포넌트만 작성
* components : Route 페이지 명으로 폴더 생성 후 관련 컴포넌트만 작성
* repeat : 반복되는 컴포넌트
* custom : 커스텀 훅 작성
* elem : 가장 작은 단위에 컴포넌트 (버튼, input ...)
* image : 이미지 파일 
* data : 하드 코딩으로 저장하기로 한 데이터
### 라이브러리 설치
* yarn 통일