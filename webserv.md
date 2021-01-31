slack에서 지엽적인 오류는 제외.

- - -

1. webserv 개요
RFC문서를 읽고 HTTP프로토콜 규칙을 준수하는 웹서버를 만드는 프로젝트. 웹서버는 다양한 방식으로 구현할 수 있는데, 해당 프로젝트의 경우 select() 함수를 이용한 단일 프로세스 multiplexing 서버.

2. 참고자료
- HTTP 서버 기본 예제 : https://medium.com/from-the-scratch/http-server-what-do-you-need-to-know-to-build-a-simple-http-server-from-scratch-d1ef8945e4fa
- HTTP 프로토콜에 대한 설명 : https://www.ntu.edu.sg/home/ehchua/programming/webprogramming/HTTP_Basics.html
- I/O multiplexing : https://notes.shichao.io/unp/ch6/#readset-writeset-and-exceptset-as-value-result-arguments
- rfc3875(cgi 프로토콜) : https://tools.ietf.org/html/rfc3875

3. workflow
- (1) 설정파일 파싱 / select()를 이용한 서버의 기본뼈대 만들기
- (2) RFC를 읽고 HTTP method GET -> POST -> 기타등등 의 순서대로 구현. 메소드 하나씩 구현할 때마다 테스터를 이용해서 테스트.
- (3) CGI 구현

4. 주의사항 & 조언
- (1) 설정파일은 nginx 를 참고하되, 완전히 똑같을 필요는 없음.
- (2) select() 는 read set, write set 을 한번에 체크하고 select() 이후 클라이언트 소켓별로 단 한번의 read 또는 write 를 써야만 한다. 이는 subject에도 명시되어있으며, 이를 어길시 0점. 해당 부분이 문제가 되면 코드를 처음부터 갈아엎어야하는 불상사가 생길수도...
- (3) read/recv/write/send 의 리턴값을 반드시 체크. -1, 0, 그 이상인지 모두 체크해야함. errno 체크시 0점.
- (4) curl, telnet 명령어를 이용한 테스트는 필수. 특히 telnet이 동작하는 방식을 잘 보면 단일 연결에 여러개의 http request 를 보낼 수 있는 것을 알 수 있는데 tester 를 통과하려면 단일 연결에 여러개의 요청을 처리할 수 있어야 한다. (nginx 를 이용, telnet으로 테스트해보자)
- (5) siege -b 명령어로 서버 부하테스트에서 99.5% 를 넘겨야함. 해당 명령어를 수행하면 무한루프가 되는데 ctrl-c 를 할때까지 멈추지 않고 계속 무한히 돌아가야함.
- (6) 영어를 잘하는 동료와 같이하면 좋음.
- (7) rfc 의 모든 부분을 읽을 필요는 없다. 꼭 알아야 하는 중요한 부분만 읽으면 되는데 문제는 중요한 부분이 뭔지 모른다는 것. 중요한게 무엇인지 알기 위해서는 읽고 또 읽어야한다....
- (8) 오랫동안 테스터를 통과하지 못하면 테스터가 문제가 있다는 현실부정 & 뇌내망상이 생기는데 테스터에는 절대로 문제가 없다. 문제가 있는건 내 코드.
- (9) 테스터를 통과하면 엄청난 것을 볼 수 있다.

- - -

- [rfc 7230 ~ 7235 번역](https://roka88.dev/111)
- [ABNF rfc5234](https://tools.ietf.org/html/rfc5234)
- [RFC 1945(HTTP 1.0) ABNF](https://b.luavis.kr/http/http-ABNF)

Q) ABNF 파싱은 어떻게 하셨나요..?
A) Rfc 7230에 request format 이 어떻게 생겼는지 읽고, 모르는 문법은 그때그때 abnf 문서 찾아봤습니다. Request 파싱 부분은 제가 하지 않아서 구체적인 답변은 못드리겠네요.

- - -

Q) On Linux our webserv now passes the entire tester provided in the project page.
However, on MacOS we are failing on the 20 workers * 5000 test with this error message.
Has anybody else had a similar issue?
And how did you fix it?

