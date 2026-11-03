The beats are timed by counting audio samples, so the rate is measured against the clock of the audio codec. An error of this clock of 1 ppm gives 0.0864 s/day. Crystals are typically within 10 to 50 ppm, and the actual sample rate can also differ from the nominal one because of the clock dividers. Without a correction, this means an error of several seconds per day.

`NTPClockSync` compares the audio time (`TimeGrapherEngine::audioTimeSec()`) with the time of an NTP server every 30 s. Answers with a round trip of more than 60 ms are ignored. A `ClockCalibrator` fits a line through the differences: its slope is the clock error. The uncertainty of the network time (a few ms) is averaged out over time, so precision grows with the duration:

| Duration | Typical uncertainty (5 ms network jitter) |
|---|---|
| 5 min | about 20 ppm (1.7 s/day) |
| 15 min | about 4 ppm (0.3 s/day) |
| 1 hour | below 1 ppm (0.06 s/day) |

The correction is applied once it is precise to 1 ppm. The example stores it in the flash, so it is also used without WiFi, and replaces it whenever a new measurement is more precise.

```c++
#include <WiFi.h>
#include <WiFiUdp.h>
#include "TinyNTP.h"
#include "TinyTimeGrapher.h"
#include "TinyTimeGrapher/NTPClockSync.h"

ClockCalibrator calibrator;
NTPClockSync<WiFiUDP> clockSync(engine, calibrator);

// in its own task: update() blocks until the server answers
void ntpLoop() {
  if (WiFi.status() == WL_CONNECTED) clockSync.update();
  delay(100);
}

// optional: show the state in the Settings
gui.setClockCalibrator(calibrator);
```

The correction is not applied in the demo mode. The calibration offset in the Settings is added on top: use it to compensate for a remaining difference against a reference watch.
