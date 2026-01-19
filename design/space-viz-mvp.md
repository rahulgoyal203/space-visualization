# Space Visualization Platform MVP - Architecture Design

## Overview

A high-performance 3D satellite visualization web application ("Google Earth for Space") capable of rendering 30,000-40,000 satellites at 60fps on mobile Chrome. The architecture prioritizes performance through GPU-optimized rendering, Web Worker-based computation, and efficient data caching.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              BROWSER MAIN THREAD                                 │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐    │
│  │                           REACT APPLICATION                              │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐ │    │
│  │  │   Header    │  │  Sidebar    │  │   Search    │  │  SatellitePanel │ │    │
│  │  │  Controls   │  │  Filters    │  │    Bar      │  │    (Details)    │ │    │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────────┘ │    │
│  │                                                                          │    │
│  │  ┌───────────────────────────────────────────────────────────────────┐  │    │
│  │  │                      TIME SCRUBBER COMPONENT                       │  │    │
│  │  │  [<<] [<] ────────────●───────────────────────────── [>] [>>]     │  │    │
│  │  │        Past          Now                            Future        │  │    │
│  │  └───────────────────────────────────────────────────────────────────┘  │    │
│  └─────────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐    │
│  │                        THREE.JS / GLOBE RENDERER                         │    │
│  │  ┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────┐  │    │
│  │  │    Earth Sphere     │  │  InstancedMesh      │  │   Orbit Lines   │  │    │
│  │  │   (TexturedMesh)    │  │  (40K Satellites)   │  │  (BufferGeom)   │  │    │
│  │  │   - Day/Night       │  │  - Single Draw Call │  │  - On-demand    │  │    │
│  │  │   - Atmosphere      │  │  - LOD by Distance  │  │  - GPU Lines    │  │    │
│  │  └─────────────────────┘  └─────────────────────┘  └─────────────────┘  │    │
│  │                                                                          │    │
│  │  ┌─────────────────────────────────────────────────────────────────┐    │    │
│  │  │                      GPU PICKING SYSTEM                          │    │    │
│  │  │  Color-encoded IDs → ReadPixels → Satellite Selection           │    │    │
│  │  └─────────────────────────────────────────────────────────────────┘    │    │
│  └─────────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐    │
│  │                         STATE MANAGEMENT LAYER                           │    │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────────────┐ │    │
│  │  │   URL State      │  │   React State    │  │    Zustand Store       │ │    │
│  │  │  (nuqs/router)   │  │   (UI/Filters)   │  │   (App-wide State)     │ │    │
│  │  │  - Camera pos    │  │  - Search query  │  │   - Selected sat       │ │    │
│  │  │  - Selected ID   │  │  - Filter state  │  │   - Time simulation    │ │    │
│  │  │  - Time offset   │  │  - Panel open    │  │   - Worker refs        │ │    │
│  │  └──────────────────┘  └──────────────────┘  └────────────────────────┘ │    │
│  └─────────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
└───────────────────┬─────────────────────────────────────────┬───────────────────┘
                    │          MessageChannel                  │
                    │         (Transferables)                  │
    ┌───────────────▼───────────────┐          ┌───────────────▼───────────────┐
    │      POSITION WORKER          │          │        ORBIT WORKER           │
    │    (positionCruncher.ts)      │          │     (orbitCruncher.ts)        │
    ├───────────────────────────────┤          ├───────────────────────────────┤
    │  • SGP4 propagation loop      │          │  • Full orbit calculation     │
    │  • 40K satellites/16ms        │          │  • Path interpolation         │
    │  • Float32Array output        │          │  • On-demand (selected only)  │
    │  • Frustum pre-culling        │          │  • Buffered output            │
    └───────────────┬───────────────┘          └───────────────┬───────────────┘
                    │                                          │
                    └──────────────────┬───────────────────────┘
                                       │
    ┌──────────────────────────────────▼───────────────────────────────────────┐
    │                           DATA LAYER                                      │
    ├─────────────────────────────────────────────────────────────────────────┬┤
    │  ┌────────────────────┐  ┌────────────────────┐  ┌─────────────────────┐││
    │  │    IndexedDB       │  │   Satellite API    │  │    TLE Parser       │││
    │  │   (idb-keyval)     │  │   Service Layer    │  │   (satellite.js)    │││
    │  │  - TLE cache       │  │  - CelesTrak fetch │  │  - OMM/TLE parse    │││
    │  │  - User prefs      │  │  - Rate limiting   │  │  - satrec creation  │││
    │  │  - Recent searches │  │  - Error retry     │  │  - Validation       │││
    │  └────────────────────┘  └────────────────────┘  └─────────────────────┘││
    └─────────────────────────────────────────────────────────────────────────┴┘
                                       │
                                       ▼
    ┌─────────────────────────────────────────────────────────────────────────┐
    │                        EXTERNAL DATA SOURCES                             │
    │  ┌───────────────────┐  ┌───────────────────┐  ┌─────────────────────┐  │
    │  │    CelesTrak      │  │   Space-Track     │  │   N2YO (backup)     │  │
    │  │  (Primary API)    │  │   (Authenticated) │  │   (Pass predictions)│  │
    │  │  - GP/OMM data    │  │   - Full catalog  │  │   - Visual passes   │  │
    │  │  - 2hr refresh    │  │   - Historical    │  │   - ISS tracking    │  │
    │  └───────────────────┘  └───────────────────┘  └─────────────────────┘  │
    └─────────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow

