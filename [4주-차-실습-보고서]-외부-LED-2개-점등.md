# 외부 LED 2개 점등


### 실습 방식
esp32와 외부 LED 2개를 사용하여 실습을 진행

## 아래와 같이 esp32와 LED를 연결합니다.

<img src="https://user-images.githubusercontent.com/50876935/227450272-5f75074a-a91f-4832-a700-04eee83bebd8.png" width="600" height="400">
<img src="https://user-images.githubusercontent.com/50876935/233582391-a4368d94-9296-477f-99df-b1a35d12d810.png" width="600" height="400">


---

## 결과화면

https://user-images.githubusercontent.com/50876935/227452169-bcf6c0ef-fd71-4982-83e3-958999d5cd41.mp4


---
# 참고사항


> 1. 브래드 보드와 LED의 특성
- 발광 다이오드의 긴 다리는 +극 , 짧은 다리는 -극을 가진다.
- 브래드 보드(빵판)의 옆에 있는 (+)와(-)극은 각 세로 구간 마다 공유되고 안에 보드는 가로줄로 공유된다.

> 2. 저항을 직렬로 연결하는 지유
- 다이오드는 한 방향으로 전류가 흐르고 정-전압을 가지고 있습니다. 발광다이오드 또한 저항처럼 전류에 비례하게 흐르는 것 // 추후 추가