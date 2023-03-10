정리된 영상설명

https://user-images.githubusercontent.com/50876935/224243191-1241b202-94e9-4d0b-880c-1e92e2b98266.mp4

성공한 실행상황

https://user-images.githubusercontent.com/50876935/224243618-4b531994-34a4-45b6-af5e-0b4475d40c1f.mp4

코드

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

# 주의사항
esp32 s2 dev 아닙니다. esp32 dev입니다.