### 1. Initial Load Sequence

```
User Opens App
      │
      ▼
┌─────────────────┐     Cache Miss      ┌─────────────────┐
│  Check IndexedDB ├───────────────────►│  Fetch CelesTrak │
│    TLE Cache     │                    │   GP/OMM Data    │
└────────┬────────┘                     └────────┬────────┘
         │ Cache Hit                             │
         │ (< 2hrs old)                          │
         ▼                                       ▼
┌─────────────────┐                     ┌─────────────────┐
│  Parse TLE/OMM   │◄────────────────────┤  Store to Cache  │
│  Create satrecs  │                    └─────────────────┘
└────────┬────────┘
         │
         ▼
┌─────────────────┐     Transfer        ┌─────────────────┐
│  Send to Worker  ├───────────────────►│ Position Worker  │
│  (satrec data)   │    Ownership       │  Initializes     │
└────────┬────────┘                     └────────┬────────┘
         │                                       │
         ▼                                       ▼
┌─────────────────┐                     ┌─────────────────┐
│  Initialize      │◄────Float32Array───┤  First Position  │
│  Three.js Scene  │     Positions      │   Calculation    │
└────────┬────────┘                     └─────────────────┘
         │
         ▼
    Render Frame
```

### 2. Real-time Rendering Loop

```
┌─────────────────────────────────────────────────────────────────┐
│                    RENDER LOOP (60fps target)                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Frame N                                                         │
│  ├── Main Thread                                                 │
│  │   ├── Check for new position buffer from worker               │
│  │   ├── Update InstancedMesh matrices (if new buffer)           │
│  │   ├── Update camera / handle user input                       │
│  │   ├── Update Earth rotation (sidereal time)                   │
│  │   ├── Render scene (single draw call for satellites)          │
│  │   └── React reconciliation (if state changed)                 │
│  │                                                               │
│  └── Worker Thread (async, parallel)                             │
│      ├── Read current simulation time                            │
│      ├── Propagate all 40K satellites (SGP4)                     │
│      ├── Write to Float32Array (x,y,z per satellite)             │
│      ├── Apply frustum pre-culling (optional)                    │
│      └── PostMessage with transferable                           │
│                                                                  │
│  Frame N+1                                                       │
│  └── ... (repeat)                                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 3. User Interaction Flow

```
User Clicks Globe
      │
      ▼
┌─────────────────┐
│  GPU Picking     │ ── Render to offscreen buffer with
│  (Color Pass)    │    color-encoded satellite IDs
└────────┬────────┘
         │ readPixels()
         ▼
┌─────────────────┐
│  Decode Color    │ ── Convert RGB to satellite index
│  to Sat ID       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     Trigger         ┌─────────────────┐
│  Update State    ├───────────────────►│  Orbit Worker    │
│  (selectedSatId) │                    │  Calculate Path  │
└────────┬────────┘                     └────────┬────────┘
         │                                       │
         ▼                                       ▼
