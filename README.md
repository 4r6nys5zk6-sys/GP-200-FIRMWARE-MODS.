# GP-200 · Custom 0.8.5

**[Download the Custom 0.8.5 generator](GP200_Custom_0.8.5.html)** · [What’s new](#version-085) · [Installation guide](#1-prepare-the-files)

> **Before installing on your Valeton GP-200**
>
> * Custom 0.8.5 is the latest stable release of this unofficial firmware. Some configurations remain untested.
> * Keep a copy of the stock firmware. You can [return to stock](#return-to-stock-firmware).
> * **GP-200JR and GP-200LT are not supported.**
>
> **Use at your own risk.** Back up your presets, NAM models and FX Lab effects before updating.

## Acknowledgements

Special thanks to [Thomas (tntexplosivesltd)](https://github.com/tntexplosivesltd) for his discoveries and help throughout the project, to [Jonas Pimentel](https://github.com/jonaspimenteldev) for the [GP-200 emulator](https://github.com/jonaspimenteldev/valeton-gp-200-rom-emulator) used for the illustrations, and to everyone who reported bugs or suggested features.

## Features

<table>
<tr>
<td width="25%" align="center" valign="bottom"><a href="docs/dual-chain.md"><strong>Dual Chain</strong><br><img src="assets/feature-dual-chain.png" alt="Separate pan controls for paths A and B"></a></td>
<td width="25%" align="center" valign="bottom"><a href="#choose-classic-or-modern"><strong>Modern</strong><br><img src="assets/feature-modern.png" alt="Preset names and tap tempo in Modern"></a></td>
<td width="25%" align="center" valign="bottom"><a href="docs/scenes.md#2-play-view-and-scene-names"><strong>Play View</strong><br><img src="assets/feature-play-view.png" alt="Eight named Scenes with H Swell selected"></a></td>
<td width="25%" align="center" valign="bottom"><a href="docs/drum-grid.md"><strong>Drum Grid</strong><br><img src="assets/feature-drum-grid.png" alt="Editing the snare pattern in Drum Grid"></a></td>
</tr>
</table>

* **[FX Lab](docs/fxlab.md)** lets you build and install your own effects.
* **[Native NAM support](docs/NAM.md)** lets you load up to 32 compatible 48 kHz NAM A2 Lite models.
* **[Universal Blocks](docs/effect-blocks.md)** expand the available effect combinations and routing options.
* **[Dual Chain](docs/dual-chain.md)** runs two parallel signal paths with independent panning and can be used alongside the FX Loop.
* **[Scenes](docs/scenes.md)** store eight sounds plus BASE in each preset. Combine Scenes with Patch, Stomp and User actions in one footswitch layout.
* **Faster preset changes** reduce gaps in the audio.
* **Trails** let delays and reverbs ring out across compatible Scene and preset changes.
* **DSP Load** shows processor usage as a percentage.
* **[Play View](docs/scenes.md#2-play-view-and-scene-names)** shows eight footswitch assignments and the active Scene. Choose separate [ON and OFF colors](docs/led-colors.md) for each switch.
* Use **GLOBAL → Display** on the pedal to switch between **Footswitch**, **Patch**, **Signal Chain** and **Play View**. All four views work in [both styles](#choose-classic-or-modern).

## PC editor

* [Custom Editor for Windows](https://github.com/Goaltoday/GP200_Custom_Editor) · [Available downloads](https://github.com/Goaltoday/GP200_Custom_Editor/releases)
* [Download USB/MIDI protocol 1.5.3 for Custom 0.8.5](GP-200%20Custom%20Firmware%20USBMIDI%20Protocol/GP200_Custom_0.8.5_Public_Protocol.zip) to connect your own editor.

## Tutorial

<details>
<summary><strong>What's New</strong></summary>

## Version 0.8.5

Choose **[Classic or Modern](#choose-classic-or-modern)** when generating your BIN. Both styles have the same features. Here’s the same preset in **Footswitch** view.

| Classic | Modern |
| :---: | :---: |
| ![Classic Footswitch view with a blue Jazz Clean header and outlined switches](assets/footswitch-classic.png) | ![Modern Footswitch view with a dark Jazz Clean header and filled switches](assets/footswitch-modern.png) |

<table>
<tr>
<td width="32%"><a href="docs/scenes.md#2-play-view-and-scene-names"><img src="docs/images/scenes/play-view.png" width="248" alt="Play View with Scene E, Lead, active"></a></td>
<td><strong><a href="docs/scenes.md#2-play-view-and-scene-names">Play View</a></strong><br>See all eight footswitch assignments and the active Scene at a glance. Choose from 31 names or use the Scene letter.</td>
</tr>
</table>

- **Footswitch** shows preset and Scene names, CTRL assignments and tap tempo. Built-in preset names replace the TNT patch names option.
- **[Edit and save Scenes](docs/scenes.md#save-a-scene-on-custom-085)** directly on the pedal.
- **[Footswitch colors](docs/led-colors.md)** let you choose independent ON and OFF colors for each switch.
- **[CTRL LEDs](docs/scenes.md#6-use-ctrl-with-scenes)** follow Scene changes.
- **[FX Lab Open SDK 1.2](docs/fxlab.md)** includes 13 example projects and seven ready-to-load effects. Each new package includes an estimate of peak DSP use for one active instance.

### Version 0.8.4

- **FX Lab integration**. Develop and install your own custom effects.
- **Updated Scenes mode** supports eight Scenes plus BASE, [MIDI control](docs/scenes.md#8-recall-scenes-via-midi) and a [custom footswitch layout](docs/scenes.md#7-universal-scenes-mode) combining Patch, Stomp and User actions.
- **Drop Tune** effect from the openrig TONEX mod.
- NAM hardware knob controls.
- Real-time color-coded DSP meter and DSP overload protection inspired by GPFORGE mod. Limits at 95% DSP usage.
- Improved stereo delays, bypass and trails
- Memory optimizations and bug fixes

### Version 0.8.2

* **Public USB/MIDI protocol specification** for developers building editors and integrations.
* **Optimized NAM engine with lower DSP usage and EQ controls.**

![image](assets/NAM.PNG)

* **True Stereo for all five Chorus models.** Switch Stereo In on for true stereo or leave it off for the original behavior.

![image](assets/MOD.png)

* **True Stereo Parametric EQ** uses the same algorithm as the Global EQ.

![image](assets/EQ.png)

* **Adjustable footswitch Hold Time.** Choose 0.5, 1 or 1.5 seconds (the default) in **GLOBAL → Footswitch**.

![image](assets/hold.png)

* Smoother preset and scene switching. *Thanks Theo Mendes!!*
* General bug fixes and stability improvements.

### Version 0.8.1

* **Improved looper.**
    * Sync the recording start or stop to the bar or beat.
    * Better workflow for the Undo/Redo function.
    * **Sync Auto** calculates the tempo of a recorded loop.
* **[Drum Grid](docs/drum-grid.md)** lets you edit drum patterns.

  ![Drum pattern editor](assets/grid%20editor.jfif)

* Minor bug fixes. Fixed Scene switching after moving the CHAIN split and improved Delay selection based on available memory.

### Version 0.8

* **Independent panning for Dual Chain.** Press **GLOBAL** in the Chain menu to reach its second page and set the pan for each path. To preserve stereo separation, use a true stereo block after the two paths rejoin.

  <img width="551" height="319" alt="Independent pan controls on the second page of the Chain menu" src="assets/dual-chain-pan.png" />

* **Dual Chain and FX Loop together.** Open the **FX Loop** menu and select the option after **Chain** to use both in the same preset.

  <img width="542" height="304" alt="Dual Chain and FX Loop option in the FX Loop menu" src="assets/dual-chain-fx-loop.png" />

* **Copy your NAM catalog over USB.** The configurator can read the models already stored on your GP-200 and include them in the generated firmware BIN.

  <img width="961" height="135" alt="USB option for copying NAM models from the GP-200" src="assets/copy-nam-catalog.png" />

### Version 0.7.5

* Corrected global tap tempo BUG.
* Option to select footswitch colors.

### Version 0.7.4

* Corrected EXP behavior. Bug https://github.com/Goaltoday/GP-200-FIRMWARE-MODS/issues/15 and toggle ON/OFF effects on EXP pedal.
* Corrected NO CAB OFF and CHAIN MOD. Bug https://github.com/Goaltoday/GP-200-FIRMWARE-MODS/issues/16

### Version 0.7.3

* Stock Module Buttons behaviour. Press to enter the Edit Settings menu of module,hold for module on/off. Short press will cycle through all the blocks with that type.

### Version 0.7.2

* QoL. Now pressing the effects block buttons go to the configuration menu of the block in that order (not the type of block)

### Version 0.7.1

* Corrected bug on the scene MOD.

### Version 0.7

* Reduced gap between preset on universal block mod.
* Reduced noise "POP" when changing between NAM files.

### Version 0.6.3

* Corrected bug on the EXP pedal. Scene changes now preserve the live values of parameters controlled by an active expression pedal.

### Version 0.6.2

* Corrected bug on stomp mode

### Version 0.6.1

* Corrected bug to activate drums.

### Version 0.6

* Load up to **32 NAM A2 models** using the HTML loader.
* **NAM BLOCK** added.
* **Choose which effect family to use in each block**, allowing more flexible effect assignments.
* Simplified HTML firmware patcher.
* Updated **Trails in Patch Mode**:
    * The block order must remain unchanged.
    * You can change the effect family assigned to each block.
    * The Delay and Reverb blocks whose trails you want to preserve must retain the same settings.

### Version 0.5

* Added a **DSP Load (%) indicator**, displayed at the top center of the screen when selecting an effect.
* Improved Trails in Patch Mode (superseded in 0.6):
    * Effect order and assignments can be changed, except for the Delay and Reverb blocks whose trails must be preserved.
    * Their parameter values must remain unchanged.
    * Their ON/OFF states can differ between presets.
* Improved Scenes Mode:
    * The original preset acts as the base state.
    * Four additional Scenes (A–D) can be activated or deactivated.
    * This effectively provides five sound states per preset.

### Version 0.4

* Added **native NAM A2 Lite support**. Please read the instructions carefully.
* Added Trails in Patch Mode.

### Version 0.3

* Scenes Mode no longer automatically returns to Stomp Mode.
* Flexible footswitch assignments for Scenes A–D and Capture.
* Expanded effect combinations, including COMP and OCTA (superseded in 0.6).

</details>

<details>
<summary><strong>Video guides</strong></summary>

**Custom 0.8.5**

<details>
<summary>Set up eight Scenes · 1:07</summary>

https://github.com/user-attachments/assets/e443f3de-51d3-427b-929f-b88121dc57b1

[Open guide](docs/scenes.md#1-set-up-eight-scenes) · [Download MP4](docs/assets/GP200-085-01-Eight-Scenes-EN.mp4?raw=true)

</details>

<details>
<summary>Play View and Scene names · 0:54</summary>

https://github.com/user-attachments/assets/e85a72a2-72de-4269-afb1-fb2508c50326

[Open guide](docs/scenes.md#2-play-view-and-scene-names) · [Download MP4](docs/assets/GP200-085-02-Play-View-Scene-Names-EN.mp4?raw=true)

</details>

<details>
<summary>Edit and save a Scene · 1:04</summary>

https://github.com/user-attachments/assets/576f96c0-d9cc-4a2c-a1bc-538ca0f5f2db

[Open guide](docs/scenes.md#save-a-scene-on-custom-085) · [Download MP4](docs/assets/GP200-085-03-Edit-Save-Scene-EN.mp4?raw=true)

</details>

<details>
<summary>ON and OFF colors · 1:04</summary>

https://github.com/user-attachments/assets/f886c11b-d54b-4419-be0f-f4d71fca4b97

[Open guide](docs/led-colors.md#set-on-and-off-colors-on-custom-085) · [Download MP4](docs/assets/GP200-085-04-LED-Colors-EN.mp4?raw=true)

</details>

<details>
<summary>CTRL and Scenes · 1:05</summary>

https://github.com/user-attachments/assets/04782df2-9548-40fd-83f0-793568582bac

[Open guide](docs/scenes.md#6-use-ctrl-with-scenes) · [Download MP4](docs/assets/GP200-085-05-CTRL-and-Scenes-EN.mp4?raw=true)

</details>

**Routing, drums and looper**

<details>
<summary>Universal Blocks · 0:35</summary>

https://github.com/user-attachments/assets/5325ce1e-f967-4a67-a132-27fcc1ac0032

[Open guide](docs/effect-blocks.md) · [Download MP4](docs/assets/GP200-Effect-Blocks-EN.mp4?raw=true)

</details>

<details>
<summary>Dual Chain · 2:05</summary>

https://github.com/user-attachments/assets/af31792b-0b73-4f4e-9256-fcef358a45a3

[Open guide](docs/dual-chain.md) · [Download MP4](docs/assets/GP200-Parallel-Chain-EN.mp4?raw=true)

</details>

<details>
<summary>Drum Grid · 2:51</summary>

https://github.com/user-attachments/assets/a5fb87cd-5086-4092-88f0-d9f651033577

[Open guide](docs/drum-grid.md) · [Download MP4](docs/assets/GP200-Drum-Grid-EN.mp4?raw=true)

</details>

<details>
<summary>Looper Sync On · 3:29</summary>

https://github.com/user-attachments/assets/b5cde7b2-6f2b-4479-b698-ad1e435185ce

[Open guide](docs/sync-on.md) · [Download MP4](docs/assets/GP200-Looper-Sync-EN-Reading.mp4?raw=true)

</details>

<details>
<summary>Looper Sync Auto · 2:51</summary>

https://github.com/user-attachments/assets/a0adc19c-03bb-4bfa-b8b8-bc9a90f9c402

[Open guide](docs/sync-auto.md) · [Download MP4](docs/assets/GP200-Looper-Sync-Auto-EN.mp4?raw=true)

</details>

**Earlier releases**

<details>
<summary>Capture Scenes (0.8.4) · 1:54</summary>

https://github.com/user-attachments/assets/68e89d5d-3a6b-4e8e-8c40-50a968e367ce

[Open guide](docs/scenes.md) · [Download MP4](docs/assets/GP200-Scenes-EN.mp4?raw=true)

</details>

<details>
<summary>Single-color LEDs (earlier releases) · 0:53</summary>

https://github.com/user-attachments/assets/5c31c38d-ff78-44fb-aaa9-0368f7e07036

[Open guide](docs/led-colors.md) · [Download MP4](docs/assets/GP200-LED-Colors-EN.mp4?raw=true)

</details>

</details>

<details>
<summary><strong>How to Install</strong></summary>

## 1\. Prepare the files

1. Back up your presets and keep the original NAM and FX Lab files. Updating firmware can replace installed models and effects.
2. Open [`GP200_Custom_0.8.5.html`](GP200_Custom_0.8.5.html) on GitHub and click **Download raw file**. Save the HTML file to your computer.
3. Choose **one** compatible GP-200 firmware file as your starting point.
    * **Stock:** Download firmware **1.8.0** or **1.8.2** from the [Valeton download page](https://www.valeton.net/download/). If it comes in a ZIP file, extract the `.bin` first.
    * **TNT:** Use a recognized BIN generated by [Thomas’s TNT Patcher 1.0](https://github.com/tntexplosivesltd/gp200-patcher).
    * **Custom:** Use a compatible BIN from a previous Custom Firmware release to recover the NAM catalog stored in that file.

## 2\. Generate the custom BIN

### Load the firmware

Open `GP200_Custom_0.8.5.html` in a desktop browser. Click **Choose firmware BIN** and select the `.bin` from step 1. Wait for the generator to confirm the source firmware or reopen your Custom BIN. If the check fails, verify the model and firmware version before continuing.

![Custom 0.8.5 with a verified stock GP-200 1.8.2 BIN](assets/install-load.png)

### Choose your NAM catalog

**Keeping the models currently on your GP-200?** Skip the manual steps below and use the USB copy button in the next section. Keep the pedal in **normal mode** until the download finishes.

**Building or editing a catalog?** You can include up to 32 compatible **48 kHz NAM A2 Lite** models. If you don't use NAM, you can leave the catalog empty.

1. Select a slot under **Position** or click a numbered slot in the list.
2. Click **Choose NAM file** and select a `.nam` file. It loads directly into the selected slot. Check the name and model count on the right.
3. To change the display name, edit **Name on the GP200** and click **Rename**. Use **Clear** to empty the selected slot. The other slots keep their numbers.
4. Repeat for each model. Keep existing models in the same slots if your presets already use them.

![Optional NAM catalog with NAM 01 selected, the file picker, Rename and Clear controls, and the empty slot list](assets/install-catalog.png)

### Choose Classic or Modern

In **3. Generate your BIN**, use **Firmware appearance** to choose a style.

* **Classic** keeps the blue preset header and outlined footswitches.
* **Modern** uses a dark header, solid colors and gray icons for bypassed effects.

![Firmware appearance set to Modern, with both download options](assets/install-generate.png)

To switch styles later, reopen your saved BIN in the generator, choose the other style and install the new BIN. If you have changed the NAM catalog on your pedal, use the USB copy option below to keep those changes.

### Download the BIN

| What you want to keep | Which button to use |
| --------------------- | ------------------- |
| The models currently on your pedal | **Copy NAM from GP-200 & download BIN** — Connect the GP-200 by USB in normal mode. Use Chrome or Edge, allow MIDI / SysEx access and wait for all 32 slots to be verified. The pedal's catalog replaces the one shown above. |
| The catalog shown in the configurator, including an empty catalog | **Download Custom 0.8.5 BIN** — No USB connection is needed. The BIN includes exactly the slots shown in the configurator. |

> **Before installing:** If the USB copy fails, stop and retry. The standard download button does not read the pedal. Installing a BIN with an empty catalog will replace the NAM models on your GP-200.

The filename includes the style you chose. A name ending in `_NAM_4.bin` means the file contains four models. Reopen it with **Choose firmware BIN** to check model names and slot numbers before installing. **Download manifest** saves an optional JSON file listing your models, slots and selected style.

## 3\. Install the BIN on the GP\-200

Use the **official Valeton updater** for the firmware. The public generator only reads NAM slots over USB. Use **Load FX Lab** in the Custom Editor or the separate FX Lab loader to install individual effects.

***OPTION 1***

1. Connect the GP-200 to your computer via USB and disconnect the pedal's power supply.
2. Hold the **two upper middle footswitches** and the **PARA** knob. Reconnect the power supply while holding all three controls to enter firmware update mode.
3. Open the official GP-200 update software. When it detects the pedal, select the **generated** Custom 0.8.5 `.bin` file and start the update.
4. Keep USB and power connected until the update finishes. When the pedal restarts, check your presets and NAM slots.

***OPTION 2*** [Video example](https://www.youtube.com/watch?v=BXEqpVEbuQk)

1. Leave the GP-200 powered on in normal mode and connect it to your computer via USB.
2. **Select a stock preset without custom routing, Scenes or universal blocks.**
3. Open the firmware update option in the official Valeton software and select the **generated** Custom 0.8.5 `.bin` file and start the update.
4. Keep USB and power connected until the update finishes. When the pedal restarts, check your presets and NAM slots.

### Return to stock firmware

Repeat the installation procedure using the **official Valeton GP-200 stock BIN**. After the pedal restarts, restore your backed-up presets as needed. If the pedal stays on **Firmware Update/Restore** after an interrupted update, reconnect it with stable power and USB and run the update again. [Valeton GP-200 FAQ](https://www.valeton.net/gp-200-faq/)

</details>

<details>
<summary><strong>How to use the new functions</strong></summary>

Follow the examples on your GP-200. The screenshots show which buttons to press and which knobs to turn.

### FX Lab — Create and install your own effects

* [FX Lab Open SDK ZIP](FXLab-Open-SDK/FXLab-Open-SDK.zip) · [Illustrated quick start](FXLab-Open-SDK/FXLab-Open-SDK-Quick-Start-GP200.pdf). Create effects in C, check their resource requirements and estimate DSP use.
* **Browser loader** — Close the editor, open `loader/FXLab-USB.html` from the extracted SDK, connect the GP-200 and check its catalog before choosing a destination.
* **Install with the [Custom Editor](https://github.com/Goaltoday/GP200_Custom_Editor)** — Connect your GP-200 via USB in normal mode, click **Load FX Lab**, then **Browse…** to select a `.fxlab` file. Choose a destination, click **Install effect** and wait for verification.
* **Use your new effect** — Once installed, the effect is available in the selected position, just like a native effect, and remains installed after restarting the GP-200.
* **Getting started** — The SDK includes a Windows installer, 13 example projects and seven compiled effects. Keep the original packages. A replacement affects every preset that uses its position.
* [Step-by-step FX Lab guide](docs/fxlab.md) — Choose a destination, install an effect and try it on your GP-200.

**Note:** Only use effects from trusted sources and back up your presets before replacing any effect.

### NAM A2 Lite

* Load NAM A2 files when generating the custom firmware or use the [Custom editor](https://github.com/Goaltoday/GP200_Custom_Editor)
* [NAM A2 Lite](docs/NAM.md) — Choose NAM in the family selector, then select a model you have loaded.

### Presets and signal routing

* [Universal Blocks](docs/effect-blocks.md) — It is possible to use any block to load a family of effects.
* [Dual Chain](docs/dual-chain.md) — Two signal paths, **A and B**, with controls for blending, pan, sample alignment, and polarity.

  <img src="docs/images/dual-chain/06.png" width="480" alt="Parallel paths with NAM and EQ on A and AMP and CAB on B">

### Scenes and footswitches

* [Scenes](docs/scenes.md) — Set up A–H and BASE. Edit a Scene with **PARA** and confirm **SAVE** on the pedal. You can leave all eight Hold actions free.
* [Footswitch LED colors](docs/led-colors.md) — Choose separate ON and OFF colors for each switch, preview changes and restore defaults.

[![Play View showing Scene E Lead active and Scene A Clean on FS5](docs/images/scenes/play-view.png)](docs/scenes.md#2-play-view-and-scene-names)

The controls work the same way in Classic and Modern. Colors and labels may look different in older videos.

| Custom 0.8.5 video guides in English | MP4 |
| --- | --- |
| [Set up eight Scenes](docs/scenes.md#1-set-up-eight-scenes) | [Download · 1:07](docs/assets/GP200-085-01-Eight-Scenes-EN.mp4?raw=true) |
| [Play View and Scene names](docs/scenes.md#2-play-view-and-scene-names) | [Download · 0:54](docs/assets/GP200-085-02-Play-View-Scene-Names-EN.mp4?raw=true) |
| [Edit and save a Scene without changing BASE](docs/scenes.md#save-a-scene-on-custom-085) | [Download · 1:04](docs/assets/GP200-085-03-Edit-Save-Scene-EN.mp4?raw=true) |
| [Choose ON and OFF colors](docs/led-colors.md#set-on-and-off-colors-on-custom-085) | [Download · 1:04](docs/assets/GP200-085-04-LED-Colors-EN.mp4?raw=true) |
| [Use CTRL with Scenes](docs/scenes.md#6-use-ctrl-with-scenes) | [Download · 1:05](docs/assets/GP200-085-05-CTRL-and-Scenes-EN.mp4?raw=true) |

### Looper sync modes

![](assets/syncmodes.PNG)

* [Looper Sync On and Undo/Redo](docs/sync-on.md) — Record to the preset tempo, choose Bar or Beat timing, and use Undo and Redo on overdubs.
* [Looper Sync Auto](docs/sync-auto.md) — Record a phrase at your own pace, correct the bar count and sync the drums to the loop.


### New Undo / Redo — Footswitch A

* **Tap A while overdubbing:** Discards the entire current overdub, even if it spans multiple loop cycles, and automatically restarts recording at the beginning of the next cycle.
* **Tap A during playback:** Removes the last recorded overdub.
* **Hold A:** Restores the last discarded overdub (Redo).
* **Hold A while waiting to retry:** Restores the discarded overdub and cancels the automatic retry.

The original loop remains intact, and drum synchronization is preserved.
**Limitation:** One level of Undo/Redo. Recording a new overdub replaces the previous undo history.

### Drums

* [Drum Grid Editor](docs/drum-grid.md) — Add or remove hits, adjust velocity, change the pattern length and save the drum bank.

  <img src="docs/images/drum-grid/08.png" width="480" alt="Drum Grid playing the snare hit on step 7 of Classic Rock 1">

</details>

<details>
<summary><strong>Third party how-to videos</strong></summary>

* [Billy Tone Match](https://www.youtube.com/watch?v=EizMDRibHA4)
* [Alex Machado](https://www.youtube.com/watch?v=DIJpO5mAZ0A)

</details>

<details>
<summary><strong>Developing custom editors</strong></summary>

[Download USB/MIDI protocol 1.5.3 for Custom 0.8.5](GP-200%20Custom%20Firmware%20USBMIDI%20Protocol/GP200_Custom_0.8.5_Public_Protocol.zip)

Use the public protocol to connect a desktop, web or mobile editor to your GP-200.

The package covers these features.

* USB/MIDI SysEx communication and message encoding.
* Preset management, effects, parameters and routing.
* Scene recall, names, Play View, footswitch colors, CHAIN, branch panning and FX Loop.
* FX Lab catalog discovery, module installation and verification.
* NAM, IR and SnapTone management.
* Drum patterns, global settings and MIDI controls.
* Machine-readable catalogs, message examples and reference implementations in Python and JavaScript.

Protocol 1.5.3 updates the Scene name catalog and documents how SAVE on the pedal differs from USB STORE. The 32 numeric IDs and message formats are unchanged. See chapters 4, 11 and 12 for saving Scenes, Play View, names and footswitch colors.

</details>
