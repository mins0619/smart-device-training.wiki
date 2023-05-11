# ThingSpeak 사용 실습
###  구현 목표
	- ThingSpeak 실습 환경을 만들 수 있다.
	- 임의의 값을 ThingSpeak에 보내 출력할 수 있다.


## 실습 1. ThingSpeak 실습 환경을 만들기

### 1. ThingSpeak 페이지에 접속하여 회원가입을 진행한다.
 > ***https://thingspeak.com/*** 

### 2. New Channl을 누른다.
<img src="https://user-images.githubusercontent.com/50876935/235062191-c33d195a-760a-4649-94c6-04a2946b7e6a.PNG" width="1000" height="500"/>

### 3. 실습 환경을 생성하고 저장한다.

<img src="https://user-images.githubusercontent.com/50876935/235062311-ecf8f279-7899-4a3d-b938-2973e5637ea3.PNG" width="1000" height="500"/>

> 아래 사진처럼 ***Name***과 ***Field1, 2***를 작성한뒤 저장합니다.

### 4. 저장 후 두 필드를 확인합니다.

<img src="https://user-images.githubusercontent.com/50876935/235062672-fba55b39-16b8-4182-8b5b-cc1c71c5a0fc.PNG" width="1000" height="500"/>

## 실습 2. 임의의 값을 ThingSpeak에 보내 출력할 수 있다.

### 1. Ardino IDE을 실행한 뒤 라이브러리 매니저를 실행합니다.

![5](https://user-images.githubusercontent.com/50876935/235063791-09944542-cc60-4d46-ba65-4b7fcfaad1e8.PNG)

- ThingSpeak를 검색하고 ThingSpeak by Math~~ 를 설치합니다.


### 2. Ardino IDE을 실행한 뒤 아래 코드를 입력한 뒤 업로드합니다.

<img src="https://user-images.githubusercontent.com/50876935/235064639-609981d2-4fd6-4010-a88b-887d5022fecb.png" width="1000" height="1200"/>

> ssid, password는 Wifi Name과 Wifi Password 입니다.<br>
> ch1_ID 와 ch1_WriteKey 는 아래 사진을 참고해주세요. 

<img src="https://user-images.githubusercontent.com/50876935/235064552-cfe21f5c-23f6-4e41-b2b0-48b525b7f8cb.png" width="1000" height="500"/>

> 코드 설명입니다.

1. 코드 상단에는 ThingSpeak 라이브러리와 WiFi 라이브러리가 선언되어 있고 WiFi 연결에 필요한 SSID와 PASSWORD가 변수에 저장되어 있습니다. 이 값을 사용하여 WiFi 연결에 필요한 정보를 제공합니다.

2. setup() 함수에서는 시리얼 통신을 시작하고, WiFi를 초기화합니다. ThingSpeak.begin() 함수를 호출하여 ThingSpeak와 통신을 시작합니다.

3. loop() 함수에서는 for문을 사용하여 4회 반복합니다. 각 반복에서는 ThingSpeak.writeField() 함수를 사용하여 ThingSpeak에 데이터를 전송하고, 이 함수는 채널 ID, 필드 번호, 데이터 값, 채널의 Write API 키를 매개 변수로 사용합니다. 또한, delay() 함수를 사용하여 데이터를 전송하는 간격을 지정합니다.

4. initWiFi() 함수는 WiFi.begin() 함수를 사용하여 WiFi에 연결하고, 연결이 완료될 때까지 대기합니다. 이때, WiFi.status() 함수를 사용하여 WiFi 연결 상태를 확인하고, 연결이 완료되면 연결 성공 메시지를 출력합니다.


### 3. 업로드가 완료되었다면, ThinkSpeak Field1에서 출력결과가 나오는 것을 확인할 수 있습니다.

<img src="https://user-images.githubusercontent.com/50876935/235064828-3a452b32-418a-4c94-98a7-96ae465838b9.PNG" width="1000" height="500"/>
 

---
# ThingSpeak 사용 실습

###  구현 목표
	- DHT를 사용하여 온도와 습도를 thinkspeak에 불러와 나타낼 수 있다.

## 실습 1. DHT11을 통한 온도와 습도 출력이 제대로 이뤄지는지 확인하기

**간단히 설명하기 때문에 자세한 내용이 궁금하시다면 [3주차(Arduino-LiquidCrystal-I2C-library)](https://github.com/mins0619/smart-device-training/wiki/%5B3%EC%A3%BC-%EC%B0%A8-%EC%8B%A4%EC%8A%B5-%EB%B3%B4%EA%B3%A0%EC%84%9C%5D-%EC%99%B8%EB%B6%80-LED-%EC%A0%90%EB%A9%B8-%EC%8B%A4%EC%8A%B5) 실습 내용을 참고해주세요.**

![1](https://github.com/mins0619/smart-device-training/assets/50876935/264316d7-9294-4265-9051-eaae3142f14b)

코드는 3주 차 실습 내용을 참고하였습니다.

<img src="https://github.com/mins0619/smart-device-training/assets/50876935/6d895fbc-78a5-446e-9155-b61af58fe742" width="600" height="400"/>

구체적인 회로 연결은 다음과 같습니다.

![3](https://github.com/mins0619/smart-device-training/assets/50876935/ed118361-51a7-497a-96e9-b0f94c507417)

출력이 잘 되었다면 아래와 같은 메세지가 위 사진처럼 출력 됩니다.

## 실습 2. DHT11를 WIFI 기능을 활용하여 통신하고 ThinkSpeak에서 출력하기

**이 실습은 위 DHT11 기능이 잘 나오는 경우 이어 진행하시면 됩니다.**

![5](https://github.com/mins0619/smart-device-training/assets/50876935/04ecea1e-a215-41ef-9753-49dc1d673779)
![6](https://github.com/mins0619/smart-device-training/assets/50876935/f46de58c-872e-452e-a246-dcf495c3b11c)

> 위 코드를 입력한 뒤 실행합니다.

![4](https://github.com/mins0619/smart-device-training/assets/50876935/864d7fac-e97d-4edf-a49a-9d7c3fee46f7)

실행 후 위와 같이 Connecting이 잘 이뤄진 경우 Wifi통신이 시작되면서 온도와 습도가 시리얼 모니터 상으로 출력 되는 것을 확인할 수 있습니다.

### 마지막으로 아래와 같이 ThinkSpeak에서 온도와 습도가 잘 출력 된다면 실습 완료입니다.

https://github.com/mins0619/smart-device-training/assets/50876935/b06441c7-2f76-489d-bdae-1b78ff69544c



