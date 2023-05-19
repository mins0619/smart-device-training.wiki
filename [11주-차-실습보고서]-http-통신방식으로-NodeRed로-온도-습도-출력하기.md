# http 통신방식으로 Node-Red로 온도 습도 출력하기

###  구현 목표
	- http 통신방식을 이해할 수 있다.
    - Node-Red로 온도와 습도 값을 받아올 수 있다.
    - Node-Red로 전달한 값을 Dashbroad를 통해 나타낼 수 있다.

**Node-Red의 설치 방법이 궁금하시다면 [8주차(Node-Red 기초)](https://github.com/mins0619/smart-device-training/wiki/%5B8%EC%A3%BC-%EC%B0%A8-%EC%8B%A4%EC%8A%B5%EB%B3%B4%EA%B3%A0%EC%84%9C%5D-Node-Red-%EA%B8%B0%EC%B4%88%EC%8B%A4%EC%8A%B5/_edit) 실습 내용을 참고해주세요.** <br>
**Node-Red 통신 방식에 대해 궁금하시다면 [10주차(Node-Red로 간단한 서버만들기)][(https://github.com/mins0619/smart-device-training/wiki/%5B8%EC%A3%BC-%EC%B0%A8-%EC%8B%A4%EC%8A%B5%EB%B3%B4%EA%B3%A0%EC%84%9C%5D-Node-Red-%EA%B8%B0%EC%B4%88%EC%8B%A4%EC%8A%B5/_edit](https://github.com/mins0619/smart-device-training/wiki/%5B10%EC%A3%BC-%EC%B0%A8-%EC%8B%A4%EC%8A%B5%EB%B3%B4%EA%B3%A0%EC%84%9C%5D-2.-NodeRed%EB%A1%9C-%EA%B0%84%EB%8B%A8%ED%95%9C-%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%B6%95)) 실습 내용을 참고해주세요.**

## 실습에 들어가기전에 알아보는 HTTP 프로토콜
<pre>
<code>
const http = require('http');

const options = {
  host: 'mins.com',
  path: '/IMpathYourSite',
  method: 'GET'
};

const req = http.request(options, (res) => {
  let data = '';
  
  res.on('data', (chunk) => {
    data += chunk;
  });
  
  res.on('end', () => {
    console.log(data); // 응답 본문 출력
  });
});

req.on('error', (e) => {
  console.error(`Problem with request: ${e.message}`); // 에러 메시지 출력
});

req.end(); // 요청 보내기

</code>
</pre>

위 코드는 **ChatGPT**가 간단히 만들어 준 Nodejs를 사용하여 **get() 방식으로 서버로 요청(request)을 보내고 응답(response)** 을 받는 간단한 코드 예시입니다.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/fd301aa2-754b-47d6-9ced-f2dce1791c59)


사용자가 http방식으로 요청(req)을 보내면 서버를 거쳐 응답(res)을 하는 방식으로 서버가 돌아간다는 것인데요.

> 이번 실습에서는 Node-Red를 사용하여 이러한 통신 방식을 구현하는 실습을 진행하겠습니다.

## Node-Red 서버구축 실습

![image](https://github.com/mins0619/smart-device-training/assets/50876935/503243a0-c7e7-4e4d-9355-49d6fa1535b1)

위 사진처럼 Node-Red에 접속한 뒤 사진 처럼 플로우를 구성해줍니다.
> network 블록에서 http in 하나

> funtion 블록에서 funtion 하나

> dashborad 블록에서 text와 common에서 debug 블록을 꺼내오시면 됩니다.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/2a2f2b29-f4ae-45e2-9fd7-b5a5136d7b50)

http in 블록의 통신 방식을 **GET** 방식으로 그리고 접속할 주소에 <code>update-sensor</code>를 입력해줍니다.
> 여기서 접속할 주소는 위 Nodejs에서 **path: '/IMpathYourSite'** 부분에 해당하는 부분입니다.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/37594f02-0fc4-400b-956a-b41e28a51901)


Funtion은 해당 기능을 수행하는 블록으로 이번 실습에서는 입력하는 온도의 text값을 가져올 수 있도록 <code>msg.payload = msg.payload.temperature;</code>를 입력합니다.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/b0d6642b-348a-40e2-acf0-c08b5f8d32f4)

입력되는 값의 text를 가져와줄 Dashborad 기능으로 label value를 선택해 주시면 됩니다.


<strong>모든 설정이 끝났다면 배포하기를 눌러줍니다.</strong>

## 실습 결과 확인

![image](https://github.com/mins0619/smart-device-training/assets/50876935/05d52f41-d188-4e06-b73d-23212e1b001f)

배포가 끝났다면 cmd를 열어 **ipconfig를 입력하고 나의 ipv4 주소** 를 복사합니다.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/a894128d-d83e-4f78-b242-4eb230256faa)

새 탭을 열고 도메인에 <code>http://ipv4/update-sensor?temperature=넣어줄온도</code>를 입력하고 디버그 값에 온도가 잘 잡히는지 Dashboard에 text로 값이 잘 출력되는지 확인합니다.

### 실습결과 영상

https://github.com/mins0619/smart-device-training/assets/50876935/6abc2124-5bca-460d-bfab-ada99485cc16