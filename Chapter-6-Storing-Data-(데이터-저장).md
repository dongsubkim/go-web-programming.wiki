# Chapter 6 Storing Data (데이터 저장)
- includes...
  - structs를 이용해 in-memory storage 이용
  - csv와 gob binaryfile을 이용한 file storage
  - SQL을 사용한 관계형 데이터베이스 저장소
  - Go와 SQL mapper
- 데이터 영속성(data persistence)
  - 기술적으로 웹 앱 프로그래밍의 일부는 아니지만, 종종 웹 앱의 세 번째 정도에 해당하는 중심 주제
    - 다른 두 중심 주제는 템플릿과 핸들러
  - 웹 앱에서 데이터를 저장하기 위한 하나 이상의 형태 존재
    - 인-메모리(프로그래미이 실행되는 중간에 저장)
    - 파일시스템에 파일 형태로 저장
    - 데이터베이스(서버 프로그램의 앞부분에 위치)
- 데이터에 접근해 데이터에 대한 생성, 조회, 업데이트 그리고 삭제(CRUD) 동작 수행
## 6.1 인-메모리 저장소
- 인-메모리 저장소
  - 인-메모리 데이터베이스에 데이터를 저장하지 않음
  - 앱이 실행되는 동안만 사용 가능
  - 인-메모리 데이터: 데이터 구조에 저장 됨(배열 arrays, 슬라이스 slices, 맵 maps, 중요 구조 structs 포함)
- 데이터를 저장하는 것은 단순히 구조체, 슬라이스 및 맵과 같은 구조를 생성하는 것에 해당
  - 궁극적으로 개별 구조체가 아닌 구조체에 대한 컨테이너를 다뤄야 함
  - 컨테이너(containers): 배열, 슬라이스, 맵, 스택, 트리 큐 등
- [예제 6-1](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_6_Storing_Data/6_1_map_store)
  - 메모리에 데이터를 저장할 때 Post 구조체 사용
  - 게시물을 맵에 저장하고 나서 게시물에 접근하려면 키(key)를 이용해 접근
  - 유의할 것은 맵핑될 때 게시물 자체가 아닌 게시물의 포인터에 맵핑(동일한 복사본을 얻을 필요가 없기 때문)
- 처리 과정은 단순하고 분명
- 데이터베이스의 성능을 향상시키려면 데이터를 캐시할 필요가 있음
- 데이터를 유지하는 데 필요한 대부분의 방법은 레디스(redis)와 같은 인-메모리 데이터베이스를 이용하는 대신 구조체를 사용
## 6.2 파일 스토리지
- 인-메모리 스토리지: 동작이 빠르고 반응이 즉각적(디스크를 이용하지 않기 때문)
  - 단점 : 메모리 내 데이터는 영구적이지 않음
- Go에서 파일로 데이터를 저장할 수 있는 두 가지 방법
  1. CSV 텍스트 포맷(콤마로 구분된 값) 이용
      - 흔한 파일 형식
      - 데이터가 시스템에서 사용할 수 있는 형태로 변환할 때 사용
      - 사용자가 대량의 형식을 시스템에 제공해야 할 때 매우 유용
      - 시스템으로부터 csv 파일을 받고 목적에 맞게 디코딩하여 사용
      - csv 파일을 웹 앱으로 보낼 수 있음
  2. `gob` 패키지 이용
      - Gob은 바이너리 포맷으로 파일 저장 시 사용
      - 빠르고 인-메모리 데이터를 하나 또는 그 이상의 파일로 시리얼라이징(serializing)할 때 효과적
      - 시스템 종료에 대비해 백업용 구조체를 신속하게 저장 가능
      - 데이터를 잠시 캐싱(caching) 때 효과적으로 사용 가능
