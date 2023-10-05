### http client 튜닝 
1. http://tleyden.github.io/blog/2016/11/21/tuning-the-go-http-client-library-for-load-testing/
2. https://tech.buzzvil.com/blog/http-connection-pool-in-go-explained/
3. https://blog.banksalad.com/tech/go-best-practice-in-banksalad/
4. https://go.dev/src/net/http/transport.go


### http trace go doc
1. https://pkg.go.dev/net/http/httptrace


### ClientTrace 구조체 분석

<pre>
/*
 GetConn은 연결이 생성되거나 유휴 풀에서 가져오기 전에 호출됩니다. hostPort는 대상 또는 프록시의 "호스트:포트"입니다.
이미 유휴 캐시된 연결이 있는 경우에도 GetConn이 호출됩니다.
*/
 GetConn func(hostPort string)
</pre>

<pre>
/*
 GotConn은 성공적인 연결을 얻은 후에 호출됩니다. 연결을 얻는 데 실패한 경우에 대한 훅(hook)은 없습니다. 대신에 Transport.RoundTrip의 오류를 사용하십시오.
*/
 GotConn func(GotConnInfo)
</pre>

<pre>
 /*
 PutIdleConn은 연결이 유휴 풀로 반환될 때 호출됩니다. err이 nil인 경우, 연결은 성공적으로 유휴 풀로 반환되었습니다.
 err이 nil이 아닌 경우, 그 이유를 설명합니다. 
 연결 재사용이 Transport.DisableKeepAlives를 통해 비활성화된 경우 PutIdleConn은 호출되지 않습니다.
 PutIdleConn은 호출자의 Response.Body.Close 호출이 반환되기 전에 호출됩니다. 
 HTTP/2의 경우, 이 훅은 현재 사용되지 않습니다.
 */
 PutIdleConn func(err error)
</pre>

<pre>
/*
 GotFirstResponseByte은 응답 헤더의 첫 번째 바이트가 사용 가능한 경우 호출됩니다.
*/
 GotFirstResponseByte func() 
</pre>

<pre>
 /*
 Got100Continue은 서버가 "100 Continue" 응답으로 응답하는 경우 호출됩니다.
 */
 Got100Continue func()
</pre>

<pre>
 /*
 Got1xxResponse는 마지막 1xx 이외의 응답 이전에 반환된 각 1xx 정보 응답 헤더에 대해 호출됩니다. Got1xxResponse는 "100 Continue" 응답에 대해서도 호출되며 Got100Continue도 정의된 경우에도 호출됩니다.
 이 함수가 오류를 반환하면 해당 오류 값으로 클라이언트 요청이 중단됩니다.
 */

 Got1xxResponse func(code int, header textproto.MIMEHeader) error
</pre>

<pre>
 /*
 DNSStart은 DNS 조회가 시작될 때 호출됩니다.
 */
 DNSStart func(DNSStartInfo)
</pre>

<pre>
 /*
 DNSDone은 DNS 조회가 종료될 때 호출된다.
 */ 
 DNSDone func(DNSDoneInfo
</pre>

<pre>
 /*
  ConnectStart은 새로운 연결의 Dial이 시작될 때 호출됩니다. 
 net.Dialer.DualStack (IPv6 "Happy Eyeballs") 지원이 활성화된 경우, 이 함수는 여러 번 호출될 수 있습니다.
 */
 ConnectStart func(network, addr string)
</pre>

<pre>
 /*
 ConnectDone은 새로운 연결의 Dial이 완료될 때 호출됩니다. 제공된 err은 연결이 성공적으로 완료되었는지 여부를 나타냅니다.
 net.Dialer.DualStack ("Happy Eyeballs") 지원이 활성화된 경우, 이 함수는 여러 번 호출될 수 있습니다.
 */

 ConnectDone func(network, addr string, err error)
</pre>

<pre>
 /*
  TLSHandshakeStart은 TLS 핸드셰이크가 시작될 때 호출됩니다. 
  HTTP 프록시를 통해 HTTPS 사이트에 연결할 때, 핸드셰이크는 프록시가 CONNECT 요청을 처리한 후에 발생합니다.
 */
 TLSHandshakeStart func()
</pre>

<pre>
 /*
  TLSHandshakeDone은 TLS 핸드셰이크 후에 호출되며, 성공적인 핸드셰이크의 연결 상태 또는 핸드셰이크 실패 시에는 non-nil 에러와 함께 호출됩니다.
 */
 TLSHandshakeDone func(tls.ConnectionState, error)
</pre>

<pre>
  /*
 WroteHeaderField는 Transport가 각 요청 헤더를 작성한 후에 호출됩니다. 
 이 호출 시점에서 값들은 버퍼에 저장되어 있을 수 있고 아직 네트워크로 전송되지 않았을 수 있습니다.
  */
 WroteHeaderField func(key string, value []string)
</pre>

<pre>
 /*
 WroteHeaders는 Transport가 모든 요청 헤더를 작성한 후에 호출됩니다.
 */
 WroteHeaders func()
</pre>

<pre>
 /*
 Wait100Continue은 Request가 "Expect: 100-continue"을 지정하고 
 Transport가 요청 헤더를 작성했지만 요청 본문을 작성하기 전에 서버로부터 "100 Continue"를 기다리고 있는 경우 호출됩니다.
 */
 Wait100Continue func()
</pre>

<pre>
 /* 
 WroteRequest은 요청과 본문을 작성한 결과와 함께 호출됩니다. 
 요청이 다시 시도되는 경우 여러 번 호출될 수 있습니다.

 */

 WroteRequest func(WroteRequestInfo)
</pre>