# Chapter 5 Displaying Content (콘텐츠 적재)
includes ... 
- 템플릿과 템플릿 엔진
- Go 템플릿 라이브러리 text/template과 html/template
- 액션, 파이프라인 그리고 템플릿에서 함수
- 중첩 템플릿과 레이아웃
## 5.1 템플릿과 템플릿 엔진
- 템플릿 엔진: 데이터와 템플릿을 합쳐 HTML 페이지 생성
- 핸들러는 템플릿 엔진을 호출 > 데이터와 템플릿을 합쳐 HTML 생성 > 클라이언트에 HTML 결과 반환
- 웹 템플릿 엔진은 SSIs(server-side includes)에서 발전
  - SSIs에서 PHP, ColdFusion 그리고 JSP와 같은 웹 프로그래밍 언어 파생
  - 템플릿 엔진에 대한 표준은 없음, 이미 존재하는 템플릿 엔진들도 만든 목적에 따라 사용법도 크게 다름
- 템플릿 엔진: 크게 두가지 유형 존재
  - 로직 최소화 템플릿 엔진(Logic-less template engines)
    - 동적 데이터는 템플릿에 전달돼 명시화된 기호(placeholders)가 실제 데이터로 대체
    - 어떠한 로직도 처리를 진행하지 않고 문자열 대체 역활만
    - 명백하게 표현과 로직이 분리되어 있고, 로직은 핸들러에서만 처리
    - 로직이 적어 적은 처리를 수행해 표시 속도가 빠름
    - 머스태시(mustache)와 같은 템플릿 엔진은 사용하는 로직이 적으며 이를 위해 조건이나 루프를 해시태그로 처리
    - 로직 최소화 템플릿 엔진은 실용적이지 못하고 핸들러에 화면 표시와 로직을 과중시키는 단점
  - 내장 로직 템플릿 엔진(Embedded Logic template engines)
    - 프로그래밍 언어 코드는 템플릿 내부로 삽입될 수 있으며, 템플릿 엔진에 의해 실행 가능
    - 템플릿 엔진에 로직이 삽입될 수 있기 때문에 매우 강력
    - 핸들러 간에 로직을 분배하는 것은 코드에 대한 유지 보수를 어렵게 만듬 
    - 프로그램과 완전히 구분
    - 내장 로직 템플릿 엔진에 대한 가장 큰 논쟁으로 표현과 로직이 적절히 조화될 수 있는지 그리고 로직이 여러 장소에 나뉠 수 있는지
    - 결과적으로 이러한 관점의 시도들은 유지 보수성을 낮춤
- 대체로 유용한 템플릿 엔진은 로직이 적으면서 다른 한편으로 내장 로직과 가까운 형태
  - Go 템플릿 엔진은 html/template에서 text/template와 HTML 명세에 속함
## 5.2 Go 템플릿 엔진
- Go 템플릿 엔진: 로직을 적게 사용하고 내장 로직을 이용
- 웹 앱의 경우 템플릿 엔진을 이용해 템플릿 실행 > Go 템플릿 엔진은 핸들러에 의해 호출 > 템플릿 데이터를 전달해 동적인 템플릿 파일 리스트 생성 > 템플릿 엔진이 HTML을 생성 또는 쓰기 작업 수행
- Go 템플릿: 텍스트 문서(웹 애플리케이션이나 HTML 파일)이며 이들 안에는 동작을 호출하는 것과 같은 특정 명령어 포함
- Go 템플릿 엔진: 텍스트(보통 템플릿 파일이라 함)이며 내장된 행동(embedded actions)을 포함
  - 텍스트를 해석하고 실행하여 텍스트 조각을 생성
  - Go는 text/template 표준 라이브러리 포함
    - 일반적인 text 포맷 유형을 처리할 수 있는 템플릿 엔진
    - HTML에 특화된 템플릿 엔진이기도 함
  - 행동을 추가하려면 특정 행동으로 {{ }}와 같이 이중 중괄호로 감쌈
