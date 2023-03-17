external LED Blink

---

실습 예시 동영상

https://user-images.githubusercontent.com/50876935/225841949-8174a9d5-c846-4587-af97-ac71802e8605.mp4

---

핀 연결 사진


https://user-images.githubusercontent.com/50876935/225842144-8bffde6d-ed28-4b80-aa7b-be7fd3ec3734.mp4

## 포트 연결은 18번과 (-), 5번과 (-), 8번 14번 저항, 5번 8번에 외부 LED를 각각 연결합니다.

--- 
아래는 실행시킨 해당 코드입니다.

<pre><code>
// LED를 연결할 핀 번호를 정의합니다.
const int ledPin = 22;

void setup() {
  // LED 핀을 출력으로 설정합니다.
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // LED를 켭니다.
  digitalWrite(ledPin, HIGH);
  
  // 1초간 기다립니다.
  delay(1000);
  
  // LED를 끕니다.
  digitalWrite(ledPin, LOW);
  
  // 1초간 기다립니다.
  delay(1000);
}
</code></pre>
