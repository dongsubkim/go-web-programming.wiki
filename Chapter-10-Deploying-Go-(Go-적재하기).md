# Chapter 10 Deploying Go (Go 적재하기)
- includes...
  - Go 웹 앱을 독립 서버에 적재하기
  - Go 웹 앱을 클라우드에 적재하기
  - Go 웹 앱을 도커 컨테이너에 적재하기
- Go 웹 앱은 다른 라이브러리를 필요로 하지 않으며 정적 바이너리 파일로 컴파일됨
- 웹 앱은 일반적으로 실행 가능한 다일 파일이 아님
- 대부분 템플릿 파일 뿐 아니라, 정적 파일인 자바스크립트, 이미지 및 스타일 시트와 같은 정적 파일로 구성됨
- 클라우드 공급자를 통해 인터넷에 배포하는 몇 가지 방법
  - 소유의 실제 서버 또는 가상 서버(인프라 스트럭처 기반 서버)
  - 클라우드 기반 플랫폼 서비스(Paas: Platform-as-a-Service 제공자), 히로쿠(Heroku)
  - 또 다른 클라우드 PaaS 제공자, 구글 앱 엔진(Google App Engine)
  - 로컬 도커(Docker) 서버 및 디지털 오션(Digital Ocean)의 가상 시스템에 배포된 도킹된 컨테이너
- 클라우드 컴퓨팅: 공유된 리소스 풀(poll of shared resources)을 제공하는 네트워크 및 컴퓨터 접근 모델
- 웹 앱을 배포하는 방법은 다양
- 배포하는 과정은 프로덕션 환경과 관련이 많음
- 프로덕션 환경은 테스트 수트 실행, 지속적인 통합(continual integration), 스테이징 서버(staging server) 포함
- 기본적으로 디비 설정은 되어 있고 디비 서버는 분리되어 있다고 가정
# 10.1 서버에 적재하기 
- [예제 ws-s](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_10_Deploying_Go/ws-s)
- 간단한 배포; 실행 가능한 바이너리 파일을 만들고 인터넷상에 서버(물리적 서버로 인터넷과 연결되어 있든지 또는 가상 머신(VM), 아마존 웹 서비스(AWS) 또는 디지털 오션이든 서버 동작은 동일를 실행
- 코드 컴파일 : `go build`
  - 디렉토리 명으로 같은 디렉토리에 실행 가능한 바이너리 파일 생성
  - 웹 서비스인 ws-s를 배포하려면 ws-s파일을 서버에 복사
- 웹 서비스를 실행하려면 서버에 로그인하여 콘솔에서 실행 : `./ws-s`
- 포그라운드(foreground)에서 실행 중이기 때문에 아무것도 할 수 없음
- 백그라운드로 실행하려면 `nohup` 명령어 사용 : `nohup ./ws-s &`
  - OS가 로그아웃한 후 웹 서비스로 전송되는 끊기(HUP:hangup) 신호를 무시
  - 백그라운드에서 웹 서비스를 실행해 죽을 염려 없음
  - 웹 서비스는 콘솔에 연결, 끊기나 종료에 관한 모든 신호 무시
  - 충돌이 발생하면, 경고 메시지가 표시되지 않으며 재시작을 위해 로그인이 필요
  - 만약 서버가 다시 시작되면 웹 서비스를 다시 시작해야 함
- nohup 대신 Upstart나 Systemd와 같은 초기화 데몬 사용 가능
  - 유닉스 기반 OS에서 init은 시스템이 부팅될 때 실행되는 첫 번째 프로세스
  - 시스템이 종료될 때까지 계속 실행
  - 다른 모든 프로세스의 간접 조상 또는 직접 조상이 되며 커널에 의해 자동 실행
- Upstart: init에 대한 이벤트 기반 대체
  - `etc/init` 디렉토리에 Upstart 작업 구성 파일 작성
  - ws.conf 파일 생성 후 etc/init 디렉토리에 배치
```
respawn
resapwn limit 10 5

setuid dongsub
setgid dongsub

exec / go / src / github.com / dongsubkim / ws-s / ws-s
```
- 각 업스타트 작업은 스탠자(stanzas)라고 부르는 명령 블록으로 구성
- 첫 스탠자는 respawn: 작업이 실패시 재발행(respawn)되거나 재시작되어야 함을 의미
- 두 번째 스탠자는 10에서 5의 범위로 제한하여 respawn에 대한 파라미터 설정
  - 중간에 5초간 기다리면서 되살아남(respawn)은 10회만 시도
  - Upstart는 작업을 다시 생성하려고 시도하는 것을 중지하고 작업이 실패한 것으로 간주
- 세 번째, 네 번째 스탠자는 프로세스를 실행하는 데 상요할 사용자와 그룹 설정
- 마지막 스탠자는 작업이 시작될 때 Upstart에 의해 실행되는 실행 파일
- Upstart 작업을 시작하려면
```
sudo start ws
ws start/running, process 2011
```
- Upstart를 실행하여 /etc/init/ws.conf 작업 구성 파일을 읽고 일을 시작
- Upstart 작업 설정 파일은 여러 스탠자를 포함하여 Upstart 작업은 다양한 방법으로 구성 가능
- 대부분의 웹 앱은 HTTP 포트 80에 배포
- 최종 배포를 수행할 때는 포트 번호를 80으로 변경
  - 또는 80으로 리다이렉 되게 해야함
## 10.2 히로쿠에 적재하기
- 히로쿠에 의해 정의되는 애플리케이션은 히로쿠가 지원하는 언어 중 하나로 작성된 소스코드의 컬랙션
- 히로쿠를 사용하기 위한 준비
  - 설정 파일 또는 종속성 정의: 루비의 Gemfile, Node.js의 package.json, Java의 pom.xml 등
  - 프록파일(Procfile): 실행할 항목을 정의하며 동시에 두 개 이상의 실행 파일을 실행할 수 있게 함
- 히로쿠는 명령 줄 "툴벨트(toolbelt)"를 제공하며 배포, 실행 및 관리 가능
- Git을 이용해 소스 푸시 가능, 코드를 배포할 서버 추가 가능
- 히로쿠 플랫폼이 코드를 수신하면 Git을 통해 앱을 빌드하고 지정된 의존성을 검색한 후 **슬러그(slug)** 조립
  - 슬러그는 격리된, 가벼운 가상화 Unix 컨테이너라는 의미의 용어이며 히로구 **다이노스**(Heroku **dynos**)에서 실행
- 프록파일(Procfile) 정의
- [예제 ws-h](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_10_Deploying_Go/ws-h)
- 참고: [Getting Started on Heroku with Go](https://devcenter.heroku.com/articles/getting-started-with-go)
## 10.3 구글 앱 엔진에 배포
- [예제 ws-g](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_10_Deploying_Go/ws-g)
## 10.4 도커에 배치
- [예제 ws-d](https://github.com/dongsubkim/go-web-programming/tree/main/Chapter_10_Deploying_Go/ws-d)