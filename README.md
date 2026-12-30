# 2D vehicle simulator on procedural terrain

Drive a two-wheel car across three hilly tracks and reach the house before the 20-second timer runs out. Each wheel responds separately to the terrain. As the front wheel climbs a ridge, the suspension pitches the chassis before the rear wheel reaches the same slope.

![Level 1 gameplay showing the car crossing a valley and approaching the finish house](docs/level-1.gif)

*Level 1 · Recorded in Pygame with scripted throttle input. The original sprites and physics are used throughout.*

## Run locally

Download the repository as a ZIP and extract it, or clone it with Git. Open a terminal in the folder containing [main.py](main.py) and [Sprites](Sprites/). On macOS or Linux, run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

On Windows, use `py -m venv .venv` and activate it with `.venv\Scripts\activate`. Tested with Python 3.12, Pygame 2.6.1 and NumPy 2.3.5. The game opens a 1280 × 720 window. Keep the working directory at the project root so Pygame can find the images and save file.

## Controls

| Input | Action |
| --- | --- |
| Mouse | Click Start, then select a numbered track |
| Right arrow | Apply forward torque to both wheels |
| Left arrow | Brake, then reverse if held |
| Pause icon | Resume, restart or return to track selection |

All three tracks are available in the included [save file](opened_levels_data.json). To start with only the first track unlocked, set `last_unlocked_level` to `0` before launch.

## How the simulation works

**Terrain.** [Perlin_noize.py](Perlin_noize.py) generates three layers of one-dimensional gradient noise. Each layer has its own frequency, amplitude and seed. [Ground.py](Ground.py) uses the resulting height samples for both drawing and wheel contact, so replaying a level produces the same hills.

**Suspension.** [Wheel.py](Wheel.py) models the suspension as a spring and damper. For vertical displacement $x$ from the resting position and relative velocity $v$, the force on the chassis is

$$
F = -kx - cv.
$$

[Body.py](Body.py) combines the forces from both wheels with gravity. A separate angular spring rotates the body towards the slope between the wheel centres. [Car.py](Car.py) applies the driver's input and updates the wheels and chassis each frame.

**Track design.** Each [level](Level_manager.py) spans 5,000 pixels. The values below are in simulation units.

| Track | Gravity | Ground stiffness | Ground damping | Time limit |
| --- | ---: | ---: | ---: | ---: |
| 1 | 1,500 | 35,000 | 300 | 20 s |
| 2 | 1,500 | 35,000 | 2,000 | 20 s |
| 3 | 400 | 50,000 | 1,500 | 20 s |

Try easing off the throttle before a crest on the third track. Its lower gravity makes jumps last longer.

## About the project

Kira Petrova · Programming Languages and Methods · Saint Petersburg State University of Economics

The project explores how a simple vehicle model interacts with procedurally generated terrain. Pygame handles graphics and input. The motion and contact equations are implemented directly in Python.
