1. Docker Container 통신 오류 
한 EC2내의 Docker끼리 Docker network로 묶지 않고 통신 하였을때 통신이 안되서 발생하는 오류. <br/>
해결법 : create nework로 네트워크 생성한 후 network connect [containerId]로 한 네트워크로 묶어야 한다.

2. Cors 에러
Spring Cloud API GateWay에서 WebFilter를 사용해 허용 origin을 정해주지 않으면 발생한다. <br/>
해결법 : WebFilter에서 Header에 ALLOWED_ORIGIN 주소를 넣고 전송한다.

3. FilePart로 Image를 받아올시 Amozon S3에 이미지가 깨져서 들어가는 현상<br/>
중간에 받아온 FilePart에서 이미지를 저장하는 과정에서 구독이 발생하지 않았다.<br/>
해결법 : publish 된 Mono를 .subcribe()로 해당 로직을 구독시킨 후 해결

4. 한번은 API통신이 성공하고 한번은 실패하는 현상<br/>
Eureka 서버에 2개의 같은 ID를 가진 APP이 붙게되면 로드밸런싱 기능을 활용해 서로에게 한번씩 요청하므로 발생하는 현상이다.<br/>
해결법 : 하나의 Eureka서버에 두개의 같은 name을 가진 Application이 등록되지 않도록 관리해야 한다.

5. 200 Ok는 발생하는 삭제되지 않는 현상<br/>
Mono<Void>를 리턴하므로 200 Ok는 발생했지만 Delete는 구독이 되지 않으므로 삭제가 이루어지지 않았다.

6. 헤더는 400 Request를 보내지만 반환값은 404인 경우<br/>
해결법 : 예외처리를 하지 않아서 발생하는 현상으로 Exception 처리 진행.

7. Kibana 서버 기동시 Kibana server not ready yet 나오는 오류 : 로그를 볼경우, 디렉토리 파일 권한 부족으로 접근이 안되서 발생하는 경우였다.<br/>
sudo를 통해 Kibana관련 파일 설치시, 주인이 root로 지정되는데 그렇기에 현재 실행 사용자가 접근을 하지 못해서 발생하는 오류이다.<br/>
해결법 : 1) chown +R을 사용하거나 2) chmod를 사용해서 디렉토리 권한을 변경시켜주어야 한다.

8. logstash pipeline을 설정할때, output elasticsearch에 보낼 index명을 지정해줄때 대문자가 포함되어서는 안된다.<br/>
해결법 : 대문자들을 전부 _로 바꾸거나 lowercase로 바꾸어서 수정하였다.

9. redis서버 설정 후 Application에서 접근할때, DENIED Redis is running in protected mode because protected mode is enabled 에러 발생 <br/>
원인 : 보안정책에 의해 막힌것이므로 <br/>
해결법 :<br/>
해결방법은 2가지이다.<br/>
1- redis 서버 비밀번호를 입력하고 들어간다.<br/>
2- redis cli로 들어가서 CONFIG SET protected-mode no를 입력한 후 protected mode를 해제한다.

10. 항상 신경을 못쓰지만, java에서 String 비교할때는 == 을 할시 주소값을 비교하므로, <br/>
해결법 : equals메소드를 사용해야 한다. (항상 의도를 가지고 코딩을 해야 한다)

11. Unable to find GatewayFilterFactory with name Method gateway filter에러 spring cloud gateway 설정이 잘못되어 발생하는 에러이다<br/>
해결법 : predicates: 설정 밑에 - Method: 의 형식으로 설정을 추가하지 않아서 발생하는 에러이다. <br/>
즉 설정 파일에 문제가 생겨서 발생하는 에러이다.

12. Google Smtp를 사용해서 메일을 보낼시, 구글 아이디랑 비밀번호 설정을 하여야 하는데, 일반적인 구글 이메일과 비밀번호를 설정파일에 설정시 not accepted에러가 뜬다.<br/>
해결법 : 2단계 보안설정을 off해주거나 휴대폰인증을 통해 2단계 보안인증을 받고 앱비밀번호를 발급받아서 그 비밀번호를 설정파일 비밀번호에 넣어줘야 해결이 되었다.

13. java.lang.illegalstateexception: block()/blockfirst()/blocklast() are blocking, which is not supported in thread reactor-http-nio-5 오류<br/>
- 절차 : Mono안에 존재하는 내장객체를 꺼내서 내장 객체안에 있는 메소드를 통해 내부 데이터를 꺼내올때,  .block()이라는 메소드를 사용하니 발생하였다.<br/>
- 원인 : WebFlux 비동기, 논블록킹으로 동작시키기 위해 설계된 Framework이며, Netty는 이를 지원하기 위해 최적화된 내장 WAS이다.<br/>
따라서 비동기, 논블록킹 방식으로 프로그램은 흐르게 되고, 이러한 비동기, 논블록킹 방식에서는 블록킹 방식이 지원이 되지 않는 thread가 존재한다.<br/>
이러한 thread를 .block() 메소드로 blocking을 시도할시 블록킹을 하면 안되는 thread이므로 위와 같은 에러가 발생한다.<br/>
- 해결방법 : 두가지 방법이 존재한다. blocking이 가능한 thread를 생성하여 block을 하는 방법과 block을 쓰지 않고 내장객체에 접근하는 방법이다.<br/>
1) Spring boot starter web의존성을 추가한다. 의존성을 추가한 후 .block()메소드를 사용하면 기존 thread reactor-http-nio-5가 아닌 block방식을 지원하는 nio-8081-exec-2이라는 thread가 실행되서 동작한다.
2) block을 쓰지 않고 다른 방식으로 내장객체에 접근하는 방법이다. 모노라는 데이터 흐름은 .map()을 통해 구독흐름으로 연결할수 있고 이 .map()안에 더블 세미콜론을 이용한 method reference를 연결할수 있다. <br/><br/>
예를 들어서 String을 반환하는 getMessage()함수가 존재한다면 String message = signalMessageMono.map(SignalMessage::getMessage)와 같은 방식으로 내부 String을 가져올수 있다. <br/><br/>
두가지 방법중 서버가 지향하는 논블록킹, 비동기 방식을 지원하면서, 예외사항을 두지 않고(spring boot starter web 의존성을 추가할시 다른 부분에서 어떤 sideeffect가 발생할지 예측이 안되므로), 서버에 부하가 되지 않는 2번째 방법을 선택하여 해결하였다. 

14. port 문제<br/>
외부와 통신할경우, 소프트웨어 port를 열어놔야 외부와의 소통이 가능하다.<br/>
SMTP의 경우 기본적으로, smtp.gmail.com의 경우 587 port를 기본으로 한다.