# WebServer

###  구현 목표
    - 동기처리와 비동기 처리에 대해 이해할 수 있다.
	- Web Server 서버를 제작한 뒤 DHT 11의 값을 불러온다.
    - 완성된 Web Server를 꾸며본다.
    - Web Server에서 esp32의 외부 LED를 제어할 수 있다.

## 동기 처리(Synchronous) vs 비동기 처리(Asynchronous)
<img src="https://github.com/mins0619/smart-device-training/assets/50876935/06cfb288-21b4-45ac-9755-6a28b4252ada" width="500" height="500">

> 위는 한장으로 요약정리한 동기 처리와 비동기 처리의 차이점.

### 동기식 처리
> 먼저 시작된 작업이 끝날 때까지 다른 작업을 시작하지 않고 대기 후 작업이 완료되면 새로운 작업을 시작하는 처리방식

<Strong>동기식 처리의 장점</Strong>

- 1. 단순성 (비동기식 처리 구조에 비해 간단한 작성 및 작업의 순서를 직관적으로 파악가능)
- 2. 예측가능성 (순차적으로 진행되면서 예측이 가능하므로 디버깅과 코드 유지보수 용의)
- 3. 오버헤드의 최소화 (비동기식 처리의 경우 오버헤드를 가질 수 있지만 동기식은 해당 없음)
- 4. 호환성 (일부 라이브러리는 비동기 처리를 지원하지 않지만 동기식으로 처리가 가능)

### 비동기식 처리
> 먼저 실행된 작업이 끝나는 것을 기다리지 않고 다음 작업을 수행하면서 한 번에 여러 작업을 진행하는 처리방식

<Strong>비동기식 처리의 장점</Strong>

- 1. 응답 대기 시간 최소화 (네트워크 요청에 따른 파일 로딩 등의 작업 시간 최소화)
- 2. 차단되는 작업 회피 
- 3. 외부 자원활용에 용의 (서버에서 데이터 요청 혹은 파일 로딩 작업과 같은 외부 작업을 백그라운드에서 처리 가능)
- 4. 병렬 처리 (작업 분산으로 인한 전체적 성능 향상)
- 5. 비동기 이벤트 처리 (예상할 수 없는 시점에 발생하는 이벤트 처리에 용의)

### 간단한 예제로 살피는 동기식과 비동기식 코드의 차이점 

```
// 동기식 처리 예제
function fetchData() {
  return "This is the fetched data.";
}

function getData() {
  const data = fetchData();
  console.log(data);
  console.log("Data fetched successfully.");
}

getData();
console.log("Fetching data...");
```
> 코드 설명

fetchData함수는 데이터 반환, getData함수는 데이터를 받아 출력.
코드를 실행하면 위부터 순차적으로 실행되면서 "Fetching data...", "This is the fetched data."와 "Data fetched successfully." 가 차례대로 출력

```
// 비동기식 처리 예제
function fetchData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const data = "This is the fetched data.";
      resolve(data);
    }, 2000);
  });
}

async function getData() {
  try {
    const data = await fetchData();
    console.log(data);
    console.log("Data fetched successfully.");
  } catch (error) {
    console.log(error);
  }
}

getData();
console.log("Fetching data...");
```

> 코드 설명

fetchData 함수는 2초 후에 프로미스를 이행 및 이행된 데이터를 반환함. 
getData함수는 async으로 선언 후 await을 사용하여 프로미스가 이행될 때 까지 대기
데이터를 성공적으로 받을 경우 데이터 및 메세지 출력, 에러 발생의 경우 catch에서 이를 처리
이 코드를 실행할 경우 "Fetching data..." 출력 및 2초후 "This is the fetched data."와 "Data fetched successfully." 가 출력됨.
<Strong>이는 async, await이 비동기 작업을 동기식으로 처리하면서 await 이후로 차단되어 데이터를 받을 때 까지 기다리기 때문</Strong>

