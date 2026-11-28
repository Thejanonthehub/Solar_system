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
  <img src="https://img.shields.io/badge/Matplotlib-11557C" alt="Matplotlib">
  <img src="https://img.shields.io/badge/method-N--body%20%C2%B7%20Verlet-orange" alt="N-body Verlet">
  <img src="https://img.shields.io/badge/units-SI-blueviolet" alt="SI units">
  <img src="https://img.shields.io/badge/license-see%20LICENSE-lightgrey" alt="License">
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-bodies-simulated">Bodies</a> •
  <a href="#-how-it-works">How it works</a> •
  <a href="#-code-structure">Code structure</a> •
  <a href="#-getting-started">Getting started</a> •
  <a href="#%EF%B8%8F-settings">Settings</a> •
  <a href="#%EF%B8%8F-limitations">Limitations</a>
</p>

---

## ✨ Overview

This project steps the solar system forward in time using **Newton's law of
universal gravitation** and the **Verlet integration** method. Every body pulls
on every other body (a full *N-body* calculation), and the stored trajectories
are plotted at the end.

The model includes the **Sun, seven planets (Venus → Neptune) and the dwarf planet Pluto**.
Mercury is left out: its orbit is so short and fast that it would need a much
smaller time step than the rest of the system.

<p align="center">
  <img src="solar_system_orbits.gif" alt="Animated planetary orbits" width="420">
  <br>
  <sub>🎞️ Orbits from this project's model with <code>num_steps</code> raised to 16 000 (≈ 254 years), so even Pluto completes an orbit.
  All bodies start lined up on the x-axis, exactly as set in <code>config.py</code>.
  Distance from the Sun is drawn on a √r scale so inner and outer orbits fit in one view.</sub>
</p>

---

## 🌍 Bodies simulated

Initial conditions as set in `config.py` (every body starts on the +x axis and moves in the +y direction):

| | Body | Mass (×10²⁴ kg) | Start distance from Sun (×10⁹ m) | Start speed (km/s) |
|:-:|:--|--:|--:|--:|
| ☀️ | Sun     | 1 989 000 | 0 | 0 |
| 🟡 | Venus   | 4.87   |   108.2 | 35.0 |
| 🔵 | Earth   | 5.972  |   149.6 | 29.8 |
| 🔴 | Mars    | 0.642  |   228.0 | 24.1 |
| 🟠 | Jupiter | 1 898  |   778.5 | 13.1 |
| 🟤 | Saturn  | 568    | 1 432.0 |  9.7 |
| 🩵 | Uranus  | 86.8   | 2 867.0 |  6.8 |
| 🔷 | Neptune | 102    | 4 515.0 |  5.4 |
| 🪨 | Pluto *(dwarf planet)* | 0.0130 | 5 906.4 | 4.7 |
| ⚪ | ~~Mercury~~ | — | — | *not simulated* |

---

## 🧮 How it works

**1. Gravity.** The acceleration of each body is the sum of the pulls from all the others:

$$
\vec{a}_i = \sum_{j \neq i} \frac{G\,m_j\,(\vec{r}_j - \vec{r}_i)}{\lvert \vec{r}_j - \vec{r}_i \rvert^{3}},
\qquad G = 6.674 \times 10^{-11}\ \mathrm{N\,m^2\,kg^{-2}}
$$

**2. Verlet integration.** Positions are advanced with the position-Verlet scheme:

$$
\text{first step:}\quad \vec{r}_1 = \vec{r}_0 + \vec{v}_0\,\Delta t + \tfrac{1}{2}\,\vec{a}_0\,\Delta t^2
$$

$$
\text{every later step:}\quad \vec{r}_{n+1} = 2\,\vec{r}_n - \vec{r}_{n-1} + \vec{a}_n\,\Delta t^2
$$

**3. The main loop** (`main.py`) repeats these steps `num_steps` times:

```mermaid
flowchart LR
    A["📍 Store initial<br/>positions<br/><sub>Pos.pos1</sub>"] --> B["🧲 Initial<br/>accelerations<br/><sub>Acc.acceleration</sub>"]
    B --> C["📍 New positions<br/>(Verlet)<br/><sub>Pos.pos2</sub>"]
    C --> D["🧲 New<br/>accelerations"]
    D --> E["💨 Update<br/>velocities<br/><sub>Vel.velo</sub>"]
    E --> F["💾 Save positions<br/><sub>Pos.pos3</sub>"]
    F --> G{"⏱️ All steps<br/>done?"}
    G -- No --> C
    G -- Yes --> H["📈 Plot<br/>trajectories<br/><sub>Plot.plt</sub>"]
```

---

## 🧩 Code structure

```mermaid
flowchart TD
    M["▶️ main.py<br/><sub>runs the time loop</sub>"]
    C["⚙️ config.py · Init<br/><sub>constants, masses,<br/>initial positions & velocities</sub>"]
    A["🧲 acc_cal.py · Acc, Acc2<br/><sub>gravitational acceleration</sub>"]
    P["📍 position.py · Pos<br/><sub>Verlet position update<br/>& storage</sub>"]
    V["💨 velocity.py · Vel<br/><sub>velocity update</sub>"]
    G["📈 plotting.py · Plot<br/><sub>draws the trajectories</sub>"]
    C --> A & P & V
    M --> A & P & V & G
```

```
Solar_system/
├── main.py                    # ▶️ entry point – run this file
├── config.py                  # ⚙️ G, Δt, num_steps, masses, initial positions & velocities
├── acc_cal.py                 # 🧲 pairwise gravitational acceleration on each body
├── position.py                # 📍 Verlet position update + stores the trajectory
├── velocity.py                # 💨 velocity update  v ← v + a·Δt
├── plotting.py                # 📈 plots the stored trajectories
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

---

## ⚙️ Settings

All settings live in `config.py`:

| Setting | Default | Meaning |
|:--|--:|:--|
| `dt` | `500000` s | time step (≈ 5.8 days) |
| `num_steps` | `365` | number of steps → total ≈ **5.8 years** |
| `G` | `6.67430e-11` | gravitational constant (SI) |

With the defaults, the inner planets complete several orbits but the outer ones
only trace part of theirs. Increase `num_steps` to see full orbits:

| To complete one orbit of… | Jupiter | Saturn | Uranus | Neptune | Pluto |
|:--|--:|--:|--:|--:|--:|
| `num_steps` needed (with `dt = 500000`) | ~750 | ~1 860 | ~5 300 | ~10 400 | ~15 700 |

> 💡 A smaller `dt` gives more accurate orbits (especially for Venus and Earth) but needs more steps.

---

## ⚠️ Limitations

- 🔸 **Simplified start** — all bodies begin lined up on the x-axis with near-circular speeds, not at their real positions for a calendar date.
- 🔸 **Flat orbits** — vectors are 3-D, but every body starts with z = 0, so all motion stays in one plane (orbital tilts are ignored).
- 🔸 **Slow drift** — the Sun starts at rest, so the whole system slowly drifts as the planets pull on it.
- 🔸 **Gravity only** — moons, asteroids and relativistic effects are not included; Mercury is excluded.
- 🔸 **Numerical error** — small errors build up each step; a larger `dt` makes orbits drift faster.

---

## 📜 License

This project is released under the terms in the [LICENSE](LICENSE) file.

<p align="center">
  <br>
  Made with ❤️ and Python &nbsp;·&nbsp; ⭐ Star this repo if you found it useful!
</p>