┌─────────────────┐                     ┌─────────────────┐
│  Show Details    │                    │  Render Orbit    │
│  Panel (React)   │                    │  Line (Three.js) │
└─────────────────┘                     └─────────────────┘
```

---

## Module Structure

```
src/
├── main.tsx                    # App entry point
├── App.tsx                     # Root component, routing
├── vite-env.d.ts               # Vite type declarations
│
├── components/                 # React UI Components
│   ├── layout/
│   │   ├── Header.tsx          # App header, branding
│   │   ├── Sidebar.tsx         # Filter panel container
│   │   └── MainLayout.tsx      # Overall page layout
│   │
│   ├── globe/
│   │   ├── GlobeCanvas.tsx     # Three.js canvas wrapper
│   │   ├── GlobeControls.tsx   # Camera controls
│   │   ├── EarthMesh.tsx       # Earth sphere with textures
│   │   └── SatelliteLayer.tsx  # InstancedMesh satellites
│   │
│   ├── satellite/
│   │   ├── SatellitePanel.tsx  # Details panel for selected sat
│   │   ├── SatelliteCard.tsx   # Compact satellite info
│   │   ├── OrbitInfo.tsx       # Orbital parameters display
│   │   └── PassPredictions.tsx # Upcoming passes for location
│   │
│   ├── search/
│   │   ├── SearchBar.tsx       # Main search input
│   │   ├── SearchResults.tsx   # Dropdown results
│   │   └── FilterPanel.tsx     # Advanced filters
│   │
│   ├── time/
│   │   ├── TimeScrubber.tsx    # Time control slider
│   │   ├── TimeDisplay.tsx     # Current sim time display
│   │   └── PlaybackControls.tsx# Play/pause/speed controls
│   │
│   └── ui/                     # Shared UI primitives
│       ├── Button.tsx
│       ├── Input.tsx
│       ├── Card.tsx
│       ├── Tooltip.tsx
│       └── LoadingSpinner.tsx
│
├── core/                       # Core business logic
│   ├── renderer/
│   │   ├── SceneManager.ts     # Three.js scene setup/teardown
│   │   ├── CameraManager.ts    # Camera state and controls
│   │   ├── InstancedSatellites.ts # GPU instancing logic
│   │   ├── GpuPicker.ts        # Color-based picking system
│   │   ├── OrbitRenderer.ts    # Orbit path rendering
│   │   └── shaders/
│   │       ├── satellite.vert  # Satellite vertex shader
│   │       ├── satellite.frag  # Satellite fragment shader
│   │       └── earth.frag      # Earth day/night shader
│   │
│   ├── propagation/
│   │   ├── SatelliteManager.ts # High-level satellite operations
│   │   ├── TleParser.ts        # TLE/OMM parsing utilities
│   │   └── PropagatorPool.ts   # Worker pool management
│   │
│   └── passes/
│       ├── PassPredictor.ts    # Pass prediction calculations
│       └── VisibilityCalculator.ts # Ground station visibility
│
├── workers/                    # Web Workers (separate bundles)
│   ├── positionCruncher.ts     # SGP4 position propagation
│   ├── orbitCruncher.ts        # Full orbit path calculation
│   └── shared/
│       ├── sgp4.ts             # SGP4 algorithm (inline)
│       └── types.ts            # Shared worker types
│
├── services/                   # External service integrations
│   ├── api/
│   │   ├── celestrak.ts        # CelesTrak API client
│   │   ├── spacetrack.ts       # Space-Track API client
│   │   └── n2yo.ts             # N2YO backup API
│   │
│   ├── cache/
│   │   ├── indexedDb.ts        # IndexedDB wrapper
│   │   ├── tleCache.ts         # TLE-specific caching
│   │   └── preferencesCache.ts # User preferences
│   │
│   └── auth/
│       ├── AuthProvider.tsx    # Auth context provider
│       └── premiumService.ts   # Premium tier logic
│
├── store/                      # State Management
│   ├── index.ts                # Zustand store setup
│   ├── slices/
│   │   ├── satelliteSlice.ts   # Satellite data state
│   │   ├── selectionSlice.ts   # Selected satellite state
│   │   ├── filterSlice.ts      # Filter/search state
│   │   ├── timeSlice.ts        # Time simulation state
│   │   └── uiSlice.ts          # UI state (panels, etc.)
│   │
│   └── urlState.ts             # URL sync with nuqs
│
├── hooks/                      # Custom React Hooks
│   ├── useGlobe.ts             # Globe initialization
│   ├── useSatelliteData.ts     # Data fetching/caching
│   ├── useWorkerMessages.ts    # Worker communication
│   ├── useGpuPicking.ts        # Click handling
│   ├── useUrlState.ts          # URL state sync
│   └── usePassPredictions.ts   # Pass calculation
│
├── types/                      # TypeScript Definitions
│   ├── satellite.ts            # Satellite data types
│   ├── tle.ts                  # TLE/OMM types
│   ├── orbit.ts                # Orbital element types
│   ├── rendering.ts            # Three.js related types
│   └── api.ts                  # API response types
│
├── utils/                      # Utility Functions
│   ├── coordinates.ts          # ECI/ECF/LLA conversions
│   ├── time.ts                 # Time/Julian date utils
│   ├── colors.ts               # Satellite categorization colors
│   ├── math.ts                 # Vector/matrix helpers
│   └── constants.ts            # Physical constants
│
└── assets/                     # Static Assets
    ├── textures/
    │   ├── earth-day.jpg       # Daytime Earth texture
    │   ├── earth-night.jpg     # Nighttime city lights
    │   ├── earth-clouds.png    # Cloud layer (optional)
    │   └── earth-bump.jpg      # Elevation bump map
    │
    └── data/
        └── satellite-categories.json # Category definitions
