http://youtu.be/X35wzMDuXWM

```c++
#include <Mobius.h>

using namespace Mobius;

LED::Array *ledBar = LED::Array::range(2, 11);
Button *btn = new Button(12);
Sensor::Ultrasonic *ultrasonic = new Sensor::Ultrasonic(23, 22);

void handleEvent(int id) {
  switch (id) {
    case Sensor::Ultrasonic::DISTANCE:
      if (!btn->pressed) {
        indicator->setValue(1 - min(ultrasonic->value/20, 1)); // >= 20cm all LEDs are off
      }
      break;
  }
}

void setup() {
  btn->attach(ledBar);
  ultrasonic->bind(Sensor::Ultrasonic::DISTANCE, &handleEvent);
}


void loop() {
  Mobius::stip();
}
```