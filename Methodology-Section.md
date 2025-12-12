# Methodology

## 🤖 Data Collection
Field data collection was conducted at the **Kellner Family Athletic Center** construction site. We chose a mobile robotic platform to capture the dynamic, egocentric perspective that stationary cameras miss.

### Hardware Setup
* **Robot:** Unitree B2 Commercial Quadruped. Selected for its ability to navigate uneven terrain and 4-5 hour battery life.
* **Sensors:** ZED 2i Stereo Camera (providing RGB and Depth).

### Strategy
The robot was manually navigated between random waypoints to cover diverse zones—including material storage and active machinery routes—ensuring the dataset reflects the unpredictability of real sites.

---

## 🛠 Data Processing Pipeline
We developed a custom Python pipeline to convert raw video into trajectory sequences.

### The Pipeline Steps
1.  **Object Tracking:** Detects agents (workers/vehicles) and assigns unique IDs to maintain consistency across frames.
2.  **Centroid Calculation:** Computes the center $(u, v)$ of each bounding box.
3.  **Sequence Generation:** Aggregates coordinates into continuous time-series tracks.

### Processing Logic
The figure below summarizes the algorithmic flow used to generate the dataset from the raw video inputs:

![Algorithm Logic](https://raw.githubusercontent.com/kanompangB/CS566_Vision-Based-Dynamic-Objects-Path-Prediction-for-Safer-Robot-Navigation-on-Construction-Sites/main/images/Algorithm.png)

### Dataset Formulation
To train the model, we split the data into sliding windows:
* **Observation ($X$):** Past coordinates (Input).
* **Ground Truth ($Y$):** Future coordinates (Target).