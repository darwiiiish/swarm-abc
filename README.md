# Artificial Bee Colony (ABC) Simulation

An interactive, visually rich simulation of the **Artificial Bee Colony (ABC)** metaheuristic optimization algorithm, developed as a web-based educational tool. 

Developed by: **Abdelrahman Mamdouh** (ID: 221010901)

---

## 🐝 Project Overview

This project simulates the foraging behavior of honeybees to solve optimization problems. It provides a real-time, interactive environment where users can observe how decentralized, collective intelligence emerges from simple, role-based bee agents. 

The simulation visualizes the exploration of food sources (flowers) by a colony divided into **Scouts**, **Employed Bees**, and **Onlookers**, utilizing the core mathematical principles of the ABC algorithm proposed by Derviş Karaboğa in 2005.

---

## 🎨 Key Features

- **Interactive Environment:** Click anywhere on the garden canvas to plant new flowers (food sources) with randomized nectar capacities.
- **Role Visualization:** Bees are color-coded and highlighted with distinctive glow effects according to their active roles:
  - <span style="color: #f43f5e; font-weight: bold;">■ Scout Bees (Exploring):</span> Magenta glow.
  - <span style="color: #f59e0b; font-weight: bold;">■ Employed Bees (Working):</span> Gold/Orange glow.
  - <span style="color: #0ea5e9; font-weight: bold;">■ Onlooker Bees (Watching):</span> Cyan/Blue glow.
- **Wiggle Dance Communication:** Bees returning with high-quality nectar perform a visual "wiggle dance" (figure-eight motion) at the hive, with duration and intensity proportional to the source quality.
- **Dynamic Parameter Controls:**
  - **Bee Population:** Adjust the number of active bee agents in real-time (10 to 300).
  - **Limit (Depletion Threshold):** Define how many foraging cycles a food source can endure without improvement before it is abandoned.
  - **Simulation Speed:** Accelerate or decelerate the simulation rate (1x to 10x).
- **Comprehensive Dashboard:** Monitor current best nectar values, iteration counts, active logs, and hive storage progression.
- **Embedded Educational Guide:** Access `explanation.html` directly to explore the underlying biological inspiration, mathematical equations, and standard pseudocode with beautiful math rendering (KaTeX).

---

## 🛠️ Technology Stack

- **Frontend:** Plain HTML5, CSS3 (Vanilla), and JavaScript (ES6+).
- **Rendering:** HTML5 Canvas API for 60fps agent animations.
- **Typography & Icons:** Google Fonts (Outfit, Lexend, Fira Code) & Lucide Icons.
- **Mathematics:** KaTeX (for LaTeX formula rendering in the explanation page).

---

## 🗂️ Project Structure

```bash
ABC/
├── assets/
│   ├── bee.png                # Bee sprite sheet/asset
│   ├── bunch_of_flowers.png   # Flower source visual
│   ├── garden.png             # Canvas background pattern
│   └── hive.png               # Hive location visual
├── abc.js                     # Algorithmic states, Bee & Flower classes, simulation loop
├── index.html                 # Main user interface and control panels
├── style.css                  # UI styling (dark theme, glassmorphic layout)
├── explanation.html           # In-depth mathematical and algorithmic explanation
└── README.md                  # Project documentation (this file)
```

---

## 📐 The ABC Algorithm in the Simulation

### 1. The Three Bee Phases
- **Employed Phase:** Assigned to a specific flower. They gather nectar and perform a **Neighborhood Search** (local exploitation) near their assigned flower using the formula:
  $$V_{ij} = X_{ij} + \phi(X_{ij} - X_{kj})$$
  *(where $X_i$ is the active source, $X_k$ is a random neighbor, and $\phi$ is a random value in $[-1, 1]$)*.
- **Onlooker Phase:** Wait at the hive and select food sources dynamically. They observe the "dancers" and choose a source using a **roulette wheel selection** weighted by the squared nectar quality.
- **Scout Phase:** If a flower's depletion counter exceeds the user-defined **Limit** parameter without finding more nectar, it is abandoned. The Employed bee becomes a Scout, exploring the canvas randomly for new food sources.

### 2. Algorithmic Mapping
- **Food Source Position** $\rightarrow$ Coordinates $(x, y)$ on the canvas.
- **Nectar Amount** $\rightarrow$ Objective function value / Candidate solution fitness.
- **Wiggle Dance** $\rightarrow$ Communication of solution quality to onlooker agents.

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/darwiiiish/swarm-abc.git
   ```
2. Navigate to the project directory:
   ```bash
   cd ABC
   ```
3. Open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge) to run the simulation locally.

*Note: Since the canvas loads local images from the `assets/` directory, opening `index.html` directly in the browser (`file:///` protocol) works perfectly. No local server is required.*
