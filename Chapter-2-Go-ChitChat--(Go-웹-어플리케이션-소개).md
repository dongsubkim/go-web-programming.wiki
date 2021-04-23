# Chapter 2 Go ChitChat  (Go 웹 어플리케이션 소개)

## 2.1 칫챗 어플리케이션
- 인터넷 포럼
- 중재자(Moderator): 포럼 관리자
- 칫챗(ChitChat) : 간단한 포럼
  - 사용자 로그인, 게시글 등록, 게시글 응답
  - 비등록 사용자는 게시글 읽기만 가능, 새로운 게시글 생성 불가
## 2.2 어플리케이션 디자인
- 칫챗 앱은 웹 앱의 전형적인 형태
  - 클라의 요청 > 서버 응답
  - 1. 클라에서 서버로 HTTP 요청을 보냄 2. 서버에서 HTTP 요청을 처리 3. 서버가 클라로 HTTP 처리 후 응다ㅂ
- 칫챗 앱의 로직은 서버에 존재
  - 클라가 서버에 요청시 서버가 허용하는 포맷 형태대로 데이터 전송
  - 서버가 응답해주는 HTML페이지에는 하이퍼링크 포함, 서버가 클라에 제공
- 칫챗의 형식: `http://<servername>/<handler-name>?<parameters>`
  - 서버 이름(servername): 칫챗 서버의 이름
  - 핸들러 이름(handler-name): 요청된 핸들러의 이름. 핸들러는 계층성 존재
    - 첫 번째 핸들러는 모듈이라고 함. 
    - 두 번째 모듈은 서브 모듈(submodule)이라고 함.
    - 말단 모듈에 다다를 때까지 핸들러 호출
- URL 쿼리(매개변수 parameters)를 이용해 핸들러에 정보 전달
- URL : `http://chitchat/thread/read?id=123` 
  - 서버에 요청 도착 > 멀티플렉서(multiplexer)가 요청 url 검사 > 요청에 맞는 핸들러와 연결
  - 핸들러는 데이터를 템플릿 엔진으로 넘겨줌.
  - 핸들러는 HTML로 생성된 템플릿을 이용해 다시 클라이언트로 반환
## 2.3 데이터 모델
- 대부분의 앱은 하나 혹은 그 이상의 형태의 데이터를 필요
- 칫챗: 데이터를 관계형 데이터베이스(relational database)에 저장
  - SQL을 이용해 데이터베이스와 상호작용
- 칫챗 데이터 모델
  - 유저(User) - 포럼의 유저 정보 표현
  - 세션(Session) - 유저의 로그인 세션 정보 표현
  - 스레드(Thread) - 포럼의 스레드를 표현
  - 게시글(Post) - 스레드 안에 있는 게시글을 표현
## 2.4 요청을 받은 후 요청을 처리
- [main.go](/dongsubkim/go-web-programming/blob/main/Chapter_2_Go_ChitChat/chitchat/main.go)
### 2.4.1 멀티플렉서
- 멀티플렉서(net/http `http.NewServeMux()`) 생성 > 요청을 핸들러에게 전달
- 핸들 함수(HandleFunc)를 이용해 URL과 핸들러 연결 : `mux.HandleFunc("/", index)` 
  - 핸들 함수: 첫번째 매개변수 URL, 두번째 맥변수 핸들러 이름
- 핸들러와 핸들 함수가 동일하지 않지만 결국 같은 결과
### 2.4.2 정적 파일 제공
- 멀티플렉서를 이용해 정적 파일 제공 > `FileServer`함수 이용
  - 디렉토리에 존재하는 파일을 핸들러가 제공할 수 있게 함