```

---

## Key Interfaces and Types

### Satellite Core Types

```typescript
// types/satellite.ts

/**
 * Parsed satellite data from TLE/OMM
 */
export interface Satellite {
  id: number;                    // NORAD Catalog ID
  name: string;                  // Satellite name
  intlDesignator: string;        // International designator (e.g., "1998-067A")

  // Orbital classification
  type: SatelliteType;
  country: string;               // ISO country code
  constellation?: string;        // e.g., "Starlink", "OneWeb"

  // TLE data
  tle: {
    line1: string;
    line2: string;
    epoch: Date;
  };

  // Cached satrec for SGP4 (serializable subset)
  satrecData: SatrecData;

  // Metadata
  launchDate?: Date;
  decayDate?: Date;
  objectType: ObjectType;        // PAYLOAD, ROCKET_BODY, DEBRIS
  rcsSize?: RCSSize;             // Radar cross-section
}

export type SatelliteType =
  | 'communication'
  | 'navigation'
  | 'earth-observation'
  | 'weather'
  | 'scientific'
  | 'military'
  | 'debris'
  | 'rocket-body'
  | 'unknown';

export type ObjectType = 'PAYLOAD' | 'ROCKET_BODY' | 'DEBRIS' | 'UNKNOWN';
export type RCSSize = 'SMALL' | 'MEDIUM' | 'LARGE';

/**
 * Real-time position output from worker
 */
export interface SatellitePosition {
  id: number;
  position: {
    x: number;  // ECI X (km)
    y: number;  // ECI Y (km)
    z: number;  // ECI Z (km)
  };
  velocity: {
    vx: number; // km/s
    vy: number;
    vz: number;
  };

  // Derived values
  altitude: number;              // km above Earth surface
  latitude: number;              // degrees
  longitude: number;             // degrees
  speed: number;                 // km/s

  // Visibility flags
  inSunlight: boolean;
  visible: boolean;              // Above horizon for observer
}

/**
 * Compact position array for GPU transfer
 * Layout: [x0, y0, z0, x1, y1, z1, ...]
 */
export type PositionBuffer = Float32Array;

/**
 * Extended data including color/size for rendering
 * Layout: [x, y, z, r, g, b, size] per satellite
 */
export type RenderBuffer = Float32Array;
```

### Worker Communication Types

```typescript
// workers/shared/types.ts

/**
 * Messages from main thread to position worker
 */
export type PositionWorkerInMessage =
  | { type: 'INIT'; satellites: SatrecData[]; }
  | { type: 'UPDATE_TIME'; timestamp: number; }
  | { type: 'SET_CAMERA_FRUSTUM'; frustum: FrustumData; }
  | { type: 'FILTER_SATELLITES'; visibleIds: number[]; };

