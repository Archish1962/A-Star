
# A* Pathfinding Visualizer

Demo Video
https://github.com/user-attachments/assets/75964807-548d-46f3-b4dc-561b01d2b87a

An interactive visualization tool for the A* pathfinding algorithm built with React, TypeScript, and Vite. This project allows users to explore how the A* algorithm searches for the shortest path on real-world road networks from OpenStreetMap.

## Features

- **Interactive A* Algorithm Visualization**: Watch the A* algorithm step-by-step as it explores a road network
- **Real-World Road Networks**: Uses OpenStreetMap data for authentic street layouts across multiple regions
- **Multiple Region Presets**: Predefined regions including Banashankari, Bangalore and others
- **Dual Visualization**:
  - **Map Canvas**: Shows the frontier and path on an interactive Leaflet map
  - **Tree Canvas**: Displays the search tree structure as a force-directed graph
- **Playback Controls**: Play, pause, and adjust the speed of algorithm visualization
- **Interactive Node Selection**: Click on the map to select start and goal nodes for pathfinding

## Quick Start

### Prerequisites

- Node.js 18+ and npm

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd A_Star

# Install dependencies
npm install
```

### Development

```bash
# Start the development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run ESLint
npm lint
```

## Project Structure

```
src/
├── components/
│   ├── MapCanvas.tsx      # Interactive map visualization using Leaflet
│   └── TreeCanvas.tsx     # Search tree visualization using Force Graph
├── lib/
│   ├── aStar.ts          # A* algorithm implementation with frame capture
│   ├── geo.ts            # Geographic/geometric utilities (Haversine distance)
│   └── osm.ts            # OpenStreetMap data fetching and processing
├── data/
│   └── regions.ts        # Region presets configuration
├── App.tsx               # Main application component
├── App.css               # Application styles
├── main.tsx              # Application entry point
└── index.css             # Global styles
```

## Technology Stack

- **Frontend Framework**: React 19.2
- **Language**: TypeScript 5.9
- **Build Tool**: Vite 8
- **Mapping**: Leaflet 1.9 & React-Leaflet 5.0
- **Visualization**: React Force Graph 2D 1.29
- **Linting**: ESLint 9 & TypeScript ESLint 8
- **Compiler**: Babel with React Compiler plugin

## Algorithm Details

The A* implementation includes:

- **Open Set Management**: Efficiently tracks nodes to be evaluated
- **Score Tracking**: Maintains g-scores (cost from start), h-scores (heuristic to goal), and f-scores (total)
- **Frame Capture**: Records each step of the algorithm for visualization
- **Haversine Heuristic**: Uses geographic distance as the heuristic function
- **Path Reconstruction**: Traces back from goal to start using the came_from map

## Data Sources

- **Road Networks**: Fetched from OpenStreetMap via the Overpass API
- **Geographic Calculations**: Haversine formula for accurate distance calculations
- **Region Data**: Predefined bounding boxes and demo points for various geographic regions

## How to Use

1. **Select a Region**: Choose from the available region presets
2. **Wait for Data**: The road network loads automatically from OpenStreetMap
3. **Set Start Point**: Click "Select Start" and click a node on the map
4. **Set Goal Point**: Click "Select Goal" and click a node on the map
5. **Visualize**: Click play to watch the A* algorithm search for the shortest path
6. **Adjust Speed**: Use the speed slider to control playback speed
7. **Explore Visualizations**: Switch between map and tree views to see different perspectives

## Visualizations

### Map Canvas
- **Closed Set** (red): Nodes already evaluated
- **Open Set** (blue): Frontier nodes to be evaluated
- **Final Path** (green): The shortest path found by the algorithm
- **Visited Count**: Total number of nodes explored

### Tree Canvas
- Force-directed graph showing the search tree structure
- Links represent parent-child relationships in the search tree
- Node sizes reflect f-scores

## Key Functions

- **runAStar()**: Main A* algorithm implementation
- **haversineDistance()**: Calculate geographic distance between coordinates
- **fetchRoadGraph()**: Fetch road network data from OpenStreetMap
- **snapToNearestNode()**: Find nearest graph node to user-selected coordinates

## Development Notes

- React Compiler is enabled for performance optimization
- TypeScript strict mode is configured
- ESLint enforces code quality standards
- Vite provides fast HMR (Hot Module Replacement) during development

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build production bundle
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint checks
