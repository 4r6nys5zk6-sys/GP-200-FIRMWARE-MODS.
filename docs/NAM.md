# Using NAM files

**Valeton GP-200 · Custom 0.8.5**

* Add up to **32 NAM A2 Lite models at 48 kHz** with the [firmware generator](../README.md#choose-your-nam-catalog) or the [Custom Editor](https://github.com/Goaltoday/GP200_Custom_Editor).
* In the effect family selector, choose **NAM** and select a model from your catalog.
* Each preset can have one NAM block, even if the block is bypassed.
* Check **DSP Load** with your preset active. Some effects use processing power even when switched off.

![NAM block selection](../assets/NAM.PNG)

**Avoid including the following effects in presets that use NAM:**

| Block | Effects |
|---|---|
| **DIST** | SnapTone, Empire OD, Revolt, Bass Hammer, Flagman Dist |
| **DLY** | Broken Delay, Ice Delay |
| **RVB** | Tube Spring, Amp Spring |

These effects can reduce the available DSP headroom even when bypassed.

#### Recommended Input/Output settings

Start with these levels and adjust them for your instrument.

| Parameter | Value |
|---|---:|
| **INPUT** | 36 |
| **OUTPUT** | 65 |