/**
 * Messages from position worker to main thread
 */
export type PositionWorkerOutMessage =
  | { type: 'POSITIONS_READY'; buffer: Float32Array; count: number; }
  | { type: 'INIT_COMPLETE'; satelliteCount: number; }
  | { type: 'ERROR'; message: string; };

/**
 * Messages from main thread to orbit worker
 */
export type OrbitWorkerInMessage =
  | { type: 'CALCULATE_ORBIT'; satelliteId: number; satrec: SatrecData; periodMinutes: number; }
  | { type: 'CANCEL'; };

/**
 * Messages from orbit worker to main thread
 */
export type OrbitWorkerOutMessage =
  | { type: 'ORBIT_READY'; satelliteId: number; points: Float32Array; }
  | { type: 'ERROR'; message: string; };

/**
 * Serializable satrec data for worker transfer
 */
export interface SatrecData {
  satnum: number;
  epochyr: number;
  epochdays: number;
  ndot: number;
  nddot: number;
  bstar: number;
  inclo: number;
  nodeo: number;
  ecco: number;
  argpo: number;
  mo: number;
  no: number;
  // ... additional SGP4 computed values
}
```

### State Management Types

```typescript
// store/slices/types.ts

export interface SatelliteState {
  satellites: Map<number, Satellite>;
  loading: boolean;
  error: string | null;
  lastUpdated: Date | null;

  // Actions
  loadSatellites: () => Promise<void>;
  refreshTLE: () => Promise<void>;
}

export interface SelectionState {
  selectedSatelliteId: number | null;
  hoveredSatelliteId: number | null;
  comparedSatelliteIds: number[];

  // Actions
  selectSatellite: (id: number | null) => void;
  hoverSatellite: (id: number | null) => void;
  addToCompare: (id: number) => void;
  clearCompare: () => void;
}

export interface FilterState {
  searchQuery: string;
  filters: {
    types: SatelliteType[];
    countries: string[];
    constellations: string[];
    altitudeRange: [number, number];
    inclination Range: [number, number];
  };
  sortBy: 'name' | 'altitude' | 'inclination' | 'launch-date';
  sortOrder: 'asc' | 'desc';

  // Derived
  filteredSatelliteIds: number[];

  // Actions
  setSearchQuery: (query: string) => void;
  setFilter: <K extends keyof FilterState['filters']>(
    key: K,
    value: FilterState['filters'][K]
  ) => void;
  clearFilters: () => void;
}

export interface TimeState {
  simulationTime: Date;
  realTime: Date;
  playbackSpeed: number;         // 1 = realtime, 60 = 1min/sec
  isPaused: boolean;

  // Actions
  setSimulationTime: (time: Date) => void;
  setPlaybackSpeed: (speed: number) => void;
  togglePause: () => void;
  resetToRealTime: () => void;
}

export interface UIState {
  sidebarOpen: boolean;
  detailsPanelOpen: boolean;
  searchFocused: boolean;
  theme: 'dark' | 'light';

  // Actions
  toggleSidebar: () => void;
  toggleDetailsPanel: () => void;
  setTheme: (theme: 'dark' | 'light') => void;
}
```

### URL State Schema

```typescript
// store/urlState.ts
import { createParser } from 'nuqs';

export const urlStateSchema = {
  // Selected satellite
  sat: createParser<number | null>({
    parse: (v) => v ? parseInt(v) : null,
    serialize: (v) => v?.toString() ?? '',
  }),

  // Camera position
  lat: createParser<number>({
    parse: (v) => parseFloat(v),
    serialize: (v) => v.toFixed(4),
  }),
  lon: createParser<number>({
    parse: (v) => parseFloat(v),
    serialize: (v) => v.toFixed(4),
  }),
  zoom: createParser<number>({
    parse: (v) => parseFloat(v),
    serialize: (v) => v.toFixed(2),
  }),

  // Time offset from now (seconds)
  time: createParser<number>({
    parse: (v) => parseInt(v),
    serialize: (v) => v.toString(),
  }),

  // Active filters (comma-separated)
  types: createParser<string[]>({
    parse: (v) => v ? v.split(',') : [],
    serialize: (v) => v.join(','),
  }),
};
```

### Rendering Types

```typescript
// types/rendering.ts
import * as THREE from 'three';

