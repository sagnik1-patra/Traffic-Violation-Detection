#  AI-Based Traffic Violation Detector from CCTV Footage

Automatically detect and flag traffic violations such as **red-light jumping**, **wrong-way driving**, and **over-speeding** using computer vision on CCTV feeds.

---

##  Objective

- Detect red-light violations using YOLOv8
- Predict vehicle behavior on road frames
- OCR license plates (optional)
- Generate heatmaps and safety maps for traffic insights

---

##  Project Structure

Traffic Violation/
├── images/ # Extracted frames from videos
│ ├── train/
│ └── val/
├── labels/ # YOLO-format label files
│ ├── train/
│ └── val/
├── traffic_violation.yaml # Dataset config for YOLO
├── traffic_violations.csv # Violation logs from videos
├── violation_model.h5 # Dummy Keras model (optional)
├── best.pt # Trained YOLOv8 model
├── predictions/ # Inference results
├── accuracy_graph.png # Simulated training accuracy plot
├── violation_heatmap.png # Heatmap of high-risk zones
├── safety_map.png # Inverse heatmap
└── *.mp4 # Original input CCTV footage

yaml
Copy
Edit

---

##  Key Features

| Feature                   | Method / Tool        |
|---------------------------|----------------------|
| Red-light violation       | YOLOv8 (Ultralytics) |
| OCR License Plate         | EasyOCR/Tesseract    |
| Frame extraction          | OpenCV               |
| CSV + YAML generation     | Python scripts       |
| Heatmap + Safety Map      | Matplotlib + Seaborn |
| Web-based demo (optional) | Streamlit/Flask      |

---

##  Dataset Preparation

Use two video files:

- `traffic_video_original.mp4`
- `traffic_video_modified.mp4`

Run the Python script below to:
- Extract frames
- Generate YOLO `.txt` labels
- Create `traffic_violation.yaml` and `traffic_violations.csv`
- Save dummy Keras model as `.h5`

```bash
python traffic_violation_processor.py
 YOLOv8 Training
Ensure Ultralytics is installed:

bash
Copy
Edit
pip install ultralytics
Run training:

bash
Copy
Edit
yolo detect train data=traffic_violation.yaml model=yolov8n.pt epochs=50 imgsz=640
This creates runs/detect/train/weights/best.pt

 YOLOv8 Inference
Use the trained model to predict violations on sample frames:

bash
Copy
Edit
python yolo_inference.py
Sample script (inside yolo_inference.py):

python
Copy
Edit
from ultralytics import YOLO
model = YOLO("best.pt")
results = model("images/val/sample.jpg", save=True)
 Visualizations
Generate model accuracy graph, violation heatmap, and safety map:

bash
Copy
Edit
python visualization_and_analysis.py
Generated files:

accuracy_graph.png

violation_heatmap.png

safety_map.png

 Output Examples
1. Violation Detection


2. Violation Heatmap


3. Safety Map


 Future Add-ons
Real-time detection from IP camera

License plate extraction with OCR

Streamlit dashboard with daily summaries

Telegram/email alerts for violations

 Dependencies
bash
Copy
Edit
pip install ultralytics opencv-python matplotlib seaborn pandas numpy keras
 Contact
Author: Sagnik Patra
Institution: IIIT Trichy
Feel free to raise an issue or suggestion!
