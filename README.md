# 🚁 AI-Powered-Surveillance-Drone

## 🚁 Overview
This project focuses on an **autonomous drone navigation system** that flies a small programmable drone through indoor spaces without a pilot. The drone is given a simple map and an objective, plans a path, and corrects its flight using computer vision and deep learning.

The algorithms are first developed and tested in a **simulator (AirSim)** and then adapted to a **real drone (DJI Tello EDU)**. The environment studied is a set of indoor corridors, including staircases and battery stations, free of moving obstacles.

> **Credits.** This is the Master's thesis project of **Maxime Meurisse** (University of Liège, 2020-2021), supervised by Pr. Pierre Geurts and Ir. Christophe Greffe. The full thesis is included (`latex.zip`). Keep this credit if you reuse or republish the code, and check the licence of the original source.

---

## 🔍 Key Capabilities
- Autonomous flight from a starting point to an objective
- A* path planning on a grid map
- Vision-based position and heading corrections
- Several navigation methods that can be compared and combined
- Staircase passage and battery station handling
- One generic controller for simulated and real drones

---

## 🧠 AI & Computer Vision
- Deep learning image classification (DenseNet121, DenseNet161, small CNN)
- Depth estimation with MiDaS, and a U-Net model
- Vanishing point detection (classic method and edgelets + RANSAC)
- ArUco and QR code decoding with OpenCV and ZBar
- OpenCV edge extraction (Canny) for data preparation

---

## 🛠️ Tech Stack
- **Language:** Python
- **AI/ML:** PyTorch, torchvision, scikit-learn, scikit-image
- **Computer Vision:** OpenCV, Pillow, pyzbar
- **Simulation:** Microsoft AirSim (Python client included)
- **Drone:** DJI Tello EDU (UDP control)
- **Path Planning:** A* (`astar` package)
- **Tools:** Conda, ImageMagick, ffmpeg
- **Documentation:** LaTeX thesis

---

## 🧩 System Architecture
1. The map of the environment is loaded from a text file
2. A* computes the shortest path, converted to a sequence of actions and key points
3. A controller (AirSim, noisy AirSim or Tello EDU) executes the actions
4. A navigation module analyses the camera image (vanishing point, deep learning, markers or depth)
5. Corrections are applied until the objective is reached

---

## ⚙️ Navigation Algorithms

| Option (`-a`) | Method |
|---|---|
| `naive` | Planned path only |
| `vanishing` | Path + vanishing point alignment |
| `vision` | Path + deep learning predictions |
| `marker` | Path + ArUco / QR marker reading |
| `depth` | Path + estimated depth map |
| `visiondepth` | Vision model + depth estimation |
| `visionmarker` | Vision model + markers |

Controllers (`-c`): `airsim`, `noisy` (simulated drone with noisy moves) and `telloedu` (real drone, address `192.168.10.1`, port `8889`).

---

## 🚀 Getting Started

**Requirements:** Python 3.8.8, PyTorch 1.7.0 and the packages in `environment.yml`, the AirSim simulator for simulated flights, and a Tello EDU for real flights.

```bash
conda env create -f environment.yml
conda activate autonomous-drone
cd python
python navigate.py -e environment.txt -c airsim -a naive -s
```

Train and evaluate a model:

```bash
python learn.py -model densenet161 -dataset class -train train.json -test test.json -epochs 30
```

**Environment file:** a text map, one character per cell: `#` wall, `.` free cell, `N`/`S`/`W`/`E` start position and orientation, `*` objective, `+` staircase up, `-` staircase down, `B` battery station.

---

## 📁 Project Structure
```
.
├── python/
│   ├── navigate.py      # Navigation process of the drone
│   ├── learn.py         # Train and evaluate a model
│   ├── uav/             # Controllers, environment, navigation algorithms
│   ├── learning/        # Models, data sets, training, evaluation
│   ├── analysis/        # Vanishing point and marker detection
│   ├── airsim/          # AirSim Python client
│   └── misc/            # Tests, comparisons, data set and drone tools
├── bash/                # Image and video tools
├── latex.zip            # Master's thesis (LaTeX sources and PDF)
└── environment.yml
```

---

## 📦 Not Included
You need to provide these yourself: an environment file (such as `environment.txt`), the data sets `train.json` and `test.json` with their images, trained weights (such as `densenet161.pth`), and the AirSim simulation environment.

---

## 🙏 Credits & Licence
Created by **Maxime Meurisse** as a Master's thesis at the University of Liège. No licence file is included, so check the original source before reusing the code.
