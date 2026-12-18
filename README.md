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

### Step 2: Commit Your Project
```bash
# 3. Stage all clean project files
git add .

# 4. Create your first commit
git commit -m "Initial commit: TerraView satellite imagery application"
```

### Step 3: Push to GitHub
1. Go to [GitHub.com](https://github.com/) and click **New Repository**.
2. Name your repository (e.g., `gee-satellite-app`) and leave it **Public** or **Private**. Do **not** check "Add a README" or ".gitignore" on GitHub since we already created them.
3. Copy the repository URL (e.g., `https://github.com/YOUR_USERNAME/gee-satellite-app.git`) and run:

```bash
# 5. Rename branch to main
git branch -M main

# 6. Link your local project to GitHub
git remote add origin https://github.com/YOUR_USERNAME/gee-satellite-app.git

# 7. Push your project
git push -u origin main
```

---

## Online Deployment Guide

To make your application accessible to anyone on the internet, deploy the backend to **Render** and the frontend to **Vercel**.

```
  ┌─────────────────────────┐               ┌─────────────────────────┐
  │      Vercel (React)     │ ──(API calls)─▶ │   Render (Node+Python)  │
  │  https://app.vercel.app │               │  https://api.render.com │
  └─────────────────────────┘               └───────────┬─────────────┘
                                                        │ (GEE API)
                                                        ▼
                                            ┌─────────────────────────┐
                                            │   Google Earth Engine   │
                                            └─────────────────────────┘
```

---

### Step 1: Cloud Earth Engine Authentication (Service Account)

Because cloud hosts like Render cannot run interactive browser logins (`earthengine authenticate`), Google Earth Engine uses a **Google Cloud Service Account** in production:

1. Open the [Google Cloud Console Credentials Page](https://console.cloud.google.com/apis/credentials).
2. Select your Google Cloud project (e.g., `gee-satellite-project-515716`).
3. Click **+ CREATE CREDENTIALS** ➔ **Service account**.
4. Enter a name (e.g. `gee-satellite-worker`) and click **CREATE AND CONTINUE**.
5. Assign the role **Earth Engine Resource Viewer** or **Service Account Token Creator**, then click **DONE**.
6. Register the service account with Earth Engine:
   - In Google Cloud Console, visit [Earth Engine Access](https://signup.earthengine.google.com/) or register the service account email (`gee-satellite-worker@YOUR_PROJECT.iam.gserviceaccount.com`).
7. In Google Cloud Console under **Service Accounts**, click on your newly created service account ➔ go to the **KEYS** tab ➔ click **ADD KEY** ➔ **Create new key** ➔ select **JSON** ➔ click **CREATE**.
8. A `.json` key file will download to your computer. Open this file in Notepad or VS Code and copy its entire contents.

---

### Step 2: Deploy Backend to Render

1. Sign up or log in at [Render.com](https://render.com/).
2. On your Render Dashboard, click **New +** ➔ select **Web Service**.
3. Choose **Build and deploy from a Git repository** and connect your GitHub repository (`gee-satellite-app`).
4. Configure the Web Service settings:
   - **Name:** `terraview-satellite-api` (or any name you choose)
   - **Region:** Choose the region closest to you (e.g. Frankfurt, Oregon, Singapore)
   - **Root Directory:** `server`
   - **Runtime:** `Node`
   - **Build Command:** `npm install && pip install -r requirements.txt`
   - **Start Command:** `node index.js`
   - **Instance Type:** `Free`
5. Scroll down to **Environment Variables** and click **Add Environment Variable**:
   | Key | Value | Description |
   | :--- | :--- | :--- |
   | `PORT` | `5000` | Server listening port |
   | `DEMO_MODE` | `false` | Enables live Earth Engine satellite imagery |
   | `GEE_PROJECT_ID` | `your-google-cloud-project-id` | Your Google Cloud project ID |
   | `GEE_SERVICE_ACCOUNT_KEY` | *(Paste the entire JSON key copied in Step 1)* | Production GEE authorization key |
   | `CLIENT_ORIGIN` | `*` | Allows your frontend to make API calls |
6. Click **Create Web Service**.
7. Wait 2–3 minutes for Render to finish building. Once active, copy your backend URL (e.g., `https://terraview-satellite-api.onrender.com`).
8. Verify it by visiting `https://terraview-satellite-api.onrender.com/api/health` in your browser. It should return `{"ok": true, "status": "online"}`.

---

### Step 3: Deploy Frontend to Vercel

1. Sign up or log in at [Vercel.com](https://vercel.com/).
2. Click **Add New...** ➔ **Project**.
3. Import your GitHub repository (`gee-satellite-app`).
4. In the configuration screen:
   - **Project Name:** `terraview-satellite-client`
   - **Framework Preset:** `Vite`
   - **Root Directory:** Click **Edit** and select `client` (Click **Continue**).
5. Expand the **Environment Variables** section:
   - **Key:** `VITE_API_URL`
   - **Value:** Paste your Render backend URL (e.g., `https://terraview-satellite-api.onrender.com` without trailing slash).
6. Click **Deploy**.
7. In ~60 seconds, Vercel will provide your live deployment URL (e.g., `https://terraview-satellite-client.vercel.app`).
8. Open your live app in any browser or on your smartphone:
   - The API indicator will turn green: **API ONLINE**.
   - Click **Pick on Map** to choose any coordinate on Earth.
   - Click **Retrieve satellite image** to fetch real Sentinel-2 or Landsat 8 satellite imagery!

---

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
