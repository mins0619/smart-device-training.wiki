# 외부 LED 점멸 실습

## 실습 예시 동영상

https://user-images.githubusercontent.com/50876935/225841949-8174a9d5-c846-4587-af97-ac71802e8605.mp4
---
## 실습 과정
---
### 1. 브래드 보드와 LED의 특성참고
- 발광 다이오드 기준 LED의 *긴 다리가 +, 짧은쪽이 -*를 가지는 것을 유념
브래드 보드 가외의 +, - 극은 각 세로 구간마다 공유되고 안의 보드는 가로줄 마다 공유됨.

2. 외부 발광 다이오드 점등시키지
> 핀 연결 사진

<img src="https://user-images.githubusercontent.com/50876935/226798173-abb75262-77a0-4d5b-8c13-db5c4e2ca6d1.jpg" width="600" height="700">
<img src="https://user-images.githubusercontent.com/50876935/233585581-c98cdb6a-2c52-4f40-8733-d052d8b67cf3.png" width="600" height="700">


### 2. 포트 연결은 18번과 (-), 5번과 (-), 8번 14번 저항, 5번 8번에 외부 LED를 각각 연결합니다.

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
### 3. 저항을 직렬로 연결하는 이유

전자 부품인 발광 다이오드(LED)는 한 방향으로만 전류가 흐르며, 일정한 전압강하가 일어나는 특성을 가지고 있습니다. 특히 LED는 정격 전압을 초과할 경우 파손될 위험이 크기 때문에 LED를 보호하기 위해서는 전압을 직접 조절할 수 있는 저항을 직렬로 연결해야 합니다. 이러한 이유로, 저항을 직렬로 연결하여 LED를 사용하는 것이 일반적인 방법입니다.