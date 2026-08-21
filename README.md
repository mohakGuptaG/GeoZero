# GeoZero

**GeoZero** is a comprehensive carbon intelligence web application designed to help the Indian coal industry address climate change challenges. It empowers coal mine operators to make informed decisions by quantifying carbon footprints, projecting future emissions using machine learning, and offering pathways to achieve carbon neutrality. 

The application provides real-time emission estimation, carbon neutrality simulations, environmental risk assessment, carbon credit calculations, and interactive data visualizations. Users can also generate and store PDF reports of their analysis.

---

## Features

- **Emission Estimation:** Calculate the carbon footprint of coal mining operations based on excavation, transportation, fuel, and equipment usage.
- **Carbon Neutrality Simulations:** Explore strategies to achieve carbon neutrality by configuring electric vehicle (EV) transportation, green fuel transitions, and afforestation.
- **ML Predictions & Risk Mapping:** Predict future CO₂ emissions and generate an environmental risk score using pre-trained machine learning models, displayed on an interactive map.
- **Data Visualization:** Visualize emission data and neutralization pathways through interactive charts and graphs.
- **Carbon Credit Calculations:** Estimate potential carbon credits and their market value based on emission reductions.
- **PDF Report Management:** Generate comprehensive PDF reports and store them in the cloud (Cloudinary & Firebase Firestore) for future retrieval and review.

---

## Technology Stack

### Frontend
- **React:** Component-based UI library.
- **Vite:** Next-generation frontend build tool and development server.
- **Tailwind CSS:** Utility-first CSS framework for design and styling.
- **GSAP:** GreenSock Animation Platform for premium frontend transitions and animations.
- **Leaflet & React Leaflet:** Open-source interactive maps for visualizing risk zones.
- **Chart.js & React-Chartjs-2:** High-performance charting library.

### Backend
- **Python (Flask):** Lightweight WSGI web framework.
- **Firebase Auth & Firestore:** Cloud services for secure user authentication and database management.
- **Cloudinary:** Cloud storage service for storing generated PDF reports.
- **Scikit-learn:** Python ML library used to train and run predictive models.

---

## Architecture

GeoZero is built on a modern decoupled architecture:

```mermaid
graph TD
    A[React Frontend] -->|REST API Requests| B[Flask Backend]
    A -->|Authentication & DB Lookup| C[Firebase Auth & Firestore]
    A -->|Upload PDF Reports| D[Cloudinary]
    B -->|Predictive Inference| E[ML Models config.py/ml_predict.py]
```

- **Frontend:** Single Page Application (SPA) communicating with the backend via REST endpoints and with Firebase for user/auth management.
- **Backend:** Flask API handling emission calculation logic, afforestation land estimations, and ML-based predictions.
- **ML Components:** A regression model to predict future emissions and a classifier/regression model to calculate environmental risk scores based on mine operation parameters.

---

## Machine Learning

The backend contains two predictive models under the `backend/ml` directory, which are trained using historic mining datasets:
1. **CO₂ Prediction Model (`model_co2.pkl`):** Predicts future CO₂ emissions (in tons) based on mine excavation volumes, transportation distance, fuel types, and equipment running hours.
2. **Risk Assessment Model (`model_risk.pkl`):** Estimates an environmental risk score (0-100) based on operational capacity and geographic coordinates.

---

## Emission Calculation

GeoZero utilizes specific emission factors to calculate carbon footprints (configured in `backend/config.py`):
- **Excavation Emissions:** Excavation tonnage multiplied by the excavation factor ($94.6\text{ kg CO}_2/\text{ton}$).
- **Transportation Emissions:** Distance traveled multiplied by the transportation factor ($74.1\text{ kg CO}_2/\text{km}$) with a route efficiency multiplier.
- **Equipment Emissions:** Operational hours multiplied by the equipment factor ($73.3\text{ kg CO}_2/\text{hr}$).
- **Fuel Emissions:** Combustible fuel usage multiplied by fuel-specific carbon emission factors (e.g. Coal: $2.42$, Oil: $3.17$, Natural Gas: $2.75$).

