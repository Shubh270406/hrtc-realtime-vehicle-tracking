# HRTC Real-Time Vehicle Tracking System

A real-time bus tracking, telemetry, and fleet operations platform built for the **Himachal Road Transport Corporation (HRTC)**. It provides a public passenger portal with live ETAs and road-following Leaflet maps alongside role-restricted portals for Drivers, Conductors, and Executive Administrators.

---

## Key Features

### Public Passenger & Citizen Portal (`/`, `/track/:busId`, `/stop/:stopId`, `/route/:routeId`, `/sms`)
- **Live Fleet & Route Search**: Search buses by origin/destination, route name, bus number, or registration number.
- **Real-Time Map & ETAs**: Interactive Leaflet maps with OSRM road-following polylines, vector bus markers, live speed/status indicators, and per-stop ETA predictions.
- **Stop & Route Details**: View upcoming arrivals by stop, elevation data, route schedules, and emission/fuel badges (`Zero Emission EV`, `BS-VI`, `BS-IV`, `BS-III`).
- **SMS Bus Tracker (`/sms`)**: Simulated offline SMS lookup using stop codes (e.g., `SML04`, `SMN01`, `DHM01`) or bus/driver queries.
- **Bilingual Support**: Instant English / Hindi (`EN` / `HI`) switching across the interface.

### Staff Portals (`/staff`)
- **Driver Dashboard (`/driver`)**: Live GPS location broadcast (`navigator.geolocation`), route navigation launch, speed status monitor, road incident & detour alerts, and SOS emergency trigger.
- **Conductor Dashboard (`/conductor`)**: Distance-based fare calculator, ticket issuance counter, live occupancy logging, and active detour/hazard notifications.

### Executive Admin Command (`/admin-portal`, `/admin/*`)
- **Operations Dashboard (`/admin`)**: Real-time KPIs (active buses, on-time performance, signal-lost count, clean fleet percentage) and live telemetry feed with status filters.
- **Fleet Map (`/admin/fleet`)**: Full-network Leaflet view across all HRTC depots and active vehicles.
- **Route Manager (`/admin/routes`)**: Tourist-season speed modeling, road incident management, and live route detour controls.
- **Reports (`/admin/reports`)**: Punctuality analytics and fleet emissions breakdown.
- **Alerts (`/admin/alerts`)**: Acknowledge and resolve live vehicle anomalies, breakdowns, and SOS alerts.
- **Staff Directory (`/admin/staff`)**: Complete directory of HRTC drivers, conductors, assigned buses, and depot coverage.

---

## Fleet & Route Coverage

- **8 Simulated HRTC Routes**:
  - `01` — Shimla Local (`Shimla ISBT (Tutikandi)` → `Kufri`, 10 stops, 16 km)
  - `02` — Shimla–Manali Highway (`Shimla ISBT` → `Manali Bus Stand`, 13 stops, 260 km)
  - `03` — Dharamshala–McLeod Ganj (`Dharamshala Bus Stand` → `McLeod Ganj`, 7 stops, 9 km)
  - `04` — Shimla–Chandigarh Express (9 stops, 112 km)
  - `05` — Dharamshala–Chandigarh Deluxe (9 stops, 240 km)
  - `06` — Manali–Delhi HIM-MANI Volvo (11 stops, 530 km)
  - `07` — Shimla–Dharamshala Super Fast (9 stops, 235 km)
  - `08` — Solan–Shimla Shuttle (6 stops, 48 km)
- **4 Depots**: Shimla Depot, Dharamshala Depot, Manali Depot, Kullu Depot
- **30 Vehicles**: Mixed EV (`HIM TARANG`), Volvo, Deluxe, and Ordinary fleet

---

## Tech Stack

