# Face Detection and Recognition System

Overview

This project implements a real-time Face Detection and Recognition System using OpenCV, Haar Cascade Classifier, and Deep Learning techniques.

The system can detect faces from images or live webcam feeds, extract facial features, and recognize individuals using a trained deep learning model.

---

Features

* Real-time face detection
* Face recognition using trained model
* Haar Cascade based face localization
* Dataset collection and preprocessing
* Deep learning model training
* Webcam integration
* Image-based recognition

---

Technologies Used

* Python
* OpenCV
* TensorFlow / Keras
* NumPy
* Pandas
* Jupyter Notebook

---

Project Structure

Face Detection/

├── collect_data.py

├── consolidated_data.py

├── face_detection.py

├── recognize.py

├── Face_Detection.ipynb

├── final_model.h5

├── haarcascade_frontalface_default.xml

└── Clean_Data/

---

 Workflow

1. Collect face images
2. Preprocess and organize data
3. Train recognition model
4. Save trained model (.h5)
5. Detect faces using Haar Cascade
6. Recognize faces in real time

---

How to Run

Install dependencies:

pip install -r requirements.txt

Run face detection:

python face_detection.py

Run face recognition:

python recognize.py

---

Future Improvements

* Attendance Management Integration
* Face Mask Detection
* Multi-person Recognition
* Cloud Deployment

---

Author

Dibya Shankar Pattanaik

ITER – SOA University
