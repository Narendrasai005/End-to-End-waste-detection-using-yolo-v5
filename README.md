# End-to-End-waste-detection-using-yolo-v5
# ♻️ End-to-End Waste Detection Using YOLOv5

An end-to-end computer vision application that detects waste objects using the **YOLOv5** object detection model. The project provides a complete machine learning pipeline, from data ingestion and validation to model training and deployment through a Flask web application.

---

## 📌 Project Overview

Waste segregation is an important step toward efficient recycling and environmental sustainability. This project automates waste detection using the YOLOv5 deep learning model, enabling users to upload an image and detect waste objects accurately.

The project follows a modular machine learning architecture with separate components for data ingestion, validation, model training, and prediction.

---

## 🚀 Features

- End-to-end machine learning pipeline
- Waste detection using **YOLOv5**
- Image upload through a Flask web application
- Modular project architecture
- Docker support
- GitHub Actions CI/CD
- AWS & Azure deployment ready
- Easy model retraining

---

## 🛠 Tech Stack

### Programming Language
- Python 3.7+

### Deep Learning
- YOLOv5
- PyTorch

### Web Framework
- Flask

### Libraries
- OpenCV
- NumPy
- Pandas
- Matplotlib
- PyYAML

### DevOps
- Docker
- GitHub Actions
- AWS EC2
- AWS ECR
- Azure Web Apps

---

## 📂 Project Structure

```
End-to-End-Waste-Detection/
│
├── app.py
├── requirements.txt
├── setup.py
├── Dockerfile
│
├── data/
│
├── templates/
│   └── index.html
│
├── wasteDetection/
│   ├── components/
│   ├── constant/
│   ├── entity/
│   ├── exception/
│   ├── logger/
│   ├── pipeline/
│   └── utils/
│
├── yolov5/
│
├── research/
│
└── README.md
```

---

## ⚙️ Machine Learning Pipeline

The project follows these stages:

1. Data Ingestion
2. Data Validation
3. Model Training
4. Model Evaluation
5. Prediction
6. Web Deployment

---

## 📊 Workflow

```
Dataset
      │
      ▼
Data Ingestion
      │
      ▼
Data Validation
      │
      ▼
YOLOv5 Model Training
      │
      ▼
Model Saving
      │
      ▼
Flask Application
      │
      ▼
Waste Detection Result
```

---

## 💻 Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/End-to-End-Waste-Detection.git
```

### Navigate into the project

```bash
cd End-to-End-Waste-Detection
```

### Create a virtual environment

```bash
conda create -n waste python=3.7 -y
```

Activate the environment:

```bash
conda activate waste
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
python app.py
```

Open your browser and visit:

```
http://localhost:5000
```

---

## 📸 How It Works

1. Upload an image containing waste.
2. The image is processed using the trained YOLOv5 model.
3. Waste objects are detected.
4. Bounding boxes are drawn around detected objects.
5. Detection results are displayed in the web application.

---

## 📁 Components

- **Data Ingestion** – Loads the dataset.
- **Data Validation** – Validates dataset quality.
- **Model Trainer** – Trains the YOLOv5 model.
- **Prediction Module** – Performs waste detection.
- **Flask App** – Provides a user-friendly interface.

---

## 🐳 Docker Support

Build the Docker image:

```bash
docker build -t waste-detection .
```

Run the container:

```bash
docker run -p 5000:5000 waste-detection
```

---

## ☁️ Deployment

The project includes configuration for:

- AWS EC2
- AWS ECR
- GitHub Actions CI/CD
- Azure Web Apps

---

## 📈 Future Improvements

- Real-time webcam detection
- Mobile application support
- More waste categories
- Higher accuracy with newer YOLO versions (YOLOv8/YOLOv11)
- Cloud-hosted prediction API

---

## 📄 License

This project is intended for educational and learning purposes.

---

## 👨‍💻 Author

**Mourya Sagar**

Artificial Intelligence & Data Science Student
