# 🎓 Student Analysis Dashboard

This project is a Python-based automation and dashboard system for analyzing student data.

It reads raw student marks data from Excel, performs calculations, and generates:
- Student report
- Top 5 students
- Fail students list
- Interactive dashboard (Streamlit)

---

## 🚀 Features

- Automatic Total and Percentage Calculation
- Grade Assignment (A, B, C, D, Fail)
- Pass/Fail Detection
- Topper Identification
- Top 5 Students Extraction
- Fail Students Report
- Interactive Dashboard
- Download Reports (CSV)

---

## 📁 Files Generated

After running the script:

- student_report.xlsx → Full processed data  
- top5_students.xlsx → Top 5 students  
- fail_students.xlsx → Failed students  

---

## 🛠️ Technologies Used

- Python
- Pandas
- Streamlit
- OpenPyXL

---

## ▶️ How to Run

### Step 1: Install dependencies
`bash
pip install -r requirements.txt

### Step 2: Run the app
`bash
streamlit run app.py
