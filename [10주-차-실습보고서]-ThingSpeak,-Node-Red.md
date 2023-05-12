# ThingSpeak, Node-Red 사용 실습

###  구현 목표
	- DHT를 사용하여 온도와 습도를 thinkspeak에 불러와 나타낼 수 있다.
    - Node-Red를 활용하여 메세지를 디버그에 출력하고 DashBoard를 통해 나타낼 수 있다.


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

![4](https://github.com/mins0619/smart-device-training/assets/50876935/864d7fac-e97d-4edf-a49a-9d7c3fee46f7)

실행 후 위와 같이 Connecting이 잘 이뤄진 경우 Wifi통신이 시작되면서 온도와 습도가 시리얼 모니터 상으로 출력 되는 것을 확인할 수 있습니다.

### 마지막으로 아래와 같이 ThinkSpeak에서 온도와 습도가 잘 출력 된다면 실습 완료입니다.

https://github.com/mins0619/smart-device-training/assets/50876935/b06441c7-2f76-489d-bdae-1b78ff69544c