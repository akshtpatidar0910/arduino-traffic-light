# arduino-traffic-light
# Arduino Traffic Light

A simple traffic light built in Tinkercad using an Arduino Uno R3,
3 LEDs and 3 resistors (220 Ω).

## Pin connections
| LED    | Arduino pin |
|--------|-------------|
| Red    | 13          |
| Yellow | 12          |
| Green  | 11          |

## How it works
A state machine using millis() cycles red → yellow → green → yellow → red
without blocking delays.

## Credits
Based on a pedestrian crossing traffic light from GitHub (add the original
repo link here), simplified to remove the button and buzzer.