- 템플릿 파일은 반드시 텍스트 포맷으로 가독성이 있어야 하며 어떤 확장자일지라도 허용
- [예제 5-1](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_1_trigger_template)
  - 점(.) 이 중괄호 사이에 위치
    - 점은 액션을 의미
    - 템플릿 엔진은 값을 교체해 명령 수행: 두 가지 단계로 수행
      1. 텍스트 포맷 템플릿 소스(문자열이나 템플릿 파일 형태)를 해석하고 템플릿 구조 생성.
      2. 템플릿 엔진은 데이터와 템플릿을 결합해 HTML을 생성 > 생성 결과를 `ResponseWriter`에 전달
  - process라고 명명된 핸들러 함수로 템플릿 엔진을 실행 
  - tmpl.html 파일을 해석(`ParseFiles` 함수 이용 : 템플릿을 해석해 정상적이라면 템플릿 반환, 정상적이지 않다면 에러 반환)
  - 메소드를 실행해 데이터를 템플릿에 적용
  - 생성된 HTML은 `ResponseWriter`에 전달 
  - 실행 시 템플릿 파일은 바이너리 파일과 같은 형태로 동일 디렉터리에 위치(여기에는 파일에 대한 절대 경로를 구체적으로 명시하지 않음
### 5.2.1 템플릿 파싱
- `ParseFiles`: 템플릿 파일을 해석하고 해석된 템플릿 구조를 생성하는 독립 함수(standalone function)
  - 호출 시 새로운 템플릿 새성
  - 템플릿 이름은 템플릿의 파일 이름과 동일
  - 템플릿에서 `ParseFiles` 메소드를 이용해 템플릿 호출 가능
  - 하나 또는 그 이상의 파일이름을 매개변수로 입력 받음
    - 매개변수가 가변적일 때는 가변 함수(variadic function)를 만들어 함수를 정희
    - 여러 매개변수를 인자로 취할 수 있음
  - 매개변수로 여러 파일을 전달해도 하나의 템플릿만 만듬
- 매개변수로 하나 이상의 파일이 전달된 경우, 반환되는 템플릿은 첫 번째 파일의 콘텐츠 이름과 동일
- 나머지 파일은 템플릿 맵 내에 위치하며 구문 분석 후 실행 중에 참조 됨
- 하나 이상의 단일 파일이나 템플릿 집합을 제공하려 할 때 `ParseFiles`가 이러한 템플릿 파일을 반환한다고 생각할 수 있음
- 템플릿 파일에 템플릿을 포함하거나, 템플릿은 중첩된 형태일 수 있음
- 파일을 분석하는 또 다른 방법으로 `ParseGlob` 함수 사용 가능
  - 패턴 매칭(pattern matching) 방식을 이용
  - 파일을 해석할 때 문자열 이용
- 실제로 템플릿을 해석하는 다른 방법은 `Parse` 메소드를 호출
- Go는 템플릿이 반환될 때 에러가 발생되면 이러한 에러 처리를 위한 방법 제공
  - `Must` 함수는 함수를 감싸고, 이 함수는 템플릿이나 에러를 가르킴
  - 에러가 없는 경우(nil) 에러를 처리할 수 없어 동작 불능에 빠짐 > 실행 중단 후 호출자(caller) 반환 > 함수 실행
  - 메인 프로그램에 닿을 때까지 스택이 증가되고 결국 충돌이 남
### 5.2.2 템플릿 실행
- 일반적인 템플릿 실행 : 함수 호출 (해석된 템플릿이 템플릿 집합(template set) 중 하나의 단일 템플릿일 경우 동작)
- 템플릿을 호출하면 템플릿 집합 중 첫 번째에 해당하는 템플릿을 취함
- 템플릿 집합 중 다른 템플릿을 실행시키려면, `Execute-Template` 메소드 이용
## 5.3 액션
- 액션: Go 템플릿 내부의 삽입된 명령어, 이중 중괄호 내에 위치
- 액션 확장 가능
  1. 조건부 액션(conditional actions)
  2. 반복자 액션(interator actions)
  3. 액션 설정(set actions)
  4. 액션 포함(include actions)
- 액션을 정의할 수 있음(이 후 
- 액션의 점(.) : 데이터가 템플릿에 전달되었을 때 해석됨. 점(.)의 대부분 기능은 포맷과 표시에 관련
### 5.3.1 조건부 액션
- 조건부 액션: 인자로 들어온 값을 평가해 여러 데이중 하나를 선택
> ```
> {{ if args }}
>  ... 
> {{ else }}
>  ... 
> {{ end }}
> ```
- `arg`: 어떤 액션을 취할지에 대한 인자
  - 값에 대한 인자: 문자열 상수, 변수, 함수, 또는 값 반환을 하는 메소드
- [예제 5-3](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_3_random_number)
  - 템플릿 파일 tmpl.html에서는 핸들러가 템플릿에 전달한 값 테스트
### 5.3.2 반복자 액션
- 반복자 액션(iterator actions)은 array, slice, map 또는 channel에 대한 순회
- 반복 순환 내에서 점(.)은 array, slice, map 또는 channel의 요소를 받아 값으로 설정
> ```
> {{ range array }}
>  점은 엘리먼트 내에 추가 {{ . }}
> {{ end }}
> ```
- 슬라이스는 {{ range . }}에 점(.)으로 전달
- 반복자 루프 내에 있는 {{ . }}은 슬라이스에 있는 엘리먼트를 표시
- [예제 5-5](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_5_iterator)
- 반복자 액션은 표시할 값이 비어 있을 때 처리 가능
### 5.3.3 액션 설정
- 액션 설정(set actions): 닫기 영역 내에 위치한 점(.)에 값이 설정되는 것
> ```
> {{ with arg }}
> Dot is set to arg
> {{ end }} 
> ```
- {{ with arg }} 와 {{ end }} 사이에 위치한 점(.)은 인자(arg)를 가르킴
- [예제 5-7](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_7_set_dot)
- 예외 사항 처리
> ```
> {{ with arg }} 
> Dot is set to arg
> {{ else }}
> Fallback if arg is empty
> {{ end }}
> ```
- 인자는 with 액션에 취하며 빈 문자열 > 콘텐츠에 있는 점은 영향을 받지 않아 여전히 hello
### 5.3.4 액션 포함하기
- 액션을 포함할 때 하나의 템플릿내에 또 다른 템플릿을 포함 가능
- 이러한 형태는 중첩 템플릿(nest templates) 
- 액션을 포함하는 형태는 {{ template "name" }} (name은 템플릿 이름)
- [예제 5-9](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_9_include)
- 이전과 달리 템플릿 파일 해석 필요, 템플릿 파일을 해석하지 않으면 아무러 결과도 얻지 못함
- 템플릿 이름을 설정하지 않았기 때문에, 템플릿 집합 중 하나의 템플릿 파일 이름을 사용
- `ParseFiles` 함수의 첫 번째 매개변수는 위치에 민감, 첫 번째 템플릿 파일은 메인 템플릿으로 해석
- t2.html에서 점 비어있음 > {{ template "name" arg }} 로 인자 전달
## 5.4 인자, 변수 그리고 파이프라인
- 인자(argument): 값이며 템플릿에서 사용하지 않음
  - Boolean, integer, string과 기탕 형
  - struct, struct의 필드, array의 키
  - 변수 그리고 메소드 또는 함수(값 혹은 에러를 반드시 반환해야 함)이기도 함
  - 점(.)이기도 한데, 값은 템플릿 엔진에 전달
- 액션에 변수를 설정 가능
  - 변수는 달러 기호($)로 시작
  - `$variable := value`
> ```
> {{ range $key, $value := . }}
>  key는 {{ $key }}이며 value는 {{ $value }} 입니다.
> {{ end }}
> ```
- 점(.)은 맵(map)이며, 범위(range)는 맵 요소를 고려해 $key와 $value를 초기화
- 파이프라인(pipelines): 인자, 함수, 메소드가 연결된 형태
  - 유닉스 파이프 라인과 같이 동작
- {{ p1 | p2 | p3 }}
  - p1, p2, p3는 함수이거나 인자
- 파이프라이닝은 인자의 출력을 또 다른 인자로 전달 > 파이프(|)에 따라 분리
## 5.5 함수
- 인자는 Go 함수일 수 있음. 
- Go 템플릿 엔진은 간단한 형태로 내장 함수를 포함할 수 있음
- Go 템플릿 엔진 함수는 제한적
  - 함수를 통해 입력 매개변수를 취할 수 있지만, 반드시 하나의 값 또는 두 번째 값이 에러일 경우만 두 번째 값만을 허용
- 커스텀 함수를 정의하려면
  1. `FuncMap`을 생성해 함수의 이름을 키로, 실제 함수를 값으로 설정
  2. `FuncMap`을 템플릿에 추가
- [예제 5-14](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_14_custom_function)
  - 핸들러에서 `FuncMap` 구조 생성 : `fdate`가 `formatDate` 함수로 연결될 수 있도록 함
  - 탬플릿 생성 > `Funcs` 함수를 체인 형태로 만듬 > `funcMap`에 전달
  - `funcMap`을 이용해 Template에 함수를 연결
- 주의할 점
  - 템플릿 함수가 해석되기 전에는 `FuncMap` 함수를 사용해 함수를 부착해야 함: 템플릿이 해석될 때 템플릿 내에 어떤 함수가 사용되었는지 알 필요가 있기 때문
  - `ParseFiles`를 호출했고 해당 템플릿 파일에 템플릿이 정의되어 있지 않다면 파일 이름을 템플릿 이름으로 대신하여 사용
    - 새로운 템플릿을 함수를 이용해 생성하라 한다면, 템플릿 이름을 전달해 줘야 함
    - 만약 템플릿 이름과 파일 이름이 매칭될 수 없다면 에러가 발생
- 보통의 함수를 대체하는 방법은 점을 매개변수로 `fdate`함수에 전달
- 파이프라이닝이 보다 강력하고 유연
  - 여러 커스텀 함수를 정의 > 하나의 함수 출력을 다른 하나의 함수 입력으로 전달 가능
  - 가독성이 증가하고 코드를 단순하게 만듬
## 5.6 상황 인지
- Go 템플릿 엔진: 콘텐츠가 표시될 때, 상황에 따라 변할 수 있음
- 콘텐츠 표시가 상황 인지(context-aware)가 됨
- 콘텐츠 표시될 때는 적절히 이스케이프(escape)처리를 함
  - contents가 HTML이면 HTML을 escape 처리
  - contents가 Javascript이면 javascript가 escape 처리 됨
- Go template engine은 contents가 URL인지 CSS style인지 인지 가능
- [예제 5-17](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_17_context_aware)
  - `<i>"What's up?"</i>` 문자열이 자동으로 escape처리
- XSS(crose-site scripting) 공격 방어 가능
### 5.6.1 XSS 공격 막기
- XSS 공격: 흔한 공격 유형, 한 번 일어나면 지속적으로 XSS 취약점에 노출
  - 공격자가 서버에 악의적 목적의 데이터를 심어놓고 사용자가 접속하는 순간 시작
  - 악의적 목적의 자바스크립트 코드를 심어놓음(`<script>` 태그 포함)
  - 악의적 코드는 사용자의 권한을 통해 사용자의 의도와 상관없이 악의적 코드가 실행
- 보통 막는 방법으로 시스템으로 데이터가 저장되거나 표시되기 전에 escape 처리
- [예제 5-19](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_19_xss)
- Go template engine은 입력 내용 중 악성 코드를 제거하지 않은 실수를 했어도 template engine이 보완해줌
- context-aware는 HTML에만 적용되는 것이 아니라 XSS 공격을 대비해 javascript, css, urls에 대해 적용
### 5.6.2 HTML에 대한 언이스케이프 처리
- HTML이나 javascript 코드가 실행 간으한 상태로 표시되길 원할 경우
- HTML에 대한 언이스케이프(unescape) 처리 지원
- template.HTML 타입으로 변환
- HTTP 응답 헤더에 X-XSS-Protection 이용 가능
## 5.7 중첩 템플릿
- 레이아웃(layouts): 웹 페이지 디자인에서 고정된 패턴으로 다중 페이지를 위해 재사용할 수 있는 디자인
- 웹 앱에서 사용하는 페이지는 일관성 있는 UI를 제공할 필요가 있음
  - 헤더, 푸터, 좌측 네비게이션, 다국어 내비게이션 메뉴 등
- 중첩 템플릿을 이용해 레이아웃을 쉽게 만들어 낼 수 있음
- 액션을 포함한 문법 : `{{ template "name" . }}
  - `name`은 템플릿 이름이며 문자열 상수
  - 파일 이름을 템플릿 이름으로 사용하려 한다면, 하나 혹은 두 개의 공통 레이아웃을 이용하는 것은 불가능
  - 모든 페이지는 저마다 하나 또는 그 이상의 템플릿 파일을 가질 수 있기 때문
- [예제 5-23](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_23_nested1)
  - `{{ define "layout" }}`으로 시작해서 `{{ end }}`로 끝남
  - 두 액션 태그는 레이아웃 템플릿 부분을 고려
  - 또 다른 액션 태그를 {{ end }} 뒤에 정의한다면, 다른 템플릿 파일을 정의 가능
  - 여러 템플릿 파일을 같은 파일 내에서 정의 가능
- [예제 5-26](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_26_nested2)
  - 다중 템플릿 파일에서 동일 템플릿 파일 정의 가능
  - 콘텐츠 템플릿 파일을 다른 두 위치에 정의
  - 템플릿 파일을 해석 콘텐츠로서 교체해 사용 가능
  - 레이아웃에 중첩된 형태로 템플릿 파일 표시 가능
## 5.8 기본 템플릿 정의를 위한 블록 액션 사용
- 블록(block) 액션: 템플릿을 사용함과 동시에 정의 가능
> ```
> {{ block arg }}
> 점이 인자로 설정됩니다.
> {{ end }}
> ```
- [예제 5-29](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_5_Displaying_Content/5_29_block)
- 블록 액션은 효과적으로 콘텐츠라고 명명된 템플릿을 정의할 수 있으며 또한 레이아웃에 해당 콘텐츠 템플릿을 둘 수 있음
- 전체 템플릿이 실행될 때 콘텐츠 템플릿을 사용할 수 없는 경우 블록에 의해 정의된 콘텐츠 템플릿이 대신 사용됨
## 5.9 요약
- 웹 앱에서 템플릿 엔진은 템플릿과 데이터를 결합해 HTML을 생성해 클라이언트에 다시 보낼 수 있음
- Go의 표준 템플릿 엔진은 html/template 패키지
- Go의 템플릿 엔진은 템플릿을 분석함으로써 작동하며 그리나서 실행
  - `ResponseWriter`에 분석 결과나 데이터 전달
  - 템플릿 엔진이 해석된 템플릿과 데이터를 합치고 나서 `ResponseWriter`에 전달
- 액션은 템플릿과 함께 데이터를 합쳐야 할지 대한 방법
  - Go는 확장 가능하고 강력한 액션 셋을 포함
- 액션 외에도 템플릿은 인자나 변수 그리고 파이프라인 포함
  - 인자: 템플릿에서 데이터 값을 표현
  - 변수: 템플릿에서 액션과 함께 사용
  - 파이프라인: 인자와 함수를 체이닝할 수 있게 허용
- Go는 기본적으로 템플릿 함수 집합에 대한 제한 존재
  - 커스터마이즈된 함수는 함수 map에 의해 생성될 수 있고 템플릿에 붙여서 사용
- Go의 템플릿 엔진은 콘텐츠를 변경할 수 있으며 데이터 위치에 따라 표시
  - 상황 인지로 XSS 공격에 대한 방어로 유용한 기능
- 웹 레이아웃은 보통 웹 앱 디자인 시 사용되며, 일관성 있는 디자인을 제공
  - Go에서 이러한 구현을 하기 위해 중첩 템플릿 사용