> 종합적으로 비교하자면
>> 비동기 코드는 가독성과 오류 처리를 향상시키며, 유연한 비동기 작업 조합이 가능 동기 코드는 단순성, 예측 가능성, 성능 오버헤드 최소화, 호환성 등의 장점을 가짐.
>>> 결론적으로는 프로젝트에 요구사항 및 개발자의 취향에 따라 사용하는 것이 바람직함.



## 실습 1. HTTP Server 생성 및 DHT11 값 불러오기

```
#include <WiFi.h> 
#include <Wire.h>
#include "DHT.h"
// Uncomment one of the lines below for whatever DHT sensor type you're using!
//#define DHTTYPE DHT11 // DHT 11
//#define DHTTYPE DHT21 // DHT 21 (AM2301)
#define DHTTYPE DHT11 // DHT 22 (AM2302), AM2321
//DHT Sensor;
uint8_t DHTPin = 13; 
DHT dht(DHTPin, DHTTYPE); 
float Temperature;
float Humidity;
const char* ssid = "mins0619"; 
const char* password = "12345678";
WiFiServer server(80);
String header;
void setup() {
  Serial.begin(115200);
  pinMode(DHTPin, INPUT);
  dht.begin();
  Serial.print("Connecting to Wifi Network");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) 
  {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("Successfully connected to WiFi.");
  Serial.println("IP address of ESP32 is : ");
  Serial.println(WiFi.localIP());
  server.begin();
  Serial.println("Server started");
}
void loop(){
  Temperature = dht.readTemperature(); 
  Humidity = dht.readHumidity(); 
  WiFiClient client = server.available();
  if (client) 
  { 
    Serial.println("Web Client connected ");    
    String request = client.readStringUntil('\r');
    client.println("HTTP/1.1 200 OK");
    client.println("Content-type:text/html");
    client.println("Connection: close");
    client.println();
    client.println("<!DOCTYPE html><html>");
    client.println("<head><meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">");
    client.println("<link rel=\"icon\" href=\"data:,\">");
    client.println("</style></head><body><h1>ESP32 Web Server Reading sensor values</h1>");
    client.println("<h2>DHT11/DHT22</h2>");
    client.println("<h2>Microcontrollerslab.com</h2>");
    client.println("<table><tr><th>MEASUREMENT</th><th>VALUE</th></tr>");
    client.println("<tr><td>Temp. Celsius</td><td><span class=\"sensor\">");
    client.println(dht.readTemperature());
    client.println(" *C</span></td></tr>"); 
    client.println("<tr><td>Temp. Fahrenheit</td><td><span class=\"sensor\">");
    client.println(1.8 * dht.readTemperature() + 32);
    client.println(" *F</span></td></tr>"); 
    client.println("<tr><td>Humidity</td><td><span class=\"sensor\">");
    client.println(dht.readHumidity());
    client.println(" %</span></td></tr>"); 
    client.println("</body></html>"); 
    client.stop();
    client.println();
    Serial.println("Client disconnected.");
    Serial.println("");
  }
}
```

### 시리얼 모니터 출력결과 확인 및 본인의 서버 IP를 확인 후 웹페이지에서 실행

