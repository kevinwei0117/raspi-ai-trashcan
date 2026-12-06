# GreenGuard – My AI Smart Recycling Binn that will chance the woerld

Hey! I'm Kevin and this is GreenGuard, a trashcan that sorts your trash FOR you. You put something on the tray, the camera looks at it, the AI figures out what it is, and the tray tilts to drop it into **Recycle** or **Trash**. No more guessing which bin to use.

## How it works
1. The Pi camera is always watching the tray
2. When something new lands on the tray and stops moving, it crops a picture of just the item
3. The AI model (MobileNetV2 trained on the TrashNet dataset) guesses what it is: cardboard, glass, metal, paper, plastic, or trash
4. Cardboard, glass, metal, paper and plastic go to **Recycle**. Trash (or anything the AI isn't sure about) goes to **Trash**
5. The servos rotate and tilt the tray to drop it in the right side, then reset for the next item

## Pictures
![GreenGuard v1](journal/img/nov14/greenguard-v1-photo.jpg)

**3D parts I designed in Fusion 360**

| Final tray (SERVO plate 3.0) | Servo platform | Big charger box | Screen holder |
|---|---|---|---|
| ![](journal/img/day00/servo-plate-3.0-final.webp) | ![](journal/img/day00/servo-platform.webp) | ![](journal/img/day00/big-charger-box-v2.webp) | ![](journal/img/day00/screen-box-underpart.webp) |

**Wiring (schematic)**

![Wiring diagram](docs/wiring-v1.png)

**Parts list for version 2:** [bom.csv](bom.csv)

## CAD files
All my Fusion 360 parts are in the [CAD](CAD) folder, as STEP (opens in any CAD program) and Fusion source (.f3d):

| Part | STEP | Fusion 360 |
|---|---|---|
| Greenguard trashcan | [Greenguard trashcan.step](CAD/Greenguard%20trashcan.step) | [Greenguard trashcan.f3d](CAD/Greenguard%20trashcan.f3d) |
| SERVO TRAY | [SERVO TRAY.step](CAD/SERVO%20TRAY.step) | [SERVO TRAY.f3d](CAD/SERVO%20TRAY.f3d) |
| SERVO plate 3.0 | [SERVO plate 3.0.step](CAD/SERVO%20plate%203.0.step) | [SERVO plate 3.0.f3d](CAD/SERVO%20plate%203.0.f3d) |
| big charger box | [big charger box.step](CAD/big%20charger%20box.step) | [big charger box.f3d](CAD/big%20charger%20box.f3d) |
| button box thing | [button box thing.step](CAD/button%20box%20thing.step) | [button box thing.f3d](CAD/button%20box%20thing.f3d) |
| charging box | [charging box.step](CAD/charging%20box.step) | [charging box.f3d](CAD/charging%20box.f3d) |
| screen box underpart (~recovered) | [screen box underpart (~recovered).step](CAD/screen%20box%20underpart%20%28~recovered%29.step) | [screen box underpart (~recovered).f3d](CAD/screen%20box%20underpart%20%28~recovered%29.f3d) |
| servo platform | [servo platform.step](CAD/servo%20platform.step) | [servo platform.f3d](CAD/servo%20platform.f3d) |
| servo trey bottom plate | [servo trey bottom plate.step](CAD/servo%20trey%20bottom%20plate.step) | [servo trey bottom plate.f3d](CAD/servo%20trey%20bottom%20plate.f3d) |

## What I built it with (version 1)
- Raspberry Pi 4 (8GB) + Pi Camera
- PCA9685 servo driver + 2 servos (one rotates, one tilts)
- A used 8 gallon trashcan I got for $30
- The frame is from an old Ender 3 3D printer I took apart
- 3D printed parts I designed in Fusion 360 (tray, servo platform, battery boxes, screen holder)
- A little monitor that shows what the camera sees and what the AI thinks
- A shutdown button so I can turn it off safely without a keyboard

## The journey so far
- **September 2026:** built the whole thing in about a week, fixed a TON of bugs (the worst one was the night before my flight when the servos stopped working because two stripped wires were touching 😭)
- **September 22–23, 2026:** brought GreenGuard to UN General Assembly Week and NYC Climate Week in New York, showed it to a bunch of people and got feedback
- **Now:** working on version 2

## Version 2 (in progress)
Based on the feedback I got in New York:
- Make it look clean, like a real product (metal look, no wires showing)
- Front doors so you can actually take the trash out easily (v1 was really hard to empty lol)
- Bigger, so it fits normal stuff like bottles, cups and takeout boxes
- A cheap Raspberry Pi Zero 2 W in each bin that sends pictures to one main AI server, so I don't need a Pi 4 in every single trashcan
- Runs from one wall plug instead of batteries

## My journal
Everything I did day by day is in [journal/README.md](journal/README.md)

## Run it
On the Pi:
```bash
cd ~/raspi-ai-trashcan
source ~/servo-env/bin/activate
python -m src.smart_bin
```
Add `--no-preview` if you don't have a screen plugged in.

## Shoutouts
- My mentor **Parag Bhatnagar** for the trained AI model and the starting code
- My dad for helping me build the divider
- My mom for taking me to New York

---

*Below are the original notes from the starting code.*

---

## Original project notes (from the starting code)


Points a camera at an object, classifies it with a MobileNetV2 model
fine-tuned on TrashNet, and sorts it into one of 4 bins: `glass`, `metal`,
`plastic`, or `other` (cardboard, paper, and general trash).

Runs today on your Mac's built-in webcam for development, and is meant to move
onto a Raspberry Pi + camera module unchanged — `src/camera.py` and
`src/sorter.py`/`src/servo_sorter.py` auto-detect the platform (Pi hardware
vs. a laptop with no GPIO/servos) so no code changes are needed when you
deploy.

## How it works

1. `src/camera.py` grabs a frame (Pi Camera via `picamera2` on a Pi, OpenCV
   webcam capture elsewhere).
2. `src/classifier.py` runs it through `models/trashnet_mobilenet_v2.tflite`,
   a quantized MobileNetV2 fine-tuned on TrashNet (see "Training the model"
   below) — **82.6% validation accuracy** in the included run.
3. `src/category_map.py` maps the predicted TrashNet label (cardboard, glass,
   metal, paper, plastic, trash) to one of the 4 physical bins: glass and
   metal and plastic each get their own bin; cardboard, paper, and trash all
   go to `other`.
4. Sorting happens one of two ways (see below): `src/sorter.py` lights an LED
   per bin on Pi GPIO pins, or `src/servo_sorter.py` physically rotates a
   platform + tilts to drop the item.

## Training the model

```bash
pip install -r requirements.txt -r requirements-train.txt
python -c "from huggingface_hub import hf_hub_download; hf_hub_download(repo_id='garythung/trashnet', filename='dataset-resized.zip', repo_type='dataset', local_dir='data')"
cd data && unzip dataset-resized.zip && rm -rf dataset-resized.zip __MACOSX .cache && cd ..
python scripts/train_trashnet.py   # ~10-15 min on a laptop CPU
```

Produces `models/trashnet_mobilenet_v2.tflite` and `models/trashnet_labels.txt`,
which both `src/main.py` and `src/smart_bin.py` expect. This must be done
before either will run — there's no bundled fallback model.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then follow "Training the model" above.

## Run (Mac, for testing)

```bash
python -m src.main
```

The first run will prompt macOS for camera permission — grant it to your
terminal/IDE. Press Ctrl+C to stop. Output looks like:

```
plastic (0.94) -> plastic
cardboard (0.97) -> other
```

`--confidence-threshold` (default 0.4) skips low-confidence frames rather
than reporting an unreliable guess.

## Deploying to a Raspberry Pi

1. Install `picamera2` and `RPi.GPIO` (already in `requirements.txt`, gated to
   only install on ARM Linux).
2. Wire an LED (with resistor) per bin to the BCM pins in
   `src/sorter.py::CATEGORY_PINS` (17/27/22/23 by default) — optional, only
   needed if you want a physical indicator.
3. Copy this project (including `models/`, however you produced it) to the
   Pi, run `pip install -r requirements.txt` there, then `python -m src.main`.
   Training is CPU/memory-heavy — do it on your Mac and copy the resulting
   `.tflite`/labels files over rather than training on the Pi itself.

No code changes needed — `Camera` and `Sorter` detect the Pi automatically.

## Physical sorter: `src/smart_bin.py`

A second, hardware-driving pipeline for a physical 4-bin sorter, built around
a PCA9685 servo driver (`adafruit_servokit`) rather than the LED indicator
above:

```
Camera -> TrashClassifier (TrashNet model) -> category_map -> ServoBinSorter
```

- **Presence detection**: a whole-frame classifier has no "nothing here"
  signal the way an object detector does, so `smart_bin.py` diffs each frame
  against a rolling background average and only classifies + sorts once the
  scene changes enough (`--diff-threshold`, default mean pixel diff of 15/255)
  and stays changed for a few consecutive frames — then waits for the
  platform to look empty again before re-arming.
- **4 bins**: `src/servo_sorter.py` rotates a platform servo to one of 4
  evenly-spaced angles (0°/60°/120°/180°, one per bin: glass/metal/plastic/
  other), then tilts a second servo to drop the item.
- **Confidence cutoff**: below `--confidence-threshold` (default 0.40),
  always sorts to `other` rather than trusting a low-confidence guess.

**Before running unattended**, run `python scripts/calibrate_servo.py
--channel 8` (rotate) and `--channel 11` (tilt) to confirm the angles in
`src/servo_sorter.py` actually line up with your bin positions — the four
evenly-spaced angles are a starting guess, not a calibrated value, and a
wrong angle drops the item between bins instead of into one.

```bash
python -m src.smart_bin              # with preview window
python -m src.smart_bin --no-preview # headless
```

Runs fine on a Mac for logic testing — `ServoBinSorter` no-ops and prints
what it would do when `adafruit_servokit`/the PCA9685 board aren't present.

## Tests

```bash
pip install pytest
pytest tests/
```