- **Frontend**: React 19, React Router v7
- **Build Tool**: Vite 8
- **Mapping & Geo**: Leaflet 1.9, OSRM road geometry routing, Survey of India boundary GeoJSON
- **State & i18n**: React Context API (`AuthContext`, `SimulationContext`, `LanguageContext`)
- **Styling**: Custom Vanilla CSS design system (`src/index.css`)
- **Deployment**: Vercel SPA rewrite configuration (`vercel.json`)

---

## Role-Based Access & Demo Credentials

Public routes (`/`, `/login`, `/sms`, `/track/*`, `/stop/*`, `/route/*`) do not expose staff links or staff phone/license details. Protected portals use `RequireRole` route guards in `src/App.jsx`, session integrity signatures, and 5-attempt rate-limiting in `src/context/AuthContext.jsx`.

### Admin Portal (`/admin-portal` or `/admin/login`)
| Role | Username | Passcode |
|---|---|---|
| System Admin | `admin` | `HRTC@2025` |
| General Manager | `gm_hrtc` | `HRTC#GM2025` |
| Depot Manager | `depot_shimla` | `SHIMLA@DEPOT` |

### Staff Portal (`/staff`)
| Role | Bus | Name | Employee ID |
|---|---|---|---|
| Driver | Bus #101 | Prem Chand Sharma | `HRTC-DRV-1984` |
| Driver | Bus #102 | Desh Raj Thakur | `HRTC-DRV-2104` |
| Driver | Bus #201 | Surender Pal Kaushal | `HRTC-DRV-1890` |
| Conductor | Bus #101 | Dhani Ram Rana | `HRTC-CND-3312` |
| Conductor | Bus #102 | Kuldeep Singh Chandel | `HRTC-CND-3490` |
| Conductor | Bus #201 | Mahender Singh Jamwal | `HRTC-CND-2910` |

> Additional staff IDs for all 30 vehicles are defined in `src/simulation/vehicles.js`.

---

## Getting Started

### Prerequisites
- Node.js 20+ and npm

### Local Development
```bash
# 1. Clone the repository
git clone https://github.com/Shubh270406/hrtc-realtime-vehicle-tracking.git
cd hrtc-realtime-vehicle-tracking

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Build for production
npm run build

# 5. Preview production build locally
npm run preview
```

---

## Project Structure

```text
├── public/
│   ├── geo/india-official-boundary.json
│   ├── hrtc-logo.svg
│   └── icons.svg
├── scripts/
│   └── remove-emojis.cjs
├── src/
│   ├── components/          # MapView, ETABadge, SustainabilityBadge, LanguageToggle, ToastContainer, Icon
│   ├── context/             # AuthContext, SimulationContext, LanguageContext
│   ├── i18n/                # EN/HI translations (strings.js)
│   ├── pages/
│   │   ├── citizen/         # Home, LiveTrack, StopDetail, RouteDetail, SMSDemo
│   │   ├── driver/          # DriverDashboard
│   │   ├── conductor/       # ConductorDashboard
│   │   ├── admin/           # Dashboard, FleetMap, RouteManager, Reports, Alerts, StaffRoster
│   │   ├── RoleLogin.jsx    # Passenger entry (/login)
│   │   ├── StaffLogin.jsx   # Driver & Conductor login (/staff)
│   │   └── AdminLogin.jsx   # Executive Admin login (/admin-portal)
│   ├── simulation/          # routes.js, vehicles.js, engine.js, eta.js, incidents.js, routeGeometry.js
│   ├── App.jsx              # Router, layouts, and RequireRole guards
│   ├── index.css            # Design system & responsive styles
│   └── main.jsx             # App entry point
├── index.html
├── package.json
├── PROJECT_HANDOFF.md
├── README.md
└── vercel.json
```

---

## Deployment

This project is ready for static SPA hosting on **Vercel** using the included `vercel.json` rewrite rules (`/(.*) -> /index.html`), ensuring direct navigation to routes such as `/staff`, `/admin-portal`, and `/track/:busId` resolves cleanly.
