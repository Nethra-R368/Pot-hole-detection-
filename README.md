# 🛣️ RoadVision AI
### AI-Powered Road Infrastructure Assessment & Maintenance Prioritization

> An intelligent computer vision system that automatically detects potholes, road encroachments, and lane conditions using Deep Learning, enabling authorities to prioritize maintenance through an interactive GIS dashboard.

---

## 📌 Overview

Road infrastructure plays a critical role in ensuring transportation safety and economic development. Traditional road inspections are labor-intensive, time-consuming, and often fail to detect issues before they become hazardous.

RoadVision AI leverages **Artificial Intelligence**, **Computer Vision**, and **Geospatial Visualization** to automate road condition assessment from traffic and satellite imagery.

The system detects road anomalies, evaluates lane quality, computes an overall **Road Quality Score (RQS)**, and visualizes results on an interactive dashboard for government authorities and urban planners.

Developed as part of **MobilityX 2.0 – 24 Hour Hackathon**.

---

# 🚀 Key Features

### 🕳️ Automated Pothole Detection
- Detects potholes using YOLOv8
- Bounding box visualization
- Confidence score prediction
- Real-time inference

---

### 🚧 Road Encroachment Detection

Automatically identifies:

- Illegal roadside encroachments
- Road obstructions
- Infrastructure violations

---

### 🛣️ Lane Detection

Uses LaneNet to:

- Detect lane boundaries
- Estimate lane width
- Analyze road geometry
- Evaluate lane quality

---

### 📊 Road Quality Score (RQS)

Generates a comprehensive road quality score (0–100) based on:

- Number of potholes
- Lane quality
- Lane width
- Sidewalk coverage
- Encroachments

---

### 🌍 Interactive Dashboard

Visualizes results using:

- Streamlit
- Folium Maps
- Heatmaps
- Geographic overlays
- Road quality visualization

---

### 📷 Multiple Input Sources

Supports:

- Traffic camera images
- Uploaded images
- Webcam input
- Satellite imagery

---

# 🎯 Problem Statement

Current road inspection methods are:

- Manual
- Expensive
- Slow
- Limited to pothole surveys

They often fail to detect:

- Lane deterioration
- Road encroachments
- Overall infrastructure quality

This project introduces an AI-driven solution capable of performing comprehensive road assessment automatically.

---

# 💡 Proposed Solution

RoadVision AI integrates multiple computer vision models into a single intelligent pipeline.

Workflow:

```
Traffic/Satellite Images
        │
        ▼
 Image Preprocessing
        │
        ▼
 YOLOv8 Object Detection
        │
        ▼
 LaneNet Lane Detection
        │
        ▼
 Road Quality Score
        │
        ▼
 Dashboard + GIS Heatmaps
```

---

# 🖥️ Tech Stack

## Artificial Intelligence

- YOLOv8
- LaneNet
- PyTorch
- TensorFlow

---

## Backend

- Python

---

## Dashboard

- Streamlit
- Folium
---

# 📈 Results

The AI system successfully:

✅ Detects potholes

✅ Identifies road encroachments

✅ Performs lane detection

✅ Generates Road Quality Scores

✅ Displays maintenance priority maps

---

# 🌍 Real-World Applications

- Smart Cities
- Highway Maintenance
- Municipal Corporations
- Public Works Department
- Disaster Recovery
- Urban Planning
- Autonomous Infrastructure Monitoring


---

# 📜 License

This project was developed for educational and hackathon purposes.

---

# ⭐ Support

If you found this project useful, consider giving the repository a ⭐ on GitHub!