- [예제 6-2](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_6_Storing_Data/6_2_read_write_files)
  - `ioutil` 패키지의 `WriteFile`과 `ReadFile` 이용
  - `WriteFile`을 이용해 파일 쓰기를 작업할 때 파일 이름, 파일 쓰기 시 사용할 데이터, 파일 설정 권한 정보를 표현하는 숫자 전달
  - `File` 구조체를 사용하여 파일에 쓰거나 읽는 것은 번잡
    - os 패키지의 `Create` 함수를 이용해 파일 생성 (파일 이름 전달) 
    - `defer` 사용해 생성 마치고 나면 파일 닫기 추가
    - `Write` 메소드는 `File` 구조체 정보를 이용해 쓰기 동작 수행
  - `File` 구조체로 읽을 시 
    - `os` 패키지의 `Open` 함수에 선택 정보 전달
    - `File` 구조체에 대한 `Read` 함수 이용
### 6.2.1 CSV 파일에 대한 읽기와 쓰기
- CSV 형식: 표 형식의 데이터(숫자 및 텍스트)를 쉽게 작성 가능 & 텍스트 에디터에서 쉽게 읽을 수 있음
  - 널리 사용되는 포맷, 엑셀과 넘버스와 같은 스프레드시트 프로그램에서 지원
  - Go를 포함한 많은 프로그래밍 언어에서는 라이브러리를 통해 CSV 파일을 생성하거나 처리 지원
