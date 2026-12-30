# FGSensors
Farmgate sensors library v1.0.1

## Supported sensors
* EC Isolated Digital Sensor
* PH Isolated Digital Sensor
* Temperature and Humidity Digital Sensor - SOON
* 
## Features EC and PH Sensors
* Temperature compensation
* 1, 2, 3 point calibration
* Anti interference designs

## EC & PH
```
       Option data bits offset 41 default is 0b11111111
       11 | 11 | 11 | 1 | 1
       1  |  2 |  3 | 4 | 5
       toggle bits for options
       1: 2 bit option for calibration type
       2: 2 bit option for software filter level
       3: 2 bit option for software averaging
       4: 1 bit option for enable disable temperature compensation
       5: 1 bit reserved keep it 1

       1: calibration type
         00 - 1 point calibration without calibration factor
         01 - 1 point calibration uses cal_pt0 as calibration factor
         10 - 2 point calibration
         11 - 3 point calibration - default
       2: filter change treshold
         00 - 0 - disabled
         01 - 5
         10 - 10
         11 - 20 - default
       3: number of average samples
         00 - 0 - disabled
         01 - 25
         10 - 50
         11 - 100 - default
       4: temperature compensation
         1 - enable - default
         0 - disable
```
## Full example 
```c++
#include <Arduino.h>
#include <Wire.h>
#include <FGSensors.h>

FGSensors temp_sensor(0x010);
FGSensors ec_sensor(0x09);
FGSensors ph_sensor(0x08);

float temp_value = 0.0;
float ec_value = 0.0;
float ph_value = 0.0;
float temp_raw = 0.0;
float ec_raw = 0.0;
float ph_raw = 0.0;
uint8_t state = 0;

void setup() {
  Serial.begin(115200);
  temp_sensor.begin();
  ec_sensor.begin();
  ph_sensor.begin();
  temp_sensor.fgScan();
}


void loop() {

  if (Serial.available() > 0) {
    char c = Serial.read();
    if (c == 'r') {
      ESP.restart();
    }
  }
  
  if (temp_sensor.fgUpdate(250, 100)) {
    temp_value = temp_sensor.fgReadValue(SENS_VALUE_START);
    temp_raw = temp_sensor.fgReadValue(RAW_VALUE_START);

    state++;
  }
  if (ec_sensor.fgUpdate(250, 50)) {
    ec_sensor.fgSetCalibration(CAL_TEMP_START, temp_value);
    ec_value = ec_sensor.fgReadValue(SENS_VALUE_START);
    ec_raw = ec_sensor.fgReadValue(RAW_VALUE_START);

    state++;
  }
  if (ph_sensor.fgUpdate(250, 0)) {
    ph_sensor.fgSetCalibration(CAL_TEMP_START, temp_value);
    ph_value = ph_sensor.fgReadValue(SENS_VALUE_START);
    ph_raw = ph_sensor.fgReadValue(RAW_VALUE_START);

    state++;
  }
  if (state >= 3) {
    state = 0;
    Serial.print("ec:");
    Serial.print(ec_value);
    Serial.print(", raw:");
    Serial.print(ec_raw);
    Serial.print(", temp:");
    Serial.print(temp_value);
    Serial.print(", raw:");
    Serial.print(temp_raw);
    Serial.print(", ph:");
    Serial.print(ph_value);
    Serial.print(", raw:");
    Serial.println(ph_raw);

    if (isnan(ec_raw) || isnan(temp_raw) || isnan(ph_raw) ) {
      Serial.println("Failed to read from FG sensors!");
      return;
    }
  }
}
```

