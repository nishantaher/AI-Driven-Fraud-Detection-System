# AI-Driven Fraud Detection System

## Project Overview
An end-to-end fraud detection system using machine learning and generative AI to identify suspicious banking transactions in real-time.

## Problem Statement
Financial institutions need automated systems to:
- Continuously monitor transactions
- Detect anomalous patterns using ML (not just rules)
- Provide AI-powered explanations for flagged transactions
- Maintain high precision (minimize false alarms)

## Tech Stack
- Python: Core language
- Scikit-learn: Isolation Forest for anomaly detection
- Pandas & NumPy: Data processing
- Plotly: Interactive visualizations
- Groq LLM: AI-powered explanations (llama-3.1-8b-instant)
- Jupyter Widgets: Interactive dashboard
- StandardScaler: Feature normalization

## Key Features
✓ Automatic safe transaction filtering
✓ Isolation Forest anomaly detection
✓ AI-powered fraud explanations
✓ Interactive transaction inspector
✓ Performance metrics (Precision, Recall, F1)
✓ Suspicious transaction export

## Dataset
- Source: bank_transactions_data.csv
- Records: 2,512 transactions
- Columns: 16 (TransactionID, Amount, LoginAttempts, etc.)
- Features: TransactionAmount, LoginAttempts, Duration, Age, Balance

## Model Performance
| Metric | Score |
|--------|-------|
| Precision | 69.00% |
| Recall | 31.22% |
| F1 Score | 0.4299 |
| Transactions Analyzed | 1,000 |
| Frauds Detected | 100 |

## How It Works

### Step 1: Data Preprocessing
- Load and clean banking transaction data
- Handle missing values
- Separate safe vs suspicious transactions using rules

### Step 2: Anomaly Detection
- Use Isolation Forest ML model
- Scale features with StandardScaler
- Detect transactions deviating from normal patterns

### Step 3: AI Explanations
- Use Groq LLM to generate reasoning for each flagged transaction
- Provide context-aware fraud analysis

### Step 4: Interactive Dashboard
- Select flagged transactions from dropdown
- View full transaction details
- Get AI-powered explanation

## Fraud Indicators
- High login attempts (4-5 attempts)
- Extended transaction duration (>250 seconds)
- High transaction amount (>$1000)
- Unusual account balance patterns
- Abnormal feature combinations

## How to Run

### Prerequisites
pip install pandas numpy scikit-learn plotly groq ipywidgets

### Steps
1. Place bank_transactions_data.csv in same folder as notebook
2. Add your Groq API key (get free from console.groq.com)
3. Run all cells in order
4. Use dashboard to explore suspicious transactions

### Get Groq API Key
1. Go to https://console.groq.com
2. Sign up free
3. Create API key
4. Replace in code: GROQ_API_KEY = "your-key-here"

## Output Files
- flagged_fraud_transactions.csv: All suspicious transactions
- fraud_detection_report.txt: Summary report
- Visualizations: 5 interactive Plotly charts

## Output Screenshots

### Interactive Dashboard
![Dashboard](screenshots/screenshot1_dashboard.png)

### Fraud Detection Visualizations
![Scatter Plot](screenshots/screenshot2_scatter_plot.png)
![Histogram](screenshots/screenshot3_histogram.png)
![Duration Plot](screenshots/screenshot4_duration_plot.png)
![Pie Chart](screenshots/screenshot5_pie_chart.png)

### Model Performance Metrics
![Metrics](screenshots/screenshot6_metrics.png)

### Project Summary Report
![Summary](screenshots/screenshot7_summary.png)

## Key Insights
1. Precision 69%: Of flagged transactions, 69% are actually fraudulent
2. Recall 31%: Model catches ~31% of actual frauds
3. Login Attempts: Strong indicator of fraud
4. Duration: Extended sessions are red flags
5. Amount: Higher amounts warrant investigation

## Technologies Learned
- Unsupervised Machine Learning (Isolation Forest)
- Generative AI Integration (Groq LLM)
- Feature Scaling & Normalization
- Classification Metrics (Precision, Recall, F1)
- Interactive Dashboards (Jupyter Widgets)
- Data ETL Pipeline

## Future Enhancements
- Real-time transaction monitoring
- Database integration (PostgreSQL)
- REST API for production deployment
- Advanced visualizations (Power BI)
- Ensemble methods (Random Forest + XGBoost)
- Scheduled automated reports

## Author
Built as part of Data Analysis + AI portfolio project

## License
Open source - feel free to use and modify
