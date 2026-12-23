# ESP32 Smart Agriculture Monitoring

An IoT prototype that monitors temperature, humidity and raw soil moisture readings and sends them to InfluxDB Cloud over Wi-Fi every five seconds.

## Hardware
- ESP32
- DHT11 (GPIO 4)
- Analog soil moisture sensor (GPIO 34)

## Setup
1. Install Arduino IDE and ESP32 board support.
2. Install the DHT sensor library (and its Adafruit Unified Sensor dependency) and InfluxDB Client for Arduino.
3. Copy `Smart-Agriculture-Monitoring/secrets.example.h` to `Smart-Agriculture-Monitoring/secrets.h` and fill in your own credentials locally. Never commit this file.
4. Open `Smart-Agriculture-Monitoring/Smart-Agriculture-Monitoring.ino`, select your ESP32 board and port, and upload.
5. Open the serial monitor at 115200 baud.

## Data
Measurement: `environment`; device tag: `esp32-garden`. Fields: `temperature`, `humidity`, `soil_raw`. Soil readings are raw ADC values, not calibrated percentages.

## Limitations
Hardware and cloud connectivity have not been retested after separating credentials. The sketch uses a blocking Wi-Fi connection loop and does not implement deep sleep.