export interface SceneConfig {
  antialias: boolean;
  pixelRatio: number;
  maxSatellites: number;
  lodDistances: {
    high: number;    // Full detail under this distance
    medium: number;  // Reduced detail
    low: number;     // Points only
  };
}

export interface GpuPickingResult {
  satelliteId: number | null;
  screenPosition: { x: number; y: number };
  worldPosition: THREE.Vector3 | null;
}

export interface CameraState {
  position: THREE.Vector3;
  target: THREE.Vector3;
  zoom: number;
  fov: number;
}

export interface InstancedSatelliteConfig {
  geometry: THREE.BufferGeometry;
  material: THREE.ShaderMaterial;
  maxInstances: number;
  colorAttribute: THREE.InstancedBufferAttribute;
  sizeAttribute: THREE.InstancedBufferAttribute;
}
```

### API Response Types

```typescript
// types/api.ts

/**
 * CelesTrak GP (General Perturbations) OMM format
 */
export interface CelesTrakGPResponse {
  OBJECT_NAME: string;
  OBJECT_ID: string;
  EPOCH: string;
  MEAN_MOTION: number;
  ECCENTRICITY: number;
  INCLINATION: number;
  RA_OF_ASC_NODE: number;
  ARG_OF_PERICENTER: number;
  MEAN_ANOMALY: number;
  EPHEMERIS_TYPE: number;
  CLASSIFICATION_TYPE: string;
  NORAD_CAT_ID: number;
  ELEMENT_SET_NO: number;
  REV_AT_EPOCH: number;
  BSTAR: number;
  MEAN_MOTION_DOT: number;
  MEAN_MOTION_DDOT: number;
}

/**
 * Space-Track authenticated API response
 */
export interface SpaceTrackResponse {
  data: CelesTrakGPResponse[];
  meta: {
    total: number;
    limit: number;
    offset: number;
  };
}

/**
 * N2YO pass prediction response
 */
export interface N2YOPassResponse {
  info: {
    satid: number;
    satname: string;
    transactionscount: number;
    passescount: number;
  };
  passes: Array<{
    startAz: number;
    startAzCompass: string;
    startEl: number;
    startUTC: number;
    maxAz: number;
    maxAzCompass: string;
    maxEl: number;
    maxUTC: number;
    endAz: number;
    endAzCompass: string;
    endEl: number;
    endUTC: number;
    mag: number;
    duration: number;
  }>;
}
```

---

## Performance Strategy

### 1. Rendering Optimizations

| Technique | Impact | Implementation |
|-----------|--------|----------------|
| InstancedMesh | Reduces draw calls from 40K to 1 | Single mesh with instance matrices |
| Points Geometry | Fallback for extreme counts | `THREE.Points` with custom shader |
| GPU Picking | O(1) selection vs O(n) raycasting | Render pass with color-encoded IDs |
| Dynamic LOD | Reduces vertex count | Distance-based geometry switching |
| Frustum Culling | Skip off-screen satellites | Set instance count dynamically |
| Shader-based Animation | Offload CPU | Update positions in vertex shader |

### 2. Computation Offloading

```
┌─────────────────────────────────────────────────────────────┐
│                   WORKER BUDGET (16ms frame)                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Position Worker                                             │
│  ├── SGP4 per satellite: ~0.3μs                             │
│  ├── 40K satellites: ~12ms                                  │
│  └── Buffer transfer: ~0.5ms                                │
│                                                              │
│  Target: Complete before next frame request                  │
│  Strategy: Double-buffering, staggered updates               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 3. Memory Management

- **Position Buffer**: 40K * 3 floats * 4 bytes = 480KB (transferred each frame)
- **Satellite Data**: ~500 bytes/satellite * 40K = 20MB (one-time load)
- **Texture Memory**: ~10MB for Earth textures (compressed)
- **Total Target**: < 100MB heap usage

### 4. Network Optimization

```typescript
// Caching strategy
const CACHE_CONFIG = {
  tle: {
    maxAge: 2 * 60 * 60 * 1000,  // 2 hours
    staleWhileRevalidate: true,
  },
  textures: {
    maxAge: 30 * 24 * 60 * 60 * 1000,  // 30 days
    immutable: true,
  },
  apiResponses: {
    maxAge: 5 * 60 * 1000,  // 5 minutes
  },
};
```

