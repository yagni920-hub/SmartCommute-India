# SmartCommute India 🚦♿

> **Problem Track:** Safety, Accessibility & Efficiency in Urban Commuting
> **MVP Status:** Functional Prototype developed in 48 hours for the Urban Mobility Hackathon.

SmartCommute India leverages simulated IoT transit streams, multimodal routing weights, and accessibility matrices to solve India's $22 Billion traffic congestion crisis and address critical pedestrian safety hazards.

---

## 🛠️ Tech Stack & System Architecture
{
  "city": "Mumbai",
  "demo_route": {
    "origin": "Bandra West",
    "destination": "Lower Parel",
    "standard_path": {
      "total_time_mins": 55,
      "safety_rating": "2.5/5",
      "accessibility_score": "10%",
      "legs": [
        {
          "mode": "Walking",
          "duration": 10,
          "alert": "High accident zone. Unmarked pedestrian crossings.",
          "coordinates": [[19.0522, 72.8258], [19.0540, 72.8300]]
        },
        {
          "mode": "Conventional Auto/Cab",
          "duration": 45,
          "alert": "Severe gridlock on Western Express Highway. 25-minute delay.",
          "coordinates": [[19.0540, 72.8300], [18.9950, 72.8250]]
        }
      ]
    },
    "smartcommute_optimized_path": {
      "total_time_mins": 32,
      "safety_rating": "4.9/5",
      "accessibility_score": "95%",
      "legs": [
        {
          "mode": "Voice-Guided E-Scooter / Pedestrian Walkway",
          "duration": 5,
          "infrastructure": "Smart Pedestrian Crossings Active (Night-vision/CV equipped)",
          "coordinates": [[19.0522, 72.8258], [19.0620, 72.8350]]
        },
        {
          "mode": "Mumbai Metro (Line 3)",
          "duration": 20,
          "infrastructure": "100% Wheelchair Accessible Platforms & Level Boarding",
          "coordinates": [[19.0620, 72.8350], [18.9980, 72.8290]]
        },
        {
          "mode": "Smart Feeder EV Bus",
          "duration": 7,
          "infrastructure": "IoT Priority Routing Enabled",
          "coordinates": [[18.9980, 72.8290], [18.9950, 72.8250]]
        }
      ]
    }
  }
}## 💻 Component 3: Mapbox Routing Core Boilerplate (`App.js`)
*Give this to your frontend developer.* This sets up the structural template to switch rendering paths between the standard gridlock route and your SmartCommute path when the user clicks the filter toggle.

```javascript
import React, { useState } from 'react';
import routeData from './routes_data.json';

function App() {
  const [prioritizeSafety, setPrioritizeSafety] = useState(false);
  const currentPath = prioritizeSafety 
    ? routeData.demo_route.smartcommute_optimized_path 
    : routeData.demo_route.standard_path;

  return (
    <div style={{ display: 'flex', height: '100vh', fontFamily: 'sans-serif' }}>
      {/* Sidebar Controls */}
      <div style={{ width: '350px', padding: '20px', background: '#0f172a', color: '#fff' }}>
        <h2>SmartCommute India</h2>
        <p><strong>Route:</strong> {routeData.demo_route.origin} → {routeData.demo_route.destination}</p>
        
        <hr style={{ borderColor: '#334155', margin: '20px 0' }} />
        
        {/* The Magic Feature Switch */}
        <label style={{ display: 'flex', alignItems: 'center', gap: '10px', cursor: 'pointer', background: '#1e293b', padding: '15px', borderRadius: '8px' }}>
          <input 
            type="checkbox" 
            checked={prioritizeSafety} 
            onChange={() => setPrioritizeSafety(!prioritizeSafety)} 
            style={{ width: '20px', height: '20px' }}
          />
          <div>
            <strong>Prioritize Safety & Accessibility</strong>
            <div style={{ fontSize: '11px', color: '#94a3b8' }}>Activates CV Crossings & Wheelchair Routes</div>
          </div>
        </label>

        {/* Dynamic Metrics Panel */}
        <div style={{ marginTop: '30px', padding: '15px', borderRadius: '8px', background: prioritizeSafety ? '#065f46' : '#1e293b' }}>
          <h4>📊 Trip Metrics:</h4>
          <p>⏱️ <strong>Est. Time:</strong> {currentPath.total_time_mins} Mins</p>
          <p>🛡️ <strong>Safety Rating:</strong> {currentPath.safety_rating}</p>
          <p>♿ <strong>Accessibility:</strong> {currentPath.accessibility_score}</p>
        </div>
      </div>

      {/* Map Placeholder View Area */}
      <div style={{ flex: 1, background: '#e2e8f0', display: 'flex', justifyContent: 'center', alignItems: 'center', position: 'relative' }}>
        <div style={{ padding: '20px', background: '#fff', borderRadius: '8px', boxShadow: '0 4px 6px -1px rgba(0,0,0,0.1)' }}>
          <h3>🗺️ Map Tracking View Simulator</h3>
          <p>Rendering <strong>{prioritizeSafety ? "Optimized Multimodal Layers" : "Standard Highway Route"}</strong> with {currentPath.legs.length} legs.</p>
          <ul>
            {currentPath.legs.map((leg, i) => (
              <li key={i}><strong>{leg.mode}:</strong> {prioritizeSafety ? leg.infrastructure : leg.alert}</li>
            ))}
          </ul>
        </div>
      </div>
    </div>
  );cd frontend
npm install
npm start
}

export default App;
