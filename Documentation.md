# Functions

## Base sketch
Please note that bridge.run() has to be called really fast, please do not use delay() inside your loop.
```arduino
#include <TSBridge.h>
TSBridge bridge;
void setup() {
  bridge.begin();
}
void loop(){
  bridge.run();
}
```
## Base sketch - custom serial port
Useful when using other serial ports or adapters. Always use 115200 baud rate.
```arduino
#include <TSBridge.h>
TSBridge bridge;
void setup() {
  Serial.begin(115200);
  bridge.begin(&Serial);
}
void loop(){
  bridge.run();
}
```
## Get and print current train speed
```arduino
#include <TSBridge.h>
TSBridge bridge;
float speed;

void setup() {
  Serial.begin();
}
void loop(){
  bridge.run();
  speed = bridge.kph;
}
```
## Control train speed, brakes and reverser
**Warning!** Due to the way the library has been built, all available controls will be sent to the game. Therefore it is necessary at least to initialize even those that are not used, otherwise they will have a value of 0. For example, pantograph needs to be set 1, otherwise train won't move.
```arduino
#include <TSBridge.h>
TSBridge bridge;
int reverserBW = 4;
int reverserFW = 5;
int io_throttle = A1;
int io_brake = A0;

void setup() {
  Serial.begin();
  pinMode(reverserFW, INPUT_PULLUP);
  pinMode(reverserBW, INPUT_PULLUP);
}
void loop(){
  bridge.run();
  // Throttle and brake
  int temp = analogRead(io_throttle);
  bridge.throttle = (float)map(temp, 0, 1024, 1000, 0);
  temp = analogRead(io_brake);
  bridge.brake = (float)map(temp, 0, 1024, 0, 1000);
  if(digitalRead(reverserFW) == LOW){
    bridge.reverser = 1.0;
  }
  if(digitalRead(reverserBW) == LOW){
    bridge.reverser = -1.0;
  }
  if((digitalRead(reverserFW) == HIGH)&&(digitalRead(reverserBW) == HIGH)){
    bridge.reverser = 0.0;
  }
}
```
## Available properties
Name|Return|Notes
:-------|:-------:|:-----------------------------------------------:|
kph|float|Train speed in KPH
ammeter|float|Train current consumption
vigilAlarm|float|Vigi alarm
AWS|float|AWS alarm
PZB40|float|PZB 40
PZB55|float|PZB 55
PZB70|float|PZB 70
PZB85|float|PZB 85
PZB500|float|PZB 500
PZB1000|float|PZB 1000
PZBWarn|float|PZB Warning
____________________________________________________________________________________
## Available commands
**Warning!** Due to the way the library has been built, all available controls will be sent to the game. Therefore it is necessary at least to initialize even those that are not used, otherwise they will have a value of 0. For example, pantograph needs to be set 1, otherwise train won't move.
Name|Value|Notes
:-------|:-------:|:-----------------------------------------------:|
throttle|float|Control the train throttle 0-1000
brake|float|Control the train brake 0-1000
reverser|float|Control the train reverser -1/0/1
horn|float|Activate or deactivate horn
wipers|float|Activate or deactivate wipers
sander|float|Activate or deactivate sander
pantograph|float|Activate or deactivate pantographs
startup|float|Activate or deactivate startup
lights|float|Activate or deactivate lights
vigilReset|float|Reset vigil alarms
AWSReset|float|Reset AWS alarms
CMD40|float|PZB cmd40
CMDFree|float|PZB cmdFree
CMDW|float|PZB Cmd_Wachsam
emergency|float|Activate or deactivate emergency brakes
doorRight|float|Open/close right doors (WIP!)
doorLeft|float|Open/close left doors (WIP!)
____________________________________________________________________________________