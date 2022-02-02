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