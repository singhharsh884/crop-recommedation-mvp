# 🌾 AI-Based Crop Recommendation System MVP
## किसान मित्र - Smart Agricultural Advisor

A simple yet powerful AI-driven crop recommendation system that helps farmers make informed decisions about crop selection based on soil properties and weather conditions.

## 🎯 Features

### Core Functionality
- **AI-Powered Recommendations**: Machine learning model trained on agricultural data
- **Soil Analysis**: Comprehensive analysis of soil parameters (N, P, K, pH)
- **Weather Integration**: Considers temperature, humidity, and rainfall
- **Multi-crop Suggestions**: Provides top 3 crop recommendations with confidence scores
- **Bilingual Support**: English and Hindi crop names
- **Market Information**: Includes market prices and seasonal data
- **Farming Tips**: Practical advice for each recommended crop

### Technical Features
- **RESTful API**: FastAPI backend with automatic documentation
- **Mobile-Responsive**: Works on all devices
- **Offline-Ready**: Can work with cached data
- **Fast Predictions**: Real-time crop recommendations

## 📋 System Requirements

- Python 3.8 or higher
- 500MB free disk space
- Windows/Linux/Mac OS

## 🚀 Quick Start

### Installation

1. **Clone or download the project**
```bash
cd crop-recommendation-mvp
```

2. **Install dependencies** (if not already installed)
```bash
python -m venv venv
venv\Scripts\activate  # On Windows
pip install -r requirements.txt
```

3. **Train the model** (already done, but you can retrain)
```bash
python train_model.py
```

### Running the Application

#### Option 1: Using the start script (Windows)
```bash
start.bat
```

#### Option 2: Manual start
```bash
# Terminal 1: Start the backend
cd backend
python app.py

# Terminal 2: Open the frontend
# Simply open frontend/index.html in your browser
```

## 📱 How to Use

1. **Open the Application**
   - Navigate to `frontend/index.html` in your browser
   - Or go to http://localhost:8000 after starting the server

2. **Enter Soil Data**
   - **Nitrogen (N)**: 0-150 kg/ha
   - **Phosphorus (P)**: 0-200 kg/ha
   - **Potassium (K)**: 0-210 kg/ha
   - **Temperature**: 10-50°C
   - **Humidity**: 30-100%
   - **pH**: 3-10
   - **Rainfall**: 0-400 mm

3. **Get Recommendations**
   - Click "Get Crop Recommendation"
   - View the recommended crop with confidence score
   - Check alternative crops
   - Review soil analysis and recommendations

## 🌱 Supported Crops

The system currently supports 20 major crops including:
- **Cereals**: Rice (धान), Wheat (गेहूं), Maize (मक्का)
- **Cash Crops**: Cotton (कपास), Sugarcane (गन्ना), Jute (जूट)
- **Pulses**: Chickpea (चना), Lentil, Mungbean
- **Fruits**: Banana (केला), Apple, Orange, Grapes, Watermelon
- **Vegetables**: Tomato (टमाटर), Papaya
- **Others**: Groundnut (मूंगफली), Coconut, Pomegranate, Muskmelon

## 📊 API Documentation

### Endpoints

#### `POST /predict`
Predicts the best crop based on input parameters.

**Request Body:**
```json
{
  "N": 90,
  "P": 42,
  "K": 43,
  "temperature": 20.87,
  "humidity": 82,
  "ph": 6.5,
  "rainfall": 202.93
}
```

**Response:**
```json
{
  "recommended_crop": "rice",
  "confidence": 95.5,
  "top_3_crops": [...],
  "soil_analysis": {...},
  "crop_details": {...}
}
```

#### `GET /crops`
Returns list of all supported crops.

#### `GET /features`
Returns feature ranges and information.

#### `GET /health`
Health check endpoint.

## 🔧 Project Structure

```
crop-recommendation-mvp/
│
├── backend/
│   └── app.py              # FastAPI application
│
├── frontend/
│   └── index.html          # Web interface
│
├── data/
│   └── crop_data.csv       # Training dataset
│
├── models/
│   ├── crop_model.pkl      # Trained ML model
│   ├── label_encoder.pkl   # Label encoder
│   └── crop_info.json      # Crop metadata
│
├── train_model.py          # Model training script
├── requirements.txt        # Python dependencies
├── start.bat              # Windows startup script
└── README.md              # This file
```

## 🎯 Model Performance

- **Accuracy**: 85.71%
- **Algorithm**: Random Forest Classifier
- **Features**: 7 input parameters
- **Training Data**: 101 samples across 20 crops

### Important Features (by importance):
1. Phosphorus (P) - 18.3%
2. Rainfall - 17.6%
3. Humidity - 17.0%
4. Potassium (K) - 17.0%
5. Temperature - 11.7%

## 🚀 Future Enhancements

### Planned Features
1. **Satellite Integration**: Real-time soil data from satellite imagery
2. **Weather API**: Live weather data integration
3. **Market Prices**: Real-time market price updates
4. **Disease Detection**: Image-based crop disease identification
5. **Multilingual Support**: More regional languages
6. **Farmer Network**: Community features for knowledge sharing
7. **Offline Mode**: Complete offline functionality
8. **SMS/Voice Interface**: For feature phones

### Technical Improvements
- Database integration for user data
- User authentication and profiles
- Historical data tracking
- Advanced ML models (Deep Learning)
- Mobile app (React Native/Flutter)
- Cloud deployment (AWS/Azure)

## 🤝 Contributing

This is an MVP (Minimum Viable Product) designed for demonstration. To contribute:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is created for the Government of Jharkhand's Hackathon.

## 🙏 Acknowledgments

- Department of Higher and Technical Education, Government of Jharkhand
- Agricultural research data sources
- Open-source community

## 📞 Support

For issues or questions:
- Create an issue in the repository
- Contact the development team

---

**Note**: This is an MVP demonstration. For production use, additional features like authentication, data validation, and extensive testing would be required.

## Sample Test Data

For quick testing, use these sample values:
- **For Rice**: N=90, P=42, K=43, Temp=20.87, Humidity=82, pH=6.5, Rainfall=202.93
- **For Wheat**: N=104, P=35, K=35, Temp=18.07, Humidity=86, pH=5.76, Rainfall=49.86
- **For Cotton**: N=28, P=62, K=44, Temp=35, Humidity=65, pH=6.2, Rainfall=90
