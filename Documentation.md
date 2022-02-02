# Functions

## Base project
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

## Setup
```arduino
CAN.begin(bitrate);
```
 * `bitrate` - bit rate in bits per seconds (bps) (`1000E3`, `500E3`, `250E3`, `200E3`, `125E3`, `100E3`, `80E3`, `50E3`, `40E3`, `20E3`, `10E3`, `5E3`)