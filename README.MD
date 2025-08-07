# 🧠 Scrap Material Classification – ML Pipeline

This project simulates real-time scrap material classification using image data.  
It was built as part of the ML Internship Assessment by AlfaStack Solutions Pvt. Ltd.

---

## 📁 Dataset Used

- **TrashNet** dataset (resized version)
- 6 material classes used: `cardboard`, `glass`, `metal`, `paper`, `plastic`, `trash`
- Preprocessed with resizing, normalization, and horizontal flipping.

---

## 🧠 Model Architecture

- Pretrained `MobileNetV2`
- Fine-tuned on 50 images per class
- Training Framework: `PyTorch`
- Evaluation metrics: Accuracy, Confidence Score

---

## 🚀 Project Structure

.
├── training.ipynb # Model training notebook
├── test.ipynb # Single image inference
├── simulation.ipynb # Real-time folder-based simulation
├── mobilenet_scrap_classifier.pth # Trained model
├── dataset-resized/ # Folder containing 6 class folders
├── results/
│ └── prediction_results.csv

---

## 🧪 How to Run

### 🔧 1. Install Requirements
```bash
pip install torch torchvision pandas pillow
📦 2. Train the Model
Run: training.ipynb
(Or use the pre-trained .pth file)

📷 3. Predict Single Image
Run: test.ipynb
Set path to any image from dataset.

🔁 4. Simulate Conveyor Prediction
Run: simulation.ipynb
Predictions will print on console and also save in results/prediction_results.csv

📊 Performance
Trained on: 300 images (50 per class)

Accuracy: ~80% (on training data)

Example Prediction Output:


plastic23.jpg → Predicted: plastic | Confidence: 0.89
🙋‍♂️ Author
Harshit Chugh

Built as part of AI Internship Test by AlfaStack Solutions Pvt. Ltd.
