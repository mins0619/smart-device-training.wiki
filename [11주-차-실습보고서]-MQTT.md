# MQTT 통신 방식으로 DHT11 온습도 출력하기

###  구현 목표
	- MQTT 통신방식에 대해 이해할 수 있다.
    - DHT11로 온도와 습도를 HiveMQ를 통해 출력할 수 있다.
    

## TCP&UDP

### TCP(Transmission Control Protocol) 와 UDP(User Datagram Protocol) 란?

TCP는 전송 계층에서 동작하는 연결 지향형(connectionoriented) 프로토콜로 데이터의 흐름을 관리하고, 데이터가 정확한지 검증하며 통신하는 방식이다. 쓰리웨이 핸드셰이킹(three-way handshaking)을 통해 연결을 설정한다. 

대표적으로 아래와 같은 특징을 가진다.
- 높은 신뢰성
- 연결의 설정과 해제
- 데이터 흐름제어
- 시간 초과와 재전송

TCP의 헤더

![image](https://github.com/mins0619/smart-device-training/assets/50876935/260ab974-eff9-4bdc-b18f-277776bb291d)


UDP는 비연결 지향형 프로토콜로서 송신 시스템과 목적지 시스템 사이에 상호 통신이 이루어지지 않으며 전송되는 데이터 중 일부가 손실되는 경우 손실 데이터에 대한 재전송을 요구하지 않으며 비연결 지향형 프로토콜 이므로 송신 시스템은 손실된 데이터의 정보를 알 수 없으며, 따라서 손실 데이터를 전송하지 않는다.

대표적으로 아래와 같은 특징을 가진다.
- 비연결 지향
- 네트워트 부하 감소
- 비신뢰성
- 전송된 데이터의 일부 소실

UDP의 헤더(8byte)

![image](https://github.com/mins0619/smart-device-training/assets/50876935/b4cf0a10-8908-44de-92e4-5ab4144c2d7a)


## MQTT란?

MQTT 는 머신 대 머신 통신에 사용되는 표준 기반 메시징 프로토콜 또는 규칙 세트로 TCP/IP 프로토콜 위에서 동작하는 통신 방식입니다. 발행(Publish)-구독(Subscribe) 기반의 메시지 송수신 프로토콜로 최소한의 전력과 패킷으로 통신하는 특징을 가지고 있으며 스마트 센서, 웨어러블 및 기타 사물 인터넷(IoT) 디바이스와 같이 일반적으로 리소스 제약이 있는 네트워크를 통해 제한된 대역폭으로 데이터를 전송하고 수신하는 디바이스에게 유용하게 사용됩니다. MQTT는 이밖에도 디바이스에서 클라우드로, 클라우드에서 디바이스로의 메시징을 지원하고 IoT 에서 구현이 쉽고 데이터를 효율적으로 전달할 수 있는 장점이 있습니다.

MQTT 통신방식의 장점은 아래와 같습니다.

- 가볍고 효율적임 : MQTT 를 IoT 디바이스에 구현할 때는 최소한의 리소스를 사용하며, MQTT 메시지 헤더도 작기 때문에 네트워크 대역폭을 최적화할 수 있습니다.

- 확장성 : MQTT 는 많은 수의 IoT 디바이스와의 통신을 지원하기 위한 기본적인 기능을 갖추고 있습니다

- 신뢰성 : MQTT에는 IoT 디바이스에서 클라우드에 다시 연결하는 데 소요되는 시간을 줄여주는 기능이 기본적으로 탑재되어 있습니다. 또한 최대 1회(0), 최소 1회(1) 및 정확히 1회(2)라는 3가지 서비스 품질 수준을 정의하여 IoT 사용 사례에 필요한 신뢰성을 보장합니다

- 보안 : 개발자는 MQTT를 사용하면 메시지를 손쉽게 암호화하고 OAuth, TLS1.3, 고객 관리형 인증서 및 기타 최신 인증 프로토콜을 사용하여 디바이스와 사용자를 인증할 수 있습니다

**MQTT의 구성은 다음과 같습니다.**

![image](https://github.com/mins0619/smart-device-training/assets/50876935/a3a29284-40aa-45b9-af9e-0c576a181c5b)

1. 클라이언트
MQTT 클라이언트는 서버부터 MQTT 라이브러리를 실행하는 마이크로컨트롤러에 이르는 모든 디바이스가 될 수 있습니다. 클라이언트는 **메시지를 보내는 경우 게시자 역할**을, **메시지를 수신하는 경우 수신자 역할**을 합니다.

2. 브로커
여러 **클라이언트 간의 메시지를 조정**하는 백엔드 시스템입니다 브로커는 메시지 수신 및 필터링, 각 메시지를 구독하는 클라이언트 식별, 메시지 전송 등과 같은 작업을 담당합니다. MQTT 클라이언트 **권한 부여 및 인증, 추가 분석을 위해 다른 시스템으로 메시지 전달, 누락된 메시지 및 클라이언트 세션 처리**하는 등에 역할을 수행합니다. 

3. 연결
클라이언트와 브로커는 MQTT 연결을 사용하여 통신을 시작하고 클라이언트는 CONNECT 메시지를 MQTT 브로커로 보내 연결을 시작합니다. 브로커는 CONNACK 메시지로 응답하여 연결이 설정되었음을 확인하고 MQTT 클라이언트와 브로커는 모두 **TCP/IP 스택**이 있어야 통신할 수 있습니다. 클라이언트는 서로 연결되지 않으며 브로커에만 연결합니다.


## 실습 1. MQTT 통신 방식을 활용하여 DHT11의 온습도를 출력하기


> DHT11을 통한 온습도 출력에 관한 실습은 이미 앞에서 많이 설명했음으로 궁금하신 내용이 있으시다면 **[5주차(DHT 11을 읽어서 온도와 습도를 LCD에 출력하기)](https://github.com/mins0619/smart-device-training/wiki/%5B5%EC%A3%BC-%EC%B0%A8-%EC%8B%A4%EC%8A%B5-%EB%B3%B4%EA%B3%A0%EC%84%9C%5D-DHT-11%EC%9D%84-%EC%9D%BD%EC%96%B4%EC%84%9C-%EC%98%A8%EB%8F%84%EC%99%80-%EC%8A%B5%EB%8F%84%EB%A5%BC-LCD%EC%97%90-%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0) 실습 내용**을 참고해주세요.

**[중요]**
이번 실습은 상당히 통신이 어렵고 난해합니다. 최대한 이 실습 보고서를 보시는 분들이 성공할 수 있도록 적었으니 꼭꼭 **문제점 및 해결방안**을 읽어주세요.


1. 아래 코드를 Arduino에 입력합니다. 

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
"", // SSID(Wifi 이름)
"", // Wifi PW
"mqtt-dashboard.com", // MQTT Broker 서버 주소 ⓐ
"", // Client id ⓑ
1883 // MQTT port ⓒ
);
void setup()
{
Serial.begin(115200); 
dht.begin();
client.enableDebuggingMessages(); 
client.enableLastWillMessage("mytopic/temp", "I am going offline");
}
void onConnectionEstablished(){
}
void loop() {
client.loop();
temp1 = dht.readTemperature(); 
humid1 = dht.readHumidity(); 
sprintf(temp, "%.2f" ,dht.readTemperature()); 
sprintf(humid, "%.2f" ,dht.readHumidity());
Serial.print(F("Humidity : "));
Serial.println(humid1);
Serial.print(F("Temperature : "));
Serial.println(temp1);
client.publish("mytopic/temp", temp); 
client.publish("mytopic/humid", humid); 
delay(); // 문제점 2번
}
</code>
</pre>

해당 코드를 Arduino에 입력 후 업로드 하기 전에 아래 사이트에 접속합니다.
> https://www.hivemq.com/demos/websocket-client/

![image](https://github.com/mins0619/smart-device-training/assets/50876935/6d92f597-7e74-456f-85fc-ba54a741de57)

- 코드에서 ⓐ는 위 사진의 Host, ⓑ는 clientID, ⓒ는 port를 나타냅니다. 해당하는 부분의 내용을 코드에 입력해주세요.

- 이후 connect 버튼을 클릭하면 사진처럼 연결되며 버튼이 disconnect로 변경됩니다.

2. 코드를 수정했다면 업로드 후 시리얼 모니터에서 MQTT와 제대로 통신이 진행되는지 확인합니다.

![5](https://github.com/mins0619/smart-device-training/assets/50876935/e598d6bb-5a04-4e00-b7cc-4a09317e9c1f)

- 온도와 습도의 값이 잘 출력되는지 여부와 값이 MQTT << 정보 형태로 출력이 전송이 잘 이루어 지는지 확인하시면 됩니다. (사진에 testtopic/temp와 test../humi는 실습 중 오류 해결을 위해 임의로 변환한 변수 명으로 위 코드와 다른 부분은 무시하셔도 됩니다.)

3. 전송이 확인된다면 홈페이지로 돌아와 Subscriptions에서 Add New Topic 버튼을 클릭 후 아래 처럼 사진 처럼 입력합니다. 

![image](https://github.com/mins0619/smart-device-training/assets/50876935/dde3bfd3-bb32-449a-88af-e366a6652a29)

- 위 코드에 <code> client.publish("이안에 있는 변수 명", temp); </code> 부분에 적으신 변수 명을 적으시면 되고 Qos는 2로 설정하시면 됩니다. 

4. 만약 MQTT통신이 되고 있다면 아래와 같이 온도와 습도가 정상적으로 출력됩니다.

![4](https://github.com/mins0619/smart-device-training/assets/50876935/8649a01f-828e-4905-a02c-d679c0f2bdb9)


## 문제점 및 해결방안

#### 1. MQTT 통신으로 HiveMQ와 연결되지 않는 경우

실습 코드를 넣고 업로드를 진행하면 HiveMQ에서 실행한 서버와 연결되지 않는 오류가 생기는 경우가 있습니다. 아래 사진처럼 disconnect 에러를 발생시키며, Retrying to connect in 15 seconds.와 같은 재 연결 시도 등도 같이 발생합니다.

![1](https://github.com/mins0619/smart-device-training/assets/50876935/64b2059b-d94d-47be-9e99-a135fc0ccdd4)

**실습을 진행하며 찾은 방법은 다음과 같습니다.**

1. Wifi 변경

실습 환경에 따라 핫스팟으로 wifi를 잡는 경우가 있는데, 원인은 모르겠지만 일부 휴대폰 기종 혹은 갤럭시와 아이폰에 차이에서 어떤 핫스팟 wifi는 되고 어떤 wifi는 연결이 되지않는 상황이 발생했습니다. 따라서 이때는 크게 미련갖지 마시고 다른 와이파이를 채용해보세요. HANSEI-WIFI도 불가능합니다. 추가로 가정용 Wifi는 가능하다는 이야기가 있으니 집에서 실습을 하시는 분들이 계시다면 가정용 Wifi도 이용을 해보시는 것을 권장드립니다.

2. HiveMQ 서버가 너무 빨리 자동으로 disconnent로 바뀌는 경우  

서버를 켜고 나서 Arduino를 통해 정보를 보내면 너무 빨리 HiveMQ 서버가 비연결로 전환되면서 제대로 값이 받아지는지 확인할 수 없는 문제가 발생했다. 진짜 스트레스를 많이 받았는데 의외로 깃헙 Issue에 같은 문제를 겪는 사람이 많은 것을 알게 되었고 한 가지 대안을 얻게 되었는데

![image](https://github.com/mins0619/smart-device-training/assets/50876935/0b98055b-befc-4714-aed2-2569c7f92813)

아래 사진을 보면 해당 유저는 코드에서 재연결 delay를 짧은 간격으로 설정하면서 이 문제를 해결했다는 내용이다.
> https://github.com/knolleary/pubsubclient/issues/372

실제로 어느 정도 효과가 있었으니 delay 시간을 너무 길게 잡았다면 짧게 만들어서 해결해보자.

3. HiveMQ 서버로 전송도 되고 서버가 꺼지지도 않는데 값을 못 불러오는 경우

위 실습 과정을 모두 진행하고 모든 세팅을 완료하였는데, 값이 불러와서 대시보드에 표시가 되지않는 경우가 있는데 아래는 제가 해결했던 방법이다.

> 변수 명을 까다롭게 설정

HiveMQ의 성격상 다수의 사용자가 이용하는 서비스이다보니 변수 명이 겹치게 되는 경우 출력이 제대로 이뤄지지 않는 경우가 종종 발생합니다. 따라서 변수 명을 보다 유니크하게 수정하시고 다시 업로드를 해보시는 것을 권해드립니다.
-> 추가로 아래 사진을 보시면 수동으로 퍼블리시가 가능하도록 되어 있으니 직접 설정하신 변수 명으로 값이 잘 들어가는지 여부도 확인해 보시는 것을 추천합니다.

![image](https://github.com/mins0619/smart-device-training/assets/50876935/574fee9c-013f-4de0-9990-b19630327f2c)

