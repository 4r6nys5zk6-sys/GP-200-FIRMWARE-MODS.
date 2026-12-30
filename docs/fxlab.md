# Build and load FX Lab effects on the GP-200

**Valeton GP-200 · Custom 0.8.5 · FX Lab Open SDK 1.2**

**FX Lab** lets you create your own guitar effects and load them directly onto the GP-200 over USB.
The **FX Lab Open SDK** is a set of guidelines, templates and tools for building effects that the GP-200 can run.
It defines how to process audio, expose controls on the pedal and declare how much memory an effect needs.

1. **Write** the effect in C on your computer, starting from a working example.
2. **Compile and test** it with the SDK. The result is a single `.fxlab` file that you can install or share.
3. **Upload** that file with the [GP-200 Custom Editor](https://github.com/Goaltoday/GP200_Custom_Editor) or the browser loader. Once installed, select the effect in the signal chain and adjust its controls like a built-in effect.

**Already have a `.fxlab` file?** Skip the SDK setup and [connect your GP-200](#2-connect-the-gp-200). To create your own effect, [start with the Drive example](#optional-build-your-own-effect).

> [!IMPORTANT]
> An FX Lab effect **replaces an existing effect across the entire pedal**. Presets and scenes that use the previous effect may sound different or fail to load. Back up your presets, keep the original `.fxlab` files and choose a destination you do not rely on. Only install effects from sources you trust.

## 1. Get an effect

Use a `.fxlab` file you already have or download the [FX Lab Open SDK ZIP](../FXLab-Open-SDK/FXLab-Open-SDK.zip) and extract it. You can load any of the seven effects in `prebuilt/` without running `Install.cmd`. The examples include Drop Tune, Stereo Chorus, VCA Studio, Tape Stereo, Auto Wah, Pattern Slicer and Tape Stop.

The following steps use `prebuilt/DropTune/DropTune.fxlab`.

Custom 0.8.5 already includes **Drop Tune** in the **PRE** family. If you only want that sound, select the built-in version and keep your other effects. The example below is for learning how to load a package.

**Upgrading the SDK?** Extract it into a new folder and read `CHANGES.md`. Keep the original `.fxlab` files for your presets and Scenes. Rebuilding an effect can change its ID.

## 2. Connect the GP-200

1. Turn on the GP-200 in normal playing mode and connect it to your computer by USB.
2. Select a preset that does not contain the effect you plan to replace. A bypassed block still counts as being in use.
3. Open the **Custom Editor** and wait for it to connect. Click **Load FX Lab** in the top toolbar.
4. Click **Browse…** and select your `.fxlab` file.

## 3. Choose what to replace

The catalog has 124 possible positions. A size match only checks storage space. The rest of the preset determines whether the pedal can run the effect.

The **Destination** column shows the original effect and its position. Check **Installed** to see what is there now. Use **Search** to find a model or **Available only** to narrow the list.

| Status | What to do |
| --- | --- |
| Available | Select this destination if you can give up the original effect. |
| Replace | Another FX Lab effect is installed. Choose a different destination to keep it. |
| In use | Switch to a preset without this effect, then click **Refresh**. |
| Too small | Choose a destination with more capacity. |
| Installed | This package is already installed here. |
| Unavailable | Choose another destination. |

For example, the supplied Drop Tune package fits in **PRE → S-Comp**. Only use that destination if it is available and you do not need S-Comp. Make a note of the family and position you choose.

## 4. Install and play

1. Select the destination and click **Install effect**. Check the old and new effect names before confirming.
2. Keep the GP-200 powered on and connected. Leave the controls alone until the editor reports **installed and verified**.
3. Start with the volume low. Open a block, select the same family and position, and enable the new effect. Look for the **FX LAB** label in the editor.
4. Adjust the controls and compare the sound with the block on and off. To keep the setup in a specific Scene, select that Scene in Scenes mode, edit it and confirm **SAVE** on the pedal. See [saving Scenes](scenes.md#save-a-scene-on-custom-085).

For the Drop Tune example, select the replacement at the former S-Comp position. Set **Drop** to **2** and **Mix** to **100**. Play an open low E. You should hear a D.

> [!TIP]
> Installing the effect saves it on the pedal. Saving a preset stores your choice of effect and its settings. Keep the package on your computer in case you need to reinstall it.

## Alternative: Use the browser loader

1. Close the Custom Editor and any other app using the GP-200 MIDI ports. Open `loader/FXLab-USB.html` from the extracted ZIP in Chrome or Edge.
2. Click **Enable USB MIDI** and allow MIDI and SysEx access. Select the GP-200 for both input and output.
3. Click **Check FX Lab**. Verify that you installed Custom 0.8.5 with FX Lab support before ticking the box. A successful catalog read alone cannot identify the firmware version.
4. Review **Pedal catalog** to see the current effect next to its factory position. **Show all positions** includes factory effects. Select your `.fxlab` file and an available destination. A CRC32 match warns about a possible duplicate and blocks a redundant write to the same position.
5. Click **Replace effect**, review both names and confirm. Keep USB and power connected until **Saved and verified** appears. The catalog refreshes automatically. If the result is uncertain, click **Check FX Lab** before doing anything else. Close the loader before reconnecting the editor, then click **Refresh** in **Load FX Lab**.

## Optional: Build your own effect

On **Windows x64**, extract the SDK ZIP and double-click **Install.cmd**. Wait for **OK. SDK ready**. Open PowerShell in the folder containing **fx.cmd** and run:

```powershell
.\fx.cmd new MyDrive --from drive
.\fx.cmd build MyDrive
```

The first command creates `projects/MyDrive` from the Drive template. Run it only once. The second command compiles the effect and tests it on an emulated processor.

| File in `projects/MyDrive` | What you define |
| --- | --- |
| `effect.c` | How the effect changes the audio. |
| `parameters.json` | The controls you can adjust on the GP-200. |
| `project.json` | Resource requirements, limits and audio references for testing. |

After **PASS**, open the **MyDrive** folder in the output directory printed in the console. Review `report.json` for audio checks and estimated DSP and `destinos.json` for storage compatibility. Follow steps 2–4 to install `effect.fxlab`. Include `LICENSES.txt` if you share the effect.

The SDK stores an estimate of peak DSP use for one active instance in the `.fxlab` file. Check **DSP Load** on the GP-200 with the full preset active to see the total load.

To try a change, edit the project and run `.\fx.cmd build MyDrive` again. Before uploading the new version, switch to a preset that does not use the effect. Choose the same destination to replace the previous version.

See the [FX Lab Quick Start PDF](../FXLab-Open-SDK/FXLab-Open-SDK-Quick-Start-GP200.pdf) for examples and testing instructions.
