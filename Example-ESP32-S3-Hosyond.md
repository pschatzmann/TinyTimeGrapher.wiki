[examples/esp32-s3-hosyond](https://github.com/pschatzmann/TinyTimeGrapher/blob/main/examples/esp32-s3-hosyond/esp32-s3-hosyond.ino) runs on the [ESP32-S3 2.8" Display (FBBA0125-002 / ESP32-S3 Hosyond Display)](https://github.com/pschatzmann/TinyGPU/wiki/Predefined-Boards#esp32-s3-28-display-fbba0125-002--esp32-s3-hosyond-display): an ILI9341 240x320 touch display and an ES8311 codec with a microphone.

Arduino IDE settings: board "ESP32S3 Dev Module", PSRAM "OPI PSRAM", Flash Size "16MB". It also needs [arduino-audio-driver](https://github.com/pschatzmann/arduino-audio-driver) and [TinyNTP](https://github.com/pschatzmann/TinyNTP).

## Measuring

Hold the microphone (next to the USB-C connector) against the movement or the case and select **Start** in the menu (top right). The KPIs appear after about 8 beats.

## How the sketch works

- The audio is copied from the codec to the engine (`StreamCopy` into a `TimeGrapherOutput`) in its own task on core 0. The GUI runs in `loop()`.
- The settings are stored in the flash with `Preferences`.
- Enter your WiFi in `kWifiSsid` and `kWifiPassword` to switch on the [clock correction with NTP](Accuracy-of-the-Rate).
- **Shut down** in the menu switches off the display and the codec and puts the ESP32 into deep sleep. Press the reset button to start again.
