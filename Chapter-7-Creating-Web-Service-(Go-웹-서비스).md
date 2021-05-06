# Chapter 7 Creating Web Service (Go 웹 서비스)
includes ... 
- RESTful 웹 서비스 사용
- Go를 이용한 XML 분석 방법 
- Go를 이용한 JSON 분석 방법
- Go 웹 서비스 작성 방법
- SOAP과 RESTful 서비스에 대한 설명
## 7.1 웹 서비스 소개
- Go의 용도 중 하나: 웹 서비스를 작성해 서비스나 데이터를 다른 서비스나 어플리케이션에 제공
- 기본 수준의 웹 서비스: 소프트웨어 프로그램으로 다른 소프트웨어 프로그램과 상호작용
  - 최종 사용자가 사람이 아닌 소프트웨어 프로그램
- 웹 어플리케이션: HTTP를 통해 브라우저로 사용자와 상호작용
  - 웹 어플리케이션도 웹 서비스와 HTTP를 통해 상호작용 가능
- 웹 서비스는 HTTP를 통해 통신
- 웹 서비스의 형태는 정의되어 있지 않음
  - W3C가 작성한 웹 서비스 아키텍쳐 문서에서 웹 서비스의 정의:
> 웹 서비스는 기계-대-기계 간 네트워크를 통해 상호작용을 지원하도록 설계된 소프트웨어 시스템입니다. 기계가 처리할 수 있는 인터페이스가 있습니다.(특별히 WSDL과 같은 웹 서비스 명세가 있음.) 다른 시스템은 미리 규정된 방식으로 웹 서비스와 상호작용합니다. 이와 관련한 프로토콜로 SOAP이 있고 HTTP를 사용해 전송하며 다른 관련 표준과 결합해 XML 직렬화함으로서 사용합니다. (웹 서비스 아키텍쳐, 2014년 2월 11일)
- 설명으로는 웹 서비스가 SOAP 기반으로 보이지만 실제로 SOAP, REST, XML-RPC 기반 등 다양한 유형의 웹 서비스 존재
- 가장 많이 사용되는 두 유형은 SOAP과 REST
- SOAP 기반은 웹 서비스로 대부분의 엔터프라이즈 시스템에 사용되며 REST 기반은 웹 서비스로 공개적으로 사용 가능한 웹 서비스에 널리 사용됨
- SOAP 기반 및 REST 기반 웹 서비스는 동일한 기능 수행하지만 장점이 다름
- SOAP 기반 웹 서비스:
  - 오랫동안 사용되어 왔으며 W3C 워킹 그룹에 의해 표준화되어 있으며 문서화도 잘 되어 있음
  - 기업이 지원하고 많은 확장 존재
  - 견고하며 WSDL(Web Service Description Language)을 사용해 서비스를 명시할 수 있고 오류를 처리할 수 있는 기능 내장
  - UDDI(Universal Description, Discovery and Integration-디렉터리 서비스)를 이용해 SOAP 기반 서비스를 발견 가능
  - 불필요하게 복잡하다고 알려짐
  - SOAP XML 메시지가 장황해지면 무제 해결(troubleshoot)이 어려워짐. 때문에 SOAP XML 메시지를 관리할 수 있는 도구 필요
  - 처리가 무거울 수 있음
  - WSDL이라는 견고한 명세가 사용되기 때문에 조금의 명세 변경도 클라이언트와 서버에 부담
  - 개발자는 작은 변화에 대한 변화조차 민감하기 때문에 버전 잠그(version lock-in)을 하기도 함
  - 기능 주도(function-driven)
  - RPC(Remote Procedure Call) 스타일
- REST 기반 웹 서비스
  - 훨씬 유연함
  - REST는 아키텍쳐 자체가 아니며 디자인 철학
  - XML을 필요로 하지 않음
  - JSON과 같은 단순 데이터 형식을 사용
  - 더 빠른 웹 서비스 제공
  - 종종 SOAP 기반 서비스보다 훨씬 간단
  - 데이터 주도(data-driven)
  - 리소스에 초점을 맞추며 HTTP 메소드를 이용해 이러한 리소스에 대한 처리를 함
- 많은 개발자와 회사가 SOAP과 REST 기반 웹 서비스를 사용 
  - 둘은 각기 다른 목적을 위해 사용
  - SOAP은 회사 내부의 엔터프라이즈 통합을 위해 사용
  - REST는 타사 개발자를 위해
  - REST는 속도와 단순성에 장점
  - SOAP은 보안과 관련한 견고성에 장점
