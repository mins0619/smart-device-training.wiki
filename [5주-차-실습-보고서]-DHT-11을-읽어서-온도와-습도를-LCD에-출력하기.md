# DHT 11을 읽어서 온도와 습도를 LCD에 출력하기
======================

###  구현 목표
	- DHT11를 사용하여 온도와 습도를 확인하는 실습을 진행한다.
	- LCD를 활용하여, "Hello World!"를 출력하고 위 아래로 이동 시킨다.
	- DHT11을 활용하여 받아온 온도와 습도의 정보를 LCD로 표시한다.

## 구체적인 실습 첫 번째

### 1. DHT11을 읽어서 온도와 습도를 시리얼 모니터에 출력하기

첫 번째로 진행할 실습은 DHT11을 esp32에 결합시켜서 온도와 습도를 시리얼모니터로 출력 시키는 실습을 진행합니다.


<img src="https://user-images.githubusercontent.com/50876935/229478069-ffa9a19c-6a1f-4bb6-b733-4022d12f7826.jpg" width="600" height="500">
<img src="https://user-images.githubusercontent.com/50876935/233573935-1d5b6586-a214-4044-92c5-3d3b16627667.png" width="600" height="500">


#### 과정
 1. 다음 사진과 같이 esp32와 DHT11을 연결합니다.
 2. 다음과 같은 코드를 적용합니다.
<pre>
<code>
#include <DHT.h> // 온습도 실습코드

#define DHTPIN 13          // DHT11 센서 연결 핀
#define DHTTYPE DHT11     // DHT11 센서 사용

DHT dht(DHTPIN, DHTTYPE); // DHT11 객체 생성

void setup() {
  Serial.begin(9600);    // 시리얼 통신 시작
  dht.begin();           // DHT11 초기화
}

void loop() {
  delay(2000);           // 2초 간격으로 측정

  float temp = dht.readTemperature(); // 온도 측정
  float hum = dht.readHumidity();     // 습도 측정

  // 시리얼 모니터 출력
  Serial.print("Temperature: ");
  Serial.print(temp);
  Serial.print(" °C, Humidity: ");
  Serial.print(hum);
  Serial.println(" %");

  // 시각화 툴 출력
  Serial.print("T:");
  Serial.print(temp);
  Serial.print(",H:");
  Serial.println(hum);
}

</code>
</pre>

#### 간단한 설명
이 코드는 아두이노와 DHT11 온습도 센서를 사용하여 온도와 습도를 측정하고 출력하는 코드입니다.
DHT.h라는 라이브러리를 사용하고 있고 이 라이브러리는 DHT 센서에서 제공하는 온습도 값을 읽어오기 위해 필요한 함수와 상수를 정의하고 있습니다.
#define을 사용하여 DHT11 센서가 연결된 핀 번호와 사용할 DHT 센서의 종류를 정의합니다. 
이 코드에서는 DHT11 센서를 사용하므로 DHTTYPE을 DHT11로 설정하였습니다.
DHT 클래스의 객체를 생성하여 DHTPIN과 DHTTYPE을 전달합니다. 이렇게 객체를 생성하면 DHT 센서에서 제공하는 메소드를 사용할 수 있습니다.

setup() 함수에서는 시리얼 통신을 시작하고, DHT11 센서를 초기화합니다.
loop() 함수에서는 2초마다 온습도를 측정하여 변수 temp와 hum에 저장합니다. 
그리고 시리얼 모니터와 시각화 툴에 측정값을 출력합니다. 
시각화 툴은 온습도 값을 실시간으로 그래프나 차트 등으로 시각화해주는 도구입니다. 
이 코드에서는 시각화 툴로 T: 온도, H: 습도 형식으로 값을 출력하고 있습니다.

따라서 이 코드를 아두이노에 업로드하고 시리얼 모니터를 열면, 2초마다 현재 온도와 습도 값을 확인할 수 있습니다. 시각화 툴을 사용하여 더 직관적으로 온습도 변화를 확인할 수도 있습니다.

### 2. 실습 결과를 확인합니다.

<img src="https://user-images.githubusercontent.com/50876935/229481072-037fd069-5241-44de-888c-0c773e54872f.png" width="700" height="500">


온도와 습도가 제대로 출력 될 경우 성공입니다.

