<p align="center">
  <img src="solar_system_banner.png" alt="Solar_system – planetary orbit simulation" width="100%">
</p>

<h1 align="center">🪐 Solar_system</h1>

<p align="center">
  <b>Approximately simulate the trajectories of all planets in the solar system (except Mercury) around the Sun using Python.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?logoColor=white" alt="Matplotlib">
  <img src="https://img.shields.io/badge/physics-Newtonian%20gravity-orange" alt="Newtonian gravity">
  <img src="https://img.shields.io/badge/license-see%20LICENSE-lightgrey" alt="License">
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-planets-simulated">Planets</a> •
  <a href="#-how-it-works">How it works</a> •
  <a href="#-code-structure">Code structure</a> •
  <a href="#-getting-started">Getting started</a> •
  <a href="#%EF%B8%8F-limitations">Limitations</a>
</p>

---

## ✨ Overview

This project uses **Newton's law of universal gravitation** to step the planets
forward in time and trace their paths around the Sun. Seven planets are
included — **Venus, Earth, Mars, Jupiter, Saturn, Uranus and Neptune** — and the
resulting trajectories are plotted with Matplotlib.

It is an *approximate* model, built to show the physics clearly rather than to
reproduce real ephemeris data. Mercury is left out: its orbit is so short and
fast that it would need a much smaller time step than the outer planets.

<p align="center">
  <img src="solar_system_orbits.gif" alt="Animated planetary orbits" width="420">
  <br>
  <sub>🎞️ Illustration: orbits over one Neptune year (~166 Earth years). Distance from the Sun is drawn on a √r scale so inner and outer planets fit in one view.</sub>
</p>

---

## 🌍 Planets simulated

| | Planet | Avg. distance from Sun (AU) | Orbital period (Earth years) | Type |
|:-:|:--|--:|--:|:--|
| 🟡 | Venus   |  0.72 |   0.62 | 🪨 Rocky |
| 🔵 | Earth   |  1.00 |   1.00 | 🪨 Rocky |
| 🔴 | Mars    |  1.52 |   1.88 | 🪨 Rocky |
| 🟠 | Jupiter |  5.20 |  11.86 | 🌪️ Gas giant |
| 🟤 | Saturn  |  9.54 |  29.45 | 🌪️ Gas giant |
| 🩵 | Uranus  | 19.19 |  84.02 | 🧊 Ice giant |
| 🔷 | Neptune | 30.07 | 164.79 | 🧊 Ice giant |
| ⚪ | ~~Mercury~~ | — | — | *not simulated* |

<sub>1 AU (astronomical unit) ≈ 150 million km, the average Earth–Sun distance.</sub>

---

## 🧮 How it works

Every planet is pulled toward the Sun (and the other bodies) by gravity.
The acceleration of body *i* is:

$$
\vec{a}_i = \sum_{j \neq i} \frac{G\,m_j\,(\vec{r}_j - \vec{r}_i)}{\lvert \vec{r}_j - \vec{r}_i \rvert^{3}}
$$

The simulation then repeats three simple steps many times over:

```mermaid
flowchart LR
    A["🪐 Initial positions<br/>& velocities"] --> B["🧲 Calculate<br/>acceleration"]
    B --> C["💨 Update<br/>velocity"]
    C --> D["📍 Update<br/>position"]
    D --> E{"⏱️ Reached<br/>end time?"}
    E -- No --> B
    E -- Yes --> F["📈 Plot the<br/>trajectories"]
```

Each pass moves time forward by one small step **Δt**. The smaller the step,
the more accurate (but slower) the simulation.

---

## 🧩 Code structure

The code is split into small modules, one job each:

```mermaid
flowchart TD
    M["▶️ main.py<br/><sub>runs the simulation</sub>"]
    C["⚙️ config.py<br/><sub>constants & planet data</sub>"]
    A["🧲 acc_cal.py<br/><sub>gravitational acceleration</sub>"]
    V["💨 velocity.py<br/><sub>velocity update</sub>"]
    P["📍 position.py<br/><sub>position update</sub>"]
    G["📈 plotting.py<br/><sub>draws the orbits</sub>"]
    C --> M
    M --> A
    M --> V
    M --> P
    M --> G
```

```
Solar_system/
├── main.py                    # ▶️ entry point – run this file
├── config.py                  # ⚙️ physical constants, planet data & settings
├── acc_cal.py                 # 🧲 gravitational acceleration calculation
├── velocity.py                # 💨 velocity update each time step
├── position.py                # 📍 position update each time step
├── plotting.py                # 📈 plots the planetary trajectories
├── solar_system_banner.png    # 🖼️ README banner
├── solar_system_orbits.gif    # 🎞️ README animation
├── LICENSE
└── README.md
```

---

## 🚀 Getting started

**1. Download the project**

```bash
git clone https://github.com/<your-username>/Solar_system.git
cd Solar_system
```

**2. Install the required libraries**

```bash
pip install numpy matplotlib
```

**3. Run the simulation**

```bash
python main.py
```

> 💡 **Tip:** to change the time step, simulation length or planet data, edit `config.py` and run `main.py` again.

---

## ⚠️ Limitations

- 🔸 **Approximate model** — starting positions are not taken from a real calendar date.
- 🔸 **Mercury excluded** — so its famous perihelion precession is not modelled.
- 🔸 **Gravity only** — moons, asteroids and relativistic effects are ignored.
- 🔸 **Numerical error** — small errors build up each step; a larger Δt makes orbits drift faster.

---

## 📜 License

This project is released under the terms in the [LICENSE](LICENSE) file.

<p align="center">
  <br>
  Made with ❤️ and Python &nbsp;·&nbsp; ⭐ Star this repo if you found it useful!
</p>