---

## Security Considerations

### 1. API Security

- **CORS**: Configure proper CORS headers for API proxy
- **Rate Limiting**: Implement client-side rate limiting for CelesTrak (respect their limits)
- **API Keys**: Store Space-Track credentials server-side only
- **Request Validation**: Sanitize satellite IDs before API calls

### 2. Data Validation

```typescript
// Validate TLE data before processing
function validateTLE(line1: string, line2: string): boolean {
  // Check line lengths
  if (line1.length !== 69 || line2.length !== 69) return false;

  // Verify checksums
  if (!verifyChecksum(line1) || !verifyChecksum(line2)) return false;

  // Validate numeric ranges
  const inclination = parseFloat(line2.substring(8, 16));
  if (inclination < 0 || inclination > 180) return false;

  return true;
}
```

### 3. Worker Security

- Workers run in isolated context (no DOM access)
- Use `structuredClone` for safe data transfer
- Validate all messages at worker boundaries
- Terminate workers on component unmount

### 4. URL State Security

- Sanitize URL parameters before use
- Limit URL state to non-sensitive data only
- Validate satellite IDs against catalog

---

## Technology Choices

| Choice | Rationale | Alternatives Considered |
|--------|-----------|------------------------|
| **Three.js** (direct) | Full control, better performance tuning than react-three-fiber | react-three-fiber, Babylon.js, CesiumJS |
| **Zustand** | Lightweight, TypeScript-first, works well with workers | Redux Toolkit, Jotai, Valtio |
| **nuqs** | Type-safe URL state, React 19 compatible | react-router state, manual URL parsing |
| **satellite.js** | Standard SGP4 implementation, well-maintained | Custom SGP4, OREKIT (Java/WASM) |
| **idb-keyval** | Simple IndexedDB wrapper, small bundle | Dexie.js, localForage |
| **Vite** | Fast HMR, native ESM, easy worker bundling | Webpack, Parcel, esbuild |
| **TailwindCSS** | Rapid UI development, good dark mode support | CSS Modules, styled-components |

---

## MVP Scope Boundaries

### In Scope (MVP)
- [x] 3D Earth with day/night cycle
- [x] 30K satellite rendering at 60fps
- [x] Search by name
- [x] Filter by type, country, constellation
- [x] Click to select satellite
- [x] Satellite details panel
- [x] Orbit path visualization
- [x] Time scrubbing (past/future)
- [x] Shareable URLs
- [x] ISS real-time tracking
- [x] Starlink constellation filter
- [x] Basic mobile support (Chrome)

### Out of Scope (Post-MVP)
- [ ] Collision prediction
- [ ] Ground station visualization
- [ ] Custom satellite upload
- [ ] Historical playback recording
- [ ] AR/VR modes
- [ ] Offline mode (ServiceWorker)
- [ ] Social features
- [ ] Advanced analytics dashboard

---

## Implementation Phases

### Phase 1: Core Rendering (Week 1-2)
1. Three.js scene setup with Earth
2. InstancedMesh satellite rendering
3. Position worker with SGP4
4. Basic camera controls

### Phase 2: Data Integration (Week 2-3)
1. CelesTrak API integration
2. TLE parsing and caching
3. IndexedDB persistence
4. Real-time position updates

### Phase 3: Interactivity (Week 3-4)
1. GPU picking system
2. Satellite selection/details
3. Search functionality
4. Filter system

### Phase 4: Advanced Features (Week 4-5)
1. Orbit visualization
2. Time scrubbing
3. URL state sharing
4. Pass predictions (ISS)

### Phase 5: Polish & Performance (Week 5-6)
1. Mobile optimization
2. Performance profiling
3. Error handling
4. Loading states

---

## Appendix: Reference Implementations

- **KeepTrack.space**: Open-source, similar architecture, good performance reference
- **Celestrak**: Official TLE source, API documentation
- **Stuffin.space**: Alternative visualization approach
- **Satellite.js**: SGP4 library documentation

---

*Document Version: 1.0*
*Last Updated: 2024*
*Author: Architecture Design Agent*
