# OrcaSlicer with fine layers (preview)

Fine layers print only the outside of a part in thin layers, for example 0.05 mm. The inside keeps thick, fast layers. Slopes, curves and small text look much smoother, without the print time of a fully fine print.

## Download

| System | File |
|---|---|
| Windows 10 and 11, 64-bit | [**⬇ Download for Windows**](https://github.com/I-changed-a-thing/OrcaSlicer/releases/download/fine-layers-preview-2027-01-01/OrcaSlicer-fine-layers-Windows-x64.zip) |
| Linux, 64-bit Intel or AMD | [**⬇ Download for Linux**](https://github.com/I-changed-a-thing/OrcaSlicer/releases/download/fine-layers-preview-2027-01-01/OrcaSlicer-fine-layers-Linux-x86_64.AppImage) |
| Mac, Intel and Apple Silicon, **not tested** | [**⬇ Download for Mac**](https://github.com/I-changed-a-thing/OrcaSlicer/releases/download/fine-layers-preview-2026-12-29-2/OrcaSlicer-fine-layers-macOS-not-tested.tar.gz) |

The Linux version is new and barely tested. **The Mac version is not tested at all:** it was built, but nobody has started it yet. It is also one version older: there you set the height of the fine layers instead of their number. It is an Intel app. On Apple Silicon it runs through Rosetta, which macOS offers to install, and is slower than a native app.

![The same grip printed with normal layers and with fine layers](docs/fine-layers-preview/grip.jpg)

> **This is an unofficial test version.** It is made by me, not by the OrcaSlicer team. Please don't report its problems to them. The official OrcaSlicer is at [orcaslicer.com](https://www.orcaslicer.com/). My goal is to get fine layers into the official version.

## Install

### Windows

1. [Download the zip file](https://github.com/I-changed-a-thing/OrcaSlicer/releases/download/fine-layers-preview-2027-01-01/OrcaSlicer-fine-layers-Windows-x64.zip).
2. Right-click the zip file and choose **Extract All**.
3. Open the new folder and start `orca-slicer.exe`.

Windows may show a blue warning, because this version is not signed. If you downloaded it from this page, click **More info**, then **Run anyway**.

It does not replace your normal OrcaSlicer. It keeps its own settings in its `data_dir` folder. To remove it, delete the folder.

### Linux

1. [Download the AppImage](https://github.com/I-changed-a-thing/OrcaSlicer/releases/download/fine-layers-preview-2027-01-01/OrcaSlicer-fine-layers-Linux-x86_64.AppImage).
2. Open a terminal in the download folder and run:

   ```
   chmod +x OrcaSlicer-fine-layers-Linux-x86_64.AppImage
   mkdir -p ~/OrcaSlicer-fine-layers
   ./OrcaSlicer-fine-layers-Linux-x86_64.AppImage --datadir ~/OrcaSlicer-fine-layers
   ```

`--datadir` keeps its settings apart from your normal OrcaSlicer. Without it, both use the same settings. It is built on Ubuntu 24.04 and may not run on older systems.

### Mac

1. [Download the Mac file](https://github.com/I-changed-a-thing/OrcaSlicer/releases/download/fine-layers-preview-2026-12-29-2/OrcaSlicer-fine-layers-macOS-not-tested.tar.gz) and double-click it to unpack it.
2. Make a new folder, for example `OrcaSlicer fine layers` in your home folder, and drag OrcaSlicer into it. In **Applications** it would replace your normal OrcaSlicer.
3. Make a folder named `data_dir` next to the app. It keeps the settings apart from your normal OrcaSlicer. Without it, both use the same settings.
4. Start the app.

macOS may block it, because this version is not signed by Apple. If you downloaded it from this page, allow it under **System Settings > Privacy & Security**. If that does not help, run this in Terminal:

```
xattr -dr com.apple.quarantine ~/"OrcaSlicer fine layers/OrcaSlicer.app"
```

### Your presets

With its own settings, you set up your printer once more. To use your own presets, export them in your normal OrcaSlicer with **File > Export > Export Preset Bundle**, then load them here with **File > Import > Import Configs**.

## Use fine layers

**On the whole part:** set **Quality > Fine layers > Fine layers per layer** to `4`. In a 0.2 mm layer, each one is then 0.05 mm high. (Mac: set **Fine layer height** to `0.05`.)

**Only where you want them:**

1. Select your model and open the **Fine layers** tool in the toolbar above it.
2. Paint the areas, or choose **Walls with visible layer steps** and click **Apply suggestion**.
3. Leave **Maximum overhang angle** at 0°. In my test, overhangs looked better with normal layers.
4. Slice. Fine layers have their own colour in the preview.

![The fine layers tool with its heat map](docs/fine-layers-preview/tool.png)

| Use it for | Skip it for |
|---|---|
| Slopes, domes and roundings | Straight walls |
| Small text | Large letters |
| Threads | Overhangs |

## Before you print

- This is experimental. Start with a small print and look at the preview first.
- I have only printed PLA on an Elegoo Neptune 4 with a 0.4 mm nozzle.
- Several colours and other nozzle sizes are only checked in the slicer, not printed yet. Look at the colours in the preview before you print.
- If the fine areas look thin or have gaps, raise **Fine layer flow ratio** a little.

![Small text: fine layers on the left, normal layers on the right](docs/fine-layers-preview/small-text.jpg)

## Source and license

This is [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer) with fine layers added. All credit for OrcaSlicer goes to its team and contributors, and to Bambu Studio, PrusaSlicer and Slic3r, which it is based on. It is licensed under the [GNU AGPL v3](LICENSE.txt), like OrcaSlicer.

The downloads are built on GitHub from the code of their [release](https://github.com/I-changed-a-thing/OrcaSlicer/releases). How fine layers work is described in [docs/HLSD/fine-layers.md](docs/HLSD/fine-layers.md).
