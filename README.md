# F1 Qualifying Telemetry Analysis (Silverstone & Las Vegas)

A Python project comparing qualifying lap speed traces, braking zones, and top speeds at **Silverstone** and the **Las Vegas Strip Circuit** using **FastF1**, **Pandas**, and **Matplotlib**.

### 1. British Grand Prix — Silverstone
![Silverstone Qualifying Speed Profile](silverstone_speed_profile.png)

### 2. Las Vegas Grand Prix
![Las Vegas Qualifying Speed Profile](las_vegas_speed_profile.png)

## What This Project Does
Using official FIA telemetry via the FastF1 API, this notebook compares fastest qualifying laps across two very different track layouts:
* **Silverstone:** Lewis Hamilton (Mercedes) vs. Lando Norris (McLaren) — high-speed corners and heavy braking zones.
* **Las Vegas:** George Russell (Mercedes) vs. Max Verstappen (Red Bull) — long flat-out straights (~348 km/h) and heavy deceleration points.

## How It Works
* **Data Extraction (`FastF1`, `Pandas`):** Pulled session telemetry and aligned lap distance (m) with car speed (km/h) in `F1_LasVegas_Telemetry_Analysis.ipynb`.
* **Visualisation (`Matplotlib`):** Plotted multi-driver speed profiles to highlight straight-line speed differences and corner entry/exit behaviour.
