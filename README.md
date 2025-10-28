# Pose Estimation and Human Attribute Recognition

This project demonstrates **real-time human pose estimation and emotion recognition** using the **YOLOv5 model** integrated with the **Oak-D Lite depth camera**.  
It detects and classifies human emotional states — such as **happy**, **sad**, and **drowsy** — while also tracking body pose for a deeper understanding of human behavior.

---

## 🎯 Project Overview

The main goal of this project is to combine **computer vision**, **deep learning**, and **depth sensing** to enable machines to interpret human emotions and poses in real time.  
The Oak-D Lite camera provides both RGB and depth data, improving the model’s robustness under various lighting and background conditions.  

This system serves as a foundation for applications in:
- Human-computer interaction  
- Surveillance systems  
- Autonomous robots  
- Assistive and monitoring technologies  

---

## 🧠 Key Features

- Real-time human detection using **YOLOv5**  
- Facial emotion classification (**Happy**, **Sad**, **Drowsy**)  
- Pose estimation and tracking  
- Integration with **Oak-D Lite depth camera** for 3D data  
- Live visualization using **OpenCV**  
- Modular and well-structured code for experimentation and extension  

---

## 🧩 Technologies Used

| Category | Tools / Frameworks |
|-----------|--------------------|
| Programming Language | Python |
| Deep Learning Model | YOLOv5 |
| Computer Vision | OpenCV |
| Depth Sensing | DepthAI |
| Hardware | Oak-D Lite Camera |
| Environment | Jupyter Notebook |
| Image annotation | LabelImg |
---

## ⚙️ Installation and Setup

### Prerequisites
- Python 3.8 or higher  
- Git installed  
- Oak-D Lite camera setup and DepthAI drivers installed  

### Steps

```bash
# Clone this repository
git clone https://github.com/JamesOjih/Pose-Estimation-Project.git

# Navigate into the project directory
cd Pose-Estimation-Project

# (Optional) Create and activate a virtual environment
python -m venv myenv
source myenv/bin/activate   # macOS/Linux
myenv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt
```

---

## ▶️ How to Run

1. Connect your **Oak-D Lite camera** to your computer.  
2. Open the **`Project_live.ipynb`** notebook.  
3. Run all cells sequentially to start the system.  
4. The video feed will display:  
   - Detected human poses  
   - Recognized emotional states  
   - Depth visualization (optional)  

---

## 🗂️ Project Structure

```
Pose-Estimation-Project/
│
├── 1_datapreparation/        # Data collection and preprocessing scripts
├── depthai/                  # DepthAI configurations and camera interface
├── yolo_training/            # YOLOv5 model training scripts and weights
├── myenv/                    # Local virtual environment (ignored by Git)
├── Project_live.ipynb        # Main Jupyter Notebook
├── requirements.txt          # Dependencies
└── README.md                 # Project documentation
```

---

## 📈 Results and Discussion

The system successfully demonstrated the ability to recognize and classify human emotions while performing pose estimation in real time.  
Integrating **depth information** from the Oak-D Lite improved detection accuracy and stability, especially in low-light or cluttered environments.  

---

## 🚀 Future Improvements

- Extend emotion recognition to include more classes (e.g. anger, surprise)  
- Integrate real-time alert systems for drowsiness detection  
- Optimize YOLOv5 inference for embedded and low-power devices  
- Explore model quantization for deployment on microcontrollers  

---

## 👨‍💻 Author

**James Ojih**  
🎓 Graduate, Mechatronics Engineering (2025)  
📍 Areas of Interest: Data Science, Machine Learning, Artificial Intelligence, and Robotics  
📧 **ojihjames1@gmail.com**  
🌐 [GitHub Profile](https://github.com/JamesOjih)

---

## 🪪 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute with proper credit.

---
