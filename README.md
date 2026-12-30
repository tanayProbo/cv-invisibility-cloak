# CV Invisibility Cloak

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> **Real-time HSV background-substitution invisibility cloak with interactive color presets.**

Category: **Optical Effects & AR**

## Features

- Captures clean background plate automatically or on keypress
- Supports red, blue, and green HSV cloak presets with morphological cleanup
- Feather-blended edge mask for smooth compositing
- Live mask HUD preview corner and synthetic cloak demo

## Installation

```bash
git clone https://github.com/tanayProbo/cv-invisibility-cloak.git
cd cv-invisibility-cloak
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `r`: Recapture background
- `c`: Cycle cloak color (red / green / blue)
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
