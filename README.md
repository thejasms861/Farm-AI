# FarmAI - AI-Powered Smart Farming Assistant 🌿

![FarmAI](https://img.shields.io/badge/FarmAI-Smart%20Farming-green)
![Python](https://img.shields.io/badge/Python-3.8+-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Flask](https://img.shields.io/badge/Flask-3.0-lightgrey)
![License](https://img.shields.io/badge/License-MIT-yellow)

FarmAI is an intelligent farming assistant that uses AI and Machine Learning to help farmers detect plant diseases, get crop recommendations, access weather forecasts, and receive farming guidance.

## 🌟 Features

### 1. **Plant Disease Identification** 🔬
- AI-powered disease detection using Deep Learning CNN
- Detects **38 different plant diseases** across **14 crop types**
- Real-time image analysis with confidence scores
- Drag-and-drop image upload interface
- Color-coded health status and treatment recommendations
- Supports: Apple, Tomato, Grape, Corn, Potato, Pepper, Cherry, Peach, Strawberry, Orange, Squash, Blueberry, Raspberry, Soybean

### 2. **Smart Crop Recommendations** 🌾
- ML-based crop suggestions
- Analyzes soil nutrients (NPK values)
- Considers environmental factors (Temperature, Humidity, pH, Rainfall)

### 3. **Weather Forecast** ☀️
- Real-time weather updates
- Temperature and humidity tracking
- Integrated farming decisions

### 4. **Fertilizer Recommendations** 🧪
- Customized fertilizer suggestions
- Based on soil quality and crop requirements

### 5. **Smart Farming Guide** 📚
- Step-by-step farming guidance
- Crop planting schedules
- Pest control advice
- Best practices for sustainable farming

## 🛠️ Tech Stack

### Frontend
- **HTML5** - Structure
- **CSS3** - Styling with modern gradients and animations
- **JavaScript (Vanilla)** - Interactive functionality and API calls

### Backend
- **Python 3.8+** - Core programming language
- **Flask 3.0** - REST API framework
- **Flask-CORS** - Cross-Origin Resource Sharing

### Machine Learning
- **TensorFlow 2.x** - Deep learning framework
- **Keras** - High-level neural networks API
- **CNN Model** - Convolutional Neural Network for disease classification
- **38 Classes** - Trained on multiple plant diseases

### Image Processing
- **Pillow (PIL)** - Image manipulation
- **NumPy** - Numerical computing

## 📋 Prerequisites

Before running the application, ensure you have:

- **Python 3.8 or higher** installed
- **pip** (Python package manager)
- **Git** (for cloning the repository)
- Modern web browser (Chrome, Firefox, Edge, Safari)

## 🚀 Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/thejasms861/Farm-AI.git
cd Farm-AI
```

### Step 2: Install Python Dependencies

Navigate to the disease identification folder and install required packages:

```bash
cd PLANT-DISEASE-IDENTIFICATION
pip install -r requirements_api.txt
```

Or install packages individually:

```bash
pip install flask flask-cors tensorflow numpy pillow
```

### Step 3: Verify Model File

Ensure the trained model file exists:
```
PLANT-DISEASE-IDENTIFICATION/trained_plant_disease_model.keras
```

This file should be approximately **89.83 MB**. If missing, the model won't work.

## ▶️ Running the Application

### Method 1: Run Both Frontend and Backend

#### Start the Backend API Server

Open a terminal/command prompt:

```bash
cd PLANT-DISEASE-IDENTIFICATION
python app.py
```

You should see:
```
Starting FarmAI Disease Detection API...
API will be available at http://localhost:5000
* Running on http://127.0.0.1:5000
```

#### Open the Frontend

Open another terminal or file explorer:

**Option A - Using File Explorer:**
- Navigate to `AgriSens-web-app` folder
- Double-click `index.html`

**Option B - Using Browser:**
- Open your browser
- Go to: `file:///path/to/Farm-AI/AgriSens-web-app/index.html`

**Option C - Using Command Line (Windows):**
```bash
cd AgriSens-web-app
start index.html
```

**Option C - Using Command Line (Mac/Linux):**
```bash
cd AgriSens-web-app
open index.html    # Mac
xdg-open index.html    # Linux
```

### Method 2: Quick Start (Windows PowerShell)

```powershell
# Start API Server
cd PLANT-DISEASE-IDENTIFICATION
Start-Process python -ArgumentList "app.py" -NoNewWindow

# Open Frontend
cd ..\AgriSens-web-app
Start-Process index.html
```

## 🎯 Using the Disease Detection Feature

1. **Start the API Server** (see above)
2. **Open the web application** in your browser
3. **Click** "Identify Plant Diseases" button
4. **Upload** a plant leaf image:
   - Click the upload area, OR
   - Drag and drop an image
5. **Wait** for analysis (2-5 seconds)
6. **View Results**:
   - Plant type
   - Disease name (or "Healthy" status)
   - Confidence percentage
   - Treatment recommendations

## 📁 Project Structure

```
Farm-AI/
├── AgriSens-web-app/           # Frontend files
│   ├── index.html              # Main homepage
│   ├── disease-identification.html  # Disease detection page
│   ├── css/                    # Stylesheets
│   ├── js/                     # JavaScript files
│   ├── images/                 # Image assets
│   ├── guide/                  # Farming guide pages
│   ├── weather-forecast/       # Weather feature
│   ├── explore/                # Explore section
│   └── developing-phase/       # Features in development
│
├── PLANT-DISEASE-IDENTIFICATION/  # Backend & ML
│   ├── app.py                  # Flask API server
│   ├── main.py                 # Original Streamlit app
│   ├── requirements_api.txt    # Python dependencies
│   ├── trained_plant_disease_model.keras  # CNN model (89.83 MB)
│   ├── Diseases.png            # Disease reference image
│   ├── training_hist.json      # Training history
│   └── test/                   # Test images
│
├── CROP-RECOMMENDATION/        # Crop recommendation module
├── Datasets/                   # Training datasets
├── Results/                    # Model results
├── vercel.json                 # Vercel deployment config
└── README.md                   # This file
```

## 🌐 API Endpoints

### Base URL
```
http://localhost:5000
```

### Endpoints

#### 1. Health Check
```http
GET /
```
**Response:**
```json
{
  "status": "success",
  "message": "FarmAI Disease Detection API is running",
  "version": "1.0"
}
```

#### 2. Predict Disease
```http
POST /predict
Content-Type: multipart/form-data
```

**Request:**
- `image`: Image file (PNG, JPG, JPEG)

**Response:**
```json
{
  "success": true,
  "plant": "Tomato",
  "disease": "Early blight",
  "confidence": 95.67,
  "raw_prediction": "Tomato___Early_blight"
}
```

## 🐛 Troubleshooting

### Issue: Connection Refused (ERR_CONNECTION_REFUSED)

**Solution:** Make sure the Flask API server is running:
```bash
cd PLANT-DISEASE-IDENTIFICATION
python app.py
```

### Issue: ModuleNotFoundError

**Solution:** Install missing dependencies:
```bash
pip install flask flask-cors tensorflow numpy pillow
```

### Issue: Model File Not Found

**Solution:** Ensure `trained_plant_disease_model.keras` exists in the `PLANT-DISEASE-IDENTIFICATION` folder.

### Issue: CORS Error

**Solution:** Flask-CORS is already configured. If issues persist:
```bash
pip install --upgrade flask-cors
```

### Issue: TensorFlow Warnings

**Info:** TensorFlow warnings about oneDNN are informational and don't affect functionality. To suppress:
```bash
set TF_ENABLE_ONEDNN_OPTS=0  # Windows
export TF_ENABLE_ONEDNN_OPTS=0  # Mac/Linux
```

### Issue: Port 5000 Already in Use

**Solution:** Change the port in `app.py`:
```python
app.run(debug=True, host='0.0.0.0', port=5001)  # Change 5000 to 5001
```

Then update the URL in `disease-identification.html`:
```javascript
const response = await fetch('http://localhost:5001/predict', {
```

## 🚀 Deployment

### Deploy Frontend to Vercel

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Deploy:
```bash
vercel
```

3. Follow the prompts and select `AgriSens-web-app` as the root directory

### Deploy Backend to Heroku/Railway

**For Heroku:**

1. Create `Procfile`:
```
web: cd PLANT-DISEASE-IDENTIFICATION && gunicorn app:app
```

2. Add `gunicorn` to requirements:
```bash
pip install gunicorn
pip freeze > requirements.txt
```

3. Deploy:
```bash
heroku create farmai-api
git push heroku master
```

**For Railway:**

1. Connect your GitHub repository
2. Set root directory to `PLANT-DISEASE-IDENTIFICATION`
3. Railway will auto-detect Flask and deploy

## 📊 Supported Plant Diseases

The model can detect the following plant diseases:

| Plant | Diseases |
|-------|----------|
| **Apple** | Apple scab, Black rot, Cedar apple rust, Healthy |
| **Tomato** | Bacterial spot, Early blight, Late blight, Leaf Mold, Septoria leaf spot, Spider mites, Target Spot, Yellow Leaf Curl Virus, Mosaic virus, Healthy |
| **Grape** | Black rot, Esca (Black Measles), Leaf blight, Healthy |
| **Corn** | Cercospora leaf spot, Common rust, Northern Leaf Blight, Healthy |
| **Potato** | Early blight, Late blight, Healthy |
| **Pepper** | Bacterial spot, Healthy |
| **Cherry** | Powdery mildew, Healthy |
| **Peach** | Bacterial spot, Healthy |
| **Strawberry** | Leaf scorch, Healthy |
| **Orange** | Citrus greening |
| **Squash** | Powdery mildew |
| **Others** | Blueberry, Raspberry, Soybean (Healthy) |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👥 Authors

- **Thejas M S** - [@thejasms861](https://github.com/thejasms861)

## 🙏 Acknowledgments

- Original AgriSens project by [@ravikant-diwakar](https://github.com/ravikant-diwakar)
- TensorFlow and Keras teams
- Plant disease dataset contributors

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

**Made with ❤️ for Farmers** 🌾

