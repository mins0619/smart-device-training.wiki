# WebServer

###  구현 목표
    - 동기처리와 비동기 처리에 대해 이해할 수 있다.
	- Web Server 서버를 제작한 뒤 DHT 11의 값을 불러온다.
    - 완성된 Web Server를 꾸며본다.
    - Web Server에서 esp32의 외부 LED를 제어할 수 있다.

## 동기 처리(Synchronous) vs 비동기 처리(Asynchronous)

![비동기처리_-002](https://github.com/mins0619/smart-device-training/assets/50876935/06cfb288-21b4-45ac-9755-6a28b4252ada)

> 위는 한장으로 요약정리한 동기 처리와 비동기 처리의 차이점.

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
>> Async와 같은 비동기처리 방식에 대한 내용은 위에서 다루고 있으니 참고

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

### BootStarp
코드 디자인에 사용.. 추후 내용수정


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

