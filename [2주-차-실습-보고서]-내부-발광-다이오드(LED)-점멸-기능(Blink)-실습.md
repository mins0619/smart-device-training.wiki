# 주제: 내부 발광 다이오드(LED) 점멸 기능(Blink) 실습 
======================

> 이번 주차에서는 아두이노 환경 설정과 esp32 대한 이해 
> esp32 내에 있는 내부 LED에 점멸 기능을 구현하는 실습을 진행합니다.


> 실습 코드는 레포지토리에서 주차 별로 확인해주시면 됩니다.
---

###  구현 목표
	- esp32 활용을 위한 Ardino 환경 세팅을 진행한다.
	- esp32 핀맵을 활용하여 esp32에 대해 공부한다.
	- esp32의 내부 LED 점멸 기능을 완성한다.


---
# 1. Ardino Setting
## 1.1 아두이노 IDE을 설치
https://www.arduino.cc/en/software 에 접속하여 버전에 맞는 IDE을 다운로드 합니다.
아두이노 아이들을 실행합니다.

## 1.2 환경 설정
왼쪽 상단 File - Preferences 클릭 <br>
언어를 한글로 설정하고, 추가 보드 관리자 URL을 선택합니다. <br>

자료사진
![image](https://user-images.githubusercontent.com/50876935/224246486-c1ebcc8b-e480-43a2-b85a-980008c60fe9.png)
> https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json
를 입력합니다.


## 1.3 esp32 사용준비

자료사진
![image](https://user-images.githubusercontent.com/50876935/224246925-632a45ff-e870-4ab4-bb07-1f2cf511c947.png)
왼쪽상단 Tools에서 Board -> Board Manager을 선택하고 esp32를 검색하여 다운로드합니다.
설치가 완료되면 Board -> Esp32 Arduino에서 기종에 맞는 아두이노 Dev를 선택하고 포트를 설정합니다.

> 이것으로 환경설정이 완료되었습니다.

---
# 내부 LED 점멸 실습 진행

* 정리된 영상 설명

https://user-images.githubusercontent.com/50876935/224243191-1241b202-94e9-4d0b-880c-1e92e2b98266.mp4

* 성공한 실행상황

https://user-images.githubusercontent.com/50876935/224243618-4b531994-34a4-45b6-af5e-0b4475d40c1f.mp4


4. 코드

<pre><code>
const int ledPin = 2;  // 내부 LED에 해당하는 핀 번호

void setup() {
  pinMode(ledPin, OUTPUT);  // LED 핀을 출력 모드로 설정
}

void loop() {
  digitalWrite(ledPin, HIGH);  // LED 켜기
  delay(1000);                 // 1초 대기
  digitalWrite(ledPin, LOW);   // LED 끄기
  delay(1000);                 // 1초 대기
}


</code></pre>

아래 코드를 타이핑 하고 실행합니다.