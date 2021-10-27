This Page should help debugging problems related to Assembly errors often encountered.

| behavior       | possible cause |
| -------------- | -------------- |
| LEDs are not updated from MCU when powered by Battery. When powered from USB, everything works. Attaching a wire to CI or DI helps| Pullup R2 or R3 not soldered correctly or wrong value|
|Programming mode cannot be entered (switch next to USB connector doesn't have any effect)| Short between C22 uand Via right next to the (upper) Pad|
