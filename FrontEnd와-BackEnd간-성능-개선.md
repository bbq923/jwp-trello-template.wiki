## 네트워크에서 Bandwidth와 Latency
* Bandwidth란?
  * 단위 시간당 실어 나를 수 있는 bit 수(Mbps, Gbps)
* Latency란?
  * 하나의 데이터 패킷을 한 지점에서 다른 지점으로 보내는데 소요되는 시간. delay 라고도 한다. 4가지 종류가 있다.
    * nodal processing: 비트 에러를 검사한다. output 링크를 결정한다. 보통 밀리세컨드 단위의 적은 시간이 소요되는 작업
    * queueing delay: output 링크에서 전송되기를 기다리는 시간. 라우터의 혼잡 레벨에 좌우된다.
    * transmission delay: L = 패킷 길이 (bits), R = 링크 대역폭 (bps) 일때, L/R 이다.
    * propagation delay: d = 링크의 물리적인 길이, s = 매체의 전달 속도 일때, d/s 이다. 

## 웹 자원 캐시
* 다음 이미지는 naver의 request 요청을 크롬 도구에서 확인한 결과이다.
* 이미지의 status를 보면 304 statuc code와 200 status code(from cache)를 확인할 수 있다.
* 이 두 code의 역할과 이 같은 status code를 받기 위한 web server 설정 방법은?
  * 200(cache)의 경우엔 아직 만료되지 않은 브라우저 캐시를 가져다 사용한다. 서버와의 네트워킹이 없다. 304는 resource의 변경사항이 있냐는 클라이언트의 질문에 대해 "없다"고 답변하는 response 이다. 
![](https://firebasestorage.googleapis.com/v0/b/nextstep-real.appspot.com/o/lesson-attachments%2F-KpXmkFtOno8TlEtnvVS%2Fnaver_status_code1.jpg?alt=media&token=765b9e07-7693-44a3-9566-1a5a3930eb11)

## 웹 자원 캐시
* HTTP Request Header의 If-Modified-Since의 용도는?
  * 서버에 resource의 마지막 갱신일로부터 변경사항이 있는지 물어본다. 변경사항이 없다면 304 NOT-MODIFIED 응답을 받게 된다.
* HTTP Response Header의 Cache-Control, Age, Expires의 용도는?
  * Cache-Control 헤더는 HTTP/1.1 사양의 일부로 정의되었으며, 응답 캐싱 정책을 정의하는 데 사용된 이전 헤더(예: Expires)를 대체합니다. 모든 최신 브라우저는 Cache-Control을 지원하므로 이것만 있으면 캐싱 정책을 정의할 수 있습니다. Age는 Cache-Control 헤더 값으로 전달됩니다. max-age=120 이런 식으로 표시될 경우 해당 응답이 120초간 캐싱되어 사용 가능함을 나타냅니다. Expires는 Cache-Control이 사양에 추가되기 전 응답 캐시가 만료되는 기간을 표시하는 데 사용되었습니다. 
* HTTP Header에서 ETag, If-None-Match의 용도는?
  * 서버는 ETag로 유효성 검사 토큰을 전달한다. 브라우저가 캐시가 만료된 리소스에 대해 서버에 요청을 하면, 서버는 요청의  ETag와 리소스의 ETag를 비교합니다. 변경사항이 없다면 응답으로 데이터를 포함하지 않는 304 Not Modified 코드와 Cache-Control에 캐싱 정책을 정의하여 반환합니다. 브라우저는 변경되지 않은 리소스를 재차 다운로드할 필요가 없어지므로 시간과 대역폭이 절약됩니다. 브라우저가 서버에 요청 리소스의 ETag를 전달할 때 사용하는 헤더가 If-None-Match 입니다. If-None-Match: [ETag value] 와 같은 형태로 전달합니다. 
* [HTTP 캐싱](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching) 문서 참고해 정리

## HTTP Compression
* HTTP Header의 Accept-encoding, Content-encoding, gzip 가 무엇이며, 용도는?
* 어떤 컨텐츠를 압축하는 것이 의미가 있는가? 모든 컨텐츠를 압축하는 것이 의미있는가?
* [텍스트 기반 자산의 인코딩 및 전송 크기 최적화](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/optimize-encoding-and-transfer) 문서 참고해 정리

## 브라우저의 웹 자원 요청 방식
* 다음 이미지는 쿠팡의 request 요청을 크롬 도구에서 확인한 결과이다.
* 요청 과정을 살펴보니 한 번에 하나의 자원을 요청하는 것이 아니라 동시에 여러 개의 자원을 요청하고 있는 것을 확인할 수 있다.
* 브라우저가 웹 자원을 요청하는 방식과 이를 개선해 성능을 높이기 위한 전략은?
![](https://firebasestorage.googleapis.com/v0/b/nextstep-real.appspot.com/o/lesson-attachments%2F-KpXmkFtOno8TlEtnvVS%2Fcoupang.jpg?alt=media&token=e64c2351-d576-40ac-94e1-0d908cd574b6)

## HTTP Connection
* 병렬(parallel) Connection, 지속(persistent) Connection, 파이프라인(pipeline) Connection이란?
* HTTP Header에서 Connection의 Keep-Alive 동작 방식은? Keep-Alive 설정 방법은?
* Connection 설정에 Keep-Alive 외에 어떤 설정이 있으며 용도는?

## 서버 요청 수를 줄인다.
* CSS Sprite란?
* data: 스키마를 활용해 이미지를 html 인라인으로 다운로드하는 방법은?
* Javascript 수를 최소화하는 방법은?

## HTTP 1.1과 HTTP 2.0의 차이점은?
* HTTP 2.0은 HTTP 1.1의 한계를 극복하고 개선하기 위해 등장했다.
* HTTP 1.1의 한계는 무엇이며, HTTP 2.0은 이를 어떻게 극복하고 있는가?
* [HTTP 2.0: The New Web Standard and Issue](http://goo.gl/paAv3t) 문서 참고해 정리