## 7.2 SOAP 기반 웹 서비스 소개
- SOAP: XML로 정의된 구조화된 데이터를 교환하기 위한 프로토콜
  - Simple Object Access Protocol의 약자
  - 용어와 달리 최근에는 더 이상 단순한 객체를 다루지 않음
  - SOAP 1.2 명세는 단순해짐
  - 다른 네트워킹 프로토콜에서 사용할 수 있으며 프로그래밍 모델과 독립적으로 사용 가능
  - 고도로 주오화되어 있으며 잘 정의되어 있음
  - 전송 시에는 XML을 이용해 데이터가 복잡할 수 있음
  - 서비스의 입력과 출력에 대한 모든 동작은 WSDL에 정의됨
  - WSDL은 클라이언트와 서버 간 통신을 위한 일종의 계약
  - WSDL에는 서비스를 어떻게 제공할지에 대해 정의해 놓음
  - 메시지 콘텐츠를 운송 컨테이너(shipping container)에 포함시켜 한 위치에서 다른 위치로 전달
- SOAP 요청 메시지, 응답 메시지
  - Content-Type: application/soap+xml
  - SOAP 본문에는 요청 메시지를 포함
  - 응답 메시지도 SOAP 본문에 포함
- SOAP 기반 웹 서비스의 정보는 HTTP를 통해서 전송
  - SOAP은 주로 HTTP POST 메소드 이용
  - SOAP 1.2는 HTTP GET 허용
- SOAP 기반 웹 서비스가 REST 기반 웹 서비스만큼 인기가 없는 이유는 웹 서비스가 복잡하기 때문
  - WSDL 메시지가 복잡하게 만듬
- SOAP 요청 메시지: WSDL에서 생성된 SOAP 클라이언트에 의해 생성
- SOAP 응답 메시지: WSDL에서 생성된 SOAP 서버에 의해 생성
- WSDL에서 생성된 언어별로 특화된 클라이언트가 있을 때, 클라이언트는 나머지 코드를 사용해 서버와 상호작용
- SOAP 클라이언트는 일반적으로 견고
  - 단점은 반환 값 유형의 변경과 같은 작은 변경일지라도 매번 서비스를 변경해야 한다는 것 > 클라이언트 재생성
  - 너무나 많은 SOAP 웹 서비스를 고쳐서 갱신하는 것을 가급적 지양
## 7.3 REST 기반 웹 서비스 소개
- REST(Representational State Transfer): 프로그램 설계 시 사용되는 설계 철학
  - 포준에 해당하는 몇가지 동작에 해당하는 방법을 통해 리소스를 조작
- 대부분의 프로그래밍 패러다임에서 메인 프로그램은 순차적으로 함수 실행
  - OOP에서 어떠한 것을 표현하기 위해 모델(객체라고 함)을 만들고 함수(메소드라고 함)를 정의해 추가 가능
  - REST는 함수를 서비스로 노출하면 리로스라고 불리는 모델이 노출
    - 몇 가지 동작(verbs라고 함)을 허용
    - HTTP를 통해 사용되면 리소스를 나타내는 데 URL이 사용
- REST는 데이터베이스의 CRUD 작업을 수행할 때 HTTP 메소드가 무엇인지에 따라 연결해 사용
  - 맵핑은 일 대 일이 아님
  - POST 와 PUT 모두 사용해 새 리소스를 만들면 둘 중 하나가 올바르게 RESTful이 됨
    - PUT은 정확히 어떤 리소스로 대체할 것인지를 결정
    - POST는 새로운 리소스를 새 URL을 부여해 생성
    - URL을 모른 채 새로운 리소스를 만들려면 POST를 사용, 기존 리소스를 대체하려면 PUT
  - PUT은 멱등성이 있어 요청이 들어오는 횟수에 관계 없이 서버의 상태는 변경되지 않음
  - PUT을 사용한다면 리소스를 만들거나 기존 리소스를 수정하려면 하나의 리소스만을 생성
- SOAP은 모든 형식을 고려, RESP API는 일반적으로 JSON 또는 SOAP 메시지보다 간결한 simple XML을 반환
  - SOAP 메시지는 구성에 있어 부담
