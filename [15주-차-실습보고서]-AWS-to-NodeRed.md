# AWS to NodeRed

###  구현 목표
    - AWS IOT-Core를 사용하여 Node-Red로 DHT11의 온습도 정보를 MQTT 통신할 수 있다.


## 구현 전 예상도
![image](https://github.com/mins0619/smart-device-training/assets/50876935/64eff3b8-9e58-45fd-be09-87e47812a6b2)

> 전체적인 통신 방식을 MQTT로 구현 
>> ESP32 에서 MQTT 방식(Node-Red를 이용)으로 정보를 AWS에 전달함

>> AWS IOT-Core에서 정보를 전달받고 MQTT형식으로 정보를 출력함 (Sub,PUb)

>> 원할경우 AWS에서 정보를 다시 송신하면 ESP32로 정보가 반환됨. (MQTT 방식)


## 구체적 실습, 그러나

![image](https://github.com/mins0619/smart-device-training/assets/50876935/e2ad3fc9-00a8-4e4a-88e7-99df384f6e80)

6월 12일경 AWS 측으로부터 잘못된 정보 수정에 대한 메일을 받음.

![0618-2](https://github.com/mins0619/smart-device-training/assets/50876935/c4e39ed1-820a-486e-98ca-1d1775785ece)

계정 제한을 해지하기 위해 노력하였으나 결국 해지되어 이번 실습은 하는 법에 대한 정리를 위주로 진행하고자 함.


## 실습 순서

> 1. AWS IOT core에서 정책을 모든 작업허용으로 변경

> 2. Node-Red 실행 후 inject 추가 및 테스트 설정

> 3. Mqtt out 노드 수정 후 완료. (Qos 0, 보존 사용하지 않음)

> 4. mqtt-out -> mqtt-broker 설정

> 5. 노드 연결

> 6. mqtt-in 노드 추가 후 mqtt-out노드와 같이 설정

> 7. AWS MQTT TEST에서 Node-Red에서 설정한 Topic 구독


## 전 주차 실습 코드

```
#include "Secrets.h"
#include <WiFiClientSecure.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
#include "WiFi.h"
 
#include "DHT.h"
#define DHTPIN 13     // Digital pin connected to the DHT sensor
#define DHTTYPE DHT11   // DHT 11
 
#define AWS_IOT_PUBLISH_TOPIC   "esp32/pub"
#define AWS_IOT_SUBSCRIBE_TOPIC "esp32/sub"
 
float h ;
float t;
 
DHT dht(DHTPIN, DHTTYPE);
 
WiFiClientSecure net = WiFiClientSecure();
PubSubClient client(net);
 
void connectAWS()
{
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
 
  Serial.println("Connecting to Wi-Fi");
 
  while (WiFi.status() != WL_CONNECTED)
  {
    delay(500);
    Serial.print("wifi not \n");
  }
 
  // Configure WiFiClientSecure to use the AWS IoT device credentials
  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);
 
  // Connect to the MQTT broker on the AWS endpoint we defined earlier
  client.setServer(AWS_IOT_ENDPOINT, 8883);
 
  // Create a message handler
  client.setCallback(messageHandler);
 
  Serial.println("Connecting to AWS IOT");
 
  while (!client.connect(THINGNAME))
  {
    Serial.print(". \n");
    delay(300);
  }
 
  if (!client.connected())
  {
    Serial.println("AWS IoT Timeout!");
    return;
  }
 
  // Subscribe to a topic
  client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);
 
  Serial.println("AWS IoT Connected!");
}
 
void publishMessage()
{
  StaticJsonDocument<200> doc;
  doc["humidity"] = h;
  doc["temperature"] = t;
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer); // print to client
 
  client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}
 
void messageHandler(char* topic, byte* payload, unsigned int length)
{
  Serial.print("incoming: ");
  Serial.println(topic);
 
  StaticJsonDocument<200> doc;
  deserializeJson(doc, payload);
  const char* message = doc["minssage"];
  Serial.println(message);
}
 
void setup()
{
  Serial.begin(115200);
  connectAWS();
  dht.begin();
}
 
void loop()
{
  h = dht.readHumidity();
  t = dht.readTemperature();
 
 
  if (isnan(h) || isnan(t) )  // Check if any reads failed and exit early (to try again).
  {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
 
  Serial.print(F("Humidity: "));
  Serial.print(h);
  Serial.print(F("%  Temperature: "));
  Serial.print(t);
  Serial.println(F("°C "));
 
  publishMessage();
  client.loop();
  delay(1000);
}
```
> 해당 코드는 Wifi 접속 후 AWS 연결을 통해 MQTT 방식으로 온도와 습도를 전달하는 코드

#### 보안 설정을 위한 Secrets.h 생성 

> 보안 설정을 진행하는 이유
>> AWS는 유료 구독 서비스로 진행되기에 공개적인 코드에 개인 정보 및 Key를 사용하게 될 경우 보안상 취약함.
>>> 따라서 해킹당하는 경우 적게는 수십만 원 많게는 수천만 원까지 피해가 발생함. 주의


- Arduino 우측 시리얼 모니터 버튼 안에 ... 버튼 클릭 후 새 파일 생성 후 이름을 "Secrets.h" 로 설정

> 아래 코드를 입력 및 설명에 따라 정보 삽입

```
#include <pgmspace.h>

#define SECRET
#define THINGNAME "" // 사물 이름 넣기 

const char WIFI_SSID[] = ""; // wifi ssid
const char WIFI_PASSWORD[] = ""; // wifi pw
const char AWS_IOT_ENDPOINT[] = "xxxxx.amazonaws.com";

// Amazon Root CA 1
static const char AWS_CERT_CA[] PROGMEM = R"EOF(
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
)EOF";

// Device Certificate
static const char AWS_CERT_CRT[] PROGMEM = R"KEY(
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
)KEY";

// Device Private Key
static const char AWS_CERT_PRIVATE[] PROGMEM = R"KEY(
-----BEGIN RSA PRIVATE KEY-----
-----END RSA PRIVATE KEY-----
)KEY";
```

## 실습 결과 확인

출력이 되는 결과 확인이 가능할 것으로 고려.

### 지난 주 실습 실패 원인 분석

![image](https://github.com/mins0619/smart-device-training/assets/50876935/3a5cd14e-a8a3-4285-b2db-f9a97356a64e)
> 위 사진은 TS님의 실습 사진

- 사진을 보면 분석한 결과 정책에서 Connect, Publish, Receive 외에 Subscribe 정책을 따로 설정해주어야 연결 가능한 것이었음.

- 해당 실습은 AWS 계정 비활성화로 성공은 하였지만 자료가 없어서 글로 적어둠.


## 참고자료
https://yejin0509.github.io/2023-06-07-week15/
https://yejin0509.github.io/2023-06-14-week15-2/
https://velog.io/@markyang92/AWS-IoT-Core-IoT-Core-%EC%83%9D%EC%84%B1-node-red-%EC%97%B0%EB%8F%99

// 교수님 한 학기동안 고생하셨습니다!
