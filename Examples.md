### Möbius: Button → Power → LED::Array 
http://www.youtube.com/watch?v=Y4l9nhQlWT0

```c++
#include <Mobius.h>

using namespace Mobius;

LED *led = new LED(10);
LED::Array *indicator = LED::Array::range(2, 9);

Power *power = new Power(500); // duration, ms
Button *btn = new Button(11);

void setup() {
    led->setEffect(new Effects::Blink(500));

    power->attach(indicator);
    btn->attach(power);

    power->bind(Power::PROGRESS, &handleEvent);
}

void handleEvent(int id) {
    switch (id) {
        case Power::VALUE:
            if (power->value == 1) {
                led->on();
            } else if (led->value) {
                led->off();
            }
            break;
    }
}

void loop() {
    Mobius::strip();
}
```