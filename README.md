# AXIOM — AI Atelier

> An interactive artificial intelligence lab in a single web page. Run real search, reasoning, game-playing and learning algorithms, and watch exactly how each one reaches its answer.

**Course:** CS 205 Artificial Intelligence · BS Artificial Intelligence, Semester III
**Event:** CASPAM Website Competition

---

## Overview

Axiom is a hands-on "atelier" (workshop) for artificial intelligence. It has **15 workbenches**, and each one turns a topic from the course into something you can use, change and measure.

- Every algorithm is written **from scratch in plain JavaScript**. It uses no AI or chart libraries.
- The whole website is **one file**, `index.html`. It needs no installation, server or internet connection; only the fonts load online.
- Each lab shows its **reasoning**: the frontier, expanded nodes, fired rules, pruned branches and weight updates, not just the final answer.

## Design

| | |
|---|---|
| Style | Neo-brutalist: dotted paper background, thick black outlines, hard offset shadows |
| Colours | Yellow `#ffcc00`, tomato `#ff5436`, cobalt `#2f5bff`, mint `#2ed3a0` |
| 3D | An isometric "AI city" on the home page, animated isometric blocks on every page, 3D optimization landscapes |
| Layout | Fixed left sidebar, a bento-grid home page, and labs with controls on the left and a "monitor" screen on the right |
| Responsive | Works on desktop, tablet and mobile (the sidebar becomes a menu) |
| Fonts | Archivo, DM Sans, Space Mono |

## Sections

| # | Section | What you can do |
|---|---|---|
| 0 | **Home base** | Isometric 3D city with a walking A* agent, lab directory, rubric scoreboard |
| 1 | **Agents in the wild** | Agent types, PEAS, environment properties, vacuum-world agents, quiz |
| 2 | **Logic & math foundry** | Truth tables, entailment by model checking, Bayes' rule, gradient descent |
| 3 | **Reasoning engine room** | Forward and backward chaining, semantic network inheritance, unification |
| 4 | **Pathfinder arena** | BFS, DFS, UCS, Greedy, A* (3 heuristics), bidirectional BFS, maze generator, comparison table |
| 5 | **Landscape climber** | Hill climbing, random restarts, simulated annealing on a 3D surface and 8-Queens, genetic algorithm for TSP |
| 6 | **Constraint workshop** | Sudoku and Pakistan map colouring using backtracking, MRV, forward checking and AC-3 |
| 7 | **Adversarial arena** | Tic-Tac-Toe with minimax and alpha-beta, Connect Four with depth-limited search |
| 8 | **Neuron forge** | Train a multi-layer neural network live and watch the decision boundary |
| 9 | **Learning bench** | K-means with elbow method, KNN, ID3 decision tree, Naive Bayes |
| 10 | **Pakistan route finder** | A*, Dijkstra and Greedy over 26 Pakistani cities |
| 11 | **PC Doctor diagnosis desk** | Rule-based expert system with certainty factors and explanations |
| 12 | **Ask Axiom tutor bot** | TF-IDF and cosine-similarity retrieval chatbot for AI questions |
| 13 | **Evidence lab** | Seeded experiments with mean ± standard deviation, charts and CSV export |
| 14 | **Field manual & viva prep** | Architecture, algorithm notes and viva questions with answers |
| 15 | **The makers** | Team members and originality statement |

## Rubric coverage (100 marks)

| # | Criterion | Marks | Where it is shown |
|---|---|---|---|
| 1 | Course content and conceptual understanding | 10 | Agents in the wild, tutor bot |
| 2 | Mathematical and logical foundations | 10 | Logic & math foundry |
| 3 | Knowledge representation and reasoning | 10 | Reasoning engine room |
| 4 | Search and optimization algorithms | 10 | Pathfinder arena, Landscape climber |
| 5 | AI algorithm implementation | 10 | Adversarial arena, Constraint workshop |
| 6 | Interactive AI laboratories | 10 | Neuron forge, Learning bench |
| 7 | Visualization and animation | 10 | Step replays, 3D landscape, isometric city |
| 8 | Experimentation and performance evaluation | 10 | Evidence lab |
| 9 | Real-world intelligent applications | 5 | Route finder, PC Doctor, tutor bot |
| 10 | Website design and user experience | 5 | Whole site, responsive sidebar interface |
| 11 | Originality and innovation | 5 | The makers |
| 12 | Documentation, presentation and viva | 5 | Field manual & viva prep, this README |

## Sample results (from the Evidence lab)

| Experiment | Result |
|---|---|
| A* vs UCS on the same grid | A* expanded 332 nodes, UCS 816, both found the optimal cost of 45 |
| 8-Queens, 200 boards | Hill climbing 14.5%, random restarts 100%, simulated annealing about 98.5% |

Results come from seeded runs, so the same seed gives the same numbers.

## How to run

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox).

That is all. To put it online, enable **GitHub Pages**: Settings → Pages → Source: `main` branch, `/ (root)` folder. The site will be at `https://<your-username>.github.io/<repo-name>/`.

## Tech

- HTML5, CSS3 and vanilla JavaScript (ES2020)
- Canvas 2D for all charts, grids and the isometric 3D scenes
- A small hand-written 3D projection engine, seeded random number generator and priority queue
- Hash-based routing, so all 15 sections live in one page

## Team

| Name | Roll number | Role |
|---|---|---|
| _Your name_ | _Roll no._ | _Role_ |
| _Member 2_ | _Roll no._ | _Role_ |
| _Member 3_ | _Roll no._ | _Role_ |

**Instructor:** _Teacher's name_

---

Made for CS 205 Artificial Intelligence · CASPAM Website Competition
