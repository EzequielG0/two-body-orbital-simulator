# Classical Two-Body Orbital Simulator (RK4)

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Interactive_Animation-11557C)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-4B8BBE)

An interactive desktop simulator written in Python that solves and animates classical Newtonian two-body trajectories from arbitrary polar boundary conditions using a custom **4th-order Runge–Kutta (RK4)** integrator. The application supports both **conservative Keplerian orbits** (circular, elliptical, parabolic, and hyperbolic) and a **dissipative spiral-collapse regime** under linear drag, accompanied by real-time conservation diagnostics and a 14-page analytical derivation report.

> **Demo Previews** *(upload your screenshots to the `figures/` folder)*
>
> ![Elliptical Orbit Simulation](figures/elliptical_orbit.png)
> ![Spiral Collapse Simulation](figures/spiral_collapse.png)

---

## Key Features

* **Boundary-Value Orbit Reconstruction:** Computes eccentricity ($\varepsilon$), semi-latus rectum ($p$), specific angular momentum ($l$), specific energy ($e$), and the exact sign of the initial radial velocity $v_r(0)$ directly from two user-supplied polar points $(r_1, \theta_1)$ and $(r_2, \theta_2)$.
* **Automatic Conic Classification:** Analytically identifies circular ($\varepsilon \approx 0$), elliptical ($0 < \varepsilon < 1$), parabolic ($\varepsilon \approx 1$), and hyperbolic ($\varepsilon > 1$) trajectories prior to integration.
* **Custom 4th-Order Runge–Kutta Integrator:** Built from scratch in NumPy with heuristic time-step ($\Delta t$) and duration ($t_{\max}$) adaptation based on Kepler's third law (bound orbits) or escape kinematics (unbound orbits).
* **Two Simulation Regimes:**
  * **Standard (Conservative):** 3D state space $(r, v_r, \theta)$ with real-time tracking of relative energy drift ($\Delta E / E_0$) and angular momentum drift ($\Delta l / l$), plus automatic surface-impact and escape detection.
  * **Spiral Collapse (Dissipative):** 4D state space $(r, v_r, \theta, l)$ with linear drag $\vec{F}_{\text{drag}} = -b m \vec{v}$ calibrated to collapse in a target number of revolutions $N$, rendered with a time-gradient trajectory (`LineCollection`) and compared directly against the analytical decay $l(t)/l_0 = e^{-bt}$.
* **Interactive 5-Panel GUI:** Dark-themed Tkinter + Matplotlib interface allowing selection between the **Sun** ($M_\odot$, distances in AU) and **Earth** ($M_\oplus$, distances in $R_\oplus$), live telemetry logging, animated phase markers across all plots, and one-click replay or reconfiguration.

---

## Physical & Mathematical Model

### 1. Boundary-Value Reconstruction
Given two points $(r_1, \theta_1)$ and $(r_2, \theta_2)$ lying on the conic section $r(\theta) = \dfrac{p}{1 + \varepsilon \cos\theta}$, the orbital parameters are recovered algebraically:

$$\varepsilon = \frac{r_2 - r_1}{r_1 \cos\theta_1 - r_2 \cos\theta_2}, \qquad p = r_1 (1 + \varepsilon \cos\theta_1)$$

$$l = \sqrt{p G M}, \qquad e = \frac{G^2 M^2}{2 l^2}\left(\varepsilon^2 - 1\right)$$

The magnitude of the initial radial velocity follows from specific energy conservation, while its sign is resolved unambiguously from the sign of $\left.\frac{dr}{d\theta}\right\vert{}_{\theta_1}$:

$$v_r(0) = \pm \sqrt{2e + \frac{2GM}{r_1} - \frac{l^2}{r_1^2}}, \qquad \frac{dr}{d\theta} = \frac{p\,\varepsilon\sin\theta}{(1 + \varepsilon\cos\theta)^2}$$

### 2. Conservative Equations of Motion (3D State)
In polar coordinates, reducing to quantities per unit mass ($e = E/m$, $l = L/m$), the autonomous first-order ODE system integrated by RK4 is:

$$\dot{r} = v_r, \qquad \dot{v}_r = \frac{l^2}{r^3} - \frac{GM}{r^2}, \qquad \dot{\theta} = \frac{l}{r^2}$$

