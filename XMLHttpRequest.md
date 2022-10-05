### XMLHttpRequest란?
- 웹브라우저와 서버 간의 데이터를 전송하기 위한 일종의 api 라고 볼 수 있고, 우리가 ajax 라고 부르는 비동기 통신 기법에 사용된다.
- xml 이라는 prefix 가 붙어서 그 데이터(xml)만 받아온다고 착각하기 쉬운데, text,json,formdata 등을 받아올 수 있다는 특징이 있다.

### XMLHttpRequest 의 프로토타입 프로퍼티, 이벤트 핸들러 프로퍼티, 메서드, 정적 프로퍼티는 뭐가 있는가?
- 프로토타입 프로퍼티: readyState, status, response ...
- 이벤트 핸들러 프로퍼티: onreadystatechange, onerror, onload...
- 메서드: open, send, setRequestHeader...
- 정적 프로퍼티: UNSENT, OPENED, DONE ...

### XHR 서버 요청 과정 요약?
- 클래스를 사용해서 인스턴스를 생성.
- open 으로 열고, 요청 보내기 전에 성공시, 실패시, 로딩시 이벤트 리스너를 달아준다.
- 요청을 send 로 보낸다. send 이후 이벤트 핸들러 작동해서 후속 로직들이 실행된다.

### XHR Fetch 공통점과 차이점은?
- 웹 api , 비동기 통신이라는 공통점
- XHR 은 이벤트 기반, fetch는 프로미스 기반.

### XMLHttpRequest의 단점?
- 요청의 상태나 변경을 구독하려면 Event를 등록해서 변경사항을 받아야만하고, 요청의 성공 실패 여부나 상태에 따라 처리되는 로직이 들어가야 한다. 이를 해결하기 위해 axios가 나오게 되었다. axios는 비동기 통신을 가능하게 해주고 return을 promise 객체로 해주기 때문에 response 데이터를 다루하기 쉬워졌다.

### XMLHttpRequest의 다섯 가지 상태?
- unsent, opened, header received, loading, done 상태
- unsent 상태는 클라이언트는 생성되었으나 아직 open이 호출되지 않은 상태
- opened는 open이 호출된 상태. 
- header_received는 send가 호출되어 헤더 및 상태를 사용할 수 있는 상태.
- loading은 응답을 받는 중인 상태입니다. 
- done은 통신이 완료된 상태입니다.

### ajax 와 XMLHTtpRequest 의 차이?
- ajax 가 XMLHTtpRequest 을 사용하는 방식이다.
