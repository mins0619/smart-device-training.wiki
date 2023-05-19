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





## Arduino 코드 세팅

<pre>
<code>
#include <WiFi.h>
#include <HTTPClient.h>
#include <DHT.h>
const char* ssid = ""; // 당신의 와이파이 이름
const char* password = ""; // 와이파이 비밀번호
DHT dht(13, DHT11);
String serverName = "http://192.168.89.40:1880/update-sensor"; // 아래 설명 1을 참고해주세요.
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
      String tem1 = String(tem); // 수정된 부분
      String hum1 = String(hum); // 수정된 부분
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

## 실습 결과 확인


### 실습결과 영상

https://github.com/mins0619/smart-device-training/assets/50876935/6abc2124-5bca-460d-bfab-ada99485cc16