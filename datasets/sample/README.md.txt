# Historical Tourism Project

## 📌 Overview

This project combines **Computer Vision** and **Recommendation Systems** to enhance tourism experiences.

### 1. Historical Structure Classification

A deep learning model built using **VGG16 Transfer Learning** to classify historical monuments and structures from images.

### 2. Tourism Recommendation System

A collaborative filtering-based recommendation engine that suggests tourist destinations based on user ratings and preferences.

---

## 🚀 Features

* Historical monument image classification
* Transfer learning using VGG16
* Image augmentation and preprocessing
* Collaborative filtering recommendation system
* Accuracy and loss visualization
* Modular and reusable code structure

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* VGG16 Transfer Learning
* NumPy
* Pandas
* Matplotlib
* Scikit-learn

---

## 📂 Project Structure

```text
Historical-Tourism-Project/
│
├── datasets/
│   ├── sample/
│   ├── Structures_Dataset/
│   └── Dataset_test/
│
├── results/
│   ├── accuracy_plot.png
│   └── loss_plot.png
│
├── src/
│   ├── cnn_model.py
│   └── recommendation_system.py
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YourUsername/Historical-Tourism-Project.git
cd Historical-Tourism-Project
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

### Train the CNN Model

```bash
python src/cnn_model.py \
--train_dir datasets/Structures_Dataset \
--test_dir datasets/Dataset_test
```

### Run the Recommendation System

```bash
python src/recommendation_system.py
```

---

## 📊 Dataset

Due to GitHub file size limitations, the complete dataset is not included in this repository.

* Sample dataset available in `datasets/sample/`
* Full dataset: **[Add Kaggle/Google Drive Link Here]**
* Dataset contains images of historical monuments and tourist attractions.

---

## 📈 Results

The CNN model generates:

* Training Accuracy
* Validation Accuracy
* Training Loss
* Validation Loss

Sample plots are stored in the `results/` directory.

---

## 🔮 Future Improvements

* Deploy model using Flask/FastAPI
* Build a web interface for tourists
* Integrate location-based recommendations
* Use advanced recommendation techniques (Matrix Factorization, Hybrid Recommenders)
* Add real-time image prediction

---

## 👨‍💻 Author

**Akshay Gund**

* Data Analyst
* M.Tech (BITS Pilani)
* Aspiring AI / Data Scientist



