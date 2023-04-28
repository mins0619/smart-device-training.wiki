# ThingSpeak 사용 실습
###  구현 목표
	- ThingSpeak 실습 환경을 만들 수 있다.
    - 임의의 값을 ThingSpeak에 보내 출력할 수 있다.
	- DHT11의 온,습도값을 ThingSpeak에 보내 출력할 수 있다.


## 실습 1. ThingSpeak 실습 환경을 만들기

1. ThingSpeak 페이지에 접속하여 회원가입을 진행한다.
 > ***https://thingspeak.com/*** 

2. New Channl을 누른다.
<img src="https://user-images.githubusercontent.com/50876935/235062191-c33d195a-760a-4649-94c6-04a2946b7e6a.PNG" width="1000" height="500"/>

3. 실습 환경을 생성하고 저장한다.

<img src="https://user-images.githubusercontent.com/50876935/235062311-ecf8f279-7899-4a3d-b938-2973e5637ea3.PNG" width="1000" height="500"/>

> 아래 사진처럼 ***Name***과 ***Field1, 2***를 작성한뒤 저장합니다.

4. 저장 후 두 필드를 확인합니다.

<img src="https://user-images.githubusercontent.com/50876935/235062672-fba55b39-16b8-4182-8b5b-cc1c71c5a0fc.PNG" width="1000" height="500"/>

## 실습 2. 임의의 값을 ThingSpeak에 보내 출력할 수 있다.

1. Ardino IDE을 실행한 뒤 라이브러리 매니저를 실행합니다.

![5](https://user-images.githubusercontent.com/50876935/235063791-09944542-cc60-4d46-ba65-4b7fcfaad1e8.PNG)

- ThingSpeak를 검색하고 ThingSpeak by Math~~ 를 설치합니다.


2. Ardino IDE을 실행한 뒤 아래 코드를 입력한 뒤 업로드합니다.

<img src="https://user-images.githubusercontent.com/50876935/235064639-609981d2-4fd6-4010-a88b-887d5022fecb.png" width="1000" height="1200"/>


> ssid, password는 Wifi Name과 Wifi Password 입니다.
> ch1_ID 와 ch1_WriteKey 는 아래 사진을 참고해주세요. <br>

<img src="https://user-images.githubusercontent.com/50876935/235064552-cfe21f5c-23f6-4e41-b2b0-48b525b7f8cb.png" width="1000" height="500"/>


3. 업로드가 완료되었다면, ThinkSpeak Field1에서 출력결과가 제대로 나오는지 확인합니다.

<img src="https://user-images.githubusercontent.com/50876935/235064828-3a452b32-418a-4c94-98a7-96ae465838b9.PNG" width="1000" height="500"/>

