# Node-Red & MQTT

###  구현 목표
	- Web Server 서버를 제작한 뒤 DHT 11의 값을 불러온다.
    - 완성된 Web Server를 꾸며본다.
    - Web Server에서 esp32의 외부 LED를 제어할 수 있다.
 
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