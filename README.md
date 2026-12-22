# Wetterstation

An ESP8266 weather station that shows temperature, humidity,
brightness and the current time on a 128×64 OLED display (SSD1306),
with weather icons that react to the measured values
(snow, heat, rain, sun, clouds, moon).

## Hardware

- ESP8266
- DHT11 temperature & humidity sensor (data pin D5)
- Brightness sensor on the ADC pin
- SSD1306 OLED display via I2C (address 0x3c)
- Flash button (D3): hold to switch temperature to Fahrenheit

## Software

- Arduino sketch (`wetterstation.ino`), version 1.0 (2023)
- Libraries: DHT, Adafruit GFX, Adafruit SSD1306
- Sensor values refresh every 2 seconds
