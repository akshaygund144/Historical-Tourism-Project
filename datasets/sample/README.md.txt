# Historical-Tourism-Project

## 📌 Overview
This project has two parts:
1. **Image Classification**: Using VGG16 + Transfer Learning to classify historical structures.
2. **Tourism Recommendation System**: Collaborative filtering based recommender using user ratings.

---

## ⚙️ Setup
1. Clone this repo:

git clone https://github.com/YourUsername/Historical-Tourism-Project.git

cd Historical-Tourism-Project

2. Install dependencies:

pip install -r requirements.txt

---

## ▶️ Run the project
Train CNN:

python src/cnn_model.py --train_dir datasets/Stuctures_Dataset --test_dir datasets/Dataset_test

Run Recommender:

python src/recommendation_system.py

---

## 📊 Data
- Full dataset is **not included** (too large).  
- A **sample dataset** is in `datasets/sample/` for testing.  
- Full dataset download link: <add Google Drive/Kaggle link here>  

---

## 📷 Results
Example accuracy/loss plots are saved in `results/`.  
