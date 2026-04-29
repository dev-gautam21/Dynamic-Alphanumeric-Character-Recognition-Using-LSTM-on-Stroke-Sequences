# Dynamic Alphanumeric Character Recognition using LSTM on Stroke Sequences

## 📌 Project Overview

This project implements a **real-time handwriting recognition system** that identifies **alphanumeric characters (A–Z, 0–9)** based on how they are written.

Unlike traditional OCR systems that analyze static images, this system captures **dynamic stroke data (x, y coordinates over time)** and uses an **LSTM (Long Short-Term Memory) model** to recognize characters.

👉 This allows the model to distinguish similar-looking characters like:
- `O` vs `0`
- `S` vs `5`
- `Z` vs `2`

---

## 🎯 Objectives

- Capture handwriting as **stroke sequences**
- Process and normalize temporal data
- Train an **LSTM model** for classification
- Achieve **high accuracy with low latency**
- Enable **real-time prediction**

---

## 🧠 Key Features

- ✍️ Real-time handwriting input using Tkinter GUI  
- 🔁 Data augmentation (50x expansion)  
- 📊 LSTM-based sequence learning  
- ⚡ Fast inference (< 100 ms)  
- 🎯 Accuracy: **~96.5%**  

---

## 🏗️ Project Workflow

1. **Data Collection**
   - Capture (x, y) stroke coordinates using GUI

2. **Preprocessing**
   - Resampling strokes to fixed length (50 points)
   - Normalization of coordinates

3. **Data Augmentation**
   - Rotation, scaling, translation, noise
   - Converts small dataset → large dataset

4. **Model Training**
   - LSTM model learns temporal patterns

5. **Prediction**
   - Real-time character recognition

---

## 📁 Project Structure

```bash
src/
├── collect_data.py    # GUI for data collection
├── augment.py         # Data augmentation
├── preprocess.py      # Resampling & normalization
├── model.py           # LSTM model
├── train.py           # Training script
├── predict.py         # Real-time prediction

README.md
requirements.txt
.gitignore
```


---

## ⚙️ Technologies Used

- **Language:** Python  
- **Libraries:** TensorFlow, Keras, NumPy  
- **GUI:** Tkinter  
- **Tools:** Git, GitHub  

---

## 🚀 Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/dev-gautam21/Dynamic-Alphanumeric-Character-Recognition-Using-LSTM-on-Stroke-Sequences.git
cd Dynamic-Alphanumeric-Character-Recognition-Using-LSTM-on-Stroke-Sequences
```
### 2️⃣ Install dependencies
```
pip install -r requirements.txt
```
### ▶️ How to Run
Step 1: Collect Data
```
python src/collect_data.py
```
Step 2: Augment Data
```
python src/augment.py
```
Step 3: Train Model
```
python src/train.py
```
Step 4: Run Prediction
```
python src/predict.py
```
## 📊 Model Details
- **Model:** LSTM (128 units)
- **Input:** 50 (x, y) points
- **Output:** 36 classes (A–Z, 0–9)
- **Accuracy:** ~96.5%
- **Latency:** < 100 ms

## 📂 Dataset
- Dataset is not included (large size)
- **Generate using:**
```
python src/collect_data.py
```

## 📈 Results
- High accuracy on validation data
- Distinguishes similar characters effectively
- Works in real-time

## ⚠️ Limitations
- Only uppercase letters + digits
- Small dataset (augmented)
- No pressure data

## 🔮 Future Improvements
- Add lowercase support
- Increase dataset size
- Mobile deployment (TensorFlow Lite)
- Continuous word recognition

## 👨‍💻 Authors
- Gautam Sharma
- Abhishek Choudhary
- Nishant Verma
- Rijuta Sharma
- Mehakdeep Kaur (MENTOR)

Apex Institute of Technology, Chandigarh University
