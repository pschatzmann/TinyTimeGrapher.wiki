Include `TinyTimeGrapher.h`. All classes are in the namespace `tinytimegrapher`, which is imported automatically on Arduino.

```c++
#include "TinyTimeGrapher.h"

TimeGrapherEngine engine;
TimeGrapherApp<RGB565> gui(board, engine);   // board: any TinyGPU LCDBoard

void setup() {
  engine.begin(48000);       // sample rate of the audio
  gui.begin();
}

void loop() {
  // audio (e.g. from a separate task): interleaved 16 bit PCM
  engine.write(pcm, frames, channels);
  gui.update();
}
```

## Classes

The building blocks can also be used on their own, e.g. only the engine with any audio source and no display.

| Class | Purpose |
|---|---|
| `TimeGrapherEngine` | Thread-safe measurement engine: feed it samples (`int16_t` PCM or `float`), read the ticks, KPIs, volume trace and KPI history. |
| `TimeGrapherOutput` | arduino-audio-tools `AudioOutput` that feeds the engine, e.g. `StreamCopy copier(grapherOut, mic);` |
| `TickDetector` | Band-pass (audio-tools `HighPassFilterDF1` / `LowPassFilterDF1`), rectifier, adaptive threshold, automatic gain control and lock-to-drop measurement. |
| `KpiCalculator` | Rate, beat error, jitter, tick/tock ratio and amplitude from the ticks of the analysis window. |
| `ClockCalibrator` | Measures the error of the audio clock in ppm (see [Accuracy of the rate](Accuracy-of-the-Rate)). |
| `NTPClockSync<UDP>` | Feeds a `ClockCalibrator` with the time of an NTP server and applies the result to the engine. Not part of `TinyTimeGrapher.h`. |
| `WatchSimulator` | Generates the sound of a watch with a given beat rate, rate error, beat error and lock-to-drop time. Used by the demo mode. |
| `TimeGrapherApp` | The complete TinyMaterialDesign GUI. `onSettingsChanged` reports changed settings (e.g. to store them), `onShutdown` implements **Shut down** in the menu. |

## Configuration

The signal processing uses `float` by default, because the ESP32-S3 has no double-precision FPU. Define `TTG_DSP_DOUBLE` to use `double`. Buffer sizes can be changed in [TinyTimeGrapherConfig.h](https://github.com/pschatzmann/TinyTimeGrapher/blob/main/src/TinyTimeGrapher/TinyTimeGrapherConfig.h).
