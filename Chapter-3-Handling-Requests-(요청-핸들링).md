# Chapter 3 Handling Requests (요청 핸들링)
includes...
- Go net/http 라이브러리 사용 방법
- Go net/http 라이브러리를 사용해 HTTP 설명
- 핸들러와 핸들러 함수에 대한 이해
- 멀티플렉서로 작업하는 과정
## 3.1 Go net/http 라이브러리
- 웹 앱 프레임워크: 그들만의 규칙과 패턴 포함
  - 이해하지 않고 무작정 사용시 카고 컬트 프로그래밍이 됨
    - 불필요하거나 해로울 수 있는 규칙에 대한 이해 없이 맹목적으로 이용/재사용
  - 카고 컬트 프로그래밍
    - 인터넷에서 찾은 코드가 어떻게 작동하는지 이해하지 않고 복사 붙여넣기
    - 코드를 변경하거나 확장할 수 없음
    - 프레임워크가 사용하는 특정 패턴이나 관례를 사용하는 이유를 이해하지 못한 채 웹 프레임워크 사용
- 웹 앱 개발은 프레임워크에 의존성을 가짐
  - 웹 앱 에 새로운 특징이 추가될 때 프레임워크에 대한 깊은 이해가 필요(프레임워크를 맞춤화할 수 있어야 함)
- 웹 앱 개발시 프레임워크에 대한 기반을 이해하고 만들 수 있어야 함
- Go 프로그래밍 언어는 표준 라이브러리 사용 : net/http, html/template
  - 이들에 대한 적절한 이해를 가지고 있으면, 패턴과 규칙이 왜 필요한지를 쉽게 알 수 있음
    - 위험성을 피할 수 있고, 명확함을 더해주며, 맹목적으로 패턴을 따르는 것을 방지
- net/http 라이브러리 구조는 두 개의 영역으로 구분
  - 클라이언트 : Client, Response, Header, Request, Cookie
  - 서버 : Server, ServerMux, Handler/HandleFunc, ResponseWriter, Header, Request, Cookie
- net/http 라이브러리는 서버에서 사용
## 3.2 Go를 통해 제공하기
- net/http 라이브러리는 HTTP 서버를 실행, 요청과 요청에 대한 응답
  - 멀티플렉서와 기본 멀티플렉서에 대한 인터페이스 제공
### 3.2.1 Go 웹 서버 
- 웹 서버를 생성할 수 있는 라이브러리 셋을 제공
- [예제 3-1](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_3_Handling_Requests/3_1_simplest/server.go)
- 서버를 생성하고 `ListenAndServe`를 호출하면 서버 실행
- 네트워크 주소가 비어있다면, 네트워크 인터페이스는 80 포트에서 동작
- 핸들러 매개변수가 `nil`이라면, 기본적으로 기본 멀티플렉서인 `DefaultServeMux` 사용
- [예제 3-2](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_3_Handling_Requests/3_2_configurable/server.go)
- Go는 서버 Struct를 제공, 서버 설정에서 이러한 Struct 정보 필요
### 3.2.2 HTTPS를 통해 제공하기
- HTTPS는 비밀번호나 신용카드 정보와 같은 민감한 정보가 공유될 때 이용
- 클라이언트와 서버 간 대화 정보를 암호화
- HTTPS는 SSL의 상단에 위차한 HTTP 레이어(실제 Transport Security layer)
- 웹 앱이 HTTPS를 통해 제공하려면 `ListenAndServeTLS` 함수를 이용
- [SSL, TLS, 그리고 HTTPS](https://github.com/dongsubkim/go-web-programming/issues/1)
- [예제 3-4](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_3_Handling_Requests/3_4_https/server.go)
  - cert.pem 파일은 SSL 인증서
  - key.pem은 서버를 위한 개인 키 
  - 실제 운영 시에는 인증 기관으로부터 SSL 인증서 획득 