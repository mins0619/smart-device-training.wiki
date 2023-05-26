# Node-Red & MQTT

###  구현 목표
	- Node-Red를 활용하여 온도와 습도를 DashBoard에 출력할 수 있다.
 
## 실습 1. Node-Red Setting

> Node-Red를 실행하고 esp32에 온도와 습도 설정을 진행.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/e9e7d567-df39-4de4-8d16-d76e3acc2144)

#### 위와 같은 플로우를 구성

> network에서 <code>mqtt in</code> 두개, <code>debug</code> 두개, <code>Gauge</code> 두개

![image](https://github.com/mins0619/smart-device-training/assets/50876935/c00793cb-2ddd-4f18-b307-3c198f0e626d)

#### mqtt in의 세부 내용 수정

> Sever : 1883

> Topic : Arduino Code에서 사용하는 온도와 습도 변수 이름

> Qos : 1


![image](https://github.com/mins0619/smart-device-training/assets/50876935/1f9b3fd0-d784-4f08-a18b-c3be9729bf39)

#### mqtt in 서버 내용수정

> 포트를 1883으로 수정

## 실습 2. Arduino 코드 구현

1. 아래 코드 입력
<pre>
<code>
#include <EspMQTTClient.h> // PubSubclient 라이브러리를 포함한 ESP32 MQTT Client 라이브러리
#include <DHT.h> //DHT11 라이브러리
#define DHTTYPE DHT11 // DHT 센서 타입 정의
DHT dht(13, DHTTYPE); //DHT 설정 dht( 핀, DHT 종류)
float temp1,humid1;
char temp[10]; // temp, humid 를 문자열로 합쳐서 전송하기 위한 변수 정의
char humid[10];
EspMQTTClient client(
"", // WIFI SSID
"", // WIFI PW
"mqtt-dashboard.com", // MQTT 서버 IP
"Smartmins", // 클라이언트 이름
1883 // MQTT 포트번호
);
void setup()
{
Serial.begin(115200); //전송속도
dht.begin();
client.enableDebuggingMessages(); // 직렬 출력으로 보낸 디버깅 메시지 사용
client.enableLastWillMessage("TestClient/lastwill", "I am going offline");
// 세 번째 매개 변수를 true로 설정하여 유지 플래그를 활성화할 수 있다.
}
void onConnectionEstablished(){
}
void loop() {
client.loop();
temp1 = dht.readTemperature(); // 온도를 읽어서 tem에 저장
humid1 = dht.readHumidity(); // 습도를 읽어서 hum에 저장
sprintf(temp, "%.2f" ,dht.readTemperature()); // 부동 소수값까지 시리얼 모니터에 나타내기 위해 sprintf를 사용
sprintf(humid, "%.2f" ,dht.readHumidity());
Serial.print(F("Humidity : "));
Serial.println(humid1);
Serial.print(F("Temperature : "));
Serial.println(temp1);
client.publish("변수 이름을 넣어봅시다.", temp); // 변수 이름
client.publish("", humid); // 번수 이름
delay(5000);
}
</code>
</pre>

#### 코드 설명 및 필요 사항

1. 이 코드는 지난 주 실습 코드와 동일
- client Push에 Node-Red에서 설정한 변수 명과 동일하게 세팅
- 포트는 1883으로 설정

## 실습 결과

![image](https://github.com/mins0619/smart-device-training/assets/50876935/4e26b1b1-eccf-43d4-960e-886039bae7dc)

> WIFI 연결 ok 이루 mqtt << 방식으로 온도와 습도가 넘어가는 것을 확인

![image](https://github.com/mins0619/smart-device-training/assets/50876935/9b91a582-4783-4e0f-9993-bc4a103da44f)

> MQTT 접속 여부 및 Debug에서 온도와 습도가 넘어오는지 확인

![image](https://github.com/mins0619/smart-device-training/assets/50876935/91307214-4d27-47cc-aeef-0c23c9fb6fea)

> DashBoard 에서 Gauge로 온도와 습도가 잘 출력되는지 확인

## 문제점 및 해결방법


## 결과 영상

https://github.com/mins0619/smart-device-training/assets/50876935/e392df18-3978-473c-8ddc-600a5e730c40


