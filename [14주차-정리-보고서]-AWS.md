# AWS to MQTT

###  구현 목표
    - AWS와 클라우드 컴퓨팅이 무엇인지 이해할 수 있다.
	- ESP32와 DHT11을 이용하여 AWS에서 MQTT 방식으로 통신할 수 있다.
    

## AWS란?

![image](https://github.com/mins0619/smart-device-training/assets/50876935/57ba88e6-4b92-4f46-98e6-80aaa54b83e1)

[Amazon.com](https://www.amazon.com/) 에서 제공하는 클라우드 컴퓨팅 플랫폼을 구성하는 원격 컴퓨팅 서비스(웹 서비스라고도 함) 모음<br>
전 세계 12개 지리적 지역에서 운영되며 컴퓨팅 성능, 스토리지, 데이터베이스 및 분석과 같은 다양한 서비스를 제공<br>
AWS 고객은 세계 최대의 클라우드 컴퓨팅 플랫폼이 제공하는 보안, 안정성 및 확장성과 리소스 모니터링 및 관리가능

### AWS의 특징

- 1. 확장성 (수천 개의 가상 서버 및 스토리지 데이터베이스를 제공하면서 필요에 따른 비지니스 성장 요구 대응)
- 2. 유연성 (AWS는 다양한 운영체제, 프로그래밍 등 다양한 환경에서 제공)
- 3. 안정성 (전 세계적인 분산 데이터 센터를 통한 서비스 제공 및 복제 및 백업 기능 제공)
- 4. 보안 (고객 데이터의 기밀성, 무결성 및 가용성 보장을 위한 네트워크 및 암호화)
- 5. 요금체계 (유연한 요금 체계를 통한 사용한 만큼 적용되는 요금으로 초기 투자비용 최소화)


## 클라우드 컴퓨팅이란?

인터넷을 통해 IT 리소스를 제공하고 사용할 수 있는 컴퓨팅 모델 필요한 컴퓨팅 리소스를 필요한 만큼 확장하거나 축소가능

### 클라우드 컴퓨팅의 특징

- 1.온디맨드 리소스 (필요한 시점에 필요한 만큼의 컴퓨팅 리소스를 제공으로 사용자가 서버 인프라를 필요한 만큼만 이용)
- 2. 공유 리소스 (다수의 사용자가 동일한 물리적 리소스를 공유하여 사용 가능)
- 3. 자동화 관리 (리소스의 프로비저닝, 구성, 모니터링 및 관리 등을 자동화하여 운영 작업의 효율성을 개선)


#### AWS와 클라우드 컴퓨팅의 종합적인 장점

- 1. 유연성과 확장성 (애플리케이션의 트래픽이나 작업 부하가 증가할 때 신속하게 대응 가능)
- 2. 비용절감 (온디맨드 리소스 제공과 유연한 요금 체계를 통해 비용을 절감으로 초기 투자 비용을 최소화)
- 3. 개발자 친화적인 환경 (개발자들이 애플리케이션을 개발, 배포 및 관리하기 쉽도록 다양한 개발 도구를 제공)

## 실습 1. AWS와 ESP32 DHT11을 이용하여 MQTT 통신방식으로 메세지를 출력하기

> 주의 : 이 실습은 실패한 실습으로 완성된 실습이 아님
>> 하지만 강의 영상을 보면서 지난학기 클라우드 컴퓨팅 강의가 생각나 하고싶다는 욕구가 생겨 최대한 부딪혀보았음.
>>> 이 실습과정을 기록으로 남기면서 내가 개선하고 더 알아보아야 할 내용을 정리하는 기회가 되었으면 함.

#### AWS에 로그인(ID가 없다면 회원가입)

![1번](https://github.com/mins0619/smart-device-training/assets/50876935/d99f2b8b-a162-464d-a41f-d5d1bed33fb3)

#### 서비스 -> 사물인터넷 -> iot core로 이동 
![2번](https://github.com/mins0619/smart-device-training/assets/50876935/72858171-4426-4634-9901-be19cb5d1348)

#### 관리 -> 사물 이동 후 "사물 생성" 버튼을 클릭
![3번](https://github.com/mins0619/smart-device-training/assets/50876935/ee3880e1-6d7d-4124-9db3-29c4e969c879)

#### 사물 이름을 "ESP32"로 설정하고 모든 값을 디폴트로 설정한뒤 이동
![4번](https://github.com/mins0619/smart-device-training/assets/50876935/700a1567-5caf-4914-9c4f-2cb7c8ede23b)

#### 생성 중 나오는 인증서 페이지에서 체크 된 3개의 인증서를 다운로드
![image](https://github.com/mins0619/smart-device-training/assets/50876935/f48e20cb-da1d-4838-a22b-1ebe966321bb)

#### 생성이 완료되었다면 왼쪽에서 보안 -> 정책 페이지로 접속
![7번](https://github.com/mins0619/smart-device-training/assets/50876935/fe4789fb-58fd-4c44-9003-0c2c9552f5e4)

#### 정책 생성 버튼을 클릭 및 작업 추가

![8번](https://github.com/mins0619/smart-device-training/assets/50876935/c9c692e4-fa88-45d0-af3e-553817cad97a)

> 아래 정책 리소스에 들어가는 코드는 각각 

<code>arn:aws:iot:"ARN주소넣기":client/"사물에서 생성한 이름"</code> <br>
<code>arn:aws:iot:"ARN주소넣기":topic/esp32/pub</code> <br>
<code>arn:aws:iot:"ARN주소넣기":topicfilter/esp32/sub</code> 

#### 모든 준비가 끝났다면 Arduino를 실행 후 아래 코드를 입력

> PubSubClient, ArduinoJson 라이브러리를 추가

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

**입력해야 하는 부분**

> 정리 
>> THINGNAME : AWS 사물의 이름<br>
>> WIFI_SSID[], WIFI_PASSWORD[] : 와이파이 ID 및 PW<br>
>> AWS_IOT_ENDPOINT[] : AWS 왼쪽 아래 설정 탭 클릭 후 엔드포인트 주소 삽입<br>
>> AWS_CERT_CA[] : [CA1](https://www.amazontrust.com/repository/AmazonRootCA1.pem) 해당 내용 삽입<br>
>> AWS_CERT_CRT[] : 위 보안관련 인증서 사진 중 .crt파일을 파일확장자 변경을 통해 열람 후 해당 내용 삽입<br> 
>> AWS_CERT_PRIVATE[] : 위 보안관련 인증서 사진 중 .private.pem 파일 열람 후 내용 삽입

#### 모든 과정이 끝났다면 코드 업로드 

![10](https://github.com/mins0619/smart-device-training/assets/50876935/2f62a41e-76ab-4f6b-ad4a-0de5e28594ed)

업로드 후 연결이 제대로 가능한지 확인

> 다만 이후로 한 번도 AWS에 연결 성공실패로 인한 실습 마무리

## 발생한 문제점

### 1. WIFI 통신에 관한 문제

- 모바일 핫스팟으로 연결을 시도하였으나 연결이 실패하는 문제 발생
  - 가정용 공유기 WIFI를 통하여 해당문제 해결

### 2. 통신포트에 관한 문제

- 13주차 MQTT 실습 당시 포트 연결에 관한 문제 발생으로 포트를 1883번으로 우회 후 문제를 해결
  - 따라서 이번에도 8883 -> 1883 변경을 시도하였으나 해결 불가

### 3. 인증서 설정에 관한 문제

- 인증서 설정 시 ARN 주소를 입력을 해야함
  - 다만 자동으로 입력할 주소를 제공하던 20~22년과는 다르게 23년에는 본인이 직접 입력해야했음.
  - 따라서 이부분에 대해 정확도 판단이 불가함. 해당 예제 없음(스택오버플로우, 공식문서 등)

### 4. AWS 연결 문제

- AWS 연결 자체가 안됨
  - 이 문제 해결을 위하여 인증서 설정 및 사물 재생성, 코드 전환, 인공지능을 통한 질문 등을 교차적으로 실시하였으나 불가능
  - THINGNAME의 경로 설정 오류, 인증서 파일 수정문제, WIFI 자체 문제 등 여러가지를 고려하였으나
  - 깃허브 Issue를 통해 찾아본 결과 사례는 존재하나 해결책이 없음


> 따라서 해당 실습을 중단하게 되었음. 다만 방학 중 해결을 위한 공부를 진행하면서 실습을 마무리하고자 함.

## 참고

https://velog.io/@cheesam31/ESP32-with-AWS-IoT-2-#3-esp32-code-uploading

https://how2electronics.com/connecting-esp32-to-amazon-aws-iot-core-using-mqtt/

https://catalog.us-east-1.prod.workshops.aws/v2/workshops/5b127b2f-f879-48b9-9dd0-35aff98c7bbc/module1