A) I’ll test on my webserv but it seems quite short, so the problem might not be the delay
Try to check with Wireshark or tcpdump the packets when the tester raise the fatal error
Are you using select with the file descriptor which contain the body of the page at the root / ?

- - -

Q) Hi guys, I am currently doing webserv, which is the project of implementation of http server. I am hesitating to decide between two ways for receiving client request, so i would like to get some advice from you. When we receive http request from client, because we don't know how long it is, we should use read() many times for receiving all the request and save this in server memory. Reading request can be done in one time or several times if it is too long... The point i concerned is, if many clients are trying to access, maybe it will happen the lack of memroy in server. So i wonder if I create file per client request, and save request data in here instead of saving request in heap memory. Is it realistic and possible way ? Thanks in advance

A) File access is very slow https://gist.github.com/jboner/2841832
A) you should read multiple times because data can be sent in multiple packets
and you store it and each part received you add it to a variable that will hold the request and then you process it and just created a simple string variable and it is working

- - -

Q) Currently failing test Test GET Expected 404 on http://127.0.0.1:4193/directory/Yeah
The tester config says : /directory/ must answer to GET request and the root of it would be the repository YoupiBanane and if no file are requested, it should search for youpi.bad_extension files
Don't understand why it's expecting a 404 since youpi.bad_extension exist at YoupiBanane/youpi.bad_extension ? I am currently sending 200 with content of youpi.bad_extension
(think I misunderstood the last part it should search for youpi.bad_extension files , does it indeed mean that I should look for youpi.bad_extension if target is a directory and in route /directory/ ?)

A) they mean index page should be youpi.bad_extension, so the index page search would fail

- - -

Q) Hello, I'm working on webserv rn and have some doubts concerning the Transfer-Encoding header. The header can have 4 distinct types of compression algorithms as its value (chunked, compressed, deflate, gzip) , do we really need to reimplement them all ? In which case, can we use zlib for the deflate algorithm for example? The subject only lists the headers to implement without going into further details, and that header sounds like a whole lot of work

A) I did only chunked encoding and the tester accepted that.
Once you pass the provided tester, you are good to go!

- - -

Q) in webserv, we should implement Transfer-Encoding header.
and Transfer-Encoding is response header, not request header.
then when will you use Transfer-Encoding?

A) requests can have transfer encoding too
you should use transfer-encoding whenever you don't know the content length ahead of time

A) 저희 팀은 청크드 인코딩 하는 기준을
- 1) body size가 서버기준에서 너무 크거나
- 2) client에 send하는 시점에 body size가 특정이 안될 때 하는 것으로 정했습니다.
- 결과적으로 아래 두 경우에 청크드 인코딩할 예정이어요~
- 1. 버퍼사이즈 넘는 파일크기를 응답할 때
- 2. Cgi 출력값을 응답할 때

- - -

Q) Hi, is there someone who knows about this error on webserv tester ?
```FATAL ERROR ON LAST TEST: Get http://localhost:8080/: EOF```

A) Don't know the context for this but EOF means "End Of File". Usually this is because you missed a closing tag of somesort somewehere and things reach end of file before they expect it

- - - 

Q) Hi! I have a question about webserv project.
The subject has an item about setup route.
Do I understand correctly that "route" in webserv is the same as "location" in nginx config file?

A) Yes

- - -

Q) in webserv. do we need to implement query strings and url-decode?

A) It says which RFC's you have to implement, and those RFC's do describe that if I read that correctly.

- - -

Q) macOS 에서 socket 을 non blocking 으로 만들때 fcntl 말고 다른 방법은 없는건가요? 리눅스에서 recv 나 send 마지막 인자로 MSG_DONTWAIT 플래그가 있는데 maxOS manual 을 보니까 없네요. 

