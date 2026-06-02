# ParkView — Miami Design District
### Real-Time Drone Parking Occupancy System

![ParkView Dashboard](parkview-dashboard-livemap.png)

A computer-vision system that uses a fleet of autonomous drones to monitor and report real-time parking availability across the Miami Design District (NE 38th–43rd St corridor). Built as a proposal for the City of Miami.

---

## How It Works

1. **10-drone fleet** patrols the NE 38th–43rd St corridor at 25–30m altitude on a 3-minute scan rotation
2. Each drone streams footage to an onboard **Jetson Nano** running **YOLOv8-nano** inference at 15 fps
3. Detections are pushed to a **PostgreSQL + PostGIS** backend via WebSocket
4. The **ParkView dashboard** surfaces live availability, zone occupancy, fleet status, and occupancy forecasts

---

## Model Performance

Fine-tuned **YOLOv8-nano** on the [PKLot dataset](https://web.inf.ufpr.br/vri/databases/parking-lot-database/) — 12,000+ labeled aerial parking images.

| Set | Images | Precision | Recall | mAP@50 | mAP@50-95 |
|-----|--------|-----------|--------|--------|-----------|
| Train | 8,692 | 99.8% | 99.8% | 99.5% | — |
| Val | 1,863 | 99.8% | 99.8% | 99.5% | — |
| **Test** | **1,242** | **99.8%** | **99.7%** | **99.4%** | **96.9%** |

**Per-class (test set · 70,684 instances):**

| Class | Precision | Recall | mAP@50 | mAP@50-95 |
|-------|-----------|--------|--------|-----------|
| space-empty | 99.7% | 99.6% | 99.4% | 97.5% |
| space-occupied | 99.9% | 99.8% | 99.4% | 96.4% |

**Inference speed (Tesla T4):** 1.0ms preprocess · 4.1ms inference · 5.2ms postprocess

![Model Performance Tab](parkview-dashboard-model.png)

---

## Dashboard Features

| Tab | Description |
|-----|-------------|
| Live Map | Real-time spot-by-spot grid across 12 city blocks · 232 monitored spots |
| Fleet Status | Per-drone battery, zone, altitude, speed, and charge rotation |
| Model Performance | Train/val/test metrics, loss curves, per-class breakdown |
| Analytics | Hourly occupancy charts, supply vs. demand visualization |
| Predictions | 8-hour occupancy forecast based on historical patterns |
| Settings | Drone fleet config, ML thresholds, coverage zone boundaries |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Computer Vision | YOLOv8-nano (Ultralytics 8.4.60) |
| Training | Google Colab · Tesla T4 GPU · PyTorch 2.11 + CUDA 12.8 |
| Edge Inference | NVIDIA Jetson Nano · TensorRT |
| Dataset | PKLot (fine-tuned) |
| Backend | Python · PostgreSQL · PostGIS · WebSocket |
| Frontend | Vanilla HTML/CSS/JS · Art Deco design system |

---

## Coverage Zone

**Miami Design District** — NE 38th–43rd St · N Miami Ave to NE 2nd Ave
- 232 monitored street-level parking spots
- 6 zone blocks with per-block occupancy tracking

---

## Status

Prototype dashboard complete. Model training and evaluation complete.
Proposed for City of Miami pilot program — Design District.

---

## License

© 2026 Fabiana C.P. · Nod Coding Stockholm. All Rights Reserved.
See [LICENSE](LICENSE) for terms.
