# http 통신방식으로 Node-Red로 온도 습도 출력하기

###  구현 목표
	- http 통신방식을 이해할 수 있다.
    - Node-Red로 온도와 습도 값을 받아올 수 있다.
    - Node-Red로 전달한 값을 Dashbroad를 통해 나타낼 수 있다.

**Node-Red의 설치 방법이 궁금하시다면 [8주차(Node-Red 기초)](https://github.com/mins0619/smart-device-training/wiki/%5B8%EC%A3%BC-%EC%B0%A8-%EC%8B%A4%EC%8A%B5%EB%B3%B4%EA%B3%A0%EC%84%9C%5D-Node-Red-%EA%B8%B0%EC%B4%88%EC%8B%A4%EC%8A%B5/_edit) 실습 내용을 참고해주세요.** <br>

**Node-Red 통신 방식에 대해 궁금하시다면 [10주차(Node-Red로 간단한 서버만들기)](https://github.com/mins0619/smart-device-training/wiki/%5B10%EC%A3%BC-%EC%B0%A8-%EC%8B%A4%EC%8A%B5%EB%B3%B4%EA%B3%A0%EC%84%9C%5D-2.-NodeRed%EB%A1%9C-%EA%B0%84%EB%8B%A8%ED%95%9C-%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%B6%95) 실습 내용을 참고해주세요.**

## 들어가기전 DHT11이 정상 작동하는지 확인
<pre>
<code>
#include <DHT.h> // 온습도 실습코드

#define DHTPIN 13          // DHT11 센서 연결 핀
#define DHTTYPE DHT11     // DHT11 센서 사용

DHT dht(DHTPIN, DHTTYPE); // DHT11 객체 생성

void setup() {
  Serial.begin(115200);    // 시리얼 통신 시작
  dht.begin();           // DHT11 초기화
}

void loop() {
  delay(2000);           // 2초 간격으로 측정

  float temp = dht.readTemperature(); // 온도 측정
  float hum = dht.readHumidity();     // 습도 측정

  // 시리얼 모니터 출력
  Serial.print("Temperature: ");
  Serial.print(temp);
  Serial.print(" °C, Humidity: ");
  Serial.print(hum);
  Serial.println(" %");

  // 시각화 툴 출력
  Serial.print("T:");
  Serial.print(temp);
  Serial.print(",H:");
  Serial.println(hum);
}

</code>
</pre>

위 코드는 5주 차 실습코드로 DHT11을 사용하여 온도와 습도를 시리얼 모니터에 출력하는 코드입니다.
> 이미 앞에서 많이 다루었음으로 자세한 내용은 5주차 실습내용을 확인해주시고 온도와 습도가 잘 나타난다면 실습 이어 진행하겠습니다.


## Node-Red 플로우 구성
![image](https://github.com/mins0619/smart-device-training/assets/50876935/ff1ae1eb-dc46-49e9-ab2f-356c6ebc3238)

위와 같이 플로우를 구성해줍니다. 

> 주의 할 부분은 기본적인 코드 세팅은 전 주와 같으나 Funticon 부분에서 변수 명은 디버그 변수 명과 같아야 한다는 것입니다.



## Arduino 코드 세팅

<pre>
<code>
#include <WiFi.h>
#include <HTTPClient.h>
#include <DHT.h>
const char* ssid = ""; // 당신의 와이파이 이름
const char* password = ""; // 와이파이 비밀번호
DHT dht(13, DHT11);
String serverName = ""; // 아래 설명을 참고해주세요.
unsigned long lastTime = 0;
unsigned long timerDelay = 5000;
float tem = 0;
float hum = 0;

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  Serial.println("Connecting");
  while(WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.print("Connected to WiFi network with IP Address: ");
  Serial.println(WiFi.localIP());
  Serial.println("Timer set to 5 seconds (timerDelay variable), it will take 5 seconds before publishing the first reading.");
}

void loop() {
  if ((millis() - lastTime) > timerDelay) {
    if(WiFi.status()== WL_CONNECTED){
      HTTPClient http;
      hum = dht.readHumidity();
      tem = dht.readTemperature();
      String tem1 = String(tem); // 문법적으로 수정 변수 값을 받아오기 위해서는 형변환이 필요함.
      String hum1 = String(hum); // 문법적으로 수정
      Serial.print("humidity :");
      Serial.print(hum);
      Serial.print("% ");
      Serial.print(",");
      Serial.print("temperature :");
      Serial.print(tem);
      Serial.print("C ");
      String serverPath = serverName + "?Temperature=" + tem1 + "&" + "Humidity=" + hum1;
      
      http.begin(serverPath.c_str());
      int httpResponseCode = http.GET();
      
      if (httpResponseCode>0) {
        Serial.print(" HTTP Response code: ");
        Serial.println(httpResponseCode);
        String payload = http.getString();
        Serial.println(payload);
      }
      else {
        Serial.print("Error code: ");
        Serial.println(httpResponseCode);
      }
      http.end();
    }
    else {
      Serial.println("WiFi Disconnected");
    }
    lastTime = millis();
  }
}
</pre>

### 코드 문제점 및 해결방법

#### 1. serverName에 관련한 문제

10주 차 영상을 참고해서 실습을 진행했다면 알 수 있는 문제 중 하나로 serverName 설정에서 어떤 IP 주소를 가져와서 세팅을 해야하는지 몰라 시간을 많이 들였다. 먼저, Node-Red IP(127..)를 그대로 가져다 쓰기도 했고, 인터넷에 중복해서 나온 IP를 가져다 쓰기도 해보고 교수님 주소를 따라쳐 보기도 하였다. 하지만 결과적으로는 Node-Red 공식 홈페이지에서 답을 찾을 수 있었는데 

> [node-red-contrib-ip 1.0.1](https://flows.nodered.org/node/node-red-contrib-ip) 해당 링크에 접속해보면

![image](https://github.com/mins0619/smart-device-training/assets/50876935/8c30c5d0-27f8-4101-9df8-c2902f59d9df)

Usage 부분에 **노드 구성에 설정된 IP 주소만 포함된다.** 라는 부분이 있고 아래 예시로 IPv6 주소, IPv4 주소, Https 등이 나와있었다.
따라서 해당 부분을 참고 cmd에서 <code>ipconfig</code>를 입력하여 ipv4 주소 :1880/update-sensor를 입력해본 결과 출력이 제대로 나오는 것을 확인할 수 있었다.

#### 2. DHT값을 HTTP를 통해 보내는 방식

두번 째는 DHT값을 어떻게 HTTP를 통해 보내는 방식에 대한 고민이었다. ThinkSpeak 실습을 진행할 때도 값이 넘어가는 방식에서 많이 헤메었는데 그 이유는 아두이노 시리얼 모니터에서는 값이 제대로 전달되고 있지만, ThinkSpeak에서는 온도와 습도의 값이 제대로 대시보드에 출력되지 않는 문제가 발생했기 때문이다. 당시에는 온도와 습도의 변수 명을 아두이노 코드에서 세팅한 변수 명과 일치시키는 것으로 해결했고, 이를 도입해 보았으나 결과는 실패적이었다.

변수 명을 수정해보고 설정을 바꿔도보고 여러 반복적인 루트를 실행해 보았지만 실패하여 마지막에 선배에게 질문한 결과 내가 URL  문법을 모르고 있었던 것을 알게되었다. 

> 당시 문제가 있었던 코드 : <code>String serverPath = serverName + "Temperature=" + String(tem) + "Humidity=" + String(hum); </code>

해당 부분에서 잘못된 문법을 사용하고 있었던 것으로 이 코드에 ?와 &를 추가로 붙이는 것으로 해결하였다.

> 해결한 코드 : <code>String serverPath = serverName + "?Temperature=" + String(tem) + "&" + "Humidity=" + String(hum);</code>

이 문제에 대해 알아보면서 **ChatGPT**에게 질문한 결과


![image](https://github.com/mins0619/smart-device-training/assets/50876935/3f59b25f-9f0f-44b8-a311-c6faae35f460)

URL은 웹 서버에 요청을 보내기 위해 사용되는 주소로 그중 쿼리 파라미터는 URL에 데이터를 전달하기 위해 사용하기 때문에 전달해야하는 값이 여러 개라면 &를 통해 구분해야 하고 전체 URL의 주소 중 ?의 뒷 부분을 쿼리라고 한다는 것을 알게되었다. 

※ 파라미터 : 특정 id나 이름을 가지고 조회할 때 사용 <br>
※ 쿼리 : 어떤 키워드를 검색하거나, 요청을 할 때 필요한 옵션을 전달할 때 사용

#### 3. 디버그 메세지에 대한 문제

마지막 문제는 디버그 메세지에 대한 문제였다. 

아래는 문제화면이다.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/51b0e021-1216-4b52-8716-73569f8a6067)

전체 출력 디버그 메세지를 확인하면 Temperature와 Humidity의 값이 제대로 출력 중인 것을 확인할 수 있는데 Temperature와 Humidity 각각의 디버깅 메세지에는 값이 담겨오지 않는 문제가 발생했다. 이 문제가 왜 해결해야 하는 문제냐면 이 값이 비어서 들어오면 DashBorad로 값이 출력되지 않는다.

아래는 대쉬보드 문제화면 

![image](https://github.com/mins0619/smart-device-training/assets/50876935/d9c20250-f92e-4d1b-841b-d8b9bc9d063e)

이 문제가 발생하게 되면서 살짝 당황했다. 아두이노에서는 제대로 값이 들어오고 있는 것을 확인할 수 있고 실제로 디버그 메세지에서 값이 잘 전달되는 것을 확인할 수 있는데 어쨰서 값이 각각은 들어오지 않는건지에 대해 당황하면서 변수 명을 수정 해본 결과(잡다한 블럭을 전부 건들여 봤다.....) 블럭에 변수 명이 아니라 오히려 Function의 코드 부분에서 문제를 발견할 수 있었다.  

![image](https://github.com/mins0619/smart-device-training/assets/50876935/0dee20dd-11d1-4890-a681-c8a252a94943)

보이는 가..?
<code>msg.payload = msg.payload.humidity;</code> 에서 **humidity** 과 디버그 부분의 **Humidity**의 대문자 명이 같지 않아서 발생하는 문제였다.
> 허무하다.

따라서 이 부분을 <code>msg.payload = msg.payload.Humidity;</code> 로 변경하면서 문제를 해결했다..

해결 된 화면

![image](https://github.com/mins0619/smart-device-training/assets/50876935/ec435a1d-1b70-4b40-b460-4fde782f479e)


## 실습 결과 확인


실습 결과는 다음과 같다.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/52f05993-f9ed-4ec9-924a-cccb4aeb52f5)
> 시리얼 모니터를 통해 온도와 습도 그리고 http response가 잘 출력되는 것을 확인할 수 있다.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/e2d0ef46-2943-4615-83ad-af2ea9d39158)
> 노드레드의 디버그를 확인해보면 전체 값과 각각의 값의 메세지가 잘 출력되는 것을 확인할 수 있다.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/7e234b37-6b52-48db-b7d3-e868bf78217b)
> 대쉬보드에서도 제대로 값을 받아 출력하는 것을 확인할 수 있다.



### 실습결과 영상


https://github.com/mins0619/smart-device-training/assets/50876935/937de2dd-0f4a-4ab3-9a32-0ff15fb78dd1

