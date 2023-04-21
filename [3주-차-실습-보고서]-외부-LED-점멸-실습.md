# 외부 LED 점멸 실습

## 실습 예시 동영상

https://user-images.githubusercontent.com/50876935/225841949-8174a9d5-c846-4587-af97-ac71802e8605.mp4
---
## 실습 과정
---
1. 브래드 보드와 LED의 특성참고
- 발광 다이오드 기준 LED의 *긴 다리가 +, 짧은쪽이 -*를 가지는 것을 유념
브래드 보드 가외의 +, - 극은 각 세로 구간마다 공유되고 안의 보드는 가로줄 마다 공유됨.

2. 외부 발광 다이오드 점등시키지
> 핀 연결 사진

<img src="https://user-images.githubusercontent.com/50876935/226798173-abb75262-77a0-4d5b-8c13-db5c4e2ca6d1.jpg" width="600" height="700">
<img src="https://user-images.githubusercontent.com/50876935/233585581-c98cdb6a-2c52-4f40-8733-d052d8b67cf3.png" width="600" height="700">


3. 포트 연결은 18번과 (-), 5번과 (-), 8번 14번 저항, 5번 8번에 외부 LED를 각각 연결합니다.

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

---
## 저항을 직렬로 연결하는 이유
- 다이오드는 *한 방향으로 전류가 흐르고 정전압을 띠는 특성*을 지니고 있어 전합강하를 신경써야하기 때문에
발광 다이오느 또한 다이오드이므로 저항처럼 전류에 비례하게 흐르는 것이 아닌 일정한 전압강하가 일어나는 것을 생각해두어야한다.