- SOAP을 위한 WSDL처럼 REST 기반 웹 서비스는 WADL(Web Application Description Language)를 이용
  - REST 기반 웹 서비스에 대한 명세 기록
  - 클라이언트를 생성해 서비스에 접근할 수 있도록 함
  - WSDL과 달리 WADL은 널리 사용되지 않고 표준도 아님
  - Swagger, RAML(Restful API Modeling Language)및 JSON-home과 같은 다른 도구와 경쟁
- CRUD 보다 복잡한 서비스인 경우 요청 처리 방법
  - REST는 리소스에 대한 임의의 동작을 허용하지 않음
  - 제한된 형태로 HTTP 메소드를 이용할 수 있음
  - 두 가지 방법: 1. 동작은 명사형으로 변환해 리소스 URI에 추가, 2. 동작은 리소스의 속성으로 사용
### 7.3.1 동작을 리소스 URI에 추가하기
- activate 동작으로 activation 리소스로 변환
- HTTP 메소드를 리소스에 적용할 수 있음
- `POST /user/456/activate HTTP/1.1`
  - `{ "date" : "2021-05-06T13:05:05Z" }`
- 사용자 상태에 다한 활성화 상태의 리소스를 생성
  - 주어진 활성화 리소스에 추가적으로 속성을 추가할 수 있다는 장점(e.g. "date")
### 7.3.2 동작을 리소소의 속성으로 사용하기
- 활성화하려는 대상을 위한 동작 생성
- HTTP 메소드 PATCH를 사용해 부분적으로 리소스에 대한 업데이트 수행
- `PATCH /user/456 HTTP/1.1`
  - `{ "active" : "true" }`
- 리소스의 `active` 속성을 `true` 로 변경
## 7.4 Go로 XML 파싱 및 작성
- XML: 인기 있는 마크업 언어(HTML은 마크업 언어의 또 다른 예)
  - 데이터를 구조화하는 데 사용, 가장 보편적으로 사용
  - W3C의 공식 권장 사항이며 W3C의 XML 1.0 명세에 따라 정의 
- XML 웹 서비스를 직접 작성하지 않고, Go를 사용해 XML을 작성하는 방법을 배우는 것이 유용
- Go에서는 구조화된 데이터 XML 또는 JSON에 대한 구문 분석 가능
  - XML 또는 JSON 패키지 하위의 인코딩 라이브러리 이용
  - encoding/xml, encoding/json
### 7.4.1 XML 파싱 
- Go에서 XML을 구조체로 분석해 전달하려면 데이터를 추출할 수 있어야 함
- 일반적으로 XML을 구문 분석하는 방법
  1. XML 데이터를 포함할 구조체 생성
  2. `xml.Unmarshal`을 사용해 XML데이터를 구조체로 언마샬(unmarshal)함