![image](https://github.com/mins0619/smart-device-training/assets/50876935/48c9f26e-bb17-4e89-b4cd-bc4449857b9d)


### 실행시킨 화면에서 온도와 습도가 출력되는 것을 확인

![0609-2](https://github.com/mins0619/smart-device-training/assets/50876935/c5c4ffce-f562-4b29-905d-c68e37a73a91)

## 실습 2. 완성된 기능의 디자인을 변경하기

> 라이브러리에서 ESPAsyncWebSrv.h를 설치 -> 설치시 하위 설치 필요 기능들이 나오면 모두 설치
>> 이번 실습에서 디자인을 위해 Bootstrap을 사용
>>> 실습2 코드의 Async와 같은 비동기처리 방식에 대한 내용은 위에서 다루고 있으니 참고

### BootStarp
<img src="https://have-been.com/img/posts/008/01.jpg" width="400" height="400">

#### BootStarp이란?

> 웹사이트 개발 프레임워크로 영어로는 FrameWork로 <strong>"부트스트랩은 HTML, CSS, JS 도우미."</strong>라 생각하면 됨.


> 무엇을 도와줄까?
<strong>코딩의 양을 줄여줌.</strong> 웹페이지 제작 시 가장 많이 사용되는 CSS, JS 파일을 미리 만들어놓고 다운로드 또는 CDN 방식으로 링크해서 사용

![image](https://github.com/mins0619/smart-device-training/assets/50876935/724ad4e4-cb34-4472-a88a-b2cadfab63d3)

위 처럼 <link> 방식 및 다운로드를 통하여 이용하게 됨.

#### BootStarp의 특징
- 반응형 디자인 가능 (사전에 정의된 CSS 클래스를 통해 다양한 화면 크기에 맞는 웹 페이지 제작)
- CSS 컴포넌트를 통한 기능 구성 (사전에 정의된 버튼, 폼, 요소, 알림 등의 다양한 UI를 쉽게 구성가능)
- JavaScript 플러그인 (모달, 드롭다운, 슬라이더 등의 기능을 사용가능)

#### BootStarp의 장점
- 빠른 개발 (Bootstrap은 사전에 정의된 스타일과 컴포넌트를 제공)
- 크로스 브라우징 지원 (주요 브라우저와의 호환성이 뛰어나며, 크로스 브라우징 문제를 최소화하여 동일한 사용자 경험 제공)
- 커뮤니티와 문서화 (매우 활발한 개발자 커뮤니티와 잘 정리된 문서, 오류 및 문제 발생지 지원에 용의)

<strong>더 자세한 내용이 알고싶다면</strong> **[BootStrap 공식문서](https://getbootstrap.kr/docs/5.2/getting-started/introduction/) 를 참고해주세요.**


> 아래는 해당 방식으로 BootStarp의 Card 예제를 사용하여 온습도 디자인을 수정한 코드

```
#include "WiFi.h"
#include "ESPAsyncWebSrv.h"
#include <DHT.h>
const char* ssid = "mins0619";
const char* password = "12345678";
#define DHTPIN 13 
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);
AsyncWebServer server(80);


String readDHTTemperature() {
  float t = dht.readTemperature();
  if (isnan(t)) {    
    Serial.println("Failed to read from DHT sensor!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}


String readDHTHumidity() {
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("Failed to read from DHT sensor!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}


const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" integrity="sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" crossorigin="anonymous">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-Zenh87qX5JnK2Jl0vWa8Ck2rdkQ2Bzep5IDxbcnCeuOxjzrPF/et3URy9Bv1WTRi" crossorigin="anonymous">
  <style>
  html {
    font-family: Arial;
    display: inline-block;
    margin: 0px auto;
    text-align: center;
  }
  h2 {
    font-size: 3.0rem;
    background-color: #FF8C00;
    color: #FFFFFF;
    padding: 10px;
  }
  p {
    font-size: 3.0rem;
  }
  .units {
    font-size: 1.2rem;
  }
  .dht-labels {
    font-size: 1.5rem;
    vertical-align: middle;
    padding-bottom: 15px;
  }
  body {
    background-color: #FFE4C4;
  }
  .container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
  }
  .card {
    width: 288px;
    margin: 20px;
  }
  .card-img-top {
    height: 200px;
    object-fit: cover;
  }
  .card-body {
    text-align: left;
  }
  .card-title {
    font-size: 2.0rem;
  }
  .card-text {
    font-size: 2.0rem;
  }
</style>
</head>
<body>
  <h2>Todays For ESP32 DHT Server</h2>
  <div id="displays" class="container mb-3">
    <div class="card">
      <img src="https://www.thomsonlinear.com/ds_images/images_relaunch/What-is-the-normal-operating-temperature-range-for-ball-bearing-screws-585x400.jpg" class="card-img-top" alt="...">
      <div class="card-body">
        <h5 class="card-title">Temperature</h5>
        <p class="card-text">Today's Temperature:</p>
        <p>
          <span id="temperature">TEMP : %TEMPERATURE% C</span>
        </p>
      </div>
    </div>
    <div class="card">
      <img src="https://www.tradeinn.com/f/13878/138787642_3/smartek-%EC%8A%B5%EB%8F%84-%EB%B0%8F-%EC%98%A8%EB%8F%84-%EA%B0%90%EC%A7%80%EA%B8%B0-sw-thd01a.jpg" class="card-img-top" alt="...">
      <div class="card-body">
        <h5 class="card-title">Humidity</h5>
        <p class="card-text">Today's Humidity:</p>
        <p>
          <span id="humidity">HUMI : %HUMIDITY% %</span>
        </p>
      </div>
    </div>
  </div>
  <script>
    setInterval(function () {
      var xhttp = new XMLHttpRequest();
      xhttp.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
          document.getElementById("temperature").innerHTML = this.responseText;
        }
      };
      xhttp.open("GET", "/temperature", true);
      xhttp.send();
    }, 10000);
    setInterval(function () {
      var xhttp = new XMLHttpRequest();
      xhttp.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
          document.getElementById("humidity").innerHTML = this.responseText;
        }
      };
      xhttp.open("GET", "/humidity", true);
      xhttp.send();
    }, 10000);
  </script>
</body>
</html>)rawliteral";


String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
  return String();
}

void setup(){ // 서버 구동 코드
  Serial.begin(115200);
  dht.begin();
  
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi..");
  }
  Serial.print("Station IP Address: ");
  Serial.println(WiFi.localIP());
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });
  server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/plain", readDHTTemperature().c_str());
  });
  server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/plain", readDHTHumidity().c_str());
  });
  server.begin();
}

void loop(){ }
```


### 코드 업로드 후 변경된 이미지 확인

![0609-3](https://github.com/mins0619/smart-device-training/assets/50876935/0dc760f8-17d3-4151-9449-b629b772e07e)


## 실습 3. Web Server에서 esp32의 외부 LED 제어하기

### 실습 전 설정
> 외부 LED 2개 설정에 대한 내용은 **[4주차(외부 LED 2개 점등)](https://github.com/mins0619/smart-device-training/wiki/%5B4%EC%A3%BC-%EC%B0%A8-%EC%8B%A4%EC%8A%B5-%EB%B3%B4%EA%B3%A0%EC%84%9C%5D-%EC%99%B8%EB%B6%80-LED-2%EA%B0%9C-%EC%A0%90%EB%93%B1) 실습 내용**을 참고

> LED는 22번과 23번을 사용함. 사용 환경에따라 사용되는 LED는 다를 수 있으니 값을 수정해서 사용 요망.

```
#include <WiFi.h>
#define gpio22LEDPin 22
#define gpio23LEDPin 23
const char* ssid = "mins0619";
const char* password = "12345678";
int gpio22Value;
int gpio23Value;
WiFiServer espServer(80);
String request;
void setup() {
  Serial.begin(115200);

  pinMode(gpio22LEDPin, OUTPUT);
  pinMode(gpio23LEDPin, OUTPUT);

  digitalWrite(gpio22LEDPin, LOW);
  digitalWrite(gpio23LEDPin, LOW);

  Serial.print("\n");
  Serial.print("Connecting to: ");
  Serial.println(ssid);
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print("*");
    delay(100);
  }
  Serial.print("\n");
  Serial.print("Connected to Wi-Fi: ");
  Serial.println(WiFi.SSID());
  delay(100);
  delay(2000);
  Serial.print("\n");
  Serial.println("Starting ESP32 Web Server...");
  espServer.begin();
  Serial.println("ESP32 Web Server Started");
  Serial.print("\n");
  Serial.print("The URL of ESP32 Web Server is: ");
  Serial.print("http://");
  Serial.println(WiFi.localIP());
  Serial.print("\n");
  Serial.println("Use the above URL in your Browser to access ESP32 Web Server\n");
}
void loop() {
  WiFiClient client = espServer.available();
  if (!client) {
    return;
  }
  Serial.println("New Client!!!");
  boolean currentLineIsBlank = true;
  while (client.connected()) {
    if (client.available()) {
      char c = client.read();
      request += c;
      Serial.write(c);
      if (c == '\n' && currentLineIsBlank) {
        if (request.indexOf("/GPIO22ON") != -1) {
          Serial.println("GPIO22 LED is ON");
          digitalWrite(gpio22LEDPin, HIGH);
          gpio22Value = HIGH;
        }
        if (request.indexOf("/GPIO22OFF") != -1) {
          Serial.println("GPIO22 LED is OFF");
          digitalWrite(gpio22LEDPin, LOW);
          gpio22Value = LOW;
        }
        if (request.indexOf("/GPIO23ON") != -1) {
          Serial.println("GPIO23 LED is ON");
          digitalWrite(gpio23LEDPin, HIGH);
          gpio23Value = HIGH;
        }
        if (request.indexOf("/GPIO23OFF") != -1) {
          Serial.println("GPIO23 LED is OFF");
          digitalWrite(gpio23LEDPin, LOW);
          gpio23Value = LOW;
        }

        client.println("HTTP/1.1 200 OK");
        client.println("Content-Type: text/html");
        client.println("Connection: close");
        client.println();
        client.println("<!DOCTYPE HTML>");
        client.println("<html>");

        client.println("<head>");
        client.println("<meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">");
        client.println("<link rel=\"icon\" href=\"data:,\">");

        client.println("<style>");
        client.println("html { font-family: Arial, sans-serif; text-align: center;}");
        client.println(".container { display: flex; justify-content: center; align-items: center; height: 100vh; }");
        client.println(".button { border: none; color: white; padding: 10px 20px; text-align: center;");
        client.println("text-decoration: none; font-size: 25px; margin: 10px; cursor: pointer;");
        client.println("border-radius: 5px; width: 150px; }");
        client.println(".button1 { background-color: #FF0000; }");
        client.println(".button2 { background-color: #00FF00; }");
        client.println(".status { margin-top: 20px; font-size: 20px; }");
        client.println("</style>");
        client.println("</head>");

        client.println("<body>");
        client.println("<h2>ESP32 Web Server</h2>");
        client.println("<div class=\"container\">");

        if (gpio22Value == LOW) {
          client.println("<p class=\"status\">GPIO22 LED Status: OFF</p>");
          client.print("<a href=\"/GPIO22ON\"><button class=\"button button1\">Click to turn ON</button></a>");
        } else {
          client.println("<p class=\"status\">GPIO22 LED Status: ON</p>");
          client.print("<a href=\"/GPIO22OFF\"><button class=\"button button2\">Click to turn OFF</button></a>");
        }

        if (gpio23Value == LOW) {
          client.println("<p class=\"status\">GPIO23 LED Status: OFF</p>");
          client.print("<a href=\"/GPIO23ON\"><button class=\"button button1\">Click to turn ON</button></a>");
        } else {
          client.println("<p class=\"status\">GPIO23 LED Status: ON</p>");
          client.print("<a href=\"/GPIO23OFF\"><button class=\"button button2\">Click to turn OFF</button></a>");
        }

        client.println("</div>");
        client.println("</body>");
        client.println("</html>");

        break;
      }
      if (c == '\n') {
        currentLineIsBlank = true;
      } else if (c != '\r') {
        currentLineIsBlank = false;
      }
    }
  }
  delay(1);
  request = "";
  //client.flush();
  client.stop();
  Serial.println("Client disconnected");
  Serial.print("\n");
}
```
### 위 코드를 입력하고 시리얼 모니터를 통해 연결이 잘 되고있는지 확인

![image](https://github.com/mins0619/smart-device-training/assets/50876935/a069870a-b4b0-426a-916c-56cb9b8b74c7)

### 웹 서버로 들어가서 해당 페이지가 실행되는지 확인

![image](https://github.com/mins0619/smart-device-training/assets/50876935/bfb00ce8-6ccd-4469-9b00-a200a2eabf41)

### 실습 3. 결과 영상


https://github.com/mins0619/smart-device-training/assets/50876935/f77e247d-dbea-4dd6-936a-096c61752e9b

