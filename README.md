# VajraNowcast

A convective weather and severe storm nowcasting platform for India, forecasting thunderstorms, heavy rainfall and severe weather hazards at lead times of zero to six hours.

VajraNowcast pairs a calibrated machine learning classifier with a deterministic rule based safety backstop, so that life safety advisories are never suppressed by a model that is operating outside the conditions it was trained on.

**Live application:** [vajranowcast.vercel.app](https://vajranowcast.vercel.app)

## Architecture

| Layer | Technology |
|:---|:---|
| Backend | Python, FastAPI |
| Frontend | Next.js 14, MapLibre GL |
| Database and auth | Supabase, with row level security |
| Model | HistGradientBoostingClassifier with isotonic calibration |
| Deployment | Vercel, with scheduled keepalive workflows |

The backend enforces authentication, role based access, rate limiting and input validation. Health reporting is decoupled from upstream weather providers: the service returns 503 when an upstream provider rate limits, rather than serving stale or partial forecasts as if they were current.

## Model specification

Model v2 is the default. It is a calibrated gradient boosted ensemble trained to resolve both warm season convective thunderstorms and cool season cyclonic precipitation bands.

| Parameter | Specification |
|:---|:---|
| Active version | `v2`, overridable with `MODEL_VERSION=v1` |
| Model type | `HistGradientBoostingClassifier` with `CalibratedClassifierCV` (isotonic regression) |
| Spatial coverage | 54 meteorological stations across India |
| Temporal span | 2019.01.01 to 2026.10.28, hourly ERA5 reanalysis |
| Input features | 24 engineered features covering thermodynamic indices, pressure and precipitation trends, and temporal harmonics |
| Optimal threshold | 0.1798, selected by F1 maximisation on held out validation data |
| Alert tiers | Watch at 0.30, Advisory at 0.40, Warning at 0.60 |

### Chronological splits

Splits are strictly chronological to prevent temporal leakage and to measure genuine forward generalisation.

| Split | Period | Samples | Purpose |
|:---|:---|:---|:---|
| Train | 2019.01.01 to 2023.12.31 | 2,427,336 hours | Base estimator fitting |
| Validation | 2024.01.01 to 2024.12.31 | 479,088 hours | Isotonic calibration and threshold tuning |
| Holdout test | 2025.01.01 to 2026.10.28 | 863,730 hours | Unseen forward benchmark |

### Holdout performance

Evaluated across 863,730 unseen test hours at threshold 0.1798.

| Metric | Value |
|:---|:---|
| ROC AUC | 0.9476 |
| PR AUC | 0.2991 |
| Brier score | 0.0151 |
| F1 | 0.3590 |
| Precision | 0.2886 |
| Recall, also probability of detection | 0.4749 |
| Critical success index | 0.2188 |
| False alarm ratio | 0.7114 |

Confusion matrix: 7,698 true positives, 18,979 false positives, 8,513 false negatives, 828,540 true negatives.

The false alarm ratio is high by design. In a life safety context a missed severe storm costs more than an unnecessary advisory, so the operating threshold favours detection over precision.

## Severe Weather Guard

The statistical classifier is paired with a deterministic guard that issues its own advisory tiers.

* Under v2, `out_of_training_range` is reserved for deep synoptic extremes: surface wind at or above 62 km/h, or surface pressure below 995 hPa.
* Under v1 rollback, the legacy guard flags temperatures at or below 25 degrees Celsius combined with rainfall at or above 2 mm/h.
* The guard never inflates or modifies the model probability. It raises separate deterministic tiers so that notifications are never suppressed by model uncertainty.

## Model rollback

Model v1 artifacts are retained under `backend/app/ml/saved_models/` with SHA-256 integrity verification.

```bash
MODEL_VERSION=v1 python -m uvicorn app.main:app --port 8000
```

## Running the backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env

pytest -v
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

The test suite is isolated from the production database using an in memory fake together with network guards, so running tests cannot reach or mutate live Supabase data.

## Running the frontend

```bash
cd frontend
npm install
npm run dev
```

## Model information endpoint

```bash
curl http://127.0.0.1:8000/api/v1/predictions/model/info
```

```json
{
  "model_version": "v2",
  "optimal_threshold": 0.1798,
  "locations_count": 54,
  "period": "2019-01-01 to 2026-10-28",
  "roc_auc": 0.9476
}
```

## Disclaimer

VajraNowcast is an experimental academic project. It does not replace official bulletins issued by the India Meteorological Department or by State Disaster Management Authorities, and must not be used as a sole basis for life safety decisions.

## Team

Built by a team of six for Smart India Hackathon 2026. Uday Mahajan built the machine learning model, the backend and the deployment.