- Go 에서는 [`encoding/csv`](https://godoc.org/encoding/csv) 패키지 지원
- [예제 6-3](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_6_Storing_Data/6_3_csv_store)
  - CSV File Write
    - 파일 생성하고 `csvFile` 변수 선언
    - `NewWriter` 함수를 이용해 `writer` 생성
    - 각 게시물에 대한 문자열 조각 생성
    - `Write` 함수를 호출 해 문자열이 CSV 파일로 저장
    - `Flush` 메소드 호출
  - CSV File Read
    - 파일을 열고 `NewReader`함수를 호출 해 파일 읽기를 수행하는 리더(reader)를 생성
    - `FieldsPerRecord` 필드에 음수 설정
      - 레코드 내에 모든 필드가 없더라도 문제가 되지 않도록 함
      - 양수 일 때 해당 숫자만큼의 필드 수가 레코드내에 존재할 것으로 예상; 아니면 에러
      - 0이면 첫 번째 레코드의 필드 수를 값으로 사용
    - `ReadAll` 메소드를 호출해 한 번에 모든 레코드를 읽을 수 있음
    - 만약 파일이 클 경우 한 번에 하나의 레코드를 검색할 수도 있음 
    - 읽은 결과는 슬라이스에 위치, 순회하여 Post 구조체 생성 가능
### 6.2.2 gob 패키지
- `encoding/gob` 패키지
  - 바이너리 데이터인 gob의 스트림을 관리
  - 인코더, 디코더 간에 변환 지원
    - 인코더와 디코더는 라이터(writer)와 리더(reader)를 둘러쌈으로 보다 편리하게 읽기와 쓰기 동작을 수행할 수 있게 함
  - 직렬화 및 데이터 전송을 지원
  - 영속 데이터에 사용되기도 함
- [예제 6-4](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_6_Storing_Data/6_4_gob_store)
  - `func store`
    - 빈 인터페이스 취함 (구조체 전달)
    - 바이트 버퍼(`bytes buffer`) 구조체 생성
       - 바이트 버퍼 변수로 선언(`Read`와 `Write` 메소드 포함)
       - 버퍼는 `reader`와 `writer`에서 사용
    - `NewEncoder` 함수에 버퍼 전달해 gob 인코더 생성
    - 버퍼를 파일에 씀
  - `func load`
    - 먼저 원시 데이터를 파일에서 읽어야 함
    - 원시 데이터로부터 버퍼 생성
      - 버퍼를 이용해 원시 데이터를 읽고 쓸 수 있는 메소드 만듬
    - `NewDecoder` 함수를 이용해 만든 버퍼로 디코더를 생성
    - 디코더는 원시 데이터를 `Post` 구조체로 만들 때 사용
## 6.3 Go와 SQL
- 메모리와 파일 시스템: 데이터를 저장하고 접근 유용
- 데이터베이스 서버(Database servers): 데이터에 대한 견고함과 확장성 제공
  - 프로그램으로 클라이언트 접근 시 서버를 통한 데이터 접근을 허용
  - 데이터는 서버 외에 다른 접근에 보호
  - 일반적으로 클라이언트는 데이터베이스 서버의 데이터에 SQL(Structured Query Language)을 이용해 접근
  - 데이터베이스 관리 시스템(DBMS)은 종종 시스템의 일부로 데이터베이스 서버를 포함
- 관계형 데이터베이스 관리 시스템(relational database mangement system, RDBMS): 가장 잘 알려진 DBMS
  - 관계형 데이터베이스 사용: 데이터의 관계형 모델에 기반, 보통 SQL을 이용해 관계형 데이터베이스 서버에 접근
- 관계형 데이터베이스와 SQL은 확장 가능하고 사용하기 쉬운 방식으로 데이터 전송 가능
### 6.3.1 데이터베이스 설정
- `createuser -P -d gwp`: gwp라는 Postgres 데이터베이스 사용자 생성
  - `-P` 옵션은 gwp 사용자에 대한 암호를 설정할 때 추가
  - `-d` 옵션은 사용자가 gwp가 데이터베이스를 생성할 수 있도록 허용한다는 의미
- `createdb gwp`: 데이터베이스 생성
  - DB 이름은 사용자 이름과 동일
  - 다른 이름으로 생성 가능하나 권한 설정 필요
- `psql -U gwp -f setup.sql -d gwp`: 데이터베이스 생성
### [예제 6-6](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_6_Storing_Data/6_6_sql_store1)
### 6.3.2 데이터베이스 접속
```go
var Db *sql.DB

func init() {
	var err error
	Db, err = sql.Open("postgres", "user=gwp dbname=gwp password=gwp sslmode=disable")
	if err != nil {
		panic(err)
	}
}
```
- 다른 작업 전에 데이터베이스에 연결해야 함
- 변수 Db를 sql.DB 구조체에 대한 포인터로 선언
- 초기화 함수 init(모든 패키지에서 자동으로 호출됨)을 사용해 초기화를 진행
- `sql.DB` 구조체는 핸들이며 데이터베이스와 0의 풀 또는 데이터베이스 연결을 나타냄
- 데이터베이스 연결은 `sql` 패키지에 의해 유지
- 데이터베이스 연결 설정은 `Open` 함수를 이용, 함수에는 데이터베이스 드라이버(예제는 postgres)와 데이터 소스 이름 전달
- `Open`함수는 `sql.DB` 구조체에 대한 포인터를 반환
- `Open`한수는 데이터베이스에 연결을 하지 않고, 파라미터 검증도 하지 않음
- `Open` 함수는 데이터베이스에 연결할 때 필요한 구조체를 설정하며 연결 또한 필요 시 늦게 이뤄짐
- `sql.DB`는 닫을 필요 없음(원하면 닫을 수 있음): `sql.DB`는 단순히 핸들(handle)에 불과하고 실제 연결된 상태가 아니기 때문
- 이러한 추상화된 정보는 디비 연결 풀을 만들고 유지 관리하는 데 필요한 정보 포함
- 전역적으로 정의된 `Db` 변수를 이용해 다양한 CRUD 메소드 함수 이용 가능
- 디비 드라이버를 등록하는 일반적인 방법은 `Register` 함수 이용, `Register` 함수 호출 시 디비 드라이버 이름과 `driver.Driver` 인터페이스 구현하는 구조체 전달
  - `sql.Register("postgres", &drv{})`
  - 이렇게 할 필요 없음
  - Postgres 드라이버(서드 파티 드라이버) 임포트할 때 자동으로 등록
- Go는 공식적으로 디비 드라이버 제공 안함
- 모든 디비 드라이버(서드 파티 드라이버)는 `sql.driver` 패키지에 정의된 인터페이스를 구현한 디비 드라이버 제공
- 디비 드라이버를 가져올 때 패키지 이름은 밑줄(_)로 설정해야 하고 디비 드라이버를 직접 다루거나 설정하면 안됨
- 드라이버 코드는 `database/sql`만 사용해야 함 : 드라이버 버전이 업그레이드 되거나 구현이 변경되더라도 일일히 모든 드라이버의 코드를 변결할 필요가 없음
### 6.3.3 게시물 생성
```go
func (post *Post) Create() (err error) {
	statement := "insert into posts (content, author) values ($1, $2) returning id"
	stmt, err := Db.Prepare(statement)
	if err != nil {
		return
	}
	defer stmt.Close()
	err = stmt.QueryRow(post.Content, post.Author).Scan(&post.Id)
	return
}
```
- `Post` 구조체 생성: Content와 Author 필드로 채워져 있음
  - Id 필드는 디비에서 자동 증가 설정이 된 기본 키로 알아서 추가 됨
- `Create` 함수는 `Post` 구조체에 대한 메소드 (`Post` 구조체 참조)
  - `Post` 구조체는 메소드의 수신자(receiver)로 불리며 함수 내에서는 앰퍼샌드(&) 없이도 참조 가능
- 준비된 명령문(SQL 구문): SQL 명령문 템플릿
  - 템플릿을 이용해 특정 값을 바꿀 수 있고, 반복적으로 사용 가능
- `sql.Stmt` 인터페이스(`sql.Driver` 패키지에 정의되어 있고 디비 드라이버를 구현한 구조체)를 참초해 생성 동작 수행
- `QueryRow` 메소드를 사용해 준비된 명령문 실행
  - `sql.Row` 구조체에 대한 참조를 반환
  - 하나 이상의 `sql.Row`가 SQL 구문을 통해 반환 시, 첫 번째 행의 결과만 반환하고 나머지는 버림
  - `Row` 구조체에 대한 `Scan` 메소드와 함께 사용되거나 파라미터로 값을 복사하는데 사용 가능
### 6.3.4 게시물 검색
```go
func GetPost(id int) (post Post, err error) {
	post = Post{}
	err = Db.QueryRow("select id, content, author from posts where id = $1", id).Scan(&post.Id, &post.Content, &post.Author)
	return
}
```
- `QueryRow` 메소드와 `Scan` 메소드를 연결
- 빈 `Post` 구조체에 반환결과 값을 복사
- sql.Stmt 대신 `sql.DB` 구조체에 대한 `QueryRow` 메소드를 이용
### 6.3.5 게시물 업로드
```go
func (post *Post) Update() (err error) {
	_, err = Db.Exec("update posts set content = $2, author = $3 where id = $1", post.Id, post.Content, post.Author)
	return
}
```
- 등록할 게시물 구조체를 준비할 필요 없이 바로 `Exec` 메소드를 호출해 게시물 업데이트 가능
- 수신자를 업데이트할 필요가 없으며 반환 시 `Scan` 메소드를 필요로 하지 않음
- 디비 변수를 전역으로 선언해 `Exec`메소드가 보ㄴ다 빠르게 동작 가능
### 6.3.6 게시물 삭제
```go
func (post *Post) Delete() (err error) {
	_, err = Db.Exec("delete from posts where id = $1", post.Id)
	return
}
```
- `sql.DB` 구조체에 대한 메소드 `Exec`을 이용해 게시글을 업데이트
### 6.3.7 모든 게시물 가져오기
```go
func Posts(limit int) (posts []Post, err error) {
	rows, err := Db.Query("select id, content, author from posts limit $1", limit)
	if err != nil {
		return
	}
	for rows.Next() {
		post := Post{}
		err = rows.Scan(&post.Id, &post.Content, &post.Author)
		if err != nil {
			return
		}
		posts = append(posts, post)
	}
	rows.Close()
	return
}
```
-  `sql.DB` 구조체에 대해 `Query` 메소드 사용
- `Query` 메소드는 행(rows) 인터페이스를 반환
- 행 인터페이스는 반복자(iterator)
- 반복적으로 Next 메소드를 호출하면 `io.EOF`가 되기 전까지 `sql.Row` 반환
## 6.4 Go와 SQL 관계
- 관계형 데이터베이스: 테이블을 이용하여 데이터 저장
- 레코드 간에 관계를 맺는 네 가지 방법
  - 일 대 일: 사용자가 하나의 프로필 정보를 가짐
  - 일 대 다: 사용자가 다양한 포럼 게시글을 가짐
  - 다 대 일: 포럼 게시글이 한 유저에게 속함
  - 다 대 다: 사용자는 많은 포럼 스레드에 참여하며 많은 사용자들이 공헌함
### 6.4.1 데이터베이스 설정
- [예제 6-13](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_6_Storing_Data/6_13_sql_store2)
- 두 개의 테이블을 사용해 데이터베이스를 다시 설정
- 테이블 간 관계 존재 (게시물을 삭제할 때 관련 코멘트도 삭제)
- 테이블에 comments을 추가, posts 테이블의 열 id를 post_id가 참조
- post_id는 기본 키 `id`를 참조하는 외래 키로 설정
### 6.4.2 일 대 다 관계
- `Post`에는 부가적으로 Comments 필드 존재
- `Comment`는 Post 필드 존재; `Post` 구조체를 가르킴(복사를 원하지 않기 때문에 포인터)
- `func GetPost`
  - `Post` 구조체에 `Comments` 필드를 초기화하고 게시물 가져옴
  - 게시물과 관련된 모든 comments을 반복해 가져옴
  - 새로운 comment 구조 생성
  - `Comments` 필드에 추가 후 Post 반환
- 관계 맺기는 어려운 일이 아니지만 웹 앱 개발을 지루하게 만듬
- 관계 맵퍼를 이용해 보다 쉽게 관계를 맺을 수 있음
## 6.5 Go 관계 맵퍼
- 실제 SQL과 호출하는 앱 간에는 서드 파티 라이브러리를 이용
- 객체 지향 프로그래밍(Object-oriented programming, OOP)에서는 이러한 것을 객체-관계 맵퍼(object-relational mappers, ORMs)라고 함
  - ORMs의 예로 하이버네이트(Java)와 액티브 레코드(Ruby) 존재
  - ORM은 관계형 데이터베이스와 객체 간 연결 지원
- 객체-관계 맵퍼는 객체 지향 언어에서만 사용되지 않음
- Go에서는 많은 관계형 맵퍼 존재
### 6.5.1 Sqlx
- Sqlx : 서드 파티 라이브러리
  - `database/sql` 패키지를 확장해 유용한 여러 기능을 제공
  - Sqlx는 `database/sql` 패키지와 함께 잘 동작함, 동일 인터페이스 사용
  - 추가 기능 제공
    - struct 태그를 사용해 데이터베이스 레코드를 structs, maps 그리고 slices로 마샬링(marshaling) 가능
    - 명명된 매개 변수를 제공하고 준비된 명령문에 대한 처리 지원
- [예제 6-17](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_6_Storing_Data/6_17_sqlx_store)
- `StructScan` 메소드를 사용하여 보다 쉽게 작업 수행
- 일반적으로 `StructScan`은 구조체를 맵핑, 필드 이름은 소문자 테이블 칼럼과 대응
  - Sqlx가 자동적으로 테이블 컬럼에서 struct 필드로 매핑
  - `Author`가 `AuthorName`으로 변경, struct 태그를 이용해 Sqlx가 올바른 열에서 데이터를 가져오도록 지시
- `sql.DB`를 사용하는 대신 `sqlx.DB` 사용
  - 둘이서 비슷하지만 `sqlx.DB`는 추가 메소드로 `Queryx`와 `QueryRowx` 존재
- `QueryRow`를 사용하는 대신 `QueryRowx`를 사용 > `Rowx` 반환
- `Rowx` 구조체로 `StructScan` 메소드 포함; 테이블 칼럼이 개별적인 필드와 매핑할 수 있도록 함
### 6.5.2 곰(Gorm)
- 곰(Go-ORM)은 Go를 위한 ORM
  - 데이터 맵퍼 패턴을 따르며, 구조체를 사용해 디비의 데이터와 매핑을 제공하는 맵퍼 제공
- 곰은 상당히 광범위한 기능 제공
  - 관계를 정의하고 데이터 마이그레이션(data migration), 체인 쿼리(chain queries) 및 기타 많은 고급 기능 수행 가능
  - 특정 데이터 이벤트가 발생할 때 트리거되는 함수인 콜백(callbacks)도 포함
  - 콜백 메소드는 데이터가 업데이트되거나 삭제되는 경우 발생함 
- [예제 6-18](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_6_Storing_Data/6_18_gorm_store)
- 더 이상 별도로 setup.sql 파일을 이용해 데이터베이스 테이블을 설정할 필요가 없음
  - 곰에는 자동 마이그레이션 기능이 있기 때문
- 데이터베이스 테이블을 생성하고 데이터베이스 테이블을 변경할 때마다 데이터베이스 테이블을 계속 업데이트
- 프로그램을 실행할 때 필요한 데이터베이스 테이블을 생성
  - 데이터베이스를 모두 삭제하고 다시 생성해야함
- `AutoMigrate` 메소드는 가변적 메소드: 하나 이상의 매개 변수를 취할 수 있음
- 구조를 변경해 새로운 필드를 추가할 수 있다면 이에 대응해 테이블 칼럼이 생성됨
- 시간 형식인 CreatedAt 필드: `time.Time` 타입으로 새 레코드가 디비에 생성될 때마다 자동으로 채워짐
- 필드 중 곰에게 지시하는 구조체 채크 존재. 구조체 태그 `` `sql:"not null"` ``은 곰에게 `null`이 아닌 열을 생성하도록 지시
- Post 필드를 `Comments` 구조체에 추가하지 않고 PostId 필드를 추가
  - 곰은 이러한 필드는 외래 키로 인식하고 필요한 관계 생성
```
post: = Post{Content: "Hello World!", Author: "Dongsub Kim"}
Db.Create(&post)
```
- 데이터베이스 핸들러 `gorm.DB`는 `Post` 구조체를 만들고, 데이터-맵퍼 패턴을 따름
  - 이전 예제와 다르게 `Post` 구조체에 대한 `Create` 메소드를 호출했을 때, 액티브 레코드 패턴을 따름
```
comment := Comment{Content: "Good post!", Author: "Joe"}
Db.Model(&post).Association("Comments").Append(comment)
```
- 댓글 생성 후 `Model` 메소드와 결합해 게시물에 댓글 추가
- PostId에 수동으로 접근할 방법은 없음
```
var readPost Post
Db.Where("author = $1", "Dongsub Kim").First(&readPost)
var comments []Comment
Db.Model(&readPost).Related(&comments)
```
- `Where` 메소드를 이용해 첫 번째 레코드 검색
- 댓글을 얻으려면 모델 메소드를 이용해 post 모델을 얻고 관련 댓글을 `Related` 메소드를 이용해 `comments` 변수로 받음
## 6.6 요약
- 더 빠른 응답을 위해 구조체를 사용해 메모리에 데이터를 캐시할 수 있음
- CSV 및 GOB 바이너리 형식의 파일로 데이터 저장 및 검색 가능
- 사용자가 업로드한 데이터나 캐시 데이터에 대한 백업을 처리 가능
- `databse/sql`을 사용하면 관계형 데이터베이스에서 CRUD를 수행 가능
- Sqlx와 Gorm을 포함한 서드 파티 접근 라이브러리는 디비를 조작하는 데 있어 강력한 도구