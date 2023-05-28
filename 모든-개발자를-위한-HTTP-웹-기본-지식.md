## 인터넷 네트워크
### ✔ IP (Internet Protocol) 
- `출발지 IP`, `목적지 IP` 등으로 IP패킷을 만들고 그안에 데이터 넣어서 전송하면 인터넷(노드)를 거쳐 목적지IP(서버)에 도착
- IP는 바뀔 수 있음
- 한계
   - 비연결성 : 패킷을 받을 대상이 없거나, 서비스 불능 상태여도 패킷 전송
   - 비신뢰성 : 패킷소실, 패킷 전달 순서 문제 발생

### ✔ TCP(Transmission Control Protocol)
- 인터넷 프로토콜 스택의 4계층
   - 애플리케이션 계층 : HTTP, FTP
   - 전송 계층 : TCP, UDP
   - 인터넷 계층 : IP
   - 네트워크 인터페이스 계층 : LAN드라이버, LAN장비
- `출발지 PORT`, `목적지 PORT`, 전송제어, 순서, 검증 정보등을 넣은 TCP 세그먼트를 IP패킷 안에 넣어 전송
- 특징
   - 연결 지향 : 3way handshake, `syn` -> `syn+ack` -> `ack` (연결 확인)후 메시지 전송
   - 데이터 전달 보증 (전달 중 누락여부 알 수 있음)
   - 전송 순서 보장
- 참고 : UDP는 IP와 거의 같으나 PORT, 체크섬 정도가 추가되어 있음, 장점은 TCP보다 빠름

### ✔ PORT
- 같은 IP 내에 프로세스 구분
- 0 ~ 65535 할당 (0 ~ 1023은 잘 알려진 포트로 사용하지 않는것이 좋음)
- HTTP - 80, HTTPS - 443

### ✔ DNS (Domain Name System)
- 도메인에 IP주소 맵핑
- IP 주소가 바뀌어도 도메인만 있으면 IP 찾을 수 있음

## URI와 웹 브라우저 요청 흐름
### ✔ URI? URL? URN?
- URI : 리소스를 식별함
   -  **`URL`** : Resource Locator (위치를 식별)
      - scheme://[userinfo@]hose[:port][/path][?query][#fragment]
      - https://[www.google.com][:443][/search][?q=hello&hl=ko][#html내 북마크]
   - URN : Resource Name (이름을 식별), 보편화X

### ✔ HTTP 메시지 전송 
- 웹브라우저가 HTTP 메시지 생성
   >GET /search?q=hello&hl=ko <br/>HTTP/1.1 Host:www.google.com
- 소켓 라이브러리를 통해 TCP/IP계층에 전달
   - TCP/IP 연결(IP, PORT) : syn / syn+ack / syn
   - 데이터 전달
- 구글서버에서 요청패킷 확인 후 HTTP 응답 메시지 생성하여 전달
- 웹 브라우저 HTML 렌더링

## HTTP 기본
### ✔ 무상태 프로토콜 (Stateless)
- 서버가 클라이언트의 상태를 보존하지 않음 
- 클라이언트가 요청할때부터 필요한 정보를 다 담아서 요청
- 항상 같은 서버를 유지 할 필요가 없으므로 서버 확장성 높음(스케일 아웃, 수평 확장)
- 서버 개발자들이 어려워하는 업무
   - 선착순 이벤트, 명절 KTX예약, .. 같은 시점에 발생하는 대용량 트래픽

### ✔ 상태 유지 (Stateful)
- 로그인한 사용자의 경우 로그인 했다는 상태를 서버에 유지
- 일반적으로 브라우저 쿠키와 서버 세션 등을 사용해서 상태 유지
- 상태 유지는 최소한만 사용

### ✔ HTTP 메시지 구조
- **start-line**
   - request-line(요청) : [Method(`GET/POST/PUT/DELETE`)] [/요청대상] [HTTP버전]
   - status-line(응답) : [HTTP버전] [상태코드(200/400/...)] [이유구문] CRLF
- **header** (header-field CRLF)
   - Host: [주소]
   - HTTP 전송에 필요한 모든 부가정보
- empty line (CRLF)
- **message body**
   - 실제 전송할 데이터
   - HTML문서, 이미지, 영상, JSON, ...

## HTTP 메서드
### ✔ API URI 설계
- `리소스`와 `행위`를 분리
- `GET` : /members, /members/{id}
   - 요청에 body가 없음
- `POST` : /members/{id}
   - 요청에 body가 있음
   - 새 리소스 생성 (등록)
   - 요청 데이터 처리 (프로세스 처리)
   - 다른 메서드로 처리하기 애매한 경우
- `PUT` : /members/{id}
   - PUT : 리소스 `완전히` 대체, 리소스가 없으면 생성
   - PATCH : 리소스 `부분변경`
- `DELETE` : members/{id}

### ✔ HTTP 메서드의 속성
- 안전(Safe)
   - 호출해도 리소스를 변경하지 않는다 (`GET`)
