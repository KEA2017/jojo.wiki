Welcome to the jojo wiki!

#include <OneWire.h>
#include <DallasTemperature.h>
#include <ESP8266WiFi.h>
#include <ESP8266HTTPClient.h>
#define temp1 D1

const char ssid[] = "Group1Wifi";
const char password[] = "Passw0rd";
WiFiClient client;

OneWire oneWire(temp1);

DallasTemperature sensors(&oneWire);

void setup()
{
  // start serial port
  Serial.begin(115200); 
  WiFi.begin(ssid, password);
  while(WiFi.status() != WL_CONNECTED){
  Serial.print(". ");
  delay(500);    
  }
  Serial.println("Du er forbundet til");
  Serial.println(WiFi.localIP());
  sensors.begin(); 
}


void loop()
{ 

  sensors.requestTemperatures(); 

  delay(750);
  Serial.print("Temperature for Device 1 is: ");
  Serial.println(sensors.getTempCByIndex(0)); 
  float tempDeviceOne = sensors.getTempCByIndex(0);
  delay(750);

  Serial.print("Temperature for Device 2 is: ");
  Serial.println(sensors.getTempCByIndex(1)); 
  float tempDeviceTwo = sensors.getTempCByIndex(1);
  delay(750);

  String requestDeviceOne = "http://api.thingspeak.com/update?api_key=4WF7131PQ373SFAC&field1=";   
  String requestDeviceTwo = "http://api.thingspeak.com/update?api_key=4WF7131PQ373SFAC&field2=";
  requestDeviceOne += String(tempDeviceOne);
  requestDeviceTwo += String(tempDeviceTwo);
  Serial.println(requestDeviceOne);
  Serial.println(requestDeviceTwo);
  HTTPClient httpDeviceOne;
  HTTPClient httpDeviceTwo;
  httpDeviceOne.begin(requestDeviceOne);
  httpDeviceTwo.begin(requestDeviceTwo);
  
  int httpCodeDeviceOne = httpDeviceOne.GET();
  int httpCodeDeviceTwo = httpDeviceTwo.GET();

  if(httpCodeDeviceOne > 0){
    Serial.println(httpCodeDeviceOne);
    if(httpCodeDeviceOne == HTTP_CODE_OK){
      Serial.println("OK");
    }
  }else{
    Serial.println("Fejl");
  }

  
  if(httpCodeDeviceTwo > 0){
    Serial.println(httpCodeDeviceTwo);
    if(httpCodeDeviceTwo == HTTP_CODE_OK){
      Serial.println("OK");
    }
  }else{
    Serial.println("Fejl");
  }
  httpDeviceOne.end();
  httpDeviceTwo.end();

  delay(10000);
}

 