### 3. Dissipative Spiral Collapse (4D State)
Introducing a linear drag force $\vec{F}_{\text{drag}} = -b m \vec{v}$ breaks angular momentum conservation ($\tau/m = -b l$), extending the state vector to $\mathbf{s} = (r, v_r, \theta, l)^\top$:

$$\dot{r} = v_r, \qquad \dot{v}_r = \frac{l^2}{r^3} - \frac{GM}{r^2} - b v_r, \qquad \dot{\theta} = \frac{l}{r^2}, \qquad \dot{l} = -b l$$

In the near-circular limit, the damping coefficient $b$ is calibrated automatically so that the trajectory decays from $r_1$ to $r_{\text{collapse}}$ in approximately $N$ initial orbital periods $T_0 = 2\pi\sqrt{r_1^3/(GM)}$:

$$b = \frac{\ln(r_1 / r_{\text{collapse}})}{2 N T_0}$$

---

## Numerical Validation

Conservation of both specific energy $e$ and specific angular momentum $l$ is monitored continuously across every conservative run. In the reference elliptical Earth orbit ($r_1 = 2\,R_\oplus, \theta_1 = 46^\circ$; $r_2 = 4\,R_\oplus, \theta_2 = 120^\circ$; $\varepsilon = 0.59009$), the relative energy drift remains at the $\sim 10^{-12}\%$ level throughout the full integration, consistent with the global $\mathcal{O}(h^4)$ accuracy of RK4. In dissipative mode, simulated $l(t)/l_0$ curves match the exact analytical exponential decay $e^{-bt}$.

---

## Getting Started

### Prerequisites
* Python 3.9 or higher (with `tkinter`, included by default in standard Python distributions)
* `numpy`
* `matplotlib`

### Installation & Run
```bash
git clone [https://github.com/EzequielG0/two-body-orbital-simulator.git](https://github.com/EzequielG0/two-body-orbital-simulator.git)
cd two-body-orbital-simulator
pip install -r requirements.txt
python Orbitas.py
```

### Sample Test Cases
Try these boundary conditions inside the GUI to explore each regime:

| Regime | Central Body | Mode | $r_1$ | $\theta_1$ | $r_2$ | $\theta_2$ | Expected Result |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Circular** | Sun (AU) | Standard | `1.0` | `0` | `1.0` | `90` | $\varepsilon = 0.000$ |
| **Elliptical** | Earth ($R_\oplus$) | Standard | `2.0` | `46` | `4.0` | `120` | $\varepsilon \approx 0.590$ |
| **Parabolic** | Sun (AU) | Standard | `1.0` | `0` | `2.0` | `90` | $\varepsilon = 1.000$ |
| **Hyperbolic** | Sun (AU) | Standard | `1.0` | `0` | `2.5` | `90` | $\varepsilon = 1.500$ |
| **Spiral Collapse** | Earth ($R_\oplus$) | Spiral ($N=5$) | `4.0` | `0` | `4.0` | `90` | Decays to surface impact in ~5 orbits |

---

## Repository Structure

```text
two-body-orbital-simulator/
├── Orbitas.py                                           # Core RK4 physics engine & Tkinter/Matplotlib GUI
├── requirements.txt                                     # Python dependencies (numpy, matplotlib)
├── docs/
│   └── Proyecto_de_Mecanica_Clasica_Ezequiel_Final.pdf  # Full 14-page analytical & numerical report (Spanish)
├── figures/
│   ├── elliptical_orbit.png                             # Screenshot of conservative elliptical simulation
│   └── spiral_collapse.png                              # Screenshot of dissipative spiral simulation
└── README.md
```

---

## Technical Report

The complete analytical derivation—starting from the polar Hamiltonian, Hamilton's equations, Binet's transformation, conic classification, RK4 convergence analysis, and the dissipative extension—is included in [`docs/Proyecto_de_Mecanica_Clasica_Ezequiel_Final.pdf`](docs/Proyecto_de_Mecanica_Clasica_Ezequiel_Final.pdf).

---

## Author

**Martin Ezequiel Guerrero Guamán**  
B.S. in Physics & Mathematics — Universidad San Francisco de Quito (USFQ)  
Course: *FIS 3003 Classical Mechanics* (Prof. Carlos Marín)