- 멱등(Idempotent)
   - 몇번을 호출해도 결과가 똑같다 (`GET`, `PUT`, `DELETE`)
- 캐시가능(Casheable)
   - 응답 결과 리소스를 캐시해서 사용해도 되는가? 
   - `GET`, `HEAD` (`POST`, `PATCH` : 실제로는 사용 잘 안함)

## HTTP 메서드 활용
### ✔ 데이터 전달방식 (클라이언트 -> 서버)
- 정적 데이터 조회
   - 이미지, 정적 텍스트 문서
- 동적 데이터 조회
   - 쿼리 파라미터를 통한 전송 (`GET`)
   - 주로 정렬 필터(검색어)
- HTML Form 데이터 전송 (`POST`, `GET`)
   - 메시지 바디를 통한 전송
   - `POST` : 메시지 바디에 데이터를 넣음
   - `GET` : URL 경로에 쿼리로 데이터를 넣음
   - < form action="/save" method="POST" enctype="multipart/form-data">
- HTTP API 데이터 전송 (`POST`, `PUT`, `PATCH`)
   - 메시지 바디를 통한 전송
   - 서버 to 서버
   - 웹 클라이언트 (AJAX)  

### ✔ HTTP API 설계 예시 [`REST Resource Naming Guide`](https://restfulapi.net/resource-naming/)
- HTTP API - 컬렉션 (서버가 URI 관리)
   - `POST 기반` 등록 (회원 등록 시스템)
      - 클라이언트는 등록 될 리소스의 URI를 모름
      - `서버`가 새로 등록 된 리소스 URI를 생성해줌
      - 여기서 컬렉션은 "/members"
- HTTP API - 스토어 (클라이언트가 URI 관리)
   - `PUT 기반` 등록 (파일 관리 시스템)
      - `클라이언트`는 등록 될 리소스의 URI를 알고 있어야 함 "/files/{filename}"
      - `클라이언트가` 직접 리소스 URI를 지정함
      - 여기서 스토어는 "/files"
- HTML FORM 사용 (`GET`, `POST`만 지원)
   - `컨트롤 URI` (/new, /edit, /delete ...)
   - 회원목록 : `GET` /members
   - 회원등록 폼 : `GET` /members/new 
   - 회원등록 : `POST` /members/new 
   - 회원조회 : `GET` /members/{id} 
   - 회원수정 폼 : `GET` /members/{id}/edit 
   - 회원수정 : `POST` /members/{id}/edit 
   - 회원삭제 : `POST` /members/{id}/delete  
  
## HTTP 상태코드
### ✔ 200 (Successful)
- 200 OK
- 201 Created : 요청 성공해서 새로운 리소스가 생성됨 (POST)
- 202 Accepted : 요청이 접수되었으나 처리가 완료되지 않음
- 204 No Content : 요청을 성공적으로 수행했지만, 응답 페이로드 본문에 보낼 데이터가 없음
  
### ✔ 300 (Redirection)
- 요청을 완료하려면 추가 행동이 필요
- 웹 브라우저는 300대 응답의 결과에 Location 헤더가 있으면, Location 위치로 자동 이동(Redirect)
- 영구 리다이렉션 : 특정 리소스의 URI가 영구적으로 이동
   - 301 Moved Permanently : 리다이렉트 시 GET (본문 제거될 수 있음)
   - 308 Permanent Redirect : 리다이렉트 시 POST
- 일시 리다이렉션 : 일시적인 변경 
   - 302 Found : 리다이렉트 시 GET (본문 제거될 수 있음)
   - 307 Temporary Redirect : 리다이렉트시 요청 메서드와 본문 유지
   - 303 See Other : 리다이렉트 시 GET
   - Post/Redirect/Get (주문 완료 후 주문 내역 화면으로 이동)
      - POST 주문 후에 주문 결과 화면을 GET 메서드로 리다이렉트(응답 302, 303)
      - 새로고침해도 결과 화면을 GET으로 조회 (응답 200)
- 기타 리다이렉션
   - 304 Not Modified : 캐시를 목적으로 사용 (캐시로 리다이렉트), 응답에 메시지 포함X

### ✔ 400 (Client Error)
- 오류의 원인이 클라이언트에 있음
- 클라이언트가 요청을 잘못했으므로 재요청해도 실패함
- 400 Bad Request : 요청 파라미터가 잘못 되었을때
- 401 Unauthorized : 클라이언트가 해당 리소스에 대한 인증이 필요함
- 403 Forbidden : 서버가 요청을 이해했지만 승인을 거부함 (접근권한 불충분)
- 404 Not Found : 요청 리소스를 찾을 수 없음

### ✔ 500 (Server Error)
- 오류의 원인이 서버에 있음
- 재요청 시 성공할 가능성이 있음
- 500 Internal Server Error
- 503 Service Unavailable : 서버 일시적 과부하 또는 예정된 작업으로 요청 처리 불가

