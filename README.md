# TerraView — Earth Observation & Satellite Image Retrieval Application

TerraView is a modern, full-stack satellite imagery exploration workspace. It enables users to pinpoint any location on Earth using an interactive map (or manual coordinates) and retrieve live, optical satellite imagery from **Sentinel-2** and **Landsat 8** via the **Google Earth Engine (GEE)** Python API.

---

## Features

- **Interactive Location Picker:** Integrated Leaflet map with satellite imagery, dark matter, and street layers. Includes a custom pulsing radar pin, draggable marker, GPS geolocation, and coordinate auto-sync.
- **Dual Satellite Support:**
  - **Sentinel-2:** European Space Agency (ESA) Copernicus Surface Reflectance (`COPERNICUS/S2_SR_HARMONIZED`).
  - **Landsat 8:** USGS Collection 2 Tier 1 Surface Reflectance (`LANDSAT/LC08/C02/T1_L2`).
- **Cloud-Cover Filtering:** Filter satellite scenes by maximum allowed cloud percentage (0% to 100%) and sort for the clearest matching image.
- **High-Resolution Lossless Imagery:** Generates 1024×1024 lossless PNG images at native sensor resolution (10 m/pixel for Sentinel-2, 30 m/pixel for Landsat 8) without thumbnail downsampling or compression blur.
- **Multi-Scene Browser:** Automatically lists up to 6 matching scenes from your date range, allowing one-click switching if the first image has cloud cover.
- **Comprehensive Scene Metadata:** Live display of image acquisition date, actual cloud cover %, native spatial resolution, image dimensions, coverage footprint, and Earth Engine Image ID.
- **Production-Ready Architecture:** Clean separation of concerns between React frontend, Node.js/Express API, and Python Google Earth Engine worker.

---

## Tech Stack

- **Frontend:** React 18, Vite, Leaflet, Lucide Icons
- **Backend:** Node.js, Express, CORS, Dotenv
- **Satellite Engine:** Python 3.10+, `earthengine-api`, `google-auth`
- **Cloud Hosting:** Vercel (Frontend) & Render (Backend)

---

## Project Structure

```text
gee-satellite-project/
├── .gitignore               # Root git ignore (protects all .env, secrets, node_modules)
├── README.md                # Project documentation & deployment guide
├── render.yaml              # Render blueprint deployment specification
├── client/                  # Frontend React application (Vite)
│   ├── .env.example         # Template for frontend environment variables
│   ├── .gitignore           # Client-specific git ignore
│   ├── index.html           # HTML entry point
│   ├── package.json         # Client dependencies & scripts
│   ├── vercel.json          # Vercel SPA routing configuration
│   ├── vite.config.js       # Vite configuration
│   └── src/
│       ├── App.jsx          # Main application dashboard
│       ├── LocationPickerModal.jsx # Interactive Leaflet map modal
│       ├── main.jsx         # React DOM mount point
│       └── style.css        # Dashboard styling & Leaflet dark theme
└── server/                  # Backend Express API & Python GEE service
    ├── .env.example         # Template for backend environment variables
    ├── .gitignore           # Server-specific git ignore
    ├── gee_search.py        # Python script communicating with Earth Engine
    ├── index.js             # Express API server & process manager
    ├── package.json         # Server dependencies & scripts
    └── requirements.txt     # Python dependencies (earthengine-api, google-auth)
```

---

## Prerequisites

Before running locally, make sure you have:
1. **Node.js** (v18 or higher) — [Download Node.js](https://nodejs.org/)
2. **Python** (v3.10 or higher) with `pip` — [Download Python](https://www.python.org/)
3. **Google Cloud Account** with a project registered for Earth Engine:
   - Go to [Google Earth Engine Signup](https://earthengine.google.com/signup/) or [Google Cloud Console](https://console.cloud.google.com/).
   - Enable the **Earth Engine API** in your Google Cloud Project.
   - Note down your **Google Cloud Project ID** (e.g., `gee-satellite-project-515716`).

---

## Local Development Setup

### 1. Set Up the Backend

1. Open a terminal and navigate to the `server` directory:
   ```bash
   cd server
   ```

2. Install Node.js dependencies:
   ```bash
   npm install
   ```

3. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Authenticate Earth Engine on your machine:
   ```bash
   earthengine authenticate
   ```
   *(This opens a browser tab allowing you to grant access with your Google account).*

5. Create your `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```
   Open `server/.env` and verify your settings:
   ```env
   PORT=5000
   GEE_PROJECT_ID=your-google-cloud-project-id
   DEMO_MODE=false
   CLIENT_ORIGIN=*
   ```

6. Start the backend server:
   ```bash
   npm start
   ```
   The backend will be live at `http://localhost:5000`. Test it in your browser: `http://localhost:5000/api/health`.

---

### 2. Set Up the Frontend

1. Open a **new terminal window** and navigate to the `client` directory:
   ```bash
   cd client
   ```

2. Install frontend dependencies:
   ```bash
   npm install
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```

4. Open `http://localhost:5173` in your browser.

---

## Preparing & Uploading to GitHub

### Step 1: Initialize Git and Check Git Status
In the **root directory** of your project (`gee-satellite project`):

```bash
# 1. Initialize git repository
git init

# 2. Check which files git sees (ensure .env is NOT listed!)
git status
```

> **IMPORTANT SECURITY CHECK:**
> Look through the `git status` output. You should see `.env.example`, but you should **NEVER** see `server/.env`, `client/.env`, or any `service_account.json` file. The `.gitignore` files protect them automatically.
 
## Environment Variables Reference

### Frontend (`client`)
| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `VITE_API_URL` | Yes (in prod) | `http://localhost:5000` | URL of the backend API service |

### Backend (`server`)
| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `PORT` | No | `5000` | HTTP port |
| `GEE_PROJECT_ID` | Yes | — | Google Cloud project ID with GEE enabled |
| `DEMO_MODE` | No | `false` | Set `true` only for offline testing without GEE credentials |
| `GEE_SERVICE_ACCOUNT_KEY` | In Prod | — | Google Cloud Service Account JSON key string |
| `CLIENT_ORIGIN` | No | `*` | Allowed frontend URL for CORS security |

---

## Troubleshooting

- **Render Free Tier Cold Start:** On Render's free tier, the backend sleeps after 15 minutes of inactivity. The first request after sleep may take ~30–50 seconds to spin up. Subsequent requests are instant.
- **Earth Engine "Cannot find images":** Sentinel-2 satellites orbit every 5 days. If searching a very narrow date range or setting cloud cover very low (e.g., 0%), Earth Engine may find zero clear images for that exact window. Try widening the date range (e.g., 2–3 months) or increasing the cloud limit to 30%.
- **CORS Error:** If you see a CORS warning in your browser console, make sure `CLIENT_ORIGIN=*` or your exact Vercel URL is added to your Render environment variables.
"# gee-satellite-project" 
