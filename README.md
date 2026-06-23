# 💰 AI Finance Tracker

An intelligent Finance Tracker built with **Python**, **Streamlit**, and the **Groq API** that helps users analyze financial data from CSV and Excel files. Upload your transaction records, spending reports, or financial statements and receive AI-powered insights, summaries, and visualizations instantly.

---

## 🚀 Features

### 📂 File Upload Support

* Upload financial data in:

  * CSV (`.csv`)
  * Excel (`.xlsx`, `.xls`)
* Automatic data loading and validation

### 📊 Financial Analytics

* Income vs Expense analysis
* Monthly spending breakdown
* Category-wise expense tracking
* Budget monitoring
* Savings calculation

### 🤖 AI-Powered Insights

* Natural language financial summaries
* Spending pattern analysis
* Expense anomaly detection
* Personalized recommendations
* Financial health assessment using Groq LLM

### 📈 Interactive Visualizations

* Expense distribution charts
* Monthly trend analysis
* Category-wise comparisons
* Income vs Expense graphs
* Custom financial dashboards

### ⚡ Fast & User-Friendly Interface

* Built with Streamlit
* Responsive and interactive UI
* Real-time data processing
* Easy file upload workflow

---

## 🛠️ Tech Stack

| Technology          | Purpose                       |
| ------------------- | ----------------------------- |
| Python              | Backend Logic                 |
| Streamlit           | Web Application Framework     |
| Pandas              | Data Processing               |
| Plotly / Matplotlib | Data Visualization            |
| Groq API            | AI-Powered Financial Insights |
| OpenPyXL            | Excel File Handling           |

---

## 📁 Project Structure

```text
finance-tracker/
│
├── app.py
├── requirements.txt
├── .env
├── README.md
│
├── data/
│   └── sample_finance_data.csv
│
├── utils/
│   ├── data_processor.py
│   ├── charts.py
│   └── ai_insights.py
│
└── assets/
    └── screenshots/
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/finance-tracker.git

cd finance-tracker
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Mac/Linux**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Groq API Setup

Create a `.env` file in the project root directory:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Get your API key from the Groq Console.

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will open automatically in your browser.

---

## 📊 Example Workflow

1. Upload a CSV or Excel financial file.
2. Review automatically generated statistics.
3. Explore charts and spending trends.
4. Generate AI-powered financial insights.
5. Receive recommendations for better budgeting and savings.

---

## 📸 Screenshots

Add screenshots of your application here:

```text
assets/screenshots/dashboard.png
assets/screenshots/analysis.png
assets/screenshots/ai-insights.png
```

---

## 🔮 Future Enhancements

* Multi-file analysis
* PDF statement support
* Budget goal tracking
* Forecasting and prediction
* Database integration
* User authentication
* Export reports to PDF
* Multi-currency support

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new feature branch
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

### Built with ❤️ using Python, Streamlit, and Groq AI
