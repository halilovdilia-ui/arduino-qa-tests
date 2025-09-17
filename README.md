# Blink_TestCases.md

This repository contains my first QA-style tests for an Arduino project,  
starting with the classic **Blink** sketch and adding external LEDs.

---

## 🔹 Project Description
- Board: Arduino UNO compatible  
- Components: LEDs, 220Ω resistors, breadboard, jumper wires  
- Goal: Test LED blinking and wiring, and document results in QA style  
---

## 🔹 Test Cases

| Test Case ID | Description | Steps | Expected Result | Status |
|--------------|-------------|-------|-----------------|--------|
| TC-01 | Connect a single LED | Connect LED with a 220Ω resistor to pin 13 and GND | LED lights up solid red |      |
| TC-02 | Upload Blink sketch | Upload Blink code to pin 13 | LED and onboard LED blink every 1s |        |
| TC-03 | Change blink frequency | Modify delay to 500ms | LED blinks twice per second |      |
| TC-04 | Connect two LEDs | Connect another LED with resistor to pin 8 | Both LEDs blink according to logic |    |
| TC-05 | Reset button | Press Reset button on board | Blink restarts |    |
| TC-06 | Disconnect pin | Remove wire from pin 13/8 | LED turns off |    |
| TC-07 | Disconnect GND | Remove ground wire | LED turns off |    |
| TC-08 | Wrong wiring | Place LED legs in same row | LED does not light |    |
| TC-09 | No resistor (negative test) | Connect LED directly to pin 13 and GND | LED may burn out / shine too bright |    |
| TC-10 | Pin mismatch | Code uses pin 8, LED wired to 13 | LED does not respond |    |

---

## 🔹 Arduino Code (Blink Example)

```cpp
int led = 13;

void setup() {
  pinMode(led, OUTPUT);
}

void loop() {
  digitalWrite(led, HIGH);
  delay(1000);
  digitalWrite(led, LOW);
  delay(1000);
}
