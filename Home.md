# Vision-Based Dynamic Object Path Prediction for Safer Robot Navigation on Construction Sites

**Course:** CS566 - Computer Vision (Fall 2025)  
**University of Wisconsin-Madison**

### 👥 Team Members
* **Liqun Xu** (Civil & Environmental Engineering)
* **Pakorn Boonpetch (Print)** (Materials Science and Engineering)

---

## 🚀 Project Overview

This project aims to enhance safety on construction sites by enabling autonomous robots to predict the future paths of dynamic agents (workers and vehicles). We utilized a **Unitree B2 quadruped robot** to collect egocentric stereo video data and developed a pipeline to track and forecast trajectories in complex, unstructured environments.

### 🏆 Key Result Teaser
Below is a Bird's Eye View (BEV) reconstruction of our model's output. The system successfully predicts future trajectory plans (colored lines) based on the observed history of agents in the scene.

![BEV Prediction Result](https://raw.githubusercontent.com/kanompangB/CS566_Vision-Based-Dynamic-Objects-Path-Prediction-for-Safer-Robot-Navigation-on-Construction-Sites/main/images/tracjectory_example1.png)

---

## Key Objectives

1.  **Mobile Data Collection:** We deployed a Unitree B2 quadruped robot equipped with a ZED 2i stereo camera to capture authentic, ego-centric footage of active construction sites.
2.  **Pipeline Development:** We built a custom "Tracking-by-Detection" pipeline to process raw video into structured trajectory datasets ($X_{obs}$, $Y_{pred}$).
3.  **Path Prediction:** We trained a baseline model to forecast future movement, validating the feasibility of using robot-collected data for safety applications.

---

## Project Documentation

Please explore the detailed sections of our project via the links below:

* **[Methodology](Methodology)** – *Details on the Unitree B2 robot, ZED 2i camera, and our Python data processing pipeline.*
* **[Results & Discussion](Results)** – *Qualitative analysis of the trajectory predictions and discussion of challenges like occlusion and lighting.*