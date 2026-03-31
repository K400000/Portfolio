# 📁 Practicum Portfolio Project

A personal portfolio website built as part of the **Practicum** course in Academic Year 2.

---

## About This Project

This portfolio website showcases information about **Supasin Khamphayae**, a Computer Science student at Kasetsart University Sriracha Campus. The website displays two main sections:

- **Profile** — Personal information, activities, and social media links
- **Grade Record** — Courses and grades organized by year and semester

---

## Tech Stack

| Technology | Role |
|---|---|
| **Vue 3** | JavaScript framework for building the UI |
| **Vite** | Build tool and development server |
| **JSON Server** | Simulates a REST API from a local JSON file |
| **Bootstrap Icons** | Icon library used throughout the UI |
| **Concurrently** | Runs the dev server and API server simultaneously |

---

## Getting Started

### Install dependencies
```bash
npm install
```

### Run both Frontend and API Server together
```bash
npm run dev:all
```

Or run them separately:
```bash
npm run server   # Start JSON Server at http://localhost:3001
npm run dev      # Start Vite Dev Server at http://localhost:5173
```
