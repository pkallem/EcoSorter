<p align="center">
  <img src="docs/media/banner.svg" alt="EcoSorter: a bin that sorts what you throw in it" width="100%">
</p>

<p align="center">
  <a href="https://hackduke2023.devpost.com/"><img alt="HackDuke 2023" src="https://img.shields.io/badge/HackDuke_2023-012169?style=for-the-badge"></a>
  <img alt="HackDuke's Choice" src="https://img.shields.io/badge/HackDuke's_Choice-d97706?style=for-the-badge">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white">
  <img alt="TensorFlow Lite" src="https://img.shields.io/badge/TensorFlow_Lite-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white">
</p>

<p align="center">
  <a href="#demo">Demo</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="https://devpost.com/software/ecosorter-4yqt9b">Devpost</a>
</p>

EcoSorter is a smart bin. A webcam looks at the item on the lid, an image model decides what it is,
and a servo tilts the lid to drop it into the right side.

## Demo

<!-- VIDEO: add the demo link here -->
> 🎬 **Demo video coming soon.**

## Awards

- **HackDuke's Choice**, HackDuke: Code for Good 2023

## The build

<table>
<tr>
<td width="33%" valign="top"><img src="docs/media/build-1.jpg" alt="Front" width="100%"><br><sub>Front</sub></td>
<td width="33%" valign="top"><img src="docs/media/build-2.jpg" alt="Top, with webcam and servo" width="100%"><br><sub>Top, with webcam and servo</sub></td>
<td width="33%" valign="top"><img src="docs/media/build-3.jpg" alt="Raspberry Pi" width="100%"><br><sub>Raspberry Pi</sub></td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
    C[Webcam] -- fswebcam --> I[image.jpg]
    I --> M[Lobe image model]
    M -- paper, over 90% --> R[Servo to max]
    M -- biological, over 90% --> L[Servo to min]
    M -- battery or unsure --> H[Lid stays level]
```

The model knows three classes: `battery`, `biological` and `paper`. Batteries are deliberately not accepted.
After each item the lid returns to level.

## Project layout

| Path | What is in it |
|---|---|
| `garbageDisposal.py` | The whole control loop |
| `TFLite/` | The exported model, its labels and signature |

## Run it

On a Raspberry Pi with a webcam and a servo on GPIO 17:

```bash
sudo apt install fswebcam pigpio
sudo systemctl start pigpiod
pip install lobe gpiozero pigpio
```

The script loads the model from `/home/pi/Downloads/model`, so copy the contents of `TFLite/` there, then:

```bash
cd /home/pi/Downloads
python /path/to/garbageDisposal.py
```

Run it from `/home/pi/Downloads`: the photo is saved in the current folder and read back from that path.