### 2.4.3 핸들러 함수 만드리
- 핸들러 함수는 Go함수로 첫 번째 매개변수로 `ResponseWriter`, 두 번째 매개변수로 `Request`
- html/template 표준 라이브러리에 정의된 `Template`구조 이용
- 핸들러 함수 정의가 `main.go`에 포함되어 있지 않음
- 핸들러 함수는 여러 다른 파일에 분리하여 저으이
### 2.4.4 쿠키를 사용한 접근 제어
- 칫챗: 접근 가능한 공개 페이지, 로그인 사용자만 접근할 수 있는 개인 페이지
- 로그인 했을 때 추후 요청 시 쿠키 사용
  - 쿠키: 클라에 전송되어 브라우저에 저장되는 정보
  - 사용자 인증이 되었을때 쿠키를 사용자에 전송
- 인증 핸들러 함수는 [`route_auth.go`](/dongsubkim/go-web-programming/blob/main/Chapter_2_Go_ChitChat/chitchat/route_auth.go)에 정의
- 인증 처리: 사용자가 존재하는지, 사용자 정보가 암호화 되었는지를 처리하는 핸들러 필요
- 사용자가 인증된 상태라면 `user.CreateSession`을 통해 세션 구조 생성
  - `Uuid` 필드는 무작위로 생성한 유니크 ID
  - 필요시 브라우저에 UUID값 저장
- 세션 정보 구성 후 `Cookie` 구조 생성
  - `Name`: 임의로 정하는 이름
  - `Value`는 브라우저에 저장된 유일한 값
  - `HttpOnly` 필드 설정 > HTTP나 HTTPS가 쿠키에 접근할 수 있도록
  - 응답 헤드를 고려해 쿠키를 추가하기 위해 `http.SetCookie(writer, &cookie)`
- 브라우저에 쿠키가 있다면 로그인 유무와 상관 없이 핸들러 함수를 이용해 쿠키 정보를 검사 가능
- [`util.go`](/dongsubkim/go-web-programming/blob/main/Chapter_2_Go_ChitChat/chitchat/util.go)의 `session`을 이용해 쿠키 검사
  - 쿠키가 존재하지 않으면 유저가 로그인 X
  - 쿠키 존재 > 세션 ID가 데이터베이스를 존재하는지 검사
## 2.5 템플릿을 이용한 HTML 생성 응답
- 템플릿 파일은 여러개로 나뉘어진 조각 형태의 파일
- 명령어가 액션(action)되면 템플릿 엔진은 Mustache나 CTemplate과 같은 동작
  - 동작이 일어나면 HTML에 정의된 {{와 }} 사이에 어노테이션(annotation)정보가 추가
- 템플릿 파일 해석 > `ParseFiles`함수를 이용해 템플릿 파일 생성
- 템플릿이 해석되고 나면 결과를 얻기 위해 `Must` 함수 이용
  - `templates := template.Must(template.ParseFiles(private_tmpl_files...))`
- 텍스트가 `{{ define "layout" }}`로 시작하면 템플릿 텍스트 시작, `{{ end }}`는 레이아웃 템플릿이 끝남을 의미
- [레이아웃 템플릿 파일](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_2_Go_ChitChat/chitchat/templates/layout.html)
  - 템플릿을 포함하도록 두 개의 액션으로 정의
  - 각 액션 정의의 끝 부분에 보면 점(.)이 추가 > 점은 데이터를 내부 템플릿으로 전달
- 템플릿 이름과 템플릿 파일명은 같을 필요는 없음
- 템플릿이 실행된다는 의미는 데이터와 템플릿을 합쳐 콘텐츠를 얻는 다는 의미 > HTML 콘텐츠 생성
### 2.5.1 정리하기
- 반복작업을 줄이기 위해 `generateHTML`을 사용
- `generateHTML(w http.ResponseWriter, data interface{}, fn ...string)`
  - `data` 매개변수는 비어 있는 인터페이스 > 모든 타입을 받아들일 수 있음
  - Go는 대개 정적인 타입 프로그래밍 언어
  - Go는 인터페이스를 이용해 유연하게 다른 타입을 수용
  - Go에서 인터페이스는 메소드의 집합이나 다른 타입을 만들 때 사용
  - 비어 있는 인터페이스는 빈 집합을 의미, any 타입은 빈 인터페이스를 의미 >> 어떤 타입의 데이터는 함수로 전달 가능