---

## Carbon Neutralisation

The simulation engine calculates mitigation pathways:
- **EV Transition:** Reduces transportation emissions by an EV efficiency constant.
- **Green Fuel Transition:** Reduces fuel footprint based on the percentage of green fuel transition.
- **Afforestation (Sequestration):** Calculates the hectares of land required for afforestation based on a carbon sequestration rate ($2.2\text{ tons of CO}_2/\text{hectare/year}$).
- **Electricity Savings:** Estimates electricity offsets based on reduced footprints.

---

## Environment Variables

### Backend (`backend/.env`)
Create a `.env` file inside the `backend` folder:
```env
SECRET_KEY=your-secret-key-here
FLASK_APP=app.py
FLASK_ENV=development
```

### Frontend (`frontend/.env`)
Create a `.env` file inside the `frontend` folder:
```env
VITE_FIREBASE_API_KEY=your-firebase-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-firebase-auth-domain
VITE_FIREBASE_PROJECT_ID=your-firebase-project-id
VITE_FIREBASE_MESSAGING_SENDER_ID=your-firebase-messaging-sender-id
VITE_FIREBASE_APP_ID=your-firebase-app-id
VITE_CLOUDINARY_UPLOAD_PRESET=your-cloudinary-upload-preset
VITE_CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
VITE_API_URL=http://localhost:5000
```

---

## Installation and Setup

### Prerequisites
- **Node.js** (v16+)
- **Python** (v3.9+)

### 1. Backend Setup
1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Create and activate a Python virtual environment:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start the Flask server:
   ```bash
   flask run
   ```
   The backend will run on `http://localhost:5000`.

### 2. Frontend Setup
1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install Node packages:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   The frontend will run on `http://localhost:3000`.

---

## API Endpoints

- `POST /calculate` - Computes emission metrics based on mine metrics.
- `POST /neutralise` - Computes reduction pathways and afforestation needs.
- `POST /predict` - Inputs operational variables to run ML prediction and returns CO₂ estimate, risk score, and map heatmap points.
- `GET /constants` - Retrieves configured emission factors and constants.
- `GET /health` - Service health status endpoint.

---

## Project Structure

```
GeoZero/
├── backend/
│   ├── ml/                 # ML training scripts and serialized models (.pkl)
│   ├── routes/             # Blueprint APIs (emissions, neutralisation, predict, meta)
│   ├── services/           # Computation and prediction logic
│   ├── app.py              # Main Flask application entry point
│   ├── config.py           # Configuration and emission factor constants
│   └── requirements.txt    # Python dependencies
├── frontend/
│   ├── public/             # Static public assets
│   ├── src/
│   │   ├── api/            # API client
│   │   ├── components/     # UI components (charts, map, form, layout)
│   │   ├── context/        # React Context providers (Firebase, Theme)
│   │   ├── pages/          # App pages (Home, Estimate, Calculations, Auth)
│   │   └── App.jsx         # App routing entry point
│   ├── index.html          # HTML template
│   ├── package.json        # Frontend dependencies and scripts
│   └── vite.config.js      # Vite configurations
└── README.md
```

---

## Screenshots

*Placeholders for user interface screenshots:*
![GeoZero Dashboard](https://github.com/mohakGuptaG/GeoZero/raw/main/screenshots/dashboard_placeholder.png)

---

## Future Improvements
- **Real-Time IoT Integration:** Support live telemetry from mining equipment.
- **Blockchain for Carbon Credits:** Tokenize calculated carbon credits on-chain for secure verification and trading.
- **Enhanced Afforestation Planning:** Integrate satellite imagery for geographic afforestation assessments.

---

## Author
- **Author:** Mohak Gupta
- **Email:** mohakgupta1022@gmail.com
- **GitHub Profile:** [mohakGuptaG](https://github.com/mohakGuptaG)
- **Repository URL:** [https://github.com/mohakGuptaG/GeoZero](https://github.com/mohakGuptaG/GeoZero)