# 🌿 Crop Disease Prediction System

A deep learning-based web application that detects and predicts diseases in crops from leaf images, helping farmers identify plant health issues early and take timely action.

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Dataset](#dataset)
- [Model Architecture](#model-architecture)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Results](#results)
- [Screenshots](#screenshots)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)

---

## 📖 About the Project

Crop diseases are a major threat to agricultural productivity, causing significant economic losses each year. Early detection is critical to minimizing damage. This project uses **Convolutional Neural Networks (CNN)** to automatically classify crop leaf images and predict the type of disease affecting the plant — or confirm if the plant is healthy.

> Built as part of an academic/personal project to apply deep learning to real-world agricultural challenges.

---

## ✨ Features

- 📷 Upload a crop leaf image to get instant disease prediction
- 🧠 Deep learning model trained on a large plant disease dataset
- 🌾 Supports multiple crops (Tomato, Potato, Corn, Rice, etc.)
- 📊 Displays prediction confidence score
- 💊 Shows disease description and suggested remedies
- 🌐 Simple and intuitive web interface

---

## 🛠 Tech Stack

| Layer        | Technology                          |
|--------------|--------------------------------------|
| Frontend     | HTML, CSS, JavaScript                |
| Backend      | Python, Flask                        |
| ML Framework | TensorFlow / Keras                   |
| Model        | CNN (Custom / Transfer Learning)     |
| Dataset      | PlantVillage Dataset                 |
| Deployment   | Localhost / Heroku / Render          |

---

## 📂 Dataset

The model is trained on the **[PlantVillage Dataset](https://www.kaggle.com/datasets/emmarex/plantdisease)**, which contains:

- **54,000+** labeled images
- **38 disease classes** across **14 crop types**
- Categories include both diseased and healthy leaf samples

---

## 🧠 Model Architecture

- Base: Convolutional Neural Network (CNN)
- Layers: Conv2D → MaxPooling → BatchNormalization → Dropout → Dense
- Activation: ReLU (hidden layers), Softmax (output layer)
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Input Size: 128×128 pixels

Optional: Transfer learning using **VGG16 / MobileNetV2** for improved accuracy.

---

## ⚙️ Installation

### Prerequisites

- Python 3.8+
- pip

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/trivediaarav04-pixel/CROP-DISEASE-PREDICTION-SYSTEM.git
cd CROP-DISEASE-PREDICTION-SYSTEM

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the application
python app.py
```

Open your browser and navigate to `http://127.0.0.1:5000/`

---

## 🚀 Usage

1. Launch the web app using the steps above.
2. Click **"Upload Image"** and select a crop leaf photo.
3. Click **"Predict"** to get the result.
4. View the predicted disease name, confidence score, and remedy suggestions.

---

## 🗂 Project Structure

```
CROP-DISEASE-PREDICTION-SYSTEM/
│
├── static/
│   ├── css/              # Stylesheets
│   ├── js/               # JavaScript files
│   └── uploads/          # Uploaded images
│
├── templates/
│   └── index.html        # Main web page
│
├── model/
│   └── crop_disease_model.h5   # Trained model file
│
├── app.py                # Flask application
├── train.py              # Model training script
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation
```

---

## 📈 Results

| Metric       | Value     |
|--------------|-----------|
| Training Accuracy | ~95%  |
| Validation Accuracy | ~93% |
| Test Accuracy | ~92%     |
| Model Size   | ~45 MB    |

---

## 🖼 Screenshots

> *(Add screenshots of your web app here)*

```
Home Page → Upload Image → Prediction Result
```

---

## 🔮 Future Improvements

- [ ] Add support for more crop types
- [ ] Integrate real-time camera capture
- [ ] Deploy on cloud (AWS / Google Cloud)
- [ ] Add multilingual support for farmers
- [ ] Build a mobile app (Android/iOS)
- [ ] Integrate weather data for disease risk forecasting

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Aarav Trivedi**  
📧 [GitHub Profile](https://github.com/trivediaarav04-pixel)

---

> *"Empowering farmers with AI — one leaf at a time."* 🌱
