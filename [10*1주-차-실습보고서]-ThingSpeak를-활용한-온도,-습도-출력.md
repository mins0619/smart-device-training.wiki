# ThingSpeak를 활용하여 온도와 습도를 출력하기

###  구현 목표
	- DHT를 사용하여 온도와 습도를 thinkspeak에 불러와 나타낼 수 있다.


## 실습 1. DHT11을 통한 온도와 습도 출력이 제대로 이뤄지는지 확인하기

**간단히 설명하기 때문에 자세한 내용이 궁금하시다면 [5주차(DHT 11을 읽어서 온도와 습도를 LCD에 출력하기)](https://github.com/mins0619/smart-device-training/wiki/%5B5%EC%A3%BC-%EC%B0%A8-%EC%8B%A4%EC%8A%B5-%EB%B3%B4%EA%B3%A0%EC%84%9C%5D-DHT-11%EC%9D%84-%EC%9D%BD%EC%96%B4%EC%84%9C-%EC%98%A8%EB%8F%84%EC%99%80-%EC%8A%B5%EB%8F%84%EB%A5%BC-LCD%EC%97%90-%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0) 실습 내용을 참고해주세요.**

![1](https://github.com/mins0619/smart-device-training/assets/50876935/264316d7-9294-4265-9051-eaae3142f14b)

코드는 5주 차 실습 내용을 참고하였습니다.

<img src="https://github.com/mins0619/smart-device-training/assets/50876935/6d895fbc-78a5-446e-9155-b61af58fe742" width="600" height="400"/>

구체적인 회로 연결은 다음과 같습니다.

![3](https://github.com/mins0619/smart-device-training/assets/50876935/ed118361-51a7-497a-96e9-b0f94c507417)

출력이 잘 되었다면 아래와 같은 메세지가 위 사진처럼 출력 됩니다.

## 실습 2. DHT11를 WIFI 기능을 활용하여 통신하고 ThinkSpeak에서 출력하기

**이 실습은 위 DHT11 기능이 잘 나오는 경우 이어 진행하시면 됩니다.**

![5](https://github.com/mins0619/smart-device-training/assets/50876935/04ecea1e-a215-41ef-9753-49dc1d673779)
![6](https://github.com/mins0619/smart-device-training/assets/50876935/f46de58c-872e-452e-a246-dcf495c3b11c)

> 위 코드를 입력한 뒤 실행합니다.

**코드 이해를 돕기 위한 설명**

이 코드는 WiFi 모듈, DHT11 온습도 센서, ThingSpeak 클라우드 서비스를 사용하여 온도와 습도를 측정하고 ThingSpeak에 데이터를 업로드하는 코드입니다. 
설정에서 WiFi 네트워크 정보, ThingSpeak 정보를 입력한 뒤 setup() 함수에서 initWiFi() 함수를 호출하여 WiFi 연결을 시도하고 DHT11 센서와 ThingSpeak 클라우드 서비스를 초기화합니다. 

loop() 함수에서는 dht.readTemperature() 함수와 dht.readHumidity() 함수를 사용하여 DHT11 센서에서 온도와 습도 값을 읽은 뒤 시리얼 모니터에 출력ThingSpeak.writeField() 함수를 사용하여 ThingSpeak에 온도와 습도 값을 업로드 합니다. 마지막으로 delay() 함수를 사용하여 2초 동안 대기하고 이를 반복합니다.


![4](https://github.com/mins0619/smart-device-training/assets/50876935/864d7fac-e97d-4edf-a49a-9d7c3fee46f7)

실행 후 위와 같이 Connecting이 잘 이뤄진 경우 Wifi통신이 시작되면서 온도와 습도가 시리얼 모니터 상으로 출력 되는 것을 확인할 수 있습니다.

> 혹시 연결이 되지 않는다면 WIFI 연결 속도가 2.4HZ로 설정되어 있는지 확인하세요. 
>> (핫스팟 Wifi를 사용하시는 경우 연결 속도가 5HZ로 설정되어 있으면 연결이 제대로 되지 않는 것을 확인하였습니다.)

### 마지막으로 아래와 같이 ThinkSpeak에서 온도와 습도가 잘 출력 된다면 실습 완료입니다.

https://github.com/mins0619/smart-device-training/assets/50876935/b06441c7-2f76-489d-bdae-1b78ff69544c


## 이번 실습에서 어려웠던 부분

이번 실습에서 가장 중요한 부분은 WIFI를 연결하고 ThingSpeak에 값을 제대로 전달할 수 있는지에 달려있다. WIFI 통신이 제대로 이뤄지지 않는다면, DHT11로 온도와 습도 값을 잘 불러올 수 있다 하더라도 결국은 통신에서 문제가 발생하여 thinkspeak에서 제대로 값이 전달되지 않기 때문이다. 

WIFI를 연결할 때 2가지 문제가 있었다. 하나는 HANSEI WIFI를 잡아서 실습을 하다보니 WIFI를 인식하지 못하는 현상이 있었다. 이 문제 때문에 빠르게 HANSEI 와이파이를 포기하였고 개인 핫스팟 테더링을 사용하면서 해결되었다.
 
나머지는 thinkspeak 연결 방식에서의 어려움이었다. 위 실습을 통해 온도와 습도의 값이 제대로 Arduino에서는 thinkspeak으로 넘어가지 않는 현상이 발생하였다. 처음에는 코드 내 문제라고 생각하여 온도와 습도를 넘기는 방식을 여러 방식으로 수정해보았으나 반응이 없어 thinkspeak에서 차트 1, 2에 값이 제대로 넘어가는지 확인하는 작업을 진행하였는데 값이 전달되지 않는 것을 확인하였고 api key를 재발급 하면서 온도와 습도 값이 제대로 넘어가는 것을 확인하였다. 또한, 차트에서 받아올 값을 제대로 입력하지 않으면 차트에 값이 제대로 전달되지 않는 문제를 확인하였고 차트 1,2에 각각 온도와 습도를 입력하여야 값이 정확히 출력 된다는 것을 알게되었다.