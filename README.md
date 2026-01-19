# YOLO Based Football Analytics ⚽🤖

## Overview
**YOLO Based Football Analytics** is a computer vision–driven project that analyzes football match videos using the YOLO (You Only Look Once) object detection framework. The system detects and tracks players, referees, and the football to extract meaningful match insights such as team ball possession, player movement, speed, and distance covered.

The project integrates multiple real-world computer vision techniques—including object detection, clustering, optical flow, and perspective transformation—to transform raw video footage into actionable football analytics. It is suitable for both beginners exploring sports analytics and experienced machine learning engineers working on video analysis systems.

![Sample Output](output_videos/screenshot.png)

---

## Key Features
- 🧍 **Player, Referee & Ball Detection** using YOLO
- 🎽 **Team Assignment** based on jersey color using K-Means clustering
- ⚽ **Ball Possession Analysis** per team
- 🎥 **Camera Motion Estimation** using Optical Flow
- 📐 **Perspective Transformation** to convert pixel movement into real-world distance (meters)
- 🚀 **Player Speed & Distance Tracking**

---

## Techniques & Modules Used
- **YOLO (You Only Look Once)** – Real-time object detection  
- **K-Means Clustering** – Jersey color segmentation and team classification  
- **Optical Flow** – Camera motion estimation between frames  
- **Perspective Transformation** – Depth and scale correction  
- **Motion Analytics** – Player speed and distance calculation  

---

## Trained Models
- 📦 **YOLOv5 Trained Model**  
  [Download Model](https://drive.google.com/file/d/1DC2kCygbBWUKheQ_9cFziCsYVSRw6axK/view?usp=sharing)

---

## Sample Input Video
- 🎬 **Football Match Video**  
  [Download Sample Video](https://drive.google.com/file/d/1t6agoqggZKx6thamUuPAIdN_1zR9v9S_/view?usp=sharing)

---

## Requirements
Ensure the following dependencies are installed before running the project:

- Python 3.x
- `ultralytics`
- `supervision`
- OpenCV
- NumPy
- Matplotlib
- Pandas

---

## Use Cases
- Football match analytics and performance tracking
- Sports AI and computer vision research
- Player movement and tactical analysis
- Educational project for computer vision pipelines

---

## License
This project is intended for educational and research purposes.

---

⭐ *If you find this project useful, consider starring the repository!*
