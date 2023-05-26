## 인터넷 네트워크
### 💜 IP (Internet Protocol) 
- `출발지 IP`, `목적지 IP` 등으로 IP패킷을 만들고 그안에 데이터 넣어서 전송하면 인터넷(노드)를 거쳐 목적지IP(서버)에 도착
- IP는 바뀔 수 있음
- 한계
   - 비연결성 : 패킷을 받을 대상이 없거나, 서비스 불능 상태여도 패킷 전송
   - 비신뢰성 : 패킷소실, 패킷 전달 순서 문제 발생

### 💜 TCP(Transmission Control Protocol)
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

### 💜 PORT
- 같은 IP 내에 프로세스 구분
- 0 ~ 65535 할당 (0 ~ 1023은 잘 알려진 포트로 사용하지 않는것이 좋음)
- HTTP - 80, HTTPS - 443

### 💜 DNS (Domain Name System)
- 도메인에 IP주소 맵핑
- IP 주소가 바뀌어도 도메인만 있으면 IP 찾을 수 있음

## URI와 웹 브라우저 요청 흐름
### 💜 URI? URL? URN?
- URI : 리소스를 식별함
   -  **`URL`** : Resource Locator (위치를 식별)
      - scheme://[userinfo@]hose[:port][/path][?query][#fragment]
      - https://[www.google.com][:443][/search][?q=hello&hl=ko][#html내 북마크]
   - URN : Resource Name (이름을 식별), 보편화X

### 💜 HTTP 메시지 전송 
- 웹브라우저가 HTTP 메시지 생성
   >GET /search?q=hello&hl=ko <br/>HTTP/1.1 Host:www.google.com
- 소켓 라이브러리를 통해 TCP/IP계층에 전달
   - TCP/IP 연결(IP, PORT) : syn / syn+ack / syn
   - 데이터 전달
- 구글서버에서 요청패킷 확인 후 HTTP 응답 메시지 생성하여 전달
- 웹 브라우저 HTML 렌더링

## HTTP 기본
### 💜 무상태 프로토콜 (Stateless)
- 서버가 클라이언트의 상태를 보존하지 않음 
- 클라이언트가 요청할때부터 필요한 정보를 다 담아서 요청
- 항상 같은 서버를 유지 할 필요가 없으므로 서버 확장성 높음(스케일 아웃, 수평 확장)
- 서버 개발자들이 어려워하는 업무
   - 선착순 이벤트, 명절 KTX예약, .. 같은 시점에 발생하는 대용량 트래픽

### 💜 상태 유지 (Stateful)
- 로그인한 사용자의 경우 로그인 했다는 상태를 서버에 유지
- 일반적으로 브라우저 쿠키와 서버 세션 등을 사용해서 상태 유지
- 상태 유지는 최소한만 사용

### 💜 HTTP 메시지 구조
- start-line
   - request-line(요청) : [Method(`GET/POST/PUT/DELETE`)] [/요청대상] [HTTP버전]
   - status-line(응답) : [HTTP버전] [상태코드(200/400/...)] [이유구문] CRLF
- header (header-field CRLF)
   - Host: [주소]
   - HTTP 전송에 필요한 모든 부가정보
- empty line (CRLF)
- message body
   - 실제 전송할 데이터
   - HTML문서, 이미지, 영상, JSON, ...

## HTTP 메서드
 - GET / POST / PUT / PATCH / DELETE
 - 안전 / 멱등 / 캐시가능

## HTTP 메서드 활용
 - 쿼리 파라미터 / 폼 / API

## HTTP 상태코드
 - 200 / 300 (리다이렉트) / 400 / 500

## HTTP 헤더
 - 표현 / 협상 / 전송방식 / 쿠키

## HTTP 캐시
 