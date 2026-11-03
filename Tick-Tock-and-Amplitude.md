The balance swings back and forth. Each swing is one beat: the swing in one direction is the **tick**, the swing back the **tock** (at 21600 bph they are 167 ms apart). Within every beat, the escapement makes three sounds in about 10 ms:

```
 tick                                  tock
 |unlock|impulse|drop|  ... 167 ms ...  |unlock|impulse|drop|
```

- **Unlock:** the balance releases the escape wheel.
- **Impulse:** the escape wheel pushes the pallet fork, the fork pushes the balance.
- **Drop:** the next escape wheel tooth lands on the pallet. Usually the loudest sound.

Tick and tock use different pallet stones (entry and exit). If the two beats are not evenly spaced, this is the **beat error**; if they differ in loudness, the **tick/tock ratio** differs from 1. The Graph view shows tick and tock as two lines.

## Amplitude

The amplitude (swing of the balance in degrees) is calculated from the time `t` from unlock to drop: the faster the balance swings, the shorter `t`.

```
A = L / (2 · sin(π · t / T))      T = 7200 / bph
```

- **Both sounds must be resolved:** the detector has to find the unlock and the drop as two separate peaks. The unlock is much quieter than the drop and is often lost in the noise; then no amplitude is shown. One millisecond of `t` is about 25–30°, so a wrong peak gives large errors. A contact microphone pressed against the case helps.
- **Lift angle `L`:** the angle through which the balance is coupled to the pallet fork, a fixed value of the movement (typically 50–53°) that you enter in the Settings. The amplitude scales directly with it: 52° set for a 50° movement reads 4 % too high. Rate and beat error do not depend on it.
