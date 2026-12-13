![esp32-tinyml-mecanum-car](docs/system_diagram.png)
 
<!-- PROJECT LOGO -->
<br />
<p align="center">
  <h3 align="center">esp32-tinyml-mecanum-car</h3>
  <p align="center">
    A mecanum robot car that reads road signs with machine learning running on an ESP32-S3.
    <br />
    <a href="#getting-started"><strong>Documentation</strong></a>
    ·
    <a href="https://github.com/MosesTheRedSea/esp32-tinyml-mecanum-car/issues">Report Bug</a>
    ·
    <a href="https://github.com/MosesTheRedSea/esp32-tinyml-mecanum-car/issues">Add New Feature</a>
  </p>
</p>
 
<!-- ABOUT THE PROJECT -->
## Introduction
 
A 4-wheel mecanum robot car that reads road signs with on-device machine learning. An ESP32-S3 camera runs a HOG + Random Forest model to recognize STOP, LEFT, RIGHT, STRAFE LEFT, STRAFE RIGHT and U-TURN signs. A handheld ESP32-C6 remote with a PIN keypad, joysticks, IMU tilt control and an LCD drives the car over ESP-NOW. ECE 4180 final project.
 
**Demo video:** [Watch on YouTube](https://www.youtube.com/watch?v=VIDEO_ID)
 
### How it works
- **Remote (ESP32-C6):** unlock with a PIN on the capacitive keypad, then drive with the joysticks (MANUAL), by tilting the remote (TILT), or switch to AUTO. The LCD shows live telemetry from the car.
- **Drive board (ESP32-S3):** mixes forward, strafe and rotate commands into 4 mecanum wheel speeds through 2 TB6612FNG drivers, reads front and back ultrasonic sensors, and runs a FreeRTOS state machine with a watchdog.
- **Camera board (Freenove ESP32-S3 WROOM CAM):** classifies each frame on-chip and sends `S,<SIGN>,<confidence>` to the drive board over UART. It also plays beeps and a horn through a speaker.
- **AUTO mode:** the car drives forward. The camera decides **which** sign is ahead, and the front ultrasonic decides **when** to act (35 cm). Anything that isn't a sign makes the car stop and honk.
 
<!-- GETTING STARTED -->
## Getting Started
 
### Project Structure
- [firmware/motor_controller_s3/](./firmware/motor_controller_s3) – Drive board: motors, mecanum mixing, ultrasonics, state machine, ESP-NOW receiver.
- [firmware/remote_controller_c6/](./firmware/remote_controller_c6) – Handheld remote: PIN keypad, joysticks, IMU tilt, LCD, ESP-NOW sender.
- [firmware/TinyML_Arduino/](./firmware/TinyML_Arduino) – Camera board: sign classifier, UART link to the car, speaker and volume knob.
- [ml/](./ml) – Image capture sketch and script, training script, and live camera test.
- [tools/](./tools) – Hardware test sketches (joystick test, motor test).
- [docs/](./docs) – System overview and wiring diagrams.
- [README.md](./README.md) – Main documentation and usage instructions.
 
> `protocol.h` (the shared ESP-NOW packet layout) must be in **both** the `motor_controller_s3` and `remote_controller_c6` folders, and the two copies must be identical.
 
### Hardware
| Board | Parts |
|---|---|
| Remote: ESP32-C6-DevKitC-1 | MPR121 capacitive keypad, ICM-20948 IMU, 2 analog joysticks, ST7789 240×240 SPI LCD, 5-way nav switch, power button |
| Car: ESP32-S3 | 2× TB6612FNG, 4× DC motors with mecanum wheels, 2× HC-SR04, turn and brake LEDs, 7.4 V 2S Li-ion battery, 5 V buck converter |
| Car: Freenove ESP32-S3 WROOM CAM | OV2640 camera, passive speaker, 10k potentiometer |
 
### Dependencies
 
**Arduino (firmware)**
- esp32 board package by Espressif (3.x) | ESP-NOW, FreeRTOS, LEDC PWM, Preferences/NVS, deep sleep, camera driver.
- Adafruit GFX Library | Graphics core for the LCD.
- Adafruit ST7735 and ST7789 Library | Driver for the 240×240 LCD.
- Adafruit MPR121 | Capacitive touch keypad.
 
**Python (machine learning)**
- everywhereml==0.2.36 | Trains the Random Forest and exports it to C++ for the ESP32.
- scikit-learn | Train/test split and model evaluation.
- numpy | HOG feature extraction and array math.
- pillow | Image loading and augmentation.
- pyserial | Receives camera frames over USB serial.
 
### Installation
 
Clone the repo
 ```sh
 git clone https://github.com/MosesTheRedSea/esp32-tinyml-mecanum-car.git
 ```
 
Set up a Python virtual environment for the ML tools
 ```sh
 python -m venv .venv
 source .venv/bin/activate
 pip install everywhereml==0.2.36 scikit-learn pillow numpy pyserial
 ```
 
Install the Arduino libraries
 ```
 Arduino IDE → Tools → Manage Libraries → install
 Adafruit GFX Library, Adafruit ST7735 and ST7789 Library, Adafruit MPR121
 ```
 
<!-- USAGE EXAMPLES -->
## Uploading the Firmware
 
| Sketch | Board | Tools settings |
|---|---|---|
| `motor_controller_s3` | ESP32S3 Dev Module | USB CDC On Boot: **Enabled** |
| `remote_controller_c6` | ESP32C6 Dev Module | USB CDC On Boot: **Enabled** |
| `TinyML_Arduino` | ESP32S3 Dev Module | PSRAM: **OPI PSRAM**, Flash Mode: QIO 80MHz, Flash Size: 8MB, Partition: **Huge APP**, USB CDC On Boot: **Disabled** (UART port) |
 
Power on the remote flat with your thumbs off the sticks, type the PIN (default `4180`), then use the nav switch: **LEFT/RIGHT** = mode, **UP/DOWN** = speed, **CENTER** = motors on/off.
 
## Training the Sign Model
 
Capture images for each sign (upload `ml/CaptureFrames` to the camera board first, and close the Serial Monitor)
  ```sh
  python ml/capture_images.py
  ```
 
Train the model and export `HogClassifier.h` to the camera sketch
  ```sh
  python ml/train_model.py
  ```
 
Test what the camera sees live (upload `ml/CameraTest`, open the Serial Monitor at 115200)
  ```
  SEES: LEFT          87%  #####################....
  *** STABLE: LEFT ***
  ```
 
### Serial Commands
 
`unpair` | Remote or car: forget the paired board. The next one heard gets paired.
 
`setpin 1234` | Remote: change the PIN (must be logged in).
 
`t` | Camera: send a TEST sign to the car to check the UART wiring.
 
`b` / `h` / `v` | Camera: test beep, test honk, read the volume knob.
 
## Acknowledgments
- Camera and ML pipeline based on the ECE 4180 SD9 lab (ESP32Cam and Simple CV) and [everywhereml](https://github.com/eloquentarduino/everywhereml).
- Mecanum drive equations from [Game Manual 0](https://gm0.org/en/latest/docs/software/tutorials/mecanum-drive.html).
- Developed with help from Claude (Anthropic) for real-time/FreeRTOS code, first drafts of parts of the firmware and scripts, debugging, and documentation.
 