- XML을 저장할 구조체 생성 > XML은 구조체로 언마샬
- [예제 7_1_xml_parsing_unmarshal_1](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_7_Creating_Web_Services/7_1_xml_parsing_unmarshal_1)
  - Post에 각 필드를 정의한 후 구조 태그(struct tag) 사용
  - Go는 구조체와 XML 엘리먼트간 맵핑 결정
  - 구조 태그는 키-값 쌍인 각 필드 후에 오는 문자열
  - 키는 문자열이고 공백이나 따옴표(")나 콜론(:)을 포함하지 않아야 함, 키는 반드시 `xml`이어야 함
  - 값은 반드시 문자열이어야 하며 큰 따옴표("") 안에 위치
- 주의할 점: Go는 맵핑을 수행하는 방식 때문에 모든 필드와 struct를 반드시 public으로 만들어야 함
  - 이름을 대문자로 입력
- XML 태그 규칙 정리
1. 요소 자체의 이름을 저장하려면 `xml.Name` 형식의 `XMLName`이라는 필드를 추가. 요소의 이름은 해당 필드에 저장
2. 요소의 속성을 저장하려면 속성과 동일한 이름으로 필드를 정의하고 구조 태그 `xml:"<name>,attr"` 사용, `<name>`은 XML 속성 이름
3. 요소의 문자 데이터 값을 저장하려면 XML 요소 태그와 같은 이름 사용, 구조 태그 `xml:",chardata"` 사용
4. XML 요소에서 원시 XML을 가져오려면 필드를 정의하고 구조 태크 `xml:",innerxml"` 사용
5. 모드 플래그(mode flag)가 없는 경우(`attr`, `chardata` 또는 `innerxml`) 구조 필드는 XML 요소와 이름이 같은 XML요소와 일치
6. XML 요소를 얻기 위해 트리 구조를 지정하지 않고 XML 요소를 직접 언드려면 구조 태크 `xml:"a>b>c"`를 사용
- [예제 7_4_xml_parsing_unmarshal_2](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_7_Creating_Web_Services/7_4_xml_parsing_unmarshal_2)
- XML 파일이 작을 때는 잘 작동하지만 XML 파일이 클 경우는 효율적인 처리를 할 수 없으므로 언마샬 함수를 사용하지 않아야 함
- 대신 `Decoder` 구조체를 사용해 수동으로 XML을 디코딩
- XML을 저장할 구조체 생성 > XML 디코딩을 위한 디코더 생성 > XML을 반복하고 구조체로 디코드
- [예제 7_6_xml_parsing_decoder](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_7_Creating_Web_Services/7_6_xml_parsing_decoder)
- 디코더 구조체를 사용해 XML의 엘리먼트별로 디코드를 수행
### 7.4.2 XML 생성
- XML 생성은 XML 파싱과 반대 동작
- XML을 Go 구조체로 디코딩할 수 있고, Go 구조체를 XML로 인코딩 할 수 있음
- 구조체 생성과 데이터 채우기 > 구조체를 XML 데이터로 마샬링
- [예제 7_7_xml_creating_marshal](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_7_Creating_Web_Services/7_7_xml_creating_marshal)
- structs 및 struct tag는 XML을 언마샬링할 때와 동일
- 마샬링은 구조체로부터 처리를 반대로 되돌려 XML 생성
- Go는 자동으로 XML 선언을 추가하지 않음
  - `xml.Header`의 상수 값을 이용해 출력시 접두어로 붙여야함
- 수동으로 Go 구조체를 XML로 인코드 가능
- 구조체 생성과 데이터 채우기 > XML 데이터 저장을 위한 XML 파일 생성 > 구조체 인코드를 위한 인코더 생성 > 인코더를 이용해 구조체를 XML 파일로 인코드
- [예제 7_8_xml_creating_encoder](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_7_Creating_Web_Services/7_8_xml_creating_encoder)
## 7.5 Go에서 파싱과 JSON 생성
- JSON(JavaScript Serialized Object Notation): 자바스크립트 기반 가벼운 텍스트 기반 데이터 형식
  - 기계나 사람이 쉽게 읽을 수 있는 데이터 형식이 목표
  - REST 기반 웹 서비스에서 널리 사용
  - 웹 서비스에서 반드시 JSON을 요청 처리하고 반환해야 하는 것은 아님
- RESTful 웹 서비스를 다루는 경우 JSON을 사용해야 할 가능성이 높음
  - JSON 사용은 웹 앱에서 매우 보편적
  - 웹 앱에서 데이터를 가져오거나 타사 인증 서비스를 수행해 다른 서비스를 제어하기도 함
- JSON을 생성하는 것도 보편적, Go는 `encoding/json` 라이브러리 지원
### 7.5.1 JSON 파싱
- JSON을 구조체로 변환 > 데이터 추출 가능
- JSON 분석 방법
1. JSON 데이터를 포함할 구조체 생성
2. `json.Unmarshal`을 사용해 JSON 데이터를 구조체로 언마샬
- 구조체 태그를 사용해 구조체를 JSON에 맵핑하는 규칙(XML보다 쉬움)
- 맵핑에는 하나의 공통 규칙: JSON 값을 저장하려면, 키가 주어지만 구조체 필드를 생성 후 구조체 태그 `json:"<name>"`과 연결 (`<name>`은 JSON 키 이름)
- JSON 저장을 위해 구조체 생성 > JSON을 구조체로 언마샬링
- [예제 7_9_json_parsing_unmarshal](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_7_Creating_Web_Services/7_9_json_parsing_unmarshal)
- XML 파싱처럼 `Decoder`를 사용해 JSON을 스트링 JSON 데이터를 위한 구조체로 디코딩 가능
- JSON 저장을 위해 구조체 생성 > JSON 디코딩을 위해 디코더 생성 > JSON을 순회하여 구조체로 디코드
- [예제 7_11_json_parsing_decoder](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_7_Creating_Web_Services/7_11_json_parsing_decoder)
- 언마샬 시 디코더를 사용할 때: 입력에 달려있음
  - `io.Reader` 스트림에서 데이터를 가져온다면, `http.Request`를 이용해 본문을 가져올 때, 디코더 사용
  - 문자열이나 메모리의 데이터가 있는 경우 언마샬 함수 사용
### 7.5.2 JSON 생성
- XML과 비슷함
- 구조체 생성과 데이터 채우기 > 구조체를 JSON 데이터로 마샬링
- [예제 7_12_json_creating_marshal](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_7_Creating_Web_Services/7_12_json_creating_marshal)
- 수동으로 JSON 생성
- 구조체 생성과 데이터 채우기 > JSON 데이터 저장을 위한 JSON 파일 생성 > JSON 인코드를 위한 인코더 생성 > 인코더를 이용해 구조체를 XXL 파일로 인코드
- [예제 7_13_json_creating_encoder](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_7_Creating_Web_Services/7_13_json_creating_encoder)
## 7.6 Go 웹 서비스 생성
- [예제 7_14_web_service](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_7_Creating_Web_Services/7_14_web_service)
- 핸들러 함수를 이용해 `handleRequest`를 호출
  - 여러 CRUD 함수를 사용할 수 있게 함
  - 호출된 각 함수는 `ResponseWriter`를 매개변수로 받아 에러를 반환하는 동안 요청
  - 에러가 있다면, 요청 시 발생한 오류를 처리하고 상태 코드 500과 에러 설명(`StatusInternalServerError`) throw
#### 게시물 생성
- `func handlePost`
- 길이만큼 바이트 슬라이스 생성 > 본문 콘텐츠(JSON) 읽어 슬라이스에 입력 > Post 구조체 선언, 내용 언마샬 > create 메소드로 디비에 저장
- 테스트 하려면 다음 스크립트 실행
  - `curl -i -X POST -H "Content-Type: application/json"  -d '{"content":"My first post","author":"Dongsub Kim"}' http://127.0.0.1:8080/post/`
  - `psql -U gwp -d gwp -c "select * from posts;"`
#### 게시물 검색
- `func handleGet`
- URL 경로를 추출하고 id 변환 > retrieve 함수로 데이터 채워진 Post 구조체 획득 > Post 구조체를 JSON 형식의 바이트 조각으로 변환 > 헤더 설정 > ResponseWriter에 쓰고 반환
- 테스트 하려면 다음 스크립트 실행
  - `curl -i -X GET http://127.0.0.1:8080/post/1`
#### 게시물 업데이트
- `func handlePut`
- 게시물 검색 후 게시물 업데이트, 업데이트할 정보는 PUT 요청을 통해 전송
- 게시물을 가져오면 요청의 본문을 읽고 검색된 게시물에 언마샬한 콘텐츠전달 > `update` 메소드 호출
- 테스트 하려면 다음 스크립트 실행
  - `curl -i -X PUT -H "Content-Type: application/json"  -d '{"content":"Updated post","author":"Dongsub Kim"}' http://127.0.0.1:8080/post/1`
  - `psql -U gwp -d gwp -c "select * from posts;"`
#### 게시물 삭제
- `func handleDelete`
- 게시물을 삭제하거나 업데이트할 때, 200 상태 코드 응답 (정상적으로 동작했음을 의미)
- 도중 오류가 발생하면 500 상태 코드를 응답
- 테스트 하려면 다음 스크립트 실행
- `curl -i -X DELETE http://127.0.0.1:8080/post/1`
## 7.7 요약
- Go의 주요한 용도는 웹 서비스 작성
- 주로 웹 서비스에서 두 유형 사용: SOAP, REST
  - SOAP은 XML로 정의된 구조화된 데이터를 교환하기 위한 프로토콜, WSDL 메시지가 복잡하기 때문에 SOAP 기반 웹 서비스는 REST 기반 웹 서비스만큼 인기가 없음
  - REST 기반 웹 서비스는 HTTP를 통해 리소스를 노출하고 특정 동작을 수행
- XML 및 JSON 의 분석을 수행하는 과정은 비슷하며, 구조체 작성을 해야함, 생성할 때는 언마샬링을 수행하고 추출할때는 마샬링 수행