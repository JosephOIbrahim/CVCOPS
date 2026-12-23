<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/logo-dark.svg">
    <img src="docs/media/logo-light.svg" alt="CVCOPs" width="340">
  </picture>
</p>

# Optical flow for Copernicus in Houdini 22.

CVCOPs measures how every pixel moves between two frames of real footage, and marks the pixels it isn't sure about.

<br>

<a href="#01-install"><img src="assets/readme/install-cvcops.svg" alt="Install CVCOPs" height="64"></a>

<sub>v0.1.0 pre-release · Tested on Windows 11 with Houdini 22.0.492<br>Needs <code>git</code> and <a href="https://docs.astral.sh/uv/">uv</a>, which fetches Python for you. Runs on the CPU.</sub>

<br>

<a href="https://github.com/JosephOIbrahim/CVCOPS/releases/download/v0.0.0/CVCOPs_explainer.mp4"><img src="docs/media/explainer-preview.gif" alt="A silent 20-second preview of the CVCOPs explainer video" width="760"></a>

<sub>Silent preview. <a href="https://github.com/JosephOIbrahim/CVCOPS/releases/download/v0.0.0/CVCOPs_explainer.mp4">Watch the full explainer</a>, 3 minutes with sound.</sub>

<br>

> [!WARNING]
> **`valid` is a flag, not a finished mask.** It misses narrow occlusions, so check thin objects by eye before you trust a fix there.

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Get the node into Houdini |
| **[02 Use it](#02-use-it)** | Get motion from a plate |
| **[03 Limits](#03-limits)** | Know what it can't do yet |
| **[04 When you get stuck](#04-when-you-get-stuck)** | Fix something that isn't working |
| **[05 Reference](#05-reference)** | Read the docs, evidence and credits |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

**1. Run the installer**

```bash
git clone https://github.com/JosephOIbrahim/CVCOPS.git
cd CVCOPS
uv run python tools/install.py
```

It builds the node under your own Houdini license, then prints the folder where it wrote one package file, `cvcops.json`.

<br>

**2. Restart Houdini**

Open a Copernicus network. In the **Tab** menu, look for `cvcops::flow::1.0`.

<br>

<details>
<summary><strong>What the installer changes, and how to undo it</strong></summary>

<br>

| It does | It never does |
|:---|:---|
| Builds a Python environment in `.venv` | Installs anything into Houdini's Python |
| Finds Houdini and writes `local.toml` | Overwrites a `local.toml` you already have |
| Runs a self-test, about 40 seconds | Changes system settings or asks for administrator rights |
| Writes one Houdini package file | Ships a built `.hda` |

Add `--check` to see what it would do without changing anything. It is safe to run again.

**To remove the node,** delete `cvcops.json` from the folder it printed.

**One-file install:** download [`install.py`](https://github.com/JosephOIbrahim/CVCOPS/releases/download/v0.1.0/install.py) and run `uv run install.py`. It clones the v0.1.0 tag first.

[Every installer option](docs/guide.md#install)

</details>

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 Use it

**1. Connect** your source image to the node.

**2. Click Bake.** CVCOPs measures the whole frame range outside Houdini and loads the result.

**3. Use the two layers** it gives you.

<br>

| Layer | What it holds |
|:---|:---|
| **`flow`** | Where each pixel went in the next frame. Use it like a motion-vector pass |
| **`valid`** | Whether to trust that answer |

<br>

```mermaid
flowchart TD
    accTitle: How a bake works
    accDescr: You click Bake. CVCOPs writes grey frames, measures the motion outside Houdini, and loads flow and valid back in. You use the two layers.
    A["You click<br/>Bake"] --> B["Grey frames<br/>written"]
    B --> C["Motion<br/>measured"]
    C --> D["flow and valid<br/>loaded"]
    D --> E["You use<br/>the layers"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is CVCOPs. Gray is you. Each flow file gets a receipt that records what ran and with which settings.</sub>

<br>

**Half scale is the quick win.** Set **Analysis Scale** to 0.5 and it ran about 3.3 times faster on synthetic 1080p test frames, for about 0.08 px more error.

**Scene-linear plates need Gamma and Gain.** Lower Gain until highlights reach 1 or less, then start with Gamma at 2.2. Anything above 1 will clip.

**[See every control](docs/CONTROLS.md)**

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Limits

| Limit | What it means for you |
|:---|:---|
| **CPU only** | The `opencl` and `cuda` choices are refused |
| **Forward flow only** | A painted fix can travel to earlier frames, never later ones |
| **Bake, not live** | The live lane isn't built |
| **Every frame needs a next frame** | The default range stops one frame early |
| **Indie builds** | A node built under Indie is limited commercial |

<br>

<details>
<summary><strong>See the measured numbers</strong></summary>

<br>

These come from synthetic test frames. They say nothing yet about production plates.

| What was measured | Result |
|:---|:---|
| Flow error, two-region test, 1080p, full scale | 0.037 px |
| Good pixels wrongly flagged, 1,000 test pairs | 0.14% on average |
| Occlusions of 12 to 16 px caught by `valid` | 0.94 (median) |
| One 1080p pair on the CPU, 48 threads | 76 ms |
| Painted mark carried eight frames back | Tracks to 0.33 px |

Each number has an entry in [FACTS](docs/FACTS.md).

</details>

**[See all fourteen limits, with evidence](docs/guide.md#limits-and-where-each-one-is-recorded)**

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 When you get stuck

| What you see | Try this first |
|:---|:---|
| **No node in the Tab menu** | Restart Houdini, then check the package path the installer printed |
| **Houdini not found** | Run the installer again with `--hython` and the path to your `hython`. If `local.toml` already exists, change its `hython` line instead |
| **A warning about clipping** | Adjust **Gain** and **Gamma** in the Analysis folder |
| **Stale or missing frames** | Click **Check Cache**, then **Bake** |
| **The last frame has no flow** | It needs one more source frame after it |

**[Report a bug](https://github.com/JosephOIbrahim/CVCOPS/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Status, design, every limit and the repository map |
| **[Controls](docs/CONTROLS.md)** | Every input, output and parameter |
| **[Facts](docs/FACTS.md)** | Every measurement, with its source |
| **[Architecture](docs/ARCHITECTURE.md)** | Where each part lives and what it may touch |
| **[What comes next](docs/OPPORTUNITIES.md)** | Uses for these layers. None are built yet |
| **[Setup](docs/SETUP.md)** | First steps for working on CVCOPs itself |

<br>

### License

**There is no license file, so default copyright applies.**

### Credits

CVCOPs was planned beside [MotionCOPs](https://github.com/Boning1011/motion-cops) by Boning1011. MotionCOPs is not bundled here.
