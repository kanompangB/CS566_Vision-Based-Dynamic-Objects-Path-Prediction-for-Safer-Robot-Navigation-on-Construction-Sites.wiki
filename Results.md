# Results & Discussion

## 📊 Qualitative Analysis
Since quantitative metrics (like Average Displacement Error) require extensive ground-truth annotation that was beyond the scope of this semester's timeline, we focused on a visual assessment of the model's plausibility. We projected the model's predictions onto a **Bird's Eye View (BEV)** map to verify spatial accuracy.

### Visual Results
![BEV Results](https://raw.githubusercontent.com/kanompangB/CS566_Vision-Based-Dynamic-Objects-Path-Prediction-for-Safer-Robot-Navigation-on-Construction-Sites/main/images/tracjectory_example1.png)
*Figure 1: The system successfully predicts future paths (colored lines) that respect site boundaries and avoid static obstacles.*

The results confirm that the model has learned the underlying motion constraints of the site. The predicted trajectories generally adhere to navigable areas, avoiding static obstacles and following the natural flow of movement observed in the training data.

---

## 🎥 Project Demos
We have compiled demonstration videos showing the robot's trajectory prediction in different real-world scenarios. Click any image below to watch the full video on YouTube.

| **Scenario** | **Video Preview** |
| :--- | :--- |
| **Demo 1: Worker Tracking**<br>*(Observation of single worker movement)* | [![Demo 1](http://img.youtube.com/vi/SbxahVgZXRQ/0.jpg)](https://youtu.be/SbxahVgZXRQ) |
| **Demo 2: Worker Navigation**<br>*(Path prediction in open space)* | [![Demo 2](http://img.youtube.com/vi/kkIQapksrHE/0.jpg)](https://youtu.be/kkIQapksrHE) |
| **Demo 3: Extended Tracking**<br>*(Longer duration sequence)* | [![Demo 3](http://img.youtube.com/vi/5YX1D6-bqGg/0.jpg)](https://youtu.be/5YX1D6-bqGg) |
| **Demo 4: Heavy Machinery**<br>*(Interaction with Load & Truck)* | [![Demo 4](http://img.youtube.com/vi/UbX9YuenmH8/0.jpg)](https://youtu.be/UbX9YuenmH8) |

---

## ⚠️ Challenges & Limitations
While the preliminary results are promising, several challenges were observed during the processing and inference stages:

* **Occlusion Handling:** In crowded zones, dynamic occlusion from machinery occasionally interrupted the tracking continuity, leading to fragmented trajectory inputs.
* **Environmental Variance:** Extreme variations in lighting (e.g., transitions from direct sunlight to building shadows) affected the consistency of the detection module, occasionally introducing noise into the coordinate data.
* **Complex Interactions:** The current baseline model treats agents independently. It does not yet fully account for social interactions (e.g., a worker pausing to let a vehicle pass). Future work will incorporate **Social GANs** to better model these agent-to-agent dynamics.