### 실습 1/주의사항
![image](https://user-images.githubusercontent.com/50876935/229483411-b0d4695d-da87-4568-947e-199fcc29e809.png)

- DHT11은 종류에 따라 DATA, VCC, GND의 위치가 모두 달라 온도, 습도가 제대로 출력 되지 않을 수 있으니 유의해야 합니다.  <br>
- 점퍼 선을 잘못 연결할 경우 DHT11의 과열로 DHT11 회로가 녹아 고장 날 수 있으니 주의해야 합니다. (이 경우 온도와 습도가 NAN, NON으로 표시됩니다.)





---

## 구체적인 실습 두 번째

### 1. esp32에 LCD 연결하고 "Hello, World!" 문장 출력 및 위 아래로 이동 시키기 

두 번째로 진행할 실습은 esp32에 LCD를 연결하고 출력 문을 LCD에 출력하는 실습을 진행합니다.


#### 과정
##### 1. LCD 뒷면을 확인해보면 GND, VCC, SDA, SCL 등의 포트가 있는데 esp32의 핀 맵을 확인하여 알맞은 자리에 점퍼 선으로 LCD를 연결합니다. 
<img src="https://user-images.githubusercontent.com/50876935/229651677-d04a0865-33f9-416e-bf4c-d124d20b7dd3.jpg" width="700" height="500">

##### 2. 사진에 맞게 연결합니다.
<img src="https://user-images.githubusercontent.com/50876935/230552491-bbaf0434-515f-4335-869d-5aad5c7c7e48.jpg" width="600" height="500">
<img src="https://user-images.githubusercontent.com/50876935/233575284-4d6666b7-960a-4d34-bc47-9a14569f3f94.png" width="600" height="500">
![image]()

##### 3. 연결을 완료하면, 다음과 같은 코드를 업로드합니다.

<pre>
<code>
 #include <LiquidCrystal_I2C.h> // Hello
int lcdColumns = 16;            // 가로 16
int lcdRows = 2;                // 세로 2
LiquidCrystal_I2C lcd(0x27, lcdColumns, lcdRows);     // LCD창 주소 및 출력 범위 지정
void setup(){
  lcd.init();         // LCD 초기화
  lcd.backlight();    // LCD 백라이트 On
}
void loop(){
  lcd.setCursor(0, 0);            // 커서를 (0,0)으로 이동
  lcd.print("Hello, World!");
  delay(1000);
  lcd.clear();                    // LCD 초기화
  lcd.setCursor(0,1);             // 커서를 (0,1)로 이동
  lcd.print("Hello, World!");
  delay(1000);
  lcd.clear();                    // LCD 초기화
}
</code>
</pre> 

#### 간단한 설명
코드 상단에 #include <LiquidCrystal_I2C.h>를 추가하여 LiquidCrystal_I2C 라이브러리를 사용합니다. 이 라이브러리는 I2C 인터페이스를 통해 LCD 화면을 제어하기 위해 사용됩니다. lcd.init() 함수를 사용하여 LCD를 초기화하고 있습니다. 이 함수는 LCD 화면을 초기화하고 설정을 적용하는데 사용됩니다.
lcd.backlight() 함수를 사용하여 LCD 화면의 백라이트를 켜고 있으며, 이 함수를 사용하여 화면의 백라이트를 제어할 수 있습니다.
lcd.print() 함수를 사용하여 LCD 화면에 문자열 "Hello, World!"를 출력하고 있습니다. lcd.setCursor() 함수를 사용하여 커서의 위치를 지정하여 문자열이 출력되는 위치를 제어하는 모습을 볼 수 있습니다.

delay() 함수를 사용하여 문자열이 화면에 표시된 후 일정 시간(여기서는 1초) 동안 대기하고 있습니다. 이는 문자열이 화면에 표시되는 시간을 조절하는데 사용됩니다.
lcd.clear() 함수를 사용하면 LCD 화면을 초기화하게 되는데 이 함수를 사용하여 화면을 지우고 새로운 내용을 출력할 수 있습니다.

##### 4. 실행 결과를 확인합니다.
<img src="https://user-images.githubusercontent.com/50876935/229652278-f3b4babd-d9ee-4726-b48b-5e9955a3d447.jpg" width="700" height="500">

### 실습 2/주의사항
- LCD 선을 잘못 연결할 경우 정상적인 LCD 출력이 이루어질 수 없으니 주의해야합니다.
- 연결된 점퍼 선이 분리될 경우 LCD에 재 업로드를 진행해 주어야 합니다.

---

## 구체적인 실습 세 번째 

### 1. LCD에 DHT11의 온도와 습도를 출력하기

마지막 실습은 LCD에 온도와 습도를 출력 시키는 실습입니다.

#### 과정

##### 1. 실습 2번에서 이어지는 상황에서 라이브러리 매니저를 실행하고 "LiquidCrystal_I2C"를 검색합니다.

![image](https://user-images.githubusercontent.com/50876935/229653387-b60142ab-812a-4b7c-903f-128832d4de89.png)

*LiquidCrystal_I2C by Frank de Brabander* 모듈을 설치합니다.

##### 2. 아래와 같은 코드를 입력합니다.


<pre>
<code>
#include <DHT.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// DHT11 핀 번호와 타입 설정
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

// LCD 설정
int lcdColumns = 16;
int lcdRows = 2;
LiquidCrystal_I2C lcd(0x27, lcdColumns, lcdRows);

void setup() {
  // DHT11, LCD 초기화
  dht.begin();
  lcd.init();
  lcd.backlight();  // 백라이트 켜기
}

void loop() {
  // 습도와 온도 값 받아오기
  float humidity = dht.readHumidity();
  float temperature = dht.readTemperature();

  // 온도와 습도 값을 출력할 위치 지정
  lcd.setCursor(0, 0);
  lcd.print("Humidity: ");
  lcd.setCursor(0, 1);
  lcd.print("Temperature: ");

  // 온도와 습도 값 출력
  lcd.setCursor(10, 0);
  lcd.print(humidity);
  lcd.print("%");
  lcd.setCursor(13, 1);
  lcd.print(temperature);
  lcd.print("C");
  
  delay(2000);  // 2초 대기
  
  lcd.clear();  // LCD 초기화
}
</code>
</pre> 

이 코드는 DHT11의 온도와 습도를 받아와서 LCD에 출력 후 2초에 한 번씩 초기화해서 보여주도록 만들어 주는 코드입니다.

##### 3. 실행 결과를 확인합니다

https://user-images.githubusercontent.com/50876935/229652820-84b79476-7114-4bdd-a1f9-090ae08dd3cb.mp4

> 정상적으로 온도와 습도가 LCD에 출력되면 성공입니다.

### 실습 3/주의사항

- 코드를 적용할 때 "LiquidCrystal_I2C.h" 라이브러리를 다운로드 하였는데도 불구하고 Arduino에서 인식을 하지 못하는 경우가 발생합니다. 
이때에는 [직접 다운로드(Arduino-LiquidCrystal-I2C-library)](https://github.com/fdebrabander/Arduino-LiquidCrystal-I2C-library)를 통해 해결이 가능하다.
 