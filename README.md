# GridGuard: Intelligent Karachi Power Grid Fault Detection & Restoration Simulator

[![C++17](https://img.shields.io/badge/Backend-C%2B%2B17%20%7C%20Winsock2-00599C?style=flat&logo=c%2B%2B)](https://en.cppreference.com/)
[![React](https://img.shields.io/badge/Frontend-React%2018%20%7C%20TypeScript-61DAFB?style=flat&logo=react)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Bundler-Vite%205-646CFF?style=flat&logo=vite)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/UI-Tailwind%20CSS-38B2AC?style=flat&logo=tailwind-css)](https://tailwindcss.com/)
[![Leaflet](https://img.shields.io/badge/Mapping-Leaflet%20%7C%20OpenStreetMap-199900?style=flat&logo=leaflet)](https://leafletjs.com/)
[![Tests](https://img.shields.io/badge/DSA%20Tests-14%2F14%20Passing-22C55E)](tests/test_suite.cpp)

**GridGuard (Karachi Edition)** is a full-stack electricity distribution fault detection, triage, and crew-restoration simulator built with a **manual Data Structures & Algorithms (DSA) C++17 backend** and a **React + TypeScript operations dashboard**.

It models **Karachi, Pakistan** across **44 verified geographical locations**, **61 simulated transmission lines**, and an interconnected arterial road network. Every core data structure and algorithm in the C++ engine is handcrafted from scratch using raw pointers, linked nodes, and dynamically resized arrays—without relying on STL containers (`std::vector`, `std::queue`, `std::stack`, `std::priority_queue`, `std::map`, or `std::sort`).

---

## Table of Contents

1. [Key Features](#1-key-features)
2. [Karachi Grid Topology](#2-karachi-grid-topology)
3. [Custom Data Structures & Algorithms](#3-custom-data-structures--algorithms)
4. [Full-Stack Architecture](#4-full-stack-architecture)
5. [Project Structure](#5-project-structure)
6. [Getting Started & Running](#6-getting-started--running)
7. [Dashboard Pages & Console Menu](#7-dashboard-pages--console-menu)
8. [REST API Reference](#8-rest-api-reference)
9. [Automated Verification Tests](#9-automated-verification-tests)
10. [Documentation](#10-documentation)

---

## 1. Key Features

* **Real Karachi Geo-Model:** Simulates 44 real municipal facilities and neighborhoods with actual latitude/longitude coordinates, realistic population weights, and mixed redundant loops + single radial feeders.
* **Zero-STL Algorithmic Engine:** Custom implementations of `Graph`, `RoadNetwork`, `CircularQueue`, `ArrayStack`, `MaxHeap`, `HashTable`, `DoublyLinkedList`, `CustomVector`, 5 sorting algorithms, and 2 search algorithms.
* **Live Grid Connectivity Analysis (BFS & DFS):** Detects which facilities lose power immediately after any line fails, distinguishing isolated outages from lines protected by redundant feeds.
* **Emergency Triage Priority Scoring (Max-Heap):** Automatically ranks outages so hospitals and high-impact sectors get repaired first:
  $$\text{Priority Score} = (\text{Severity} \times 10) + (\text{Critical Facilities Affected} \times 20) + \frac{\text{Population Affected}}{100} + (\text{Outage Duration} \times 2)$$
* **Optimal Dispatch Routing (Dijkstra):** Computes minimum travel-time routes along Karachi road arteries (Shahrah-e-Faisal, University Road, Korangi Road, Lyari Expressway corridors, etc.).
* **Reversible Simulation & Audit Ledger:** Every failure and restoration pushes an inverse checkpoint onto a custom LIFO `ArrayStack` for instant Undo, while recording chronological events in a `DoublyLinkedList`.
* **Full-Stack Web Dashboard + Console CLI:** Run as a full-stack web application (`GridGuardServer.exe` + React/Leaflet dark-mode operations UI with live C++ sorting/search endpoints) or as a standalone interactive C++ terminal simulator.

---

## 2. Karachi Grid Topology

| Category | Count | Examples |
| :--- | :---: | :--- |
| **Simulated Supply Hubs** | 4 | Central (PECHS / Shahrah-e-Faisal), West (SITE), East (Malir), South (Clifton) |
| **Simulated Substations** | 4 | Saddar, Gulshan-e-Iqbal, Korangi, North Nazimabad |
| **Hospitals** | 8 | JPMC, Aga Khan University Hospital, Indus Hospital, Civil Hospital, Liaquat National, South City, SIUT, Abbasi Shaheed |
| **Universities** | 7 | FAST-NUCES, NED University, University of Karachi (KU), IBA, Habib University, Dow University (Ojha), Bahria University |
| **Residential Sectors** | 14 | Gulshan-e-Iqbal, Gulistan-e-Jauhar, North Nazimabad, FB Area, Clifton, DHA, Saddar, Malir, Korangi, Landhi, PECHS, Nazimabad, Lyari, Shah Faisal |
| **Commercial & Industrial** | 7 | Saddar Commercial, Tariq Road, Clifton Commercial, Korangi Industrial (KIA), SITE, Landhi Industrial (LIA), Port Qasim |
| **Total** | **44** | Connected by **61 power lines** and a weighted **Karachi road network** |

---

## 3. Custom Data Structures & Algorithms

| Component | Implementation | Role in GridGuard | Time Complexity |
| :--- | :--- | :--- | :---: |
| **Graph** ([Graph.h](include/Graph.h), [Graph.cpp](src/Graph.cpp)) | Manual adjacency list (`AdjEdgeNode*`) + `CustomVector<PowerLine>` | Power distribution topology & operational line toggles | $O(V + E)$ traversal |
| **Road Network** ([RoadNetwork.h](include/RoadNetwork.h), [RoadNetwork.cpp](src/RoadNetwork.cpp)) | Weighted adjacency list (`RoadEdgeNode*`) | Ground travel-time corridors for repair trucks | $O(V^2 + E)$ Dijkstra |
| **Circular Queue** ([CircularQueue.h](include/CircularQueue.h)) | Contiguous array with modulo wraparound | Powers BFS reachability analysis in `Graph::runBFS` | $O(1)$ enqueue/dequeue |
| **Max-Heap** ([MaxHeap.h](include/MaxHeap.h)) | Dynamic binary heap (`heapifyUp`, `heapifyDown`) | Prioritizes emergency repairs by triage score | $O(\log n)$ insert/extract |
| **Hash Table** ([HashTable.h](include/HashTable.h)) | Separate chaining (`HashNode**` buckets + djb2/modulo hash) | Fast record storage and lookup for locations & faults | $O(1)$ avg lookup |
| **Doubly Linked List** ([DoublyLinkedList.h](include/DoublyLinkedList.h)) | Bidirectional `DNode` (`prev`, `next`) | Forward & reverse chronological incident log | $O(1)$ append, $O(n)$ scan |
| **Array Stack** ([ArrayStack.h](include/ArrayStack.h)) | Contiguous dynamic array stack ($2\times$ resize) | LIFO undo history (`UndoAction`) | $O(1)$ amortized push/pop |
| **Custom Vector** ([CustomVector.h](include/CustomVector.h)) | Dynamic resizing array with Rule-of-Three memory management | Replaces `std::vector` for power lines, BFS/DFS, and routes | $O(1)$ amortized append |
| **Sorting Suite** ([Sorting.h](include/Sorting.h), [Sorting.cpp](src/Sorting.cpp)) | Bubble, Selection, Insertion, Quick, and Merge Sort | Sorts fault records by Priority, Severity, Population, Duration, or ID | $O(n^2)$ / $O(n \log n)$ |
| **Search Suite** ([SearchAlgorithms.h](include/SearchAlgorithms.h)) | Linear Search & Binary Search + step counter | Compares $O(n)$ unsorted scan vs. $O(\log n)$ sorted search | $O(n)$ / $O(\log n)$ |

> **Note:** [Queue.h](include/Queue.h) and [Stack.h](include/Stack.h) also contain manual singly-linked list implementations retained for reference (`Stack.h` defines `UndoAction`), while active simulation paths use `CircularQueue` and `ArrayStack`.

---

## 4. Full-Stack Architecture

```
+-------------------------------------------------------------------------+
|                    Browser (React 18 + TypeScript)                      |
|         http://localhost:5173 (Dev)  |  http://localhost:8081 (Prod)    |
+------------------------------------+------------------------------------+
                                     |
         +---------------------------+---------------------------+
         | Dev Mode: Vite Proxy (/api -> :8081)                  | Prod Mode: Direct Same-Origin
         v                                                       v
+-------------------------------------------------------------------------+
|              C++ HTTP Backend — GridGuardServer (Port 8081)             |
|                   [src/server_main.cpp + GridGuardServer.cpp]           |
|                                                                         |
|  GET  /api/health            GET  /api/network-state                    |
|  GET  /api/sort-faults       GET  /api/search-fault                     |
|  POST /api/simulate-failure  POST /api/process-repair  POST /api/undo   |
|  GET  /* (serves frontend/dist/ in single-port production mode)         |
+------------------------------------+------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
|                 Simulation Engine [src/Simulation.cpp]                  |
|      (Also runnable standalone via Console CLI: main.cpp)               |
+--------------------+-------------------------------+--------------------+
                     |                               |
                     v                               v
     Graph / BFS / DFS / Dijkstra        MaxHeap / HashTable / UndoStack
     CustomVector<T> / CircularQueue     Sorting (5x) / SearchAlgorithms
```

* **Live Backend Mode (`LIVE_CPP`):** All failures, repairs, undo actions, fault sorting (`Sorting.cpp`), and fault ID search comparisons (`SearchAlgorithms.h`) execute directly inside the C++ backend and stream JSON to the dashboard.
* **Offline Fallback (`SYNCED_LOCAL`):** If the C++ server is stopped, `frontend/src/services/api.ts` falls back to a synchronized TypeScript simulation mirror and indicates the active engine in the sidebar and telemetry bar.

---

## 5. Project Structure

```
dsa-project/
├── include/                    # C++ headers (custom DSA classes, models, server, Simulation)
├── src/                        # C++ implementations
│   ├── Graph.cpp               # Adjacency-list grid graph, BFS, recursive DFS
│   ├── RoadNetwork.cpp         # Karachi arterial road graph & Dijkstra shortest path
│   ├── Sorting.cpp             # Bubble, Selection, Insertion, Quick, and Merge Sort
│   ├── Simulation.cpp          # Core simulation engine, triage, & JSON serializers
│   ├── GridGuardServer.cpp     # Winsock2 HTTP REST API & static file server
│   └── server_main.cpp         # Backend server entry point
├── tests/
│   └── test_suite.cpp          # 14 automated verification tests
├── frontend/                   # React 18 + TypeScript + Tailwind + Leaflet dashboard
│   ├── src/
│   │   ├── components/         # KarachiMap, Sidebar, Header, Modals, NetworkInspectorPanel
│   │   ├── pages/              # Overview, PowerNetwork, FaultManagement, RepairScheduling, History, Settings
│   │   ├── services/api.ts     # Backend REST client + synchronized local fallback
│   │   ├── data/initialData.ts # Karachi coordinates, lines, and road definitions
│   │   └── types/index.ts      # TypeScript interfaces
│   ├── package.json
│   └── vite.config.ts          # Dev proxy (/api -> localhost:8081)
├── docs/                       # DSA architecture & test documentation
│   ├── DSA_Explanation.md
│   ├── MANUAL_DSA_IMPLEMENTATIONS.md
│   └── Test_Cases.md
├── main.cpp                    # Standalone C++ console application (Menu Options 1–24)
├── Makefile                    # Targets: all, dev, server, console, test, clean
├── CMakeLists.txt              # CMake configuration
├── compile.bat                 # Compiles GridGuard.exe & test_suite.exe
├── start-dev.bat               # One-click launcher for full-stack development
├── build-production.bat        # Builds C++ server + React production bundle
└── HOW_TO_RUN.md               # Detailed setup & troubleshooting guide
```

---

## 6. Getting Started & Running

### Prerequisites
* **C++ Compiler:** `g++` (MinGW-w64 / GCC 9+ with C++17 support and Winsock2 `-lws2_32` on Windows)
* **Node.js:** v18.0+ and **npm** v9.0+

---

### Mode 1: One-Click Full-Stack Development (Recommended)

From the repository root, run:
```bat
start-dev.bat
```
This compiles `bin/GridGuardServer.exe`, installs frontend packages if needed, starts the C++ backend on **http://localhost:8081**, and starts Vite on **http://localhost:5173**.

Open **http://localhost:5173** in your browser.

---

### Mode 2: Manual Two-Terminal Setup

**Terminal 1 — C++ Backend Server:**
```powershell
if (-not (Test-Path bin)) { New-Item -ItemType Directory bin }
g++ -std=c++17 -O2 -Wall -Iinclude src/Graph.cpp src/RoadNetwork.cpp src/Simulation.cpp src/Sorting.cpp src/GridGuardServer.cpp src/server_main.cpp -o bin/GridGuardServer.exe -lws2_32
.\bin\GridGuardServer.exe
```

**Terminal 2 — React Frontend:**
```powershell
cd frontend
npm install
npm run dev
```
Open **http://localhost:5173**.

---

### Mode 3: Single-Port Production Deployment

Compile the C++ server and bundle React static assets into `frontend/dist/`:
```bat
build-production.bat
bin\GridGuardServer.exe
```
Open **http://localhost:8081** — the C++ server serves both the React dashboard and all `/api/*` endpoints from one port.

---

### Mode 4: Standalone C++ Console Application

Run the full 24-option DSA simulator in the terminal without the web UI:
```powershell
if (-not (Test-Path bin)) { New-Item -ItemType Directory bin }
g++ -std=c++17 -O2 -Wall -Iinclude main.cpp src/Graph.cpp src/RoadNetwork.cpp src/Simulation.cpp src/Sorting.cpp -o bin/GridGuard.exe
.\bin\GridGuard.exe
```
*(Or run `.\compile.bat` / `make console`.)*

---

## 7. Dashboard Pages & Console Menu

### Web Dashboard Pages
* **Overview:** Live grid health score, KPI cards, Network Health Distribution donut chart, and incident activity timeline.
* **Karachi Map:** Interactive dark-mode Leaflet map with live line status, pulsing disconnected nodes, one-click failure simulation, and Dijkstra route overlays.
* **Power Network:** Visual node-edge topology inspector (`@xyflow/react`) for toggling and inspecting lines.
* **Fault Management:** Displays registered faults sorted live by your C++ `Sorting.cpp` engine (choose **Quick**, **Merge**, **Insertion**, **Selection**, or **Bubble Sort** and click any column header), plus live C++ `SearchAlgorithms.h` Linear vs. Binary step diagnostics when searching by Fault ID.
* **Repair Scheduling:** Inspects the priority triage queue and dispatches repair crews along shortest Dijkstra routes.
* **Incident History:** Chronological audit ledger with Undo support.
* **Settings:** System diagnostics and simulation reset controls.

### Console Menu Highlights (`main.cpp`)
* `1–5`: View network/locations, simulate power line failure, inspect outages & critical facilities
* `6–9`: View Max-Heap priority queue, process next repair (Dijkstra + restore), view all fault records
* `10–11`: Hash Table $O(1)$ lookup for Locations & Faults (`22` displays collision bucket diagnostics)
* `12`: Sort fault records using any of the 5 manual sorting algorithms
* `13–15, 23`: View Doubly Linked List history forward/backward, Undo last operation, inspect ArrayStack
* `16–19`: Run BFS (`CircularQueue`), recursive DFS, connectivity check, manual restoration
* `24`: Compare Linear Search vs. Binary Search comparison counts by Fault ID

---

## 8. REST API Reference

| Method | Endpoint | Description |
| :---: | :--- | :--- |
| `GET` | `/api/health` | Backend liveness check |
| `GET` | `/api/network-state` | Full serialized state (locations, lines, faults, history, stats) |
| `GET` | `/api/sort-faults?algo=quick&criterion=priorityScore&asc=false` | Sorts fault records in C++ (`Sorting.cpp`). `algo`: `bubble`, `selection`, `insertion`, `quick`, `merge` (or `1`–`5`). `criterion`: `priorityScore`, `severity`, `population`, `duration`, `faultId`. |
| `GET` | `/api/search-fault?id=101` | Runs C++ Linear & Binary search (`SearchAlgorithms.h`) and returns match + comparison counts |
| `POST` | `/api/simulate-failure` | Body: `{"lineId": 48, "severity": 2, "durationMinutes": 45}` |
| `POST` | `/api/process-repair` | Body: `{"faultId": -1}` (`-1` extracts max from `MaxHeap`) |
| `POST` | `/api/undo` | Pops `ArrayStack` and reverses the latest reversible operation |

---

## 9. Automated Verification Tests

Compile and run the 14-test academic verification suite:

```powershell
g++ -std=c++17 -O2 -Wall -Iinclude tests/test_suite.cpp src/Graph.cpp src/RoadNetwork.cpp src/Simulation.cpp src/Sorting.cpp -o bin/test_suite.exe
.\bin\test_suite.exe
```

**Verified Test Coverage (14/14 Passing):**
1. Karachi baseline full-grid connectivity (44/44 online)
2. Radial line failure isolation (Malir Line #48)
3. Redundant feed resilience (Aga Khan University Hospital dual feed)
4. Critical hospital isolation & priority elevation (South City Hospital Line #25)
5. Multi-fault `MaxHeap` extraction order
6. Post-repair power restoration & connectivity recovery
7. `ArrayStack` LIFO undo reversal
8. Dijkstra shortest road route calculation across Karachi arteries
9. `HashTable` separate-chaining collision handling
10. `DoublyLinkedList` forward and backward traversal
11. `CircularQueue` FIFO wraparound behavior
12. `ArrayStack` LIFO & dynamic resizing
13. All 5 manual sorting algorithms + Linear & Binary search verification
14. `HashTable` node deletion inside a collision chain without breaking neighbors

---

## 10. Documentation

* **[HOW_TO_RUN.md](HOW_TO_RUN.md)** — Full setup, troubleshooting, and endpoint examples
* **[docs/DSA_Explanation.md](docs/DSA_Explanation.md)** — Detailed explanations of the custom data structures and scoring logic
* **[docs/MANUAL_DSA_IMPLEMENTATIONS.md](docs/MANUAL_DSA_IMPLEMENTATIONS.md)** — Reference manual for manual pointer and memory implementations
* **[docs/Test_Cases.md](docs/Test_Cases.md)** — Formal verification test matrix

---

## License

Developed for academic and educational demonstration of Data Structures & Algorithms.
