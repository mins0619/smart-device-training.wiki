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

```
```