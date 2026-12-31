# GP-200 · Custom 0.8.5

![GP-200 Custom Firmware 0.8.5 in Modern view. The preset splits into NAM and Parametric EQ on path A and AMP and CAB on path B, then rejoins for chorus, delay and reverb.](assets/banner-modern-085.png)

**[Download the Custom 0.8.5 installer](GP200_Custom_0.8.5.html)** · [What’s new](#version-085) · [Installation guide](#1-prepare-the-files)

> **Before installing on your Valeton GP-200**
>
> * Custom 0.8.5 is the latest stable release of this unofficial firmware. Some configurations remain untested.
> * Keep a copy of the stock firmware. You can [return to stock](#return-to-stock-firmware).
> * **GP-200JR and GP-200LT are not supported.**
>
> **Use at your own risk.** Back up your presets and drum patterns. Keep the original NAM models and FX Lab effect files.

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

* **[Direct USB installation](#1-prepare-the-files)** updates the GP-200 from Chrome or Edge. You can also download a BIN for the Valeton updater.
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

Choose **[Classic or Modern](#choose-classic-or-modern)** in the installer. Both styles have the same features. Here’s the same preset in **Footswitch** view.

| Classic | Modern |
| :---: | :---: |
| ![Classic Footswitch view with a blue Jazz Clean header and outlined switches](assets/footswitch-classic.png) | ![Modern Footswitch view with a dark Jazz Clean header and filled switches](assets/footswitch-modern.png) |

<table>
<tr>
<td width="32%"><a href="docs/scenes.md#2-play-view-and-scene-names"><img src="docs/images/scenes/play-view.png" width="248" alt="Play View with Scene E, Lead, active"></a></td>
<td><strong><a href="docs/scenes.md#2-play-view-and-scene-names">Play View</a></strong><br>See all eight footswitch assignments and the active Scene at a glance. Choose from 31 names or use the Scene letter.</td>
</tr>
</table>

- **[Update over USB](#4-update-over-usb)** directly from the installer. On compatible firmware, you can keep your installed NAM models and FX Lab effects.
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
<summary><strong>How to Install</strong></summary>

## 1\. Prepare the files

<!-- INSTALL_VIDEO | Replace this entire line with the GitHub attachment URL for Install GP-200 Custom 0.8.5 (1:00). -->

1. Back up your presets and drum patterns. Keep the original `.nam` and `.fxlab` files.
2. Open [GP200_Custom_0.8.5.html](GP200_Custom_0.8.5.html) on GitHub, click **Download raw file** and open the saved HTML in **Chrome or Edge** on your computer.
3. Close other MIDI apps and tabs. Connect one GP-200 by USB in **normal playing mode**.

## 2\. Load the firmware

Click **Choose firmware BIN** and select a GP-200 file. Wait for the installer to recognize it.

- **Stock** — Download **1.8.0** or **1.8.2** from [Valeton](https://www.valeton.net/download/). If needed, extract the `.bin` from the ZIP.
- **TNT** — Use a recognized BIN from [TNT Patcher 1.0](https://github.com/tntexplosivesltd/gp200-patcher).
- **Custom** — A compatible BIN also loads its NAM catalog and supported TNT options.

![The installer recognizes a stock GP-200 1.8.2 BIN](assets/install-load.png)

## 3\. Set up your update

Skip the optional NAM section unless you want to [prepare a new catalog](#choose-your-nam-catalog).

### Choose Classic or Modern

Click either preview under **3. Generate your BIN**. To switch styles later, run the installer again.

![Modern selected, with both preservation options on, First migration, Update and Download BIN](assets/install-generate.png)

**Both boxes start checked.** Choose settings based on the firmware already on the pedal, even if you opened a different BIN.

| What you want to do | Settings |
| --- | --- |
| Install Custom for the first time from stock | **Uncheck both boxes.** The installer uses the NAM catalog shown in the HTML. |
| Keep installed NAM models | Leave **Preserve installed NAM models** checked. All 32 slots on the pedal take priority. |
| Use the NAM catalog in the HTML | Uncheck **Preserve installed NAM models**. An empty catalog clears all slots. |
| Keep installed FX Lab effects | Leave **Preserve installed FX Lab effects** checked. For older firmware, see **First migration** below. |

<details>
<summary><strong>First migration from earlier Custom firmware</strong></summary>

If your firmware can list FX Lab effects but cannot read them back, expand **First migration** in the installer. Select the original `.fxlab` files for **all installed effects**. They must match the installed revisions. On later updates, compatible firmware supplies the effects directly.

If a preservation check fails, stop and check your files and USB connection. Only turn off an unsupported option if you have nothing to preserve or are prepared to replace that content. Turning off FX Lab preservation replaces installed effects.

</details>

## 4\. Update over USB

1. Click **Update** and allow **MIDI and SysEx** access if prompted.
2. Review the style, NAM slots and FX Lab destinations. If anything is missing, click **Cancel**.
3. Click **Confirm update**. Keep the browser open and leave power and USB connected while the pedal restarts.
4. Wait for **GP-200 reconnected**. Check the verification results for each option you selected. If verification fails, inspect the affected catalog before trying again.

![The GP-200 reconnects after verifying 32 NAM slots and two FX Lab effects in this example](assets/install-result.png)

<details>
<summary><strong>Optional · Add or replace NAM models</strong></summary>

### Choose your NAM catalog

You can add up to **32 NAM A2 Lite models at 48 kHz**. Keep models in their original slots when existing presets depend on them.

1. Select a **Position** or click a numbered slot.
2. Click **Choose NAM file** and open a `.nam` model. Check the name and model count.
3. To change the label, edit **Name on the GP200** and click **Rename**. **Clear** empties only the selected slot.
4. Uncheck **Preserve installed NAM models on Update** to install this catalog.

![Example NAM catalog with Clean Combo in slot 1 and Lead Stack in slot 2](assets/install-catalog.png)

</details>

<details>
<summary><strong>Alternative · Download a BIN and use the Valeton updater</strong></summary>

### Download the BIN

**Download BIN** saves a file without connecting to the pedal. It uses the style and NAM catalog shown in the HTML. Both preservation options apply only to **Update**. The downloaded BIN does not include your installed FX Lab effects.

Close the browser before opening the official Valeton software. Use the generated Custom BIN and follow the updater instructions. Keep power and USB connected until the pedal restarts.

- **Normal mode** — Select a stock preset without custom routing, Scenes or universal blocks. Open the firmware update option in the Valeton software. [Video example](https://www.youtube.com/watch?v=BXEqpVEbuQk)
- **Manual update mode** — With USB connected and power disconnected, hold the two upper middle footswitches and the **PARA** knob while reconnecting power. Select the generated BIN in the official updater.

</details>

<details>
<summary><strong>Recovery and return to stock firmware</strong></summary>

### Recovery after an interrupted update

If the GP-200 already shows **Firmware Update/Restore**, keep it powered and restore a stable USB connection. In the HTML, load a compatible BIN, check the selected NAM catalog, then open **Recovery** and check **The pedal already shows Firmware Update/Restore**. Click **Update** to perform a full installation. Recovery disables both preservation options because the installer cannot read the pedal’s catalogs in this mode.

### Return to stock firmware

Use the **official Valeton updater** with the original [GP-200 stock BIN](https://www.valeton.net/download/). Opening a stock BIN in the Custom installer generates Custom firmware. Restore compatible backups after the pedal restarts. [Valeton GP-200 FAQ](https://www.valeton.net/gp-200-faq/)

</details>

</details>

<details>
<summary><strong>How to Use the Custom Features</strong></summary>

Choose a feature below. Open a video to watch it here, follow the illustrated guide or download the MP4. Classic and Modern use the same controls.

### Scenes and Footswitches

[Set up eight Scenes](docs/scenes.md) in one preset. Assign A–H to the eight footswitches in **GLOBAL → Footswitch → Scenes**. Tap the active Scene again to return to BASE. All eight Hold actions can stay free.

<details>
<summary>Video · Set up eight Scenes · 1:07</summary>

https://github.com/user-attachments/assets/e443f3de-51d3-427b-929f-b88121dc57b1

[Open guide](docs/scenes.md#1-set-up-eight-scenes) · [Download MP4](docs/assets/GP200-085-01-Eight-Scenes-EN.mp4?raw=true)

</details>

In **GLOBAL → Display**, use **QUICK 1** to select Play View, **QUICK 2** to pick a Scene and **QUICK 3** to choose its name. Confirm **SAVE** to keep the names with the preset.

<td width="32%"><a href="docs/scenes.md#2-play-view-and-scene-names"><img src="docs/images/scenes/play-view.png" width="248" alt="Play View with Scene E, Lead, active"></a></td>

<details>
<summary>Video · Play View and Scene names · 0:54</summary>

https://github.com/user-attachments/assets/e85a72a2-72de-4269-afb1-fb2508c50326

[Open guide](docs/scenes.md#2-play-view-and-scene-names) · [Download MP4](docs/assets/GP200-085-02-Play-View-Scene-Names-EN.mp4?raw=true)

</details>

To edit a Scene, select it, press **PARA** and adjust the sound. Confirm **SAVE** on the pedal. On/off states and parameter values can differ by Scene. Effect models, block order and routing are shared with BASE and all Scenes.

<details>
<summary>Video · Edit and save a Scene without changing BASE · 1:04</summary>

https://github.com/user-attachments/assets/576f96c0-d9cc-4a2c-a1bc-538ca0f5f2db

[Open guide](docs/scenes.md#save-a-scene-on-custom-085) · [Download MP4](docs/assets/GP200-085-03-Edit-Save-Scene-EN.mp4?raw=true)

</details>

To switch an effect while staying in the same Scene, assign **CTRL 1** to a footswitch. The example uses **FS1** for the amp in place of the shortcut to Scene E. The Scene stays in the preset.

<details>
<summary>Video · Use CTRL with Scenes · 1:05</summary>

https://github.com/user-attachments/assets/04782df2-9548-40fd-83f0-793568582bac

[Open guide](docs/scenes.md#6-use-ctrl-with-scenes) · [Download MP4](docs/assets/GP200-085-05-CTRL-and-Scenes-EN.mp4?raw=true)

</details>

[Footswitch LED colors](docs/led-colors.md) let you choose separate ON and OFF colors for each switch, preview changes and restore the defaults.

<details>
<summary>Video · Choose ON and OFF colors · 1:04</summary>

https://github.com/user-attachments/assets/f886c11b-d54b-4419-be0f-f4d71fca4b97

[Open guide](docs/led-colors.md#set-on-and-off-colors-on-custom-085) · [Download MP4](docs/assets/GP200-085-04-LED-Colors-EN.mp4?raw=true)

</details>

### Presets and Signal Routing

[Universal Blocks](docs/effect-blocks.md) let you choose an effect family for any block.

<details>
<summary>Video · Universal Blocks · 0:35</summary>

https://github.com/user-attachments/assets/5325ce1e-f967-4a67-a132-27fcc1ac0032

[Open guide](docs/effect-blocks.md) · [Download MP4](docs/assets/GP200-Effect-Blocks-EN.mp4?raw=true)

</details>

[Dual Chain](docs/dual-chain.md) splits the signal into paths **A** and **B**. Adjust the blend, pan, sample alignment and polarity for your setup.

<img src="docs/images/dual-chain/06.png" width="480" alt="Parallel paths with NAM and EQ on A and AMP and CAB on B">

<details>
<summary>Video · Dual Chain · 2:05</summary>

https://github.com/user-attachments/assets/af31792b-0b73-4f4e-9256-fcef358a45a3

[Open guide](docs/dual-chain.md) · [Download MP4](docs/assets/GP200-Parallel-Chain-EN.mp4?raw=true)

</details>

### NAM A2 Lite

Load compatible 48 kHz models with the [installer](#choose-your-nam-catalog) or the [Custom Editor](https://github.com/Goaltoday/GP200_Custom_Editor). On the pedal, choose [NAM](docs/NAM.md) in the family selector and select a loaded model.

### FX Lab — Create and install your own effects

* [FX Lab Open SDK ZIP](FXLab-Open-SDK/FXLab-Open-SDK.zip) · [Illustrated quick start](FXLab-Open-SDK/FXLab-Open-SDK-Quick-Start-GP200.pdf). Create effects in C, check their resource requirements and estimate DSP use.
* **Browser loader** — Close the editor, open `loader/FXLab-USB.html` from the extracted SDK, connect the GP-200 and check its catalog before choosing a destination.
* **Install with the [Custom Editor](https://github.com/Goaltoday/GP200_Custom_Editor)** — Connect your GP-200 via USB in normal mode, click **Load FX Lab**, then **Browse…** to select a `.fxlab` file. Choose a destination, click **Install effect** and wait for verification.
* **Use your new effect** — Once installed, the effect is available in the selected position, just like a native effect, and remains installed after restarting the GP-200.
* **Getting started** — The SDK includes a Windows installer, 13 example projects and seven compiled effects. Keep the original packages. A replacement affects every preset that uses its position.
* [Step-by-step FX Lab guide](docs/fxlab.md) — Choose a destination, install an effect and try it on your GP-200.

**Note:** Only use effects from trusted sources and back up your presets before replacing any effect.

### Looper

![Looper sync settings](assets/syncmodes.PNG)

[Looper Sync On](docs/sync-on.md) records at the preset tempo. Choose Bar or Beat timing and use Undo and Redo on overdubs.

<details>
<summary>Video · Looper Sync On · 3:29</summary>

https://github.com/user-attachments/assets/b5cde7b2-6f2b-4479-b698-ad1e435185ce

[Open guide](docs/sync-on.md) · [Download MP4](docs/assets/GP200-Looper-Sync-EN-Reading.mp4?raw=true)

</details>

With [Looper Sync Auto](docs/sync-auto.md), record a phrase at your own pace, correct the bar count and sync the drums to the loop.

<details>
<summary>Video · Looper Sync Auto · 2:51</summary>

https://github.com/user-attachments/assets/a0adc19c-03bb-4bfa-b8b8-bc9a90f9c402

[Open guide](docs/sync-auto.md) · [Download MP4](docs/assets/GP200-Looper-Sync-Auto-EN.mp4?raw=true)

</details>

#### Undo and Redo with footswitch A

* **Tap A while overdubbing** to discard the entire current overdub, even if it spans multiple loop cycles. Recording restarts at the beginning of the next cycle.
* **Tap A during playback** to remove the last recorded overdub.
* **Hold A** to restore the last discarded overdub.
* **Hold A while waiting to retry** to restore the discarded overdub and cancel the automatic retry.

The original loop stays intact and the drums stay in sync. You can undo one overdub at a time. Recording a new overdub replaces the previous undo history.

### Drums

Use the [Drum Grid Editor](docs/drum-grid.md) to add or remove hits, adjust velocity, change the pattern length and save the drum bank.

<img src="docs/images/drum-grid/08.png" width="480" alt="Drum Grid playing the snare hit on step 7 of Classic Rock 1">

<details>
<summary>Video · Drum Grid · 2:51</summary>

https://github.com/user-attachments/assets/a5fb87cd-5086-4092-88f0-d9f651033577

[Open guide](docs/drum-grid.md) · [Download MP4](docs/assets/GP200-Drum-Grid-EN.mp4?raw=true)

</details>

</details>

<details>
<summary><strong>Third-party Tutorials</strong></summary>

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
