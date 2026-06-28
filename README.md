<h1 align="center">🗺️ Pathfinder — Uninformed Search Visualizer</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Tkinter-GUI-yellow?style=for-the-badge" />
</p>

<p align="center"><b>A desktop application that visualizes how uninformed search algorithms explore a grid step by step, in real time.</b></p>

---

## 📖 Project Explanation

Pathfinder provides an interactive 30×20 grid where users can draw walls, reposition the start and target cells, and watch search algorithms expand their frontier one step at a time. Explored cells, frontier cells, and the final discovered path are each rendered with distinct color coding against a custom dark theme, rather than the default Tkinter look.

## 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/Language-Python-3776AB?style=flat-square&logo=python" />
  <img src="https://img.shields.io/badge/UI-Tkinter-yellow?style=flat-square" />
</p>

## 🧩 Things Used

- **Tkinter** — grid rendering and interactive UI
- **`collections.deque`** — frontier queue for breadth-first style search
- **`heapq`** — priority queue support for cost-based search variants
- **Custom theming** — a dark color palette applied throughout instead of default Tk styling

## 📂 Project Structure

```
.
└── search_code.py    # Grid interface and search algorithm implementations
```

## 🚀 Setup & Usage

```bash
python search_code.py
```

Draw walls by clicking and dragging on the grid, set the start and target positions, then run a search algorithm to watch it animate across the board.

## ⭐ Honest Review

**Strengths:** The interactive, drawable grid is a genuinely nice touch — most student search-algorithm projects just hardcode a maze, but letting the user draw their own walls makes this far more demo-friendly and engaging to show off live.

**Areas for improvement:** The project currently lives in a single file, which makes sense at its current size but would benefit from being split into `grid.py`, `algorithms.py`, and `ui.py` if more algorithms get added later. It would also pair very well with the companion informed-search project — merging both into one repository with a toggle between uninformed and informed modes would tell a more complete story about the search-algorithms unit than two separate thin repositories do.

## 👤 Author

Ayaan Amir — Artificial Intelligence coursework project.

## 📄 License

MIT
