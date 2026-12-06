# HRTC Real-Time Vehicle Tracking System — Developer Handoff & Architecture Guide

## 1. Project Overview & Repository
- **GitHub Repository**: [https://github.com/Shubh270406/hrtc-realtime-vehicle-tracking](https://github.com/Shubh270406/hrtc-realtime-vehicle-tracking)
- **Tech Stack**: React 19, Vite 8, React Router v7, Leaflet 1.9, Vanilla CSS Design System, Context API.

---

## 2. Security & Role-Based Access Control (RBAC) Architecture

The application enforces strict separation between public passenger access and staff/admin controls.

### Public Passenger Portal (`/` or `/login`)
- **Public Entry Point**: Accessing `/` or `/login` defaults to **Passenger Mode**.
- **Privacy Hardened**: Driver phone numbers, license numbers, and conductor details are omitted from customer views.
- **Hidden Auth Routes**: Staff and Admin login forms live on dedicated routes (`/staff` and `/admin-portal`).

### Staff & Admin Portals (`/staff`, `/admin-portal`)
- Driver and Conductor login is served at `/staff`.
- Executive Admin login is served at `/admin-portal` (and `/admin/login`).
- Unauthenticated or mismatched-role access is blocked by `RequireRole` guards in `src/App.jsx`, backed by signed `localStorage` session verification and 5-attempt lockout rate limiting in `src/context/AuthContext.jsx`.

---

## 3. Staff & Admin Credentials Directory

### Admin Logins (`/admin-portal`)
| Role | Username | Passcode | Access Level |
|---|---|---|---|
| **System Admin** | `admin` | `HRTC@2025` | Full Fleet, Route Manager, Reports, Alerts & Staff Roster |
| **General Manager** | `gm_hrtc` | `HRTC#GM2025` | Full Executive Overview |
| **Depot Manager** | `depot_shimla` | `SHIMLA@DEPOT` | Shimla Depot Oversight |

### Sample Driver Logins (`/staff`)
| Bus Number | Assigned Driver | Employee ID (Login) | License No | Phone |
|---|---|---|---|---|
| **Bus #101** | Prem Chand Sharma | `HRTC-DRV-1984` | HP01-2008-004921 | +91 98160-12341 |
| **Bus #102** | Desh Raj Thakur | `HRTC-DRV-2104` | HP65-2012-008122 | +91 98160-12342 |
| **Bus #201** | Surender Pal Kaushal | `HRTC-DRV-1890` | HP68-2006-003412 | +91 98160-23451 |

### Sample Conductor Logins (`/staff`)
| Bus Number | Assigned Conductor | Staff ID (Login) | Phone |
|---|---|---|---|
| **Bus #101** | Dhani Ram Rana | `HRTC-CND-3312` | +91 98160-55011 |
| **Bus #102** | Kuldeep Singh Chandel | `HRTC-CND-3490` | +91 98160-55012 |
| **Bus #201** | Mahender Singh Jamwal | `HRTC-CND-2910` | +91 98160-55021 |

> Full driver and conductor records for all 30 vehicles are maintained in `src/simulation/vehicles.js`.

---

## 4. Key Directory & Code Base Structure

```
├── public/
│   ├── hrtc-logo.svg               # Official vector HRTC emblem logo
│   ├── icons.svg                   # Icon sprite sheet
│   └── geo/
│       └── india-official-boundary.json
├── scripts/
│   └── remove-emojis.cjs           # Utility script to keep UI emoji-free
├── src/
│   ├── components/
│   │   ├── MapView.jsx             # Leaflet map with vector bus pins & route polylines
│   │   ├── ETABadge.jsx            # On-time & delayed ETA status badges
│   │   ├── SustainabilityBadge.jsx # Fuel & emission standards (Zero Emission EV, BS-VI)
│   │   ├── LanguageToggle.jsx      # English / Hindi switcher
│   │   ├── ToastContainer.jsx      # Real-time alert notifications
│   │   └── Icon.jsx                # Inline SVG icon components
│   ├── context/
│   │   ├── AuthContext.jsx         # Session storage, HMAC-style checksum & role validation
│   │   ├── SimulationContext.jsx   # Real-time telemetry feed, GPS broadcast & incident state
│   │   └── LanguageContext.jsx     # i18n translation context
│   ├── pages/
│   │   ├── RoleLogin.jsx           # Public passenger entry page (/login)
│   │   ├── StaffLogin.jsx          # Driver & Conductor login (/staff)
│   │   ├── AdminLogin.jsx          # Executive Admin login (/admin-portal)
│   │   ├── citizen/                # Home, LiveTrack, StopDetail, RouteDetail, SMSDemo
│   │   ├── driver/                 # DriverDashboard (GPS broadcast, SOS, route status)
│   │   ├── conductor/              # ConductorDashboard (Fare calculator, tickets, occupancy)
│   │   └── admin/                  # Dashboard, FleetMap, RouteManager, Reports, Alerts, StaffRoster
│   ├── simulation/
│   │   ├── routes.js               # 8 HRTC routes, stops, elevation & depot definitions
│   │   ├── vehicles.js             # 30-vehicle HRTC directory & staff credentials
│   │   ├── engine.js               # Real-time physics-based bus movement simulation
│   │   ├── eta.js                  # ETA calculation & time formatters
│   │   ├── incidents.js            # Weather & road hazard telemetry
│   │   └── routeGeometry.js        # OSRM road-following geometry loader
│   ├── i18n/
│   │   └── strings.js              # Translation strings (EN / HI)
│   ├── App.jsx                     # Main router, layouts & RequireRole route guards
│   ├── index.css                   # Institutional HRTC design system CSS
│   └── main.jsx                    # Application entry point
├── package.json
├── PROJECT_HANDOFF.md
├── README.md
└── vercel.json
```

---

## 5. Local Setup & Commands

```bash
# 1. Clone repository
git clone https://github.com/Shubh270406/hrtc-realtime-vehicle-tracking.git
cd hrtc-realtime-vehicle-tracking

# 2. Install dependencies
npm install

# 3. Start local development server
npm run dev

# 4. Test production build
npm run build
```
