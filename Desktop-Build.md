The unit tests and a desktop version build with CMake. The desktop version shows the GUI in an SDL2 window, uses the mouse as the touch input, and records from the computer's default microphone with audio-tools' `MiniAudioStream`.

```sh
cmake -B build -S .
cmake --build build
./build/tests/test_dsp
./build/examples/desktop-simulator
```

- To build against local checkouts, pass `-DFETCHCONTENT_SOURCE_DIR_<NAME>=/path` for `TINYMATERIALDESIGN`, `TINYGPU`, `ARDUINO_EMULATOR` and `ARDUINO_AUDIO_TOOLS`.
- The single header `miniaudio.h` (0.11.22) is downloaded at configure time; pass `-DMINIAUDIO_DIR=/path` to use a local copy.
- With the environment variable `TTG_SCREENSHOTS=<dir>`, no audio device is opened: the desktop version measures a simulated watch, saves every page as a BMP file and exits.
