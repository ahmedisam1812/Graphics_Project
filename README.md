# 

A 3D car racing game built with **Unity** and **C#**, featuring selectable vehicles, responsive player driving physics, and waypoint-guided AI opponents. Designed with modular gameplay scripts covering menu navigation, live HUD feedback, race timing, and finish-line detection.

## Project Files & Download

Download the complete project archive from Google Drive: https://drive.google.com/file/d/13Iy27by6fh7ajMtoQ8924AerxHn5yonK/view

## Key Features

* **Car Selection System:** Browse and select between available vehicles before starting a race (`CarSelection`).
* **Player Driving Mechanics:** Smooth acceleration, steering, and braking controls (`PlayerCarController`).
* **Waypoint-Guided AI Opponents:** Rival cars navigate the track autonomously using configurable waypoint nodes (`OpponentCar`, `OpponentCarWaypoints`, `Waypoint`).
* **Live HUD & Race Flow:**
  * Real-time **Speedometer** display (`Speedometer`)
  * Accurate **Race Timer** (`Timer`)
  * **Skip Button** for intros/cutscenes (`SkipButton`)
  * **Finish-Line Detection** and end-of-race handling (`Finish`)
* **Menu Navigation:** Clean start and in-game menu flow (`Menu`).

## Tech Stack

* **Game Engine:** Unity (3D)
* **Programming Language:** C#

## Getting Started

1. **Download** the project archive using the https://drive.google.com/file/d/13Iy27by6fh7ajMtoQ8924AerxHn5yonK/ view above.
2. **Extract** the downloaded folder to your local machine.
3. Open **Unity Hub** and click **Add** → **Add project from disk**.
4. Select the extracted project folder and open it with a compatible Unity version.
5. Open the main scene (from the `Assets/Scenes` folder) and press **Play** in the Unity Editor.

## Controls

| Action | Key |
| :--- | :--- |
| Accelerate / Brake | `W` / `S` or `↑` / `↓` |
| Steer Left / Right | `A` / `D` or `←` / `→` |

## Project Structure

```text
Assets/
├── Scripts/
│   ├── CarSelection.cs
│   ├── PlayerCarController.cs
│   ├── OpponentCar.cs
│   ├── OpponentCarWaypoints.cs
│   ├── Waypoint.cs
│   ├── Speedometer.cs
│   ├── Timer.cs
│   ├── SkipButton.cs
│   ├── Menu.cs
│   └── Finish.cs
└── Scenes/
```

---
