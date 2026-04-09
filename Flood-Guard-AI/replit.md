# FloodGuard AI

Full-stack real-time flood monitoring and AI prediction system for emergency managers.

## Architecture

### Services (4 workflows)
| Service | Stack | Port |
|---------|-------|------|
| `artifacts/floodguard` | React + Vite + Tailwind | via Vite HMR |
| `artifacts/api-server` | Express + TypeScript + pnpm | 8080 |
| `artifacts/ml-service` | Python Flask + scikit-learn | 5000 |
| `artifacts/mockup-sandbox` | Vite Component Preview | varies |

### Database
PostgreSQL (Replit-managed). Tables:
- `sensor_readings` — live + historical sensor data (water_level, rainfall, humidity, temp)
- `alerts` — system alerts with severity and acknowledged state
- `flood_predictions` — AI risk predictions with confidence scores

---

## Key Features

### Dashboard (`/`)
- Live KPI cards: current risk level, avg water level, avg rainfall, active alerts
- AI Prediction Engine panel (risk score, confidence, recommendation)
- Critical sensors list, recent alerts feed
- Auto-refreshes every 30s; manual + auto-simulation controls in sidebar

### Sensors Map (`/sensors`)
- Live sensor table with water level, rainfall, humidity, temperature readings
- 48h historical Recharts line chart per sensor
- Risk-coloured badge per sensor row

### Alerts Center (`/alerts`)
- Full alerts list with severity badges (info / warning / critical)
- One-click acknowledge, clear-all action
- Recharts bar chart: alert counts by sensor

### AI Predictions (`/predictions`)
- Current prediction panel (risk level, score, confidence, recommendation)
- 48h prediction history Recharts area chart
- Risk score distribution breakdown

### ML Analysis (`/ml-analysis`) — NEW
- **Live Flood Risk Predictor**: Interactive form → POST `/api/predict` → instant scikit-learn result
- Dataset summary stats (500 rows, avg water level / rainfall / soil moisture)
- **Feature Importance** horizontal bar chart (rainfall 39%, soil moisture 31%, water level 20%)
- **Risk Distribution** pie chart of training dataset labels
- **Scatter chart**: Water Level vs Rainfall coloured by risk class
- Raw dataset table (25 sample rows)
- ML Service Online/Starting badge

---

## Python ML Service (`artifacts/ml-service/`)

| File | Purpose |
|------|---------|
| `generate_data.py` | Generates 620-row balanced synthetic dataset (Low 50%, Medium 30%, High 20%) |
| `train_model.py` | Trains scikit-learn Random Forest classifier; saves `flood_model.pkl` + `label_encoder.pkl` |
| `app.py` | Flask API on port 5000 |

### Flask Endpoints
- `GET /ml/health` — service status + model classes
- `GET /ml/get-data?n=500` — dataset rows with predictions + summary stats
- `POST /ml/predict` — `{rainfall, water_level, soil_moisture, temperature, humidity}` → risk prediction
- `GET /ml/feature-importance` — feature importance scores from trained model

### Express Proxy (→ Flask)
- `GET /api/get-data` → `/ml/get-data`
- `POST /api/predict` → `/ml/predict`
- `GET /api/feature-importance` → `/ml/feature-importance`
- `GET /api/ml-health` → `/ml/health`

---

## API Code Generation

OpenAPI spec at `lib/api-spec/openapi.yaml`. Generated hooks in `lib/api-client-react/`.

Run codegen after any spec change:
```bash
pnpm --filter @workspace/api-spec run codegen
```

---

## Sidebar Controls

- **System Risk badge** — live risk level from `/api/dashboard/summary`
- **Run Simulation** — manual one-shot sensor data simulation
- **Auto Simulate** — toggle that triggers simulation every 10 seconds
- Risk escalation toasts appear automatically when risk hits HIGH/CRITICAL
- HIGH/CRITICAL risk banner shows inside main content area

---

## Risk Levels

| Level | Color | Meaning |
|-------|-------|---------|
| LOW | Emerald | Normal operations |
| MEDIUM | Amber | Elevated monitoring |
| HIGH | Orange | Response teams on standby |
| CRITICAL | Red (pulsing) | Full emergency protocols |