A) webserv 과제에서 주제에 fcntl 을 반드시 사용해야하만 한다 고 명시된 이유가 저희가 주어진 함수로 macOS 에서 fcntl 이외의 방법으로 논 블럭을 못하기 때문으로 이해했었거든요. 반면에 exam06 과제 마지막에는 fcntl 을 이용해서 테스트하라 는 문장이 있어요.  fcntl 을 사용하지 말라면서 fcntl 을 사용해서 테스트하라는 말인데....
그럼  우리가 제출하는 서버인 deepthought 가 linux 라는 가정하에 recv / send 에 MSG_DONTWAIT 옵션을 사용해서 nonblock 으로 만들어 주는게 출제 의도가 아닐까 생각중이었어요.

- - -

Q) Hi I am starting with the project webserv and I'm lost with what I'm allow to use and what not. For example, can I install cgicc library and use it ?

A) No

- - -

Q) Hello. I've got several questions about webserv project.
Should we implement optional methods like PUT, POST, DELETE, etc (cuz RFC7231 says that only GET and HEAD are mandatory)? If yes, we should send POST request body through cgi? And if we have simple index.html page we have to return 405 status code (Method not allowed)?

A) put is required because of the tester and yes you should return 405

- - -

Q) Hi, Im' in Webserv . Our team has an issue when sending CGI responses to chunked. The requested entity is too large when sending data to child process, so it is divided several times and send to child process. However, once the data is sent, the WRITE set of write_fd_to_cgi that send the data to the child process is set but it is not detected in select. What's strange is that there is no problem when the buffer size is small (about 500 ), but there is a problem when the buffer size is too large or when the request body is too large. Does anyone have a similar issue or know a solution?

A) 질문만 있다

- - -

Q) for webserv the old subject pdf said openssl is allowed, however in the new subject it has been removed but the bonus still asks for https support, are we allowed to use openssl or leave out the https part? or do we have to rewrite openssl

A) rewrite openssl

- - -

There is also https://en.wikipedia.org/wiki/Hyper_Text_Coffee_Pot_Control_Protocol and https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/418 which you can implement in the webserv project (http server)

- - -

Q) webserv에서 CGI를 작성하다 헷갈리는 점이 있어서 질문 올립니다.  저희 팀은 php같은 경우에는 config에다가 cgi_path를 지정해놓고, .php같은 확장자가 들어올 때마다 cgi_path에 있는 CGI를 실행했습니다. (예를 들어 cgi_path에 php-cgi가 들어있고, target이 index.php라면 index.php를 php-cgi에게 전달하는 방식)
그런데 위키백과를 보면
http://localhost/cgi-bin/script.pl/with/additional/path
이런식으로 URL상에서 CGI를 정하고, 거기다가 with/additional/path를 PATH_INFO로 보내라는데 어떤게 맞을까요? 이 방식은 PHP랑은 또 다른것 같아서..

A) 테스터를 보니 원래 방식 (cgi_path를 명시)이 맞는 것 같아 다시 고치고 있네요 ㅠㅅㅠ
A) 이걸 왜 지금봤지..! 우리는 default로 (php가 아닌) cgi_path를 적어주었고, url에 php가 들어왔을 때만 해당 php path를 넘겨줬어!

- - -

Q) 지금 테스터도 돌리려고 하는데 /post_body는 any POST에 응답해야한다고 하는데,
여기선 뭘 응답해야 하는거야..?

A) 잘기억은안나는데 그 포스트바디 라우트에 limit except가 걸려있던것같거든? 그 안에 해당하는 것들(200응답)은 그냥 index.html같은 거 아무거나 응답해도됐던것같아 전부 reject면 아마 bad status code 나올듯!

Q) 우리가 근데 reject 했던 이유가 CGI가 아닌 request는 POST 데이터를 처리할 주체가 없어서

A) 포스트바디 라우트에 들어오면 다 cgi로 돌리는건..? 일단 200 응답하게 바꾸면 테스터는 통과할거!

- - -

webserv CGI에서 php-cgi를 실행할 때는 REDIRECT_STATUS, SCRIPT_FILENAME을 명시해야 만 제대로 실행이 되네요.  삽질좀 했습니다. CGI 표준에 있는 것도 아닌데 이게 뭐람..
관련 글 : https://woozle.org/papers/php-cgi.html (

- - -

Q) in webserv, if nginx and rfc acts differently,
what should I follow?

A) Always follow rfc. But tester comes first. :joyjoy:

