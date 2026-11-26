<div align="center">

  <h1>Autofocus for Phonon Microscopy</h1>

  <p>
    Autofocus system for phonon microscope to account for drift during scans
  </p>

<p>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" />
  </a>
  <a href="https://github.com/Onafuwadav/autofocus/actions/workflows/tests.yml">
    <img src="https://github.com/Onafuwadav/autofocus/actions/workflows/tests.yml/badge.svg" alt="Tests" />
  </a>
</p>

<h4>
  <a href="https://onafuwadav.github.io/">Try the autofocus bench in my portfolio</a>
</h4>
</div>

<br />


## About the Project

A phonon microscope builds an image point by point, so a scan can take hours, and over that time drift
moves the sample out of focus. This project compares four image focus metrics (Laplacian, Tenengrad,
Brenner, FFT) with four ways of normalising each frame, on a 41-frame focus sweep taken under bright,
normal and dim light. It then designs a closed-loop autofocus around the chosen metric: a stepper for
coarse moves, a piezo for fine moves, and a hill-climbing controller.

The original MATLAB analysis is in `matlab/`. The Python port in `python/autofocus/` reproduces all of
its best-frame picks and is checked against the MATLAB scores in the tests.

<details>
  <summary>Focus curves</summary>

| Bright | Normal | Dim |
|---|---|---|
| ![Bright](results/bright.png) | ![Normal](results/normal.png) | ![Dim](results/dim.png) |

</details>

### Tech Stack

[![Python][python-badge]][python-url] [![Arduino][arduino-badge]][arduino-url] [![MATLAB][matlab-badge]][matlab-url] [![OpenCV][opencv-badge]][opencv-url] [![NumPy][numpy-badge]][numpy-url] [![pytest][pytest-badge]][pytest-url]  [![GitHub Actions][actions-badge]][actions-url]

## Getting Started

### Prerequisites
- Python 3.10+

### Installation
```bash
git clone https://github.com/Onafuwadav/autofocus.git
cd autofocus
python -m venv .venv
source .venv/bin/activate   .venv\Scripts\activate
pip install -e ".[dev]"
pytest
```

## Usage

```bash
autofocus score data/sample/bottom_018.png                              # all metric scores for a frame
python demo/simulate_hill_climb.py --image data/sample/bottom_018.png   # simulated autofocus run
python demo/webcam_focus.py --camera 0                                  # live webcam focus score (need opencv-python)
```

To reproduce the full results table, download `Magnification-2(size).zip` from the Releases page, unzip it
into `data/`, and run:

```bash
autofocus compare "data/Magnification-2(size)" --out results
```

## Results

- **Tenengrad was selected for real-time control.** It agreed with Brenner and FFT under all three lighting
  conditions and took 19 ms per image in MATLAB, about 2.4 times faster than FFT.
- **Laplacian fails in dim light.** It is the fastest metric, but with normalised input it picked frames
  014 and 040 when the other metrics agreed on 016 to 018, because it amplifies sensor noise.

<details>
  <summary>Frame 028: one bad frame that fooled most of the metrics</summary>

While porting the analysis to Python, I found that frame `bottom_028` in the Normal stack was almost black,
with only 9 grey levels. Per-image normalisation stretched those levels across the full range, so the noise
looked like fine detail, and most normalised metrics picked it as the sharpest frame. With that one frame
excluded, all 16 combinations pick frame 017 or 018. This showed me that a live system should reject frames with very little dynamic range before scoring them.

![Frame 028](results/normal_frame_028.png)

</details>

<details>
  <summary>Simulated autofocus</summary>

The hill-climbing controller runs against a simulated stage that blurs the real in-focus frame. Starting
45 µm out of focus, it reaches focus in 19 frames and then tracks 4 µm of drift with 0.41 µm RMS error.

![Simulated hill climb](results/hill_climb_simulation.png)

</details>

## Contact

David Onafuwa: [LinkedIn](https://www.linkedin.com/in/david-onafuwa) · [Donafuwa@outlook.com](mailto:Donafuwa@outlook.com)

<!-- Tech stack badges -->
[python-badge]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/
[numpy-badge]: https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white
[numpy-url]: https://numpy.org/
[opencv-badge]: https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white
[opencv-url]: https://opencv.org/
[matlab-badge]: https://img.shields.io/badge/MATLAB-E16737?style=for-the-badge
[matlab-url]: https://www.mathworks.com/products/matlab.html
[pytest-badge]: https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white
[pytest-url]: https://pytest.org/
[arduino-badge]: https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white
[arduino-url]: https://www.arduino.cc/
[actions-badge]: https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white
[actions-url]: https://github.com/features/actions
