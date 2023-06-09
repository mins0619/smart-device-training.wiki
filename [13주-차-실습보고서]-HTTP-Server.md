# Node-Red & MQTT

###  구현 목표
	- Http Server 서버를 제작한 뒤 DHT 11의 값을 불러온다.
    - 완성된 Http Server를 꾸며본다.
    - Http Server에서 esp32의 외부 LED를 제어할 수 있다.
 
## 실습 1. HTTP Server 생성 및 DHT11 값 불러오기

<pre>
<code>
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
</code>
</pre>

해당 코드 입력 후 시리얼 모니터에서 본인의 서버 IP를 확인 후 웹페이지에서 실행

![0609-1](https://github.com/mins0619/smart-device-training/assets/50876935/eaa51181-d53d-4c16-9c87-7cdd594796e4)