## HTTP 헤더
### ✔ 표현(Representation)
- 메시지 본문(표현 데이터)을 해석하기 위한 정보
- 전송과 응답에 둘다 사용
- Content-Type : 표현 데이터의 형식 (text/html;charset=UTF8, application/json, image/png)
- Content-Encoding : 표현 데이터의 압축방식(gzip, deflate, identity)
- Content-Language : 표현 데이터의 자연 언어 (ko, en, en-US)
- Content-Length : 표현 데이터의 길이 (바이트 단위)
  
### ✔ 협상(Content Negotiation)
- 클라이언트가 선호하는 표현 요청
- 요청 시에만 사용
- Quality Values(q)값 사용, 0~1, 클수록 높은 우선순위, 생략하면 1
   - Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7

### ✔ 전송방식
- 단순전송: Content-Length:100
- 압축전송 : Content-Encoding:gzip
- 분할전송 : Transfer-Encoding:chunked, Content-Length X
- 범위 전송 : Content-Range:bytes 1001-2000 / 2000

### ✔ 정보성 헤더
- referer : 현재 요청된 페이지의 이전 웹 페이지 주소, 유입 경로 분석
- user-agent : 클라이언트 애플리케이션 정보(Mozilla, AppleWebKit, Chrome, Safari,..)
- server: 요청을 처리하는 origin 서버의 소프트웨어 정보
- `host` : 요청에서 사용하는 필수값, 요청한 호스트 정보(도메인)
- location : 페이지 리다이렉션
- retry-after : 서비스가 언제까지 불능인지 알려줄 수 있음(503 Service Unavailable)
- www-authenticate: 리소스 접근 시 필요한 인증방법 정의

### ✔ 쿠키
- set-cookie : 서버에서 클라이언트로 쿠키 전달(응답)
   - Expires: 만료일 설정(GMT)
- cookies : 
   - 모든 요청에 쿠키 정보 자동 포함
   - 사용자 로그인 세션관리(세션 id, 인증 토큰), 광고 정보 트래킹
   - 쿠키 정보는 항상 서버에 전송되므로 네트워크 트래픽 추가 유발
   - domain=example.org => example.org 및 dev.example.org,.. 에서 사용가능
   - path=/home => /home 및 /home/level1, /home/level1/lever2에서 사용가능
   - secure : https인 경우에만 전송
   - httponly : http전송에만 사용 (Java Script에서 접근 불가), XSS 공격 방지
   - SameSite : 요청 도메인과 쿠키 설정 도메인이 같은 경우만 쿠키 전송, XSRF 공격 방지

## HTTP 캐시
### ✔ 캐시 기본동작
- cache-control: max-age=60 : 캐시가 유효한 시간 (60초)
- 서버에 최초 요청 시 응답 결과를 캐시에 저장,
- 두번째 요청 시 캐시 유효시간 내에 있으면 캐시에서 조회
- 세번째 요청 시 캐시 시간초과 했을 경우 서버에 재요청, 응답 결과를 캐시에 저장
- 캐시 유효 시간이 초과하면 서버를 통해 데이터를 다시 조회하고, 캐시를 갱신함

### ✔ 검증 헤더와 조건부 요청 헤더
- Last-Modified, If-Modified-Since
   - Last-Modified: 데이터가 마지막에 수정된 시간 (UTC표기법)
   - 캐시 유효시간 초과 시 서버에 재요청 보낼 때 최종수정일을 같이 보냄(if-modified-since: 최종수정시간)
   - 서버에서 요청을 받았을 때 최종수정일이 변경되지 않았으면 `304 Not Modified` && HTTP Body 없이 헤더만 전송
   - 클라이언트는 캐시 메타정보 갱신 후 저장되어있는 데이터 재활용
   - 서버에서 요청을 받았을 때 최종수정일이 변경되었으면 `200 OK` && 모든 데이터 전송 (Body 포함)
   - 단점 : 데이터를 수정해서 날짜는 다르지만 데이터 결과가 같을때
- ETag, If-None-Match
   - ETag : 캐시용 데이터에 임의의 고유한 버전 이름을 달아둠
   - 데이터가 변경되면 이 이름을 바꾸어서 변경함 (Hash 다시 생성)
   - 캐시 제어 로직을 서버에서 완전히 관리

### ✔ 캐시 제어 헤더
- Cache-Control (캐시 지시어)
   - max-age : 캐시 유효 시간, 초 단위
   - no-cache : 데이터는 캐시해도 되시만, 항상 origin 서버에 검증하고 사용
   - no-store : 데이터에 민감한 정보가 있으므로 저장X
   - public : 응답이 public 캐시에 저장되어도 됨
   - private : (기본값)
   - s-maxage : 프록시 캐시에만 적용되는 유효 시간

### ✔ 캐시 무효화
- Cache-Control: no-cache, no-store, must-revalidate, Pragma: no-cache
   - must-revalidate : 캐시만료 후 최초 조회 시 origin 서버에서 검증
   - Pragma: no-cache : HTTP 1.0 하위 호완