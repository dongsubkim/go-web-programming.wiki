# Chapter 4 Processing Requests (요청 처리)
includes ... 
- Go를 이용한 요청과 응답
- Go를 이용한 HTML 폼 처리
- `ResponseWriter`를 이용해 클라이언트에게 다시 응답 보내기
- 쿠키를 이용한 작업
- 쿠키를 이용한 플래시 메시지 구현

## 4.1 요청과 응답
- 요청과 응답 구조
  1. 요청과 응답 줄
  2. 0 또는 그 이상의 헤더 필드
  3. 빈 줄
  4. 선택적으로 메시지 몸체가 옴
### 4.1.1 요청
- 요청 구조에 대한 표현은 클라이언트가 보낸 HTTP 요청 메시지
- HTTP 요청은 오로지 텍스트만을 표시
- 중요 항목: 
  - URL
  - Header
  - Body
  - Form, PostForm, MultipartForm
- 요청 시 쿠키 접근, URL 참조, 요청 메소드 확인 가능
- 요청은 서버에 요청하거나 사용자로부터 요청을 받을 수 있음
### 4.1.2 요청 URL
- 요청 URL 필드는 URL에 대한 표현, 요청 라인의 부분
- URL 필드는 URL을 가리키며, URL에 대한 여러 필드 [구조](https://pkg.go.dev/net/url#URL):
```go
type URL struct {
	Scheme      string
	Opaque      string    // encoded opaque data
	User        *Userinfo // username and password information
	Host        string    // host or host:port
	Path        string    // path (relative paths may omit leading slash)
	RawPath     string    // encoded path hint (see EscapedPath method)
	ForceQuery  bool      // append a query ('?') even if RawQuery is empty
	RawQuery    string    // encoded query values, without '?'
	Fragment    string    // fragment for references, without '#'
	RawFragment string    // encoded fragment hint (see EscapedFragment method)
}
```
- URL의 일반적인 형태: `scheme://[userinfo@]host/path[?query][#fragment]`
- 스키마에 이어서 입력하는 URL은 슬래시로 시작하지 않음 : `scheme:opaque[?query][#fragment]`
- 클라이언트에서 서버로 URL 쿼리를 이용해 정보를 전달
- 로쿼리(RawQuery) 필드는 실제 쿼리 문자열을 통해 정보 제공
- 요청 받은 URL로부터 키-값을 얻으려면 URL을 분석(parse)해 주어야 함
- 브라우저에서 요청을 하였다면 URL에서 프래그먼트(fragment field)를 추출할 수 없음
  - 프래그먼트는 서버에 전송되기 전에 브라우저에 의해 벗겨짐
  - 브라우저는 모든 것을 요청하지 않음
  - 요청은 서버에서만 수행되지 않음. 클라이언트에서도 수행
### 4.1.3 요청 헤더
- 요청과 응답 헤더는 헤더 타입에 기술
- 헤더 타입은 HTTP 헤더상에서 키-값 쌍에 대한 표현
- 헤더에는 4개의 메소드 존재
- 주어진 키를 이용해 키-값 쌍에 대한 add, delete, set, get에 대한 동작 허용
- 헤더는 키를 가지는 맵(map) 형태, 문자영과 값으로 이러어진 문자열 조각(slice)
- 키를 설정하면 값에 대한 빈 문자열 조각이 생성
- 첫 번째 조각에 보면 새로운 헤더 갑이 위치, 주어진 키에 대해 새로운 헤더 값을 추가하려면 새로운 엘리먼트(element)를 이미 존재하는 문자열 조각에 추가
- [예제 4-2](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_4_Processing_Requests/4_2_header/server.go)
  - 만약 Header를 직접적으로 참조하려면, 헤더의 Get메소드를 이용, 콤마로 구분된 값 목록을 얻을 수 있음
### 4.1.4 요청 본문
- 요청과 응답 몸체는 몸체 필드(body field)로 표현, 몸체 필드는 `io.ReadCloser`인터페이스 이용
- 몸체 필드는 `Reader`인터페이스와 `Closer` 인터페이스로 구성
- `Reader`: 인터페이스, `Read` 메소드 포함. 
  - `Read`메소드: 바이트 조각을 취하며 읽은 바이트를 숫자로 반환해주거나 반환해 주지 못할 경우 에러 출력
- `Closer`: 인터페이스, `Close` 메소드 포함
  - `Close` 메소드: 매개변수 이용 안함. 에러 발생시 에러 메시지 반환
- 요청 몸체(Body field)에 대한 콘텐츠를 읽으려면 몸체 필드의 Read 메소드 호출
- [예제 4-3](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_4_Processing_Requests/4_3_body/server.go)
  - 첫 번째로 어떻게 읽을지를 결정
  - 콘텐츠 길이만큼의 바이트 배열(byte array)를 만듦
  - Read 메소드를 이용해 바이트 배열에 대한 읽기 수행
  - 테스트 하려면 POST 요청을 서버에 보냄 > GET 요청은 메시지 몸체를 포함하지 않기 때문
  - 보통 POST 요청은 브라우저를 통해 진행, cURL 같은 커맨드 라인 도구도 사용 가능
  - 보통 폼을 있는 그대로 읽기 원하지 않음 > Go가 FormValue나 FormFile 같은 POST폼에 대한 값을 추출할 수 있는 기능을 제공
## 4.2 HTML 폼과 Go
- 종종 POST 요청은 HTML 폼에 대한 폼 내부에 선언, 이러한 내용이 POST 요청으로 서버에 요청
- `<form>` 태그 내부에 폼 엘리먼트 위치, 데이터는 사용자가 폼 요청 버튼을 선택할 때 서버로 전달
- 데이터는 서버로 전송될 때 HTTP POST를 요청 > 요청에 대한 몸체를 교체
- 데이터 형식: HTML 폼 데이터는 항상 키-값 쌍으로 보내짐
  - POST 요청을 브라우저로 받고 받은 데이터를 해석하여 키-값 쌍으로 추출
- POST 요청을 통해 키-값 쌍 형식으로 보낼 때는 HTML폼 컨텐츠에 타입이 명시되어 있어야 함
  - `enctype` 속성으로 이용
  - 기본값은 `application/x-www-form-urlencoded`
    - 브라우저는 최소한 이 타입에 대한 요청 지원
    - HTML5 는 이에 더해 `text/plain` 값 지원
  - `application/x-www-form-urlencoded`로 설정 시 
    - 브라우저는 HTML 폼 데이터를 긴 쿼리 문자열로 인코딩
    - 이름-값 쌍으로 만들고 이러한 연결은 앰퍼샌드(ampersand) & 를 이용
    - 이름과 값은 등호(=)로 구분
  - 다른 값으로 `multipart/form-data` 설정 가능
    - 이름-값 쌍이 MIME 메시지로 전환
  - 간단한 텍스트 데이터를 보내는 경우 URL로 인코딩한 형식이 나음
    - 간단하게 효과적이고 처리에 대한 부담도 적음
  - 파일 업로드와 같이 큰 데이터를 보내야 하는 상황이라면 multipart-MIME 폼으로
  - 특히 Base64 인코딩으로 텍스트를 바이너리 형태로 보낼 수 있음
### 4.2.1 폼
- 요청 시 함수는 URL이나 폼에 대한 몸체에서 데이터를 추출
- 데이터는 키-값 쌍으로 이루어짐, 보통 POST 요청에서 얻음
- 일반적인 알고리즘: 
1. 요청 해석을 위해 `ParseForm` 또는 `ParseMultipartForm`을 호출
2. 폼에 접근한다면, PostForm 또는 MultipartForm 필드를 고려해 접근
- [예제 4-4](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_4_Processing_Requests/4_4_form/server.go)
- `ParseForm`으로 입력 요청 해석 후 `r.Form` 폼 필드로 접근
- [HTML 파일](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_4_Processing_Requests/4_4_form/client.html) : `hello` 키 값이 URL과 폼 모두 존재
  - `hello: [dongsub kim world]`
  - 폼 구조는 맵(map), 키는 문자열, 값은 여러 문자열 조각
  - 맵은 정렬하지 않음
### 4.2.2 PostForm
- 폼과 URL이 동일한 키라면, 나열된 여러 값 중 URL 값을 우선
- `PostForm` 필드 이용시 URL이 아닌 폼에 대한 키-값 쌍을 제공
- 콘텐츠 타입을 `multipart/form-data`로 변경
  - URL에 대한 키-값 쌍만을 얻고, 폼의 키-값 쌍은 얻지 못함
  - PostForm 필드는 오로지 `application/x-www-form-urlencoded`만을 지원
  - multipart 키-값 쌍을 메시지 몸체로부터 얻으러면 `MultipartForm` 필드를 이용해야함
### 4.2.3 MultipartForm
- 요청 구조에 대한 `ParseForm` 메소드 대신에 요청에 대한 폼 필드 이용
- `ParseMultipartForm` 메소드와 `MultipartForm` 필드를 사용 
- `MultipartForm` 필드는 오로지 폼에 대한 키-값 쌍을 포함
- `&{map[hello:[dongsub kim] post:[456]] map[]}`
  - 값이 반환되면 더 이상 맵 구조는 아님, 두 개의 맵을 포함
  - 첫 번째 맵은 키로 이루어진 문자열과 문자열 조각
  - 두 번째 맵은 비어있
- 요청에 대한 메소드 중 FormValue 메소드는 폼 필드와 같이 키-값 쌍에 쉽게 접근할 수 있음 (특정 키는 제외)
- `ParseForm`이나 `ParseMultipartForm`메소드는 호될 필요 없음(`FormValue`에서 처리)
- `FormValue` 메소드는 오직 첫 번째 값만 탐색
- `FormValue`와 `PostFormValue` 메소드는 `ParseMultipartForm` 메소드를 호출
- 클라이언트 폼이 `multipart/form-data` 일때 값을 얻으려면 `FormValue` 또는 `PostFormValue` 메소드 사용
- `MultipartForm` 메소드 호출을 통해서는 값을 얻을 수 없음
- Form, PostForm 그리고 MultipartForm 필드 간에 비교

필드 | 호출해야 할 메소드 | URL 키-값 쌍 | 폼 키-값 쌍 | 인코딩된 URL (콘텐츠 타입) | Multipart (콘텐츠 타입)
--- | --- | :-: | :-: | :-: | :-:
Form | ParseForm | v | v | v | -
PostForm | Form | - | v | v | -
MultipartForm | ParseMultipartForm | - | v | - | v
FormVale | NA | v | v | v | -
PostFormValue | NA | - | v | v | -

### 4.2.4 파일
- 파일 업로드를 하면 폼 enctype을 `multipart/form-data` 방식으로 설정
- [예제 4-5](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_4_Processing_Requests/4_5_formfile)
- `ParseMultipartForm` 메소드를 호출 > `MultipartForm` 필드의 `File`필드에서 `FileHeader`를 가져와 `Open` 메소드 호출
- `FormFile` 메소드를 이용해 업로드된 파일 사용 가능
  - 키가 주어지면 첫 번째 값을 반환
  - 업로드할 파일이 하나뿐인 경우 더 빠름
  - `ParseMultipartForm` 메소드는 호출 X
  - 파일과 파일 헤더를 동시에 반환

### 4.2.5 JSON 본문에 대한 POST 요청 처리
- POST 요청을 통해 JSON 데이터를 얻고자 한다면, 앵귤러 클라이언트의 `ParseForm` 메소드나 Jquery 라이브러리를 이용해 이러한 데이터를 얻을 수 있음
- 이런 클라이언트 프레임워크는 POST 요청을 인코딩 처리
  - Jquery의 POST 요청은 HTML 폼과 같은 application/x-www-form-urlencoded(헤더 콘텐츠 타입) 방식으로 인코딩 처리
  - 앵귤러의 POST 요청은 `application/json` 방식으로 인코딩
  - Go는 `ParseForm` 메소드를 이용해 폼을 해석하고 `application/json`은 받아들이지 않음
## 4.3 ResponseWriter
- 클라이언트에 응답을 해주려면 `Response` 구조를 만들고 구조 내 응답할 데이터 설정
- 클라이언트에 응답해 주기 위해 `ResponseWriter` 이용
- `ResponseWriter`: 인터페이스, 핸들러가 HTTP 응답을 만들 때 사용
  - `ResponseWriter`의 실제 구조는 비노출 구조인 `http.response`
  - 비노출이기 때문에 직접적으로 호출해 사용할 수 없고 ResponseWriter 인터페이스를 통해서만 사용 가능
  - 세 개의 메소드: Write, WriteHeader, Header
### 4.3.1 ResponseWriter로 쓰기
- `Write` 메소드는 바이트 배열을 취하고 HTTP 응답에 대한 몸체로 쓰기를 수행
- 헤더가 `Write`가 호출되기까지 콘텐츠 타입이 없다면, 첫 512 바이트 데이터에 대한 만큼만 콘텐츠 타입으로 감지해 사용
- [예제 4-8](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_4_Processing_Requests/4_8_write)
  - `curl -i 127.0.0.1:8080/write`으로 확인
  - 콘텐츠 타입을 설정하지 않았지만 콘텐츠 타입이 적절히 감지되고 설정됨
- `WriteHeader` 메소드는 어떤 헤도도 쓰기(`Header`를 이용해야 함)를 수행하지 않음
  - 그러나 HTTP 응답에 대한 상태 코드를 표현하기 위해 정수를 취함
  - HTTP 응답을 상태 코드로 응답해 줌
  - 이 메소드가 호출되고 나면, 여전히 `ReponseWriter`가 쓰기 동작을 하고 있을 수 있음
  - 이 메소드를 호출하지 않으면 기본적으로 `Write` 메소드를 호출하며 200 OK 응답 코드 전송
- `WriteHeader` 사용법 : 에러 코드를 반환, API나 정의한 인터페이스를 통해 쓰기를 수행, 501데 대한 미구현 상태 코드 반환 등
  - 재시지의 동작에 관한 것들, 상태 코드 302에 해당 `headerExample`
  - 헤더가 `Location`이라는 이름으로 추가되고 원하는 위치로 재지시
  - 상태 코드 전에 `Location` 헤더가 추가됨
  - `WriteHeader`는 호출 후에 헤더에 수정이 일어나는 것을 막아주기 때문
- `ResponseWriter`를 직접적으로 이용 `jsonExample`
  - 클라이언트에게 JSON 응답을 줌
  - 콘텐츠 타입을 `application/json`으로 지정한 헤더를 사용한다면 `ResponseWriter`가 JSON 문자열을 만듬
## 4.4 쿠키
- 쿠키를 이용해 세션과 지속적으로 사용할 수 있는 세션 활용
- 쿠키: 클라이언트에 저장되는 작은 정보
  - 서버가 HTTP 응답 메시지를 통해 보내 온 메시지를 이용
  - 클라이언트가 HTTP 요청을 서버에 보낼 때마다 쿠키도 함께 전송
  - 쿠키는 HTTP가 상태를 가지지 않는(state-less) 문제를 극복하기 위한 용도로 설계
- 쿠키 종류: 서드 파티 쿠키, 좀비 쿠키(zombie cookies), 슈퍼 쿠키(super cookies) 등
  - 일반적으로 두 종류
  - 세션 쿠키(session cookie)
  - 영속 쿠키(persistent cookies) > 다양한 변형 타입 존재
### 4.4.1 Go에서 쿠키 사용하기
```go
type Cookie struct {
	Name  string
	Value string

	Path       string    // optional
	Domain     string    // optional
	Expires    time.Time // optional
	RawExpires string    // for reading cookies only

	// MaxAge=0 means no 'Max-Age' attribute specified.
	// MaxAge<0 means delete cookie now, equivalently 'Max-Age: 0'
	// MaxAge>0 means Max-Age attribute present and given in seconds
	MaxAge   int
	Secure   bool
	HttpOnly bool
	SameSite SameSite
	Raw      string
	Unparsed []string // Raw text of unparsed attribute-value pairs
}
```
- 필드 설정이 만료되지 않았다면, 쿠키는 세션이거나 일시적으로 사용하는 쿠키
- 세션 쿠키: 브라우저가 닫히면 브라우저에서 제거
- 영속 쿠키: 영속성이 있어 브라우저가 닫혀도 제거되지 않음
- 만료 시간 설정 방법 두 가지
  - Expires 필드 이용: 쿠키가 만료되는 시점
  - MaxAge 필드 이용: 브라우저에서 생성되고 나서 얼마만큼 지속할 것인지
  - HTTP 1.1 에서는 Expires는 더 이상 사용하지 않고 MaxAge를 사용
  - 그러나 거의 대부분의 브라우저에서는 Expires를 여전히 지원
  - MaxAge의 경우 MS Explorer 6, 7, 8에서 지원되지 않음
  - 두 가지 모두 이용해 모든 브라우저에서 지원되도록 하는게 실용적인 해결책
### 4.4.2 브라우저로 쿠키 전송
- 쿠키는 쿠키를 사용하지 위한 문자역 메소드 존재
- 이 메소드는 직렬화(serialization)된 쿠키를 반환
- 반환된 결과는 `Set-Cookie` 응답 헤더에서 설정
- [예제 4-13](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_4_Processing_Requests/4_13_cookie/server.go)
- `Set` 메소드를 이용해 첫 번째 쿠키를 추가, `Add` 메소드는 두 번째 쿠키를 추가
- 간단하게 `SetCookie`함수를 net/http 라이브러리를 호출해 사용 가능 (참초를 이용해 쿠키 전달)
### 4.4.3 브라우저로부터 쿠키 얻기
- 클라이언트의 쿠키 탐색 예제 4-13의 `getCookie`
- Go는 요청 시 쿠키 메소드를 제공
  - 해당 이름으로 명명된 쿠키를 검색 후 없으면 에러 발생
  - 단일 값만 반환
  - 모든 값을 얻고자 한다면 모든 쿠키를 Go 슬라이스(slice)로 검색
- Expires 나 MaxAge를 설정하지 않아 브라우저를 닫을 경우 쿠키 삭제
### 4.4.4 플래시 메시지를 위한 쿠키 사용하기
- 최신의 쿠키 기술, 짧은 정보성 메시지를 사용자에게 보여주기
- 일시적이지만 특정 상태를 보여 주어야 할 때 > 일시적인 메시지를 플래시 메시지(flash messages)라고 함
- 플래시 메시지를 구현하는 많은 방법 존재: 흔한 방법 중 하나는 페이지가 갱신될 때 플래시 메시지를 저장하고 세션 쿠키를 제거
- [예제 4-17](https://github.com/dongsubkim/go-web-programming/blob/main/Chapter_4_Processing_Requests/4_17_cookie_flash/server.go)
  - `setMessage` : 메시지를 Base64 URL로 인코딩 > 쿠키 값이 헤더에서 URL로 인코딩 되어야 하기 때문
  - `showMessage` : 쿠키를 찾고 못 찾으면 에러 메시지
    - 쿠키 찾고 메시지 발견하면:
    1. 동일한 이름에 대한 쿠키를 만듬. 그러나 MaxAge를 음수로 설정, 과거에 있던 것과 동일한 값으로 설정
    2. `SetCookie`를 이용해 쿠키를 브라우저에 전송
  - 기존에 존재하던 쿠키를 교체 > 쿠키를 필히 제거
  - 문자열을 해독해 표시
## 4.5 요약
- Go는 HTTP 요청을 표현하기 위해 다양한 구조(struct)를 사용하고 이를 이용해 요청으로부터 데이터를 추출
- Go 요청 구조는 3개의 필드: Form, PostForm, MultipartForm 
  - 요청에 대한 다른 데이터를 추출할 수 있는 방법 제공
  - `ParseForm`, `ParseMultipartForm` 호출
- 폼은 URL과 HTML 폼으로부터 얻은 인코딩된 URL 데이터 사용
  - PostForm은 오직 HTML 폼의 데이터에 대한 인코딩된 URL 데이터에 사용
  - MultipartForm은 URL이나 HTML 폼으로 받은 데이터를 고려할 때 사용
- 클라이언트에 다시 데이터를 되돌려 주기 위해 Writer 헤더와 몸체 데이터 쓰기를 수행 > `ResponseWriter` 사용
- 클라이언트의 영속 데이터를 위해 `ResponseWriter`를 이용해 쿠키 전송
- 쿠키는 플래시 메시지에 사용