blink 실습 정리
---


정리된 영상설명

https://user-images.githubusercontent.com/50876935/224243191-1241b202-94e9-4d0b-880c-1e92e2b98266.mp4

성공한 실행상황

https://user-images.githubusercontent.com/50876935/224243618-4b531994-34a4-45b6-af5e-0b4475d40c1f.mp4

실행방식

1. 파일 -> 기본설정
![image](https://user-images.githubusercontent.com/50876935/224246486-c1ebcc8b-e480-43a2-b85a-980008c60fe9.png)

밑줄친 공간에 아래 주소를 입력합니다.
> https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json

2. 도구 -> 도구 -> 보드매니저로 이동합니다.
![image](https://user-images.githubusercontent.com/50876935/224246925-632a45ff-e870-4ab4-bb07-1f2cf511c947.png)
esp 32를 설치합니다.

3. 이제 포트설정입니다.
도구 -> 보드 -> esp32 항목에서 esp32 dev 모듈을 선택합니다.
모듈이 활성화 되면 
도구 -> 포트 -> 알맞은 포트 선택을 진행합니다.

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