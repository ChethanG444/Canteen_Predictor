# 🍽️ Canteen Demand Predictor

A machine learning-powered web application that predicts food demand for a canteen based on various factors such as day of the week, weather conditions, attendance, and festivals. This helps reduce food waste and ensures efficient meal preparation.

## ✨ Features

- **Intelligent Predictions**: Unlike traditional models that only use historical demand, this system considers:
  - Weather conditions (Sunny, Cloudy, Rainy)
  - Day of the week (Weekday vs Weekend)
  - Festival days
  - Expected attendance
- **Interactive Web Interface**: User-friendly Streamlit app for easy predictions
- **Model Training Script**: Complete pipeline for training and evaluating the Random Forest model
- **Visual Analytics**: Generates charts and visualizations for demand analysis

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

### Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd hmm
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install required packages:
```bash
pip install -r requirements.txt
```

## 📋 Usage

### Training the Model

1. Ensure you have your data file `canteen_demand_data.xlsx` in the project directory
2. Run the training script:
```bash
python canteen_predictor.py
```

This will:
- Load and prepare the data
- Train a Random Forest Regressor model
- Evaluate the model performance
- Generate visualizations
- Save the trained model as `canteen_model.pkl`

### Running the Web Application

1. Start the Streamlit app:
```bash
streamlit run app.py
```

2. Open your browser to the URL shown (typically `http://localhost:8501`)
3. Enter the following information:
   - Day of the week
   - Expected attendance (using the slider)
   - Whether it's a festival day
   - Weather condition
4. Click "Predict Demand" to see predictions for each food item

## 📁 Project Structure

```
hmm/
├── app.py                      # Streamlit web application
├── canteen_predictor.py        # Model training and evaluation script
├── canteen_demand_data.xlsx    # Training data (Excel file)
├── requirements.txt            # Python dependencies
├── README.md                   # This file
└── .gitignore                  # Git ignore rules
```

## 🧠 Model Details

- **Algorithm**: Random Forest Regressor
- **Features**: Weekday, Weekend flag, Festival flag, Attendance, Weather conditions, Food items
- **Evaluation Metrics**: Mean Absolute Error (MAE) and R² Score

## 📊 Output Files

The training script generates:
- `canteen_model.pkl`: Trained model (excluded from git)
- `actual_vs_predicted_with_regression.png`: Model accuracy visualization
- `predicted_demand_bargraph.png`: Sample predictions bar chart
- `panel_summary_metrics.txt`: Model evaluation summary

*Note: These files are excluded from git and will be generated when you run the training script.*

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements.

## 📝 License

This project is open source and available for educational and commercial use.

## 🔮 Future Enhancements

- [ ] Add more external factors (season, special events)
- [ ] Implement time-series analysis
- [ ] Add user feedback loop for continuous model improvement
- [ ] Deploy to cloud platform
- [ ] Add API endpoints