- 매개변수의 세개의 점(...) > 가변(variadic) 함수
  - 마지막 가변 매개변수를 통해 0개 시앙의 템플릿 파일을 입력으로 전달 받
  - 템플릿 파일의 개수를 제한하지 않음
  - 가변 함수의 마지막 매개변수는 가변 매개변수로 선언
## 2.6 PostgreSQL 설치
## 2.7 데이터베이스 접속
- `data` 서브 디렉토리 생성 > [`thread.go`](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_2_Go_ChitChat/chitchat/data/thread.go) 파일 생성
  - 패키지 이름이 `data`
  - 사용할 때 `data.Thread`와 같이 선언
- [`data.go`](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_2_Go_ChitChat/chitchat/data/data.go)에 DB와 관련된 전역변수(`sql.DB`) 설정
- `init`함수는 앱이 실행될때 Db를 초기화
- 지금까지 데이터 테이블과 데이터베이스 연결 요청을 위한 데이터베이스 커넥션풀(connection pool)을 정의함
- 스레드 구조와 스레드 테이블간에 상호작용이 일어날 때마다 함수를 만들어 사용
- 스레드 구조가 데이터베이스 테이블로 접근하는 단계
1. 데이터베이스 커넥션 풀을 이용해 데이터베이스 접속
2. SQL 쿼리를 데이터베이스에 보내면, 데이터베이스가 한 개 이상의 열(rows)을 반환
3. struct 생성
4. 리턴 받은 열을 순회
- 데이터베이스로 받은 데이터 > struct으로 변화 > 템플릿 생성시 점(.)으로 데이터 전송
- named 필드에 접근 가능 > 점(.) 다음 대문자로 시작하는 필드 이름
- 점(.)뒤에 메소드 이름으로 메소드 사용 가능
## 2.8 서버 실행
- 멀티플렉서가 서버에 붙음 > 서버 구조를 만들고 `ListenAndServe` 함수 호출
- `go build` > 실행 가능한 바이너리 생성 (chitchat 파일 생성)
- `./chitchat` > 서버 실행
## 2.9 마무리
- 전체적인 흐름
1. 클라이언트 요청을 서버에 전송
2. 멀티플렉서가 응답을 받고, 적절한 핸들러로 연결
3. 핸들러가 요청 처리
4. 데이터가 필요하면 하나 이상의 데이터 구조(모델)이며, 구조에 들어갈 데이터는 데이터베이스 내에 위치
5. 모델은 함수가 실행이 되거나 데이터 구조의 메소드가 실행이 되었을 때 데이터베이스에 연결을 가짐
6. 처리가 완벽하게 되었다면 핸들러가 템플릿 엔진을 실행, 때로는 모델로부터 얻은 데이터 전송
7. 템플릿 엔진은 템플릿 파일을 해석해서 템플릿 파일을 만듬. 데이터와 템플릿을 합쳐서 HTML을 생성
8. 생성된 HTML은 다시 클라이언트로 응답
## 2.10 요약
- 요청을 받고 요청을 처리하는 것은 웹 앱에서 중요
- 멀티플렉서는 HTTP가 정확한 핸들러에 연결될 수 있도록 재지시, 이때 핸들러는 정적 파일 처리
- 핸들러 함수는 첫 번째 매개변수로 ResponseWriter를 취하고, 두 번째 매개변수로 Request에 대한 포인터를 취함
- 쿠키는 접근 제어를 위한 매커니즘에 사용
- HTML응답은 템플릿 파일에 대한 해석 결과를 생성, data는 HTML data를 제공해 줌. 결국 브라우저가 응답을 받음
- 관계형 데이터베이스에 있는 영속 데이터에 대한 질의늰 SQL을 이용, SQL 질의시 sql 패키지 이용
