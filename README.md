# Real-Time ISS Tracker

> **Built by CosmoCoder Nihal**

Live Demo: [https://nihaorbit.live](https://nihaorbit.live)  
YouTube: [CosmoCoder Niha](https://youtube.com/@CosmoCoderNiha)  
Built by: **Nihal**

---

## Project Overview

| Feature               | Status       | Description |
|-----------------------|--------------|-------------|
| Live ISS Tracking     | Done      | Real-time position using `wheretheiss.at` API |
| Interactive Map       | Done      | 2D Leaflet + Orbit Path |
| Responsive Design     | Done      | Mobile & Desktop |

---

## Tech Stack

- **Frontend**: React 
- **Map**: react-leaflet + OpenStreetMap  
- **Icons**: lucide-react  
- **Styling**: Tailwind CSS  
- **Data**: `https://api.wheretheiss.at/v1/satellites/25544`  


---

## Project Structure

src/
├── components/
│   └── ISSTracker.jsx     Live map + data
├── App.jsx                Entry point
├── main.jsx               React root
├── index.html
└── assets/
    └── iss-icon.png       Custom marker


---

## How It Works (Text Flow)

1. User opens `nihaorbit.live`  
2. App fetches ISS data every 5 seconds  
3. API returns: `{lat, lng, velocity, altitude}`  
4. Map updates marker + draws orbit path  
5. Dashboard shows live stats  

---

## Data Accuracy

| Source                | Update     | Accuracy | Notes |
|-----------------------|------------|----------|-------|
| wheretheiss.at        | ~5 sec     | ±1–2 km  | NORAD TLE |
| NASA Spot The Station | ~1 min     | ±0.5 km  | Official |
| Open-Notify           | ~10 sec    | ±2 km    | Community |

> **We use `wheretheiss.at` — fastest free real-time API**

