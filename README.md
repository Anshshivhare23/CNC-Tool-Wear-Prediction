# Predictive Maintenance

## 📋 Description

This project implements a **predictive maintenance system** using machine learning to predict tool wear in CNC machining processes. By analyzing sensor data from cutting forces, vibrations, and acoustic emissions, the model can forecast tool wear and help optimize maintenance schedules, reducing downtime and increasing operational efficiency.

## 🎯 Objective

The goal of this project is to:
- Predict cutting tool wear based on real-time sensor data
- Identify patterns in CNC machining operations
- Enable proactive maintenance scheduling
- Reduce unexpected tool failures and production downtime
- Improve overall equipment effectiveness (OEE)

## 📊 Dataset

The project uses the **Anand Enterprises CNC Machining Dataset**, which contains:

- **Sensor Features:**
  - Cutting forces: `force_x`, `force_y`, `force_z`
  - Vibration signals: `vibration_x`, `vibration_y`, `vibration_z`
  - Acoustic emission: `acoustic_emission_rms`
  
- **Target Variable:**
  - `tool_wear` - The actual wear of the cutting tool (in original units)

- **Metadata:**
  - `timestamp` - Time progression of measurements
  - `experiment_tag` - Experimental conditions and identifiers

## 🔧 Technology Stack

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Scikit-learn** - Machine learning models and preprocessing
- **Matplotlib & Seaborn** - Data visualization
- **Jupyter Notebook** - Interactive development environment
- **Twilio** - SMS alert notifications (optional)

## 🚀 Project Workflow

### 1. **Data Loading & Exploration**
   - Load data from Excel file 
   - Perform exploratory data analysis (EDA)
   - Check for missing values
   - Generate descriptive statistics

### 2. **Data Visualization**
   - Time-series plots for each sensor feature
   - Distribution analysis of tool wear
   - Correlation analysis between features

### 3. **Feature Scaling**
   - Apply StandardScaler (Z-score normalization) to sensor features
   - Normalize all sensor inputs to have zero mean and unit variance
   - Preserve original units of target variable (`tool_wear`)
   - Exclude metadata columns (`timestamp`, `experiment_tag`)

### 4. **Feature Engineering**
   - Extract statistical features from raw sensor signals
   - Compute aggregated metrics (mean, std, min, max)
   - Generate lag features for temporal dependencies
   - Create rolling window statistics

### 5. **Model Development**
   - Train regression models to predict tool wear
   - Implement multiple algorithms for comparison
   - Perform hyperparameter tuning
   - Evaluate model performance using appropriate metrics

### 6. **Model Evaluation**
   - Assess predictions on test data
   - Calculate performance metrics (MSE, RMSE, R², MAE)
   - Visualize predictions vs actual values
   - Identify prediction patterns and anomalies

## 📈 Key Features

✅ **Comprehensive Data Preprocessing** - Missing value handling, outlier detection  
✅ **Intelligent Feature Scaling** - Proper normalization without affecting target variable  
✅ **Advanced Feature Engineering** - Statistical and temporal feature extraction  
✅ **Multiple Models** - Comparison of different regression algorithms  
✅ **Visual Analytics** - Detailed plots and charts for insights  
✅ **Production Ready** - Scaled model suitable for real-world deployment  
✅ **SMS Alerts** - Optional Twilio integration for notifications  

## 💡 Use Cases

- **Predictive Maintenance** - Forecast tool replacement needs before failure
- **Cost Optimization** - Reduce unnecessary maintenance and premature tool replacement
- **Quality Assurance** - Maintain consistent product quality by monitoring tool condition
- **Production Planning** - Schedule maintenance during planned downtime
- **Process Optimization** - Identify optimal operating conditions for tool longevity

## 📝 How to Use

### 1. Clone the Repository
```bash
git clone <repository-url>
cd Predictive_Maintenance
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl jupyter python-dotenv twilio
```

### 3. Setup Environment Variables (Optional - Only for SMS Alerts)

**Step 1:** Copy the example environment file
```bash
cp .env.example .env
```

**Step 2:** Edit `.env` and add your Twilio credentials
```
TWILIO_ACCOUNT_SID=your_account_sid_here
TWILIO_AUTH_TOKEN=your_auth_token_here
TWILIO_PHONE=
OWNER_PHONE=
```

**Step 3:** Get your credentials from [Twilio Console](https://www.twilio.com/console)

⚠️ **IMPORTANT SECURITY NOTE:**
- **NEVER commit the `.env` file to GitHub!**
- The `.env` file is protected by `.gitignore`
- Only `.env.example` should be committed
- Each developer should create their own `.env` locally

### 4. Prepare Your Data
- Ensure `AnandEnterprises.xlsx` is in the project root directory
- Verify the data format matches the expected schema

### 5. Run the Notebook
```bash
jupyter notebook Predictive_Maintenance.ipynb
```

### 6. Execute Cells
- Run cells sequentially from top to bottom
- Review outputs and visualizations
- Adjust parameters as needed

## 🔍 Model Output

The trained model provides:
- **Tool Wear Predictions** - Estimated wear values for given sensor inputs
- **Confidence Intervals** - Uncertainty quantification for predictions
- **Feature Importance** - Which sensors matter most for predictions
- **Trend Analysis** - Historical and forecasted tool wear patterns
- **SMS Alerts** - Notifications when critical wear levels are detected (if SMS enabled)

## 📊 Performance Metrics

The model is evaluated using:
- **RMSE** (Root Mean Square Error) - Overall prediction accuracy
- **R² Score** - Percentage of variance explained
- **MAE** (Mean Absolute Error) - Average absolute deviation
- **Cross-validation Score** - Model generalization capability

## 🔐 Security

This project follows security best practices:

- **Sensitive Credentials:** Store API keys and tokens in `.env` file
- **Version Control:** `.gitignore` prevents accidental commits of sensitive data
- **Environment Variables:** Load credentials at runtime, not hardcoded
- **Example File:** `.env.example` provides template without actual credentials

### Files Protected by `.gitignore`
- `.env` - Your actual credentials
- `__pycache__/` - Python cache files
- `.ipynb_checkpoints/` - Jupyter checkpoints
- Data files (`.xlsx`, `.csv`) - Large data files

## 🎓 Learning Outcomes

This project demonstrates:
- Data preprocessing and feature engineering best practices
- Time-series analysis and forecasting
- Machine learning model development and evaluation
- Real-world application of sensor data analysis
- Industrial IoT and predictive analytics implementation
- Security best practices for API credentials

## 📚 References

- CNC Machining Process Optimization
- Predictive Maintenance Literature
- Machine Learning for IoT Applications
- Feature Scaling and Normalization Techniques
- [Twilio SMS API Documentation](https://www.twilio.com/docs/sms)

## ⚙️ Requirements

- Python 3.7 or higher
- 4GB RAM minimum
- Excel file with sensor data
- (Optional) Twilio account for SMS alerts

## 📄 License

This project is provided as-is for educational and research purposes.

## 👨‍💼 Author

Developed as a machine learning project for predictive maintenance in manufacturing.

---

**Last Updated:** 2026

For questions or improvements, feel free to